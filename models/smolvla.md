---
type: model
tags: [vla, flow-matching, open-source, lerobot, small-model]
created: 2026-12-25
updated: 2026-12-28
---

# SmolVLA

SmolVLA 是 Hugging Face 在 2025-06-02 发布的轻量级视觉-语言-动作模型（VLA），参数量 4.5 亿（450M）。论文标题为 *SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics*（arXiv:2506.01844，24 页），代码、预训练权重和训练数据都在 LeRobot 中开放。

它的定位是“能在单卡训练、在消费级显卡甚至 CPU 上部署”的小型 VLA，同时用 LeRobot 社区采集的数据（主要是 SO100 低成本机械臂）做预训练。论文称效果与比它大 10 倍的 VLA 可比。

本笔记的事实来源是论文 v1 和 LeRobot 仓库 commit `9f44766`（与 [LeRobot 代码笔记](../code/lerobot.md) 同一版本，0.7.2）的源码。我没有实际运行过模型。

## 架构和基座

SmolVLA 由两个部分组成：一个冻结的小型视觉语言模型（VLM）做感知，一个用流匹配训练的动作专家（action expert）输出连续动作块。结构上和 π0 是同一类思路，但把 VLM 换成 5 亿参数级、只取前半部分层，并冻结整个 VLM。

| 部分 | 内容 | 维度 |
|---|---|---|
| 视觉编码器 | SmolVLM-2 的 SigLIP，只用全局图、不做 tiling，经 pixel shuffle 压缩 | 输入 512×512，每帧最多 64 个图像 token |
| 语言骨干 | SmolVLM-2 的 SmolLM2 解码器，只用前 16 层（共 32 层） | 隐藏维度 960，15 个注意力头，5 个 KV 头 |
| 状态 token | 机器人状态经一个线性层投影成 1 个 token，放在前缀末尾 | 960 |
| 动作专家 | 16 层 Transformer，交叉注意力和因果自注意力交替，流匹配 | 隐藏维度 720（0.75 × 960） |
| 参数总量 | 约 4.5 亿，其中动作专家约 1 亿 | |

### 一次前向的数据流

```text
相机图像（最多 3 路）──► SigLIP + pixel shuffle ──► 每帧 ≤ 64 个图像 token ──┐
语言指令 ──► 分词（LeRobot 默认最多 48 个 token）───────────────────────────┤
机器人状态 ──► 线性投影 ──► 1 个状态 token ────────────────────────────────┤
                                                                             ▼
                                       [图像 token] [语言 token] [状态 token]（前缀）
                                                                             │
                                      SmolVLM-2 前 16 层（冻结）──► 缓存 KV
                                                                             │
带噪动作块 50 × 32 ──► 线性映射 + 时间步 MLP ──► 50 个动作 token ────────────┘
                                                                             │
                                      动作专家 16 层：CA / SA 交替，10 步 Euler 积分
                                                                             │
                                                                             ▼
                                                                     50 × 32 动作块
```

### 结构细节

下面的配置数字来自论文和 LeRobot 的 `configuration_smolvla.py`（commit `9f44766`）。

**VLM 只取前 16 层**。SmolVLM-2 的文本解码器一共 32 层，SmolVLA 丢掉后 16 层，只用前 16 层的输出特征去条件化动作专家。论文的消融（LIBERO 平均成功率）：

| 使用的 VLM 层数 | 平均成功率 |
|---|---|
| 8 层 | 75.0% |
| 16 层 | 78.5% |
| 24 层 | 79.5% |
| 32 层（全部） | 80.3% |
| 隔层取（Skip 2） | 75.5% |
| 换成 2.56 亿的小 VLM | 75.8% |

取一半层数是速度和性能的折中：比缩小 VLM 好，比用全部层省一半计算。

**视觉 token 压到每帧 64 个**。SmolVLM-2 原本用图像切块（tiling）提升精度，SmolVLA 为了速度不用 tiling，只用全局图，再用 pixel shuffle 把每帧压到最多 64 个 token。所以多相机也不至于撑爆序列长度。

**状态放在前缀，不放在后续的 token 里**。机器人状态经线性层投影成 1 个 token，和图像、语言一起送进 VLM（代码里排在图像和语言之后）。论文对比了两种放法：把状态放 VLM 前缀时 LIBERO 平均 80.3%，放动作专家侧（suffix）只有 73.3%。

**动作专家是交叉注意力和自注意力交替**。动作专家有 16 层，每 2 层里 1 层是交叉注意力（CA），1 层是因果自注意力（SA），也就是 8 层 CA 加 8 层 SA：

- **CA 层**：动作 token 作为 query，VLM 的特征作为 key / value，让动作读取观测。
- **SA 层**：50 个动作 token 之间做因果注意力，只能看前面的动作，防止未来信息泄漏。

论文消融：纯 CA 79.0%，纯 SA 74.5%，CA / SA 交替 85.5%；SA 用双向掩码掉到 67.5%。

**动作和时间的注入**。50 步动作块每一步是一维向量（LeRobot 里补零到 32 维），经线性层映射到专家维度 720。流匹配的时间步做正弦余弦编码后，和动作嵌入拼在一起，过两层 MLP（SiLU 激活），做法和 π0 一致。论文把专家隐藏维度从 1.0 倍降到 0.75 倍（960 → 720）来换速度。

**输出**。动作专家最后一层输出经线性层从 720 维降回 32 维，得到速度场。前缀（图像、语言、状态）在推理时只算一次并缓存 KV，10 步 Euler 去噪只算动作专家部分。

**流匹配目标**。论文的写法：

```text
带噪动作 A^τ = τ × A + (1 − τ) × ε，ε 是标准高斯噪声
网络学习的速度场 u = ε − A
损失 = ‖ 动作专家(A^τ, 观测特征) − u ‖²
```

`τ` 和 π0 一样从 Beta 分布采样。论文在 LIBERO 上对比：流匹配 80.25%，L1 回归 75.25%。

**训练时只训动作专家**。VLM 的视觉编码器和语言解码器全部冻结，只训练动作专家、状态投影层、动作输入输出投影层和时间 MLP。这既是它能在低成本硬件上训练的原因，也意味着 VLM 的视觉语言能力完全来自 SmolVLM-2 的原始预训练。

### 和其他 VLA 的结构对比

| 项目 | OpenVLA（2024） | π0.5（2025） | SmolVLA（2025） |
|---|---|---|---|
| 参数 | 7B | 约 3.3B | 0.45B |
| 视觉语言骨干 | Llama 2 7B + DINOv2/SigLIP | PaliGemma 3B | SmolVLM-2 500M（只用前 16 层） |
| VLM 是否训练 | 全量微调 | 端到端训练 | 冻结 |
| 动作输出 | 7 个离散 token | 流匹配动作块 | 流匹配动作块，50 步 |
| 输入 | 单图 + 指令 | 多图 + 指令 + 文本状态 | 最多 3 路图 + 指令 + 状态 token |

## 训练数据

预训练数据全部来自 Hugging Face Hub 上的 LeRobot 社区数据集：

| 项目 | 数值 |
|---|---|
| 数据集数量 | 481 个 |
| 轨迹数 | 22.9K |
| 帧数 | 10.6M |
| 机器人本体 | SO100（单一机型） |

筛选标准包括本体类型、轨迹数、数据质量和帧覆盖情况。和学术数据集相比，社区数据有三类问题，论文分别处理：

- **任务描述噪声大**。有些数据集用 `task desc` 这类占位符，或者只写 “Hold”“Up”，甚至没有指令。论文用 Qwen2.5-VL-3B-Instruct 采样代表帧自动生成一句简短的动作导向描述。
- **相机命名不统一**。不同数据集里 `images.laptop` 可能是俯视、侧视或腕部视角。论文人工把每路相机映射到三种标准视角：top、wrist、side，重命名为 `OBS_IMAGE_1`、`OBS_IMAGE_2`、`OBS_IMAGE_3`，多余视角在训练时丢弃。
- **图像尺寸统一**。训练时缩放到 512×512。

## 训练方法

### 预训练

- 只训练动作专家和几个投影层，VLM 冻结。
- 流匹配输出长度 50 的动作块。
- batch size 256；前 100 步 warmup，学习率按余弦从 1e-4 降到 2.5e-6；AdamW，β=(0.9, 0.95)。
- bfloat16 加 `torch.compile()`；固定序列长度和 batch size，丢掉凑不满一个 batch 的多余帧。
- 预训练用了 4 块 GPU，作者说单卡也能训练（只是 batch 放不下）；整个项目（含消融和基线）约消耗 3 万 GPU 小时。

### 下游微调

- 从 `lerobot/smolvla_base` 初始化，在目标任务数据上微调。
- LeRobot 文档建议每个任务先准备约 50 条示范，并且每个变化条件（例如物体位置）都要有足够样本；50 条分布在 5 个起始位置、每个位置 10 条的效果比 25 条好很多。
- 文档给的参考：2 万步在单块 A100 上约 4 小时，batch size 64。
- 默认微调配置只训练动作专家（`train_expert_only=True`），视觉编码器冻结（`freeze_vision_encoder=True`），状态投影层可训练（`train_state_proj=True`）。
- 论文在 LIBERO 上微调 10 万步、batch 64；真机任务微调 20 万步。作者说实际可以比这少很多步。

LeRobot 默认配置（`SmolVLAConfig`）：

| 参数 | 默认值 |
|---|---|
| `chunk_size` / `n_action_steps` | 50 / 50 |
| `n_obs_steps` | 1 |
| `resize_imgs_with_padding` | (512, 512) |
| `tokenizer_max_length` | 48 |
| `num_steps`（去噪步数） | 10 |
| `num_vlm_layers` | 16 |
| `self_attn_every_n_layers` | 2 |
| `expert_width_multiplier` | 0.75 |
| `max_state_dim` / `max_action_dim` | 32 / 32 |
| 优化器 | lr 1e-4，β=(0.9, 0.95)，weight decay 1e-10 |
| 调度 | warmup 1000 步，30k 步余弦衰减到 2.5e-6 |

## 输入和输出

- 输入：最多 3 路相机图像、机器人状态向量（不足 32 维补零）、一句语言指令。每次只看当前一帧观测（`n_obs_steps=1`），没有历史帧。
- 输出：50 步连续动作块，动作维度补零到 32 维。
- 动作生成：流匹配 10 步 Euler 去噪；前缀 KV 缓存复用。
- 控制频率：论文真机实验的相机帧率是 30 fps；模型一次输出 50 步，执行方式可以同步也可以异步。论文没有给出单步推理延迟的数字。

## 推理和部署

### 异步推理栈

论文的一个重要工程贡献是异步推理（asynchronous inference），它和模型结构无关，任何输出动作块的策略都能用。

做法是把机器人端（RobotClient）和策略端（PolicyServer）分开：

1. 机器人端从动作队列里逐步取动作执行。
2. 当队列剩余比例低于阈值 `g`（论文常用 `g=0.7`）时，采集新观测并异步发给策略端预测下一个动作块，同时继续执行当前队列。
3. 新块返回后，把重叠时间步的动作聚合起来。
4. 发送观测前在关节空间比较相似度，近似重复的观测直接丢弃，减少无用的服务器调用。

三种阈值的行为：

| 阈值 | 行为 | 问题 |
|---|---|---|
| `g=0` | 队列清空后才预测下一块 | 推理期间机器人空等（同步模式） |
| `g≈0.7` | 剩约 30% 时触发预测 | 论文采用的折中 |
| `g=1` | 每个控制周期都发观测 | 最灵敏，但每步都要前向，算力消耗大 |

真机效果（SO100 三任务）：

| 模式 | 平均成功率 | 平均任务耗时 | 60 秒内完成抓放次数 |
|---|---|---|---|
| 同步 | 78.3% | 13.75 秒 | 9 |
| 异步 | 73.3% | 9.70 秒 | 19 |

异步快了约 30%，固定时间内完成数翻倍，但平均成功率略降：Pick-Place 75% → 80%，Stacking 90% → 90%，Sorting 70% → 50%。异步不是免费提升，要在响应速度和动作精度之间按任务调参。

### 部署条件

- 论文称可在消费级 GPU 甚至 CPU 上部署，但没有给具体硬件和延迟基准。
- LeRobot 的 rollout 提供异步推理和 RTC（real-time chunking）选项，用于在推理较慢时平滑动作；官方文档还给了面向 SO100/SO101 的实机命令。
- `smolvla_base` 期望相机名为 `camera1`、`camera2`、`camera3`。用自己的数据集训练或推理时，要用 `rename_map` 把数据集里的相机名映射过去，否则会报特征不匹配。

## 评测结果

### 仿真

LIBERO（多任务微调，10 次/任务）：

| 方法 | 参数 | 机器人数据预训练 | 平均成功率 |
|---|---|---|---|
| SmolVLA | 0.45B | 否 | 87.3% |
| π0 | 3.3B | 是 | 86.0% |
| OpenVLA | 7B | 是 | 76.5% |
| Octo | 93M | 是 | 75.1% |
| Diffusion Policy | — | 否 | 72.4% |

各子集：Spatial 90%、Object 96%、Goal 92%、Long 71%。

- 注意：仿真表里的 SmolVLA 没有用社区机器人数据预训练，只从 VLM 初始化；真机实验才用预训练后的 `smolvla_base`。
- 论文还给了 2.25B 版本：LIBERO 平均 88.75%，Meta-World 平均 68.24%。
- Meta-World 上 0.45B 版本平均 57.3%，对比 π0（预训练版）47.9%。
- 论文称相比 π0，训练快约 40%，显存少 6 倍。

### 真机

SO100 多任务微调：

| 方法 | Pick-Place | Stacking | Sorting | 平均 |
|---|---|---|---|---|
| ACT | 70% | 50% | 25% | 48.3% |
| π0（3.5B） | 100% | 40% | 45% | 61.7% |
| SmolVLA（0.45B） | 75% | 90% | 70% | 78.3% |

SO101 单任务（Pick-Place-Lego）：分布内 ACT 70%、SmolVLA 90%；分布外（新位置）ACT 40%、SmolVLA 50%。

预训练和多任务微调的作用（SO100 三任务平均）：

| 设置 | 平均成功率 |
|---|---|
| 单任务训练，不预训练 | 40.0% |
| 多任务训练，不预训练 | 51.7% |
| 多任务训练，社区数据预训练 | 78.3% |

### 设计消融

论文在 LIBERO 上做消融，模型都不做机器人数据预训练、VLM 冻结，只从 VLM 初始化训练动作专家：

| 项目 | 结果 |
|---|---|
| 注意力机制 | CA 79.0%、SA 74.5%、CA+SA 交替 85.5% |
| 动作 token 掩码 | 因果 74.5%、双向 67.5% |
| VLM 层数 | 取前 16 层 78.5%，全部 32 层 80.3% |
| 状态位置 | 放 VLM 前缀 80.3%，放动作专家侧 73.3% |
| 训练目标 | 流匹配 80.25%，L1 回归 75.25% |
| 动作块长度 | 1 步 50.0%、10 步 84.0%、50 步 80.3%、100 步 74.5% |
| 执行几步后刷新观测 | 每 1 步 80.3%、每 10 步 82.8%、每 30 步 70.8%、执行完 50 步 51.8% |

最后一行和异步推理的取舍直接相关：动作块很长但不刷新观测，成功率会明显下降。

## 局限

论文列出的局限：

- **数据来自单一本体 SO100**。虽然能微调到 SO101，但跨本体预训练数据缺失。
- **数据规模小**。约 2.3 万条轨迹，远小于 OpenVLA 的约 100 万条。
- **VLM 底座不是为机器人训练的**。SmolVLM-2 的预训练偏图文和 OCR，是否适合机器人交互还不确定。
- **没有联合训练互联网多模态数据**。
- **任务偏简单、时长短**。长时任务需要分层策略或规划。
- **只做了模仿学习**，没有强化学习。

工程上要注意：

- 输入只有当前一帧观测，没有观测历史。
- 50 步动作块执行完再刷新会导致掉点，实际部署要用异步、缩短执行步数或 RTC。
- 论文的仿真结论（不预训练）和真机结论（预训练）用的不是同一个初始化，横向比较时别混。
- 论文没给出推理延迟、显存下限和量化结果，选型时要自己测。

## 许可证和算力需求

- **许可证**：LeRobot 代码和 `lerobot/smolvla_base` 权重均为 Apache-2.0；底座 SmolVLM-2-500M 也是 Apache-2.0。
- **预训练**：论文用了 4 块 GPU，整个项目约 3 万 GPU 小时（包含消融和基线）。
- **微调**：官方文档给的参考是单块 A100、batch 64、2 万步约 4 小时；作者称消费级显卡减 batch 也能训。
- **推理**：论文称可跑在消费级 GPU 或 CPU 上；没有给延迟数字。本机（M4 Pro，MPS）实测单次 50 步动作块约 0.20 秒，MPS 驱动内存约 1.3 GB。
- **发布物**：`lerobot/smolvla_base`；LeRobot 内置策略实现；论文用的 SO100/SO101 真机数据集（见来源）；Colab 微调 notebook。

## 复现情况

- [x] 离线推理跑通（Apple M4 Pro / MPS，单帧前向，未接实机）
- [x] LeRobot 微调跑通（200 步冒烟训练，batch 4；完整 2 万步未跑）

### 本机实测（2026-12-25）

环境：Apple M4 Pro、48 GB 统一内存、macOS，使用 MPS，没有 CUDA；Python 3.12.9，uv 虚拟环境安装 `lerobot[dataset,smolvla]`（commit `9f44766`，版本 0.7.2），依赖 torch 2.15.0、transformers 5.22.2、av 15.1.0。数据集 `lerobot/svla_so100_pickplace`：50 条轨迹、19631 帧、30 fps、2 路相机（top 和 wrist，640×480），状态和动作都是 6 维。

训练（冒烟测试，不是完整微调）：

```bash
lerobot-train \
  --policy.path=lerobot/smolvla_base \
  --dataset.repo_id=lerobot/svla_so100_pickplace \
  --policy.repo_id=local/smolvla_200 \
  --policy.push_to_hub=false \
  --rename_map='{"observation.images.top": "observation.images.camera1", "observation.images.wrist": "observation.images.camera2"}' \
  --batch_size=4 --steps=200 --num_workers=0 --log_freq=50 \
  --output_dir=/tmp/smolvla-run/outputs/train/smoke200 \
  --job_name=smolvla_200 --policy.device=mps --trackio.enable=false
```

实测结果：

| 项目 | 结果 |
|---|---|
| 可训练参数 / 总参数 | 99.88M / 450.05M（与论文的 450M、动作专家约 100M 一致） |
| 速度（batch 4，MPS） | 稳定后约 0.60 秒/步（1.67 步/秒、7 样本/秒），200 步约 2 分钟 |
| 损失 | 约 0.94（起点）→ 0.55（50 步）→ 0.37（100 步）→ 0.26（200 步） |
| 产物 | `checkpoints/000200/pretrained_model/`，含模型权重、tokenizer 和前/后处理流水线 |

离线推理：

```python
policy = SmolVLAPolicy.from_pretrained(ckpt).to("mps").eval()
pre, post = make_pre_post_processors(policy.config, pretrained_path=ckpt)
# 数据集单帧样本转成 batch_size=1，做 rename_map，再走 pre
chunk = policy.predict_action_chunk(batch)  # (1, 50, 6)
actions = post(chunk)                        # 反归一化后的 50 步动作
```

| 项目 | 结果 |
|---|---|
| 输出形状 | 50 步 × 6 维动作块，反归一化后为各关节目标值 |
| 动作块推理延迟 | 约 0.19–0.20 秒（预热后 5 次平均 0.196 秒，约 5.1 块/秒） |
| MPS 内存 | 常驻约 0.88 GB，驱动占用约 1.27 GB |
| 范围限制 | 只做了离线单帧前向，没有接 SO100 实机，也没有测闭环成功率 |

踩过的坑：

- 只装 `lerobot[smolvla]` 不够，训练脚本导入数据集模块时报缺 `datasets`，要装 `lerobot[dataset,smolvla]`。
- macOS 上 `torchcodec` 找不到 FFmpeg 动态库，自动回退到 `pyav`；`cv2` 和 `av` 各带一份 `libavdevice`，启动时有重复符号告警，不影响运行。
- 数据集相机名是 `observation.images.top` 和 `observation.images.wrist`，必须用 `rename_map` 映射到 `camera1`、`camera2`。该数据集只有两路相机，也能正常工作。
- `--resume=true` 在已有 checkpoint 目录上恢复时，0.7.2 的训练脚本报 `Optimizer config is required but not provided in TrainPipelineConfig`；没有继续追，改为新开目录重跑。
- `policy.select_action()` 返回模型输出空间里的归一化动作，真实部署要经过后处理流水线反归一化；`predict_action_chunk` 的输出同样要过 postprocessor。
- 首次运行需要下载模型和数据、初始化较慢（约几分钟）；缓存之后重启只要几秒。

LeRobot 官方微调命令（来自文档）：

```bash
lerobot-train \
  --policy.path=lerobot/smolvla_base \
  --dataset.repo_id=lerobot/svla_so100_pickplace \
  --policy.repo_id=${HF_USER}/my_smolvla \
  --rename_map='{"observation.images.top": "observation.images.camera1", "observation.images.wrist": "observation.images.camera2"}' \
  --batch_size=64 \
  --steps=20000 \
  --output_dir=outputs/train/my_smolvla \
  --job_name=my_smolvla_training \
  --policy.device=cuda \
  --trackio.enable=true
```

实机推理（文档还提供 `lerobot-rollout`）：

```bash
lerobot-rollout \
  --strategy.type=base \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_blue_follower_arm \
  --robot.cameras="{ top: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}}" \
  --rename_map='{"observation.images.top": "observation.images.camera1", "observation.images.wrist": "observation.images.camera2"}' \
  --task="Grasp a lego block and put it in the bin." \
  --policy.path=${HF_USER}/my_smolvla
```

记录环境、显存、延迟和踩过的坑。

## 我的分析

- **工程价值大于结构创新**。结构还是“VLM + 流匹配动作专家”，但通过冻结 VLM、只取前 16 层、每帧 64 个视觉 token、专家维度 0.75 倍，把训练和部署成本压到个人可承受的范围，并且整套绑定 LeRobot 和 SO100/SO101 硬件。
- **小 VLM 够用**。仿真里 0.45B 不做机器人预训练就在 LIBERO 拿到 87.3%，高于 7B 的 OpenVLA 和 3.3B 的 π0。前提是动作头用流匹配连续输出、输入分辨率给到 512×512。
- **冻结 VLM 只是这个规模的取舍**。VLM 不更新省了显存和算力，但预训练知识无法针对机器人微调；π0.5、π1 这类大模型走的是端到端联合训练。复现小任务时这个取舍划算，做跨本体泛化时不够。
- **数据清洗比模型更花功夫**。481 个社区数据集的主要工作是统一相机命名、用 VLM 重写任务描述、筛质量。结果是预训练把真机平均成功率从 51.7% 拉到 78.3%，比任何结构改动都大。
- **异步推理栈可以直接复用**。队列阈值、重叠聚合、关节空间相似度过滤这套逻辑和模型无关。但论文的数据说明它不是免费提升：排序任务从 70% 掉到 50%，需要按任务调阈值和执行步数。
- **适合作为第一次动手的对象**。本机（M4 Pro，MPS）不用 CUDA 就完成了 200 步微调和离线推理，单次 50 步动作块约 0.20 秒，MPS 内存约 1.3 GB；完整 2 万步微调仍需数小时。建议先用 `svla_so100_pickplace` 跑通，再换自己的任务。

## 相关笔记

- 专题：[VLA 概述](../topics/VLA概述.md)
- 模型：[π0.5](pi05.md)（流匹配动作专家加大模型路线）；[DreamZero](dreamzero.md)（世界动作模型）
- 论文：[OpenVLA](../papers/2024-openvla.md)（离散 token 路线，用于对比）；[SmolVLA 论文](https://arxiv.org/abs/2506.01844)
- 代码：[LeRobot](../code/lerobot.md)（SmolVLA 实现在 `src/lerobot/policies/smolvla/`）；[GitHub](https://github.com/huggingface/lerobot)
- 数据集：[LIBERO](../datasets/libero.md)、Meta-World、LeRobot 社区数据集（笔记待写）；论文真机数据集 [svla_so100_pickplace](https://huggingface.co/spaces/lerobot/visualize_dataset?path=%2Flerobot%2Fsvla_so100_pickplace%2Fepisode_0)、svla_so100_stacking、svla_so100_sorting、svla_so101_pickplace

## 来源

- 论文：[SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics](https://arxiv.org/abs/2506.01844)，arXiv:2506.01844v1，2025-06-02
- 模型：[lerobot/smolvla_base](https://huggingface.co/lerobot/smolvla_base)
- 文档：[LeRobot — SmolVLA](https://huggingface.co/docs/lerobot/smolvla)
- 源码：[huggingface/lerobot](https://github.com/huggingface/lerobot)，commit `9f4476652dc4371618fcbe1607620e2e3b9e46a2`（0.7.2）；主要文件为 `src/lerobot/policies/smolvla/configuration_smolvla.py`、`src/lerobot/policies/smolvla/modeling_smolvla.py`
- 底座模型：[SmolVLM2-500M-Video-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct)，Apache-2.0
