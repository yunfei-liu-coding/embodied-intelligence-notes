---
type: paper
title: "OpenVLA: An Open-Source Vision-Language-Action Model"
venue: "CoRL 2024"
year: 2024
url: "https://arxiv.org/abs/2406.09246"
tags: [vla, open-source, discrete-token, llm, finetune]
created: 2026-12-25
updated: 2026-12-25
---

# OpenVLA: An Open-Source Vision-Language-Action Model

OpenVLA 是 Stanford、UC Berkeley 等机构在 2024-06-13 发布的开源视觉-语言-动作模型（VLA），7B 参数，训练数据是 Open X-Embodiment 中约 97 万条真实机器人轨迹。论文发表在 CoRL 2024，获 Outstanding Paper Award Finalist。

它和闭源的 RT-2-X（55B）属于同一路线：拿一个预训练好的视觉语言模型，用机器人数据微调成策略。OpenVLA 的贡献有两块：一是把模型权重、训练代码和微调流程全部开放；二是系统研究了 VLA 的微调与部署方法（全量微调、LoRA、量化推理）。

本笔记的事实来源是论文 v3（2024-09-05）和 GitHub 仓库 `openvla/openvla`（commit `c8f03f48`，2025-03-23）的源码。我没有实际运行过模型。

## 解决什么问题

- **现有 VLA 闭源**。RT-2-X（55B）等模型不公开结构、训练数据和权重，外部无法研究和复现。
- **缺少 VLA 的微调与部署方法**。怎样用少量示范把 VLA 微调到新机器人、新任务，怎样在消费级显卡上训练和推理，此前没有系统的公开答案。
- **开源基线不够强**。OpenVLA 之前最好的开源通用策略 Octo（93M 参数）不是从视觉语言模型起步的，在需要语言指代的任务上表现有限。

## 模型结构

OpenVLA 是在 Prismatic-7B 视觉语言模型上微调出来的。结构就是“双视觉编码器 + MLP 投影层 + Llama 2 7B”，把连续动作离散成语言模型词表里的 token，用下一 token 预测来生成动作。

| 部分 | 内容 | 维度 |
|---|---|---|
| 视觉编码器 | DINOv2 ViT-L/14（带 4 个 register）和 SigLIP ViT-SO400M/14，输入 224×224 | 每路 256 个 patch；DINOv2 1024 维，SigLIP 1152 维，拼接后 2176 维 |
| 投影层 | 3 层 MLP，GELU 激活 | 2176 → 8704 → 4096 → 4096 |
| 语言骨干 | Llama 2 7B 基座（非对话版） | 32 层，隐藏维度 4096，32 个注意力头 |
| 动作输出 | 复用语言模型的输出头，从 256 个动作 token 中预测 | 每个动作维度 1 个 token，共 7 个 |

论文表 1 记可训练参数 71.88 亿（7188.1M），论文称视觉编码器约 6 亿参数。

### 一次前向的数据流

```text
图像 224×224 ──┬─► DINOv2 ViT-L/14 ──► 256 × 1024 ─┐
               └─► SigLIP So400M/14 ──► 256 × 1152 ─┴─► 按 patch 通道拼接 256 × 2176
                                                          │
                                                          ▼ 3 层 MLP（GELU）
                                                     256 × 4096 图像 token
指令文本 ──► 模板"In: What action should the robot take to {指令}?\nOut: "──► 文本 token
                                                                 │
        [图像 token × 256] + [文本 token] ──► Llama 2 7B ──► 7 个动作 token
                                                                  │
                                                                  ▼ 反离散化 + 反归一化
                                                          7 维连续动作
```

### 结构细节

**双视觉编码器在通道维融合，不是拼成两串 token**。同一张图分别过 DINOv2 和 SigLIP，源码里两个编码器都取倒数第二层的 patch 特征。第 i 个 patch 的两路特征在通道维拼成 2176 维，所以图像总共还是 256 个 token，不是 512 个。DINOv2 提供低层空间细节，SigLIP 提供和语言对齐的语义特征。

**投影层**。论文正文说是一个“小型 2 层 MLP”，源码里的 `FusedMLPProjector`（配置名 `fused-gelu-mlp`）实际是 3 个线性层：2176 → 8704（4 倍宽）→ 4096 → 4096，前两层后各接一个 GELU。作用是把视觉 patch 特征映射到 Llama 2 的 4096 维嵌入空间。

**语言骨干**。用 Llama 2 7B 基座模型（`llama2-7b-pure`），不是对话微调版。提示词是单轮模板：`In: What action should the robot take to {指令}?\nOut: `，没有 system prompt。推理时源码会先把指令转成小写。

**动作表示**。7 维动作沿用 RT-1/RT-2 的约定：末端执行器平移增量 3 维、旋转增量 3 维、夹爪 1 维。处理分三步：

1. **按数据集归一化**。每个数据集的每一维动作分别用该数据集 1% 和 99% 分位数映射到 [-1, 1]，而不是 min-max。这样能忽略离群动作，避免离散区间被少数异常值撑大。
2. **离散成 256 个 bin**。在 [-1, 1] 上均匀切 256 个区间，取区间中心作为解码值。
3. **映射成词表 token**。Llama 2 分词器只预留了 100 个特殊 token，不够 256 个 bin 用；OpenVLA 沿用 RT-2 的做法，把词表里最少使用的最后 256 个 token 覆盖成动作 token。7 维动作正好对应 7 个 token。

**训练目标**。标准的下一 token 预测，交叉熵只在 7 个动作 token 的位置上计算，图像 token 和提示词 token 不计入损失。

**推理**。给定图像和指令，自回归生成 7 个 token（`max_new_tokens=7`），把 token ID 还原成各维的 bin 中心，再按目标数据集的 q01/q99 反归一化。所以调用 `predict_action` 时必须传 `unnorm_key`（例如 `bridge_orig`），多数据集训练的模型不能省略。

**输入输出的硬限制**：只有单张第三人称图像，没有本体状态、没有历史帧、没有多相机；一次前向只输出一步动作，没有动作块（action chunking）。

### 和后续主流结构的对比

| 项目 | OpenVLA（2024） | π0.5（2025） |
|---|---|---|
| 语言骨干 | Llama 2 7B | PaliGemma（Gemma 2B）加独立动作专家 |
| 视觉编码器 | DINOv2 加 SigLIP 融合 | SigLIP |
| 动作输出 | 7 个离散 token，自回归 | 流匹配生成连续动作块 |
| 单次输出 | 1 步动作 | 50 步动作块 |
| 控制频率 | 约 6 Hz（RTX 4090） | 50 Hz |

## 训练数据

- 来源：[Open X-Embodiment](../datasets/open-x-embodiment.md)。
- 筛选条件：只保留操作任务、至少有一路第三人称相机、单臂末端执行器控制的数据，这样才能统一成“单张图 + 7 维动作”的格式。
- 规模：约 97 万条轨迹，论文附录表 3 列出 27 个数据集及其混合权重。
- 混合权重主要沿用 Octo 的规则：任务和场景更多样的数据集加权，重复度高的降权。与 Octo 相比新增了 DROID 等数据集，DROID 权重为 10%。

附录表 3 中权重较高的数据集：

| 数据集 | 权重 |
|---|---|
| BridgeData V2 | 13.3% |
| Fractal | 12.7% |
| Kuka | 12.7% |
| DROID（仅前三分之二训练） | 10.0% |
| BC-Z | 7.5% |
| FMB | 7.1% |
| Language Table | 4.4% |
| Stanford Hydra | 4.4% |

数据清洗和取舍：

- 过滤掉 Bridge 数据集里的全零动作。论文说这一步对避免模型在评测时卡住很重要。
- DROID 学得慢，训练中动作 token 准确率一直上不去；论文在最后三分之一的训练里把它移出混合，把权重分给其他数据集。

## 训练方法

### 预训练

- 从 Prismatic-7B VLM 初始化，全量微调全部 7B 参数，包括视觉编码器。
- 训练 27 个 epoch，batch size 2048，学习率固定 2e-5，没有 warmup。
- 算力：64 块 A100 训练 14 天，约 21,500 A100-hours。

论文在 BridgeData V2 上做小规模实验得到的设计结论：

| 选择 | 结论 |
|---|---|
| VLM 骨干 | Prismatic 好于 LLaVA，LLaVA 好于 IDEFICS-1；语言指代任务上 LLaVA 比 IDEFICS 高 35 个百分点，Prismatic 又比 LLaVA 高约 10 个百分点 |
| 输入分辨率 | 224×224 和 384×384 效果没有差别，后者训练慢 3 倍，所以用 224 |
| 视觉编码器是否微调 | 必须微调。冻结视觉编码器会明显掉点，这和普通 VLM 训练的常见做法相反 |
| 训练轮数 | 需要多轮，直到动作 token 准确率超过 95%；最终用了 27 个 epoch |
| 学习率 | 固定 2e-5 最好，warmup 没有收益 |

### 微调新任务

论文测试了全量微调和参数高效微调两类方法。

- **全量微调**：每个任务用 10–150 条示范，8 块 A100 训练 5–15 小时。
- **LoRA**：只训练 1.4% 的参数，单块 A100 训练 10–15 小时，比全量微调省约 8 倍算力。
- 微调时要开图像增强（`--image_aug True`）。仓库 README 说明：关掉增强会看到接近 100% 的动作准确率，因为 `openvla-7b` 的预训练数据已经覆盖了该数据集，容易过拟合。

源码 `vla-scripts/finetune.py` 的默认参数：

| 参数 | 默认值 |
|---|---|
| LoRA rank / alpha / dropout | 32 / min(rank, 16) / 0.0 |
| LoRA 目标模块 | `all-linear`（所有线性层） |
| 学习率 | 5e-4 |
| batch size | 16 |
| 最大步数 | 200,000 |
| 图像增强 | 开启 |

**注意**：论文 5.2–5.4 节的微调对比用的是另一个稍小的模型，只用了 SigLIP 视觉编码器，训练数据也是 Octo 的混合配方，不是最终的 DINOv2+SigLIP 版 `openvla-7b`。论文在 5.3 节脚注 4 说明了这一点。

## 输入和输出

- 输入：单张第三人称 RGB 图像（224×224）和一句语言指令。
- 输出：7 维末端执行器增量动作（平移 3 维、旋转 3 维、夹爪 1 维），按目标数据集统计量反归一化后交给控制器。
- 动作块：无，每次只生成一步。
- 控制频率：动作生成约 6 Hz（RTX 4090，bfloat16，不开编译和投机解码等优化）。微调实验用的控制器是 5 Hz（Franka-Tabletop）和 15 Hz（Franka-DROID）。

## 实验和结论

### 多机器人开箱即用

| 评测 | OpenVLA | RT-2-X（55B） | Octo（93M） | RT-1-X（35M） |
|---|---|---|---|---|
| BridgeData V2 WidowX，17 个任务 170 次试验 | 70.6% | 50.6% | 20.0% | 18.5% |
| Google Robot，12 个任务 60 次试验 | 85.0% | 78.3% | 26.7% | 33.3% |

- 合计 29 个评测任务，OpenVLA 比 RT-2-X 平均高 16.5 个百分点，参数量少约 7 倍。
- 例外是语义泛化：涉及互联网概念的任务（例如“把可乐罐移到 Taylor Swift 旁边”），RT-2-X 更好。原因是 RT-2-X 会把互联网图文数据和机器人数据一起训练，OpenVLA 只用机器人数据微调，预训练知识被冲淡了。

### 少量数据微调

| 设置 | Diffusion Policy | Octo | OpenVLA（不预训练） | OpenVLA |
|---|---|---|---|---|
| Franka-Tabletop（5 Hz，7 个任务） | 48.5% | 43.4% | 43.4% | 67.2% |
| Franka-DROID（15 Hz，2 个任务） | 35.0% | 38.3% | 21.7% | 58.3% |

- Diffusion Policy 在单一指令、动作精细的任务上更强。
- OpenVLA 在多物体、多指令、需要语言指代的任务上更好，是唯一在全部任务上成功率都 ≥ 50% 的方法。
- “OpenVLA（不预训练）”是直接把基座 Prismatic VLM 在目标数据上微调，明显更差，说明 OpenX 预训练本身有价值。

### 参数高效微调（Franka-Tabletop 子集）

| 方法 | 成功率 | 训练参数（百万） | 显存（batch 16） |
|---|---|---|---|
| 全量微调 | 69.7% | 7,188.1 | 163.3 GB（2 卡 FSDP） |
| 只训最后一层 | 30.3% | 465.1 | 51.4 GB |
| 冻结视觉编码器 | 47.0% | 6,760.4 | 156.2 GB（2 卡） |
| Sandwich（视觉、词嵌入、最后一层） | 62.1% | 914.2 | 64.0 GB |
| LoRA r=32 | 68.2% | 97.6 | 59.7 GB |
| LoRA r=64 | 68.2% | 195.2 | 60.5 GB |

LoRA 用 1.4% 的可训练参数达到和全量微调相当的效果，rank 从 32 加到 64 没有收益。

### LIBERO 仿真基准（LoRA 微调）

| 方法 | Spatial | Object | Goal | Long | 平均 |
|---|---|---|---|---|---|
| OpenVLA（LoRA r=32） | 84.7% | 88.4% | 79.2% | 53.7% | 76.5% |
| Octo | 78.9% | 85.7% | 84.6% | 51.1% | 75.1% |
| Diffusion Policy | 78.3% | 92.5% | 68.3% | 50.5% | 72.4% |

仿真上的优势比真机小，论文认为原因是预训练只用真实数据，存在域差。

### 量化推理

在 BridgeData V2 的 8 个代表任务上测试：

| 精度 | 成功率 | 显存 |
|---|---|---|
| bfloat16 | 71.3% | 16.8 GB（正文写约 15 GB） |
| int8 | 58.1% | 10.2 GB |
| int4 | 71.9% | 7.0 GB |

int8 掉点主要不是精度问题，而是推理变慢：在评测用的 A5000 上只有 1.2 Hz，和训练时的 5 Hz 控制器动态不匹配。int4 在 A5000 上约 3 Hz，成功率与 bfloat16 持平。

### 消融

- **OpenX 预训练**：只用 BridgeData V2 训练（OpenVLA-Bridge）比完整 OpenVLA 掉 30 个百分点。
- **双视觉编码器**：只用 SigLIP 掉约 5 个百分点。
- **视觉编码器微调**：冻结视觉编码器明显更差，结果见论文表 10。
- **不微调视觉编码器或只训最后一层**：见上表，掉点严重。

## 局限

论文列出的局限：

- **只有单张图像输入**。不支持多相机、本体状态和观测历史。
- **推理太慢**。6 Hz 无法用于 ALOHA 这类 50 Hz 双臂任务；论文建议加动作块或投机解码。
- **可靠性不足**。任务成功率通常低于 90%。
- **语义泛化弱于 RT-2-X**。没有联合训练互联网图文数据。
- **算力受限，很多设计问题没展开**：基座 VLM 规模、互联网数据联合训练、视觉特征选择等。

工程上还有几点：

- 动作空间是单臂末端增量，没有关节空间、底盘和双臂；换本体会损失表达能力。
- 离散 token 自回归每维一个 token，动作精度受 256 格限制，而且每步都要跑一次 7B 模型。
- 论文的微调结论来自较小的 SigLIP-only 模型，不能直接当成 `openvla-7b` 的精确数字。

## 算力、许可证与复现

- **预训练**：64 块 A100 × 14 天，约 21,500 A100-hours；batch size 2048，27 个 epoch。
- **LoRA 微调**：单块 A100 80GB、10–15 小时；仓库示例 batch size 16 时约需 72 GB 显存，减小 batch 最低可在约 27 GB 显存的显卡上跑。学习率 5e-4，LoRA r=32。
- **推理**：bfloat16 约 15–17 GB 显存；int4 约 7 GB；RTX 4090 上约 6 Hz。
- **许可证**：代码仓库和 Hugging Face 模型卡标注 MIT；底座 Llama 2 权重受 Meta 的 Llama 2 许可约束，商用前需要核对。视觉编码器 DINOv2、SigLIP 各有原始许可证。
- **发布物**：`openvla/openvla-7b` 主模型；LIBERO 四个任务套件各自的 LoRA 检查点；微调 notebook；PyTorch 训练代码；REST 推理服务脚本（`vla-scripts/deploy.py`）。

推理示例（来自仓库 README）：

```python
processor = AutoProcessor.from_pretrained("openvla/openvla-7b", trust_remote_code=True)
vla = AutoModelForVision2Seq.from_pretrained(
    "openvla/openvla-7b",
    attn_implementation="flash_attention_2",
    torch_dtype=torch.bfloat16,
    low_cpu_mem_usage=True,
    trust_remote_code=True,
).to("cuda:0")

prompt = "In: What action should the robot take to {<INSTRUCTION>}?\nOut:"
inputs = processor(prompt, image).to("cuda:0", dtype=torch.bfloat16)
action = vla.predict_action(**inputs, unnorm_key="bridge_orig", do_sample=False)
```

LoRA 微调命令（来自仓库 README，BridgeData V2 示例）：

```bash
torchrun --standalone --nnodes 1 --nproc-per-node 1 vla-scripts/finetune.py \
  --vla_path "openvla/openvla-7b" \
  --data_root_dir <数据目录> \
  --dataset_name bridge_orig \
  --run_root_dir <输出目录> \
  --adapter_tmp_dir <适配器临时目录> \
  --lora_rank 32 \
  --batch_size 16 \
  --grad_accumulation_steps 1 \
  --learning_rate 5e-4 \
  --image_aug True
```

- [ ] 推理跑通
- [ ] LoRA 微调跑通

## 对我的启发

- **贡献主要是开放和配方，不是结构创新**。结构就是现成 VLM 加动作 token 化；真正稀缺的是 97 万条轨迹的清洗、混合比例，以及全量微调、LoRA、量化的完整实验。
- **动作离散化有三个可复用的工程细节**：用 1%/99% 分位数而不是 min-max；借用词表末尾 256 个低频 token 而不是加新 token；推理时必须带训练时的数据集统计量做反归一化。
- **“视觉编码器必须微调、要训 27 轮”是机器人任务和 VLM 任务的差别**。机器人控制需要精细空间信息，按 VLM 的经验冻结视觉塔或只训一两轮会明显掉点。
- **这个结构已经被新路线取代**。单步 6 Hz 的离散自回归在 2025 年后基本让位给“动作专家 + 流匹配 + 动作块”（π0、π0.5、GR00T N1 等）。OpenVLA 团队自己也发布了 OpenVLA-OFT，改用连续动作头、动作块和并行解码，官方称动作生成快 25–50 倍。
- **复现的现实路径**：全量预训练个人做不了；拿 `openvla/openvla-7b` 做 LoRA 微调是单卡可承受的。如果要在新项目里用 OpenVLA，直接参考 OpenVLA-OFT，而不是原始配方。

## 相关笔记

- 专题：[VLA 概述](../topics/vla.md)
- 模型：[π0.5](../models/pi05.md)（另一种动作输出路线：流匹配动作专家加动作块）
- 论文：RT-2、Octo（笔记待写）；OpenVLA-OFT（后续工作，[GitHub](https://github.com/moojink/openvla-oft)）
- 代码：[openvla/openvla](https://github.com/openvla/openvla)（commit `c8f03f48`）；[LeRobot](../code/lerobot.md)
- 数据集：[LIBERO](../datasets/libero.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)、BridgeData V2、DROID（笔记待写）

## 来源

- 论文：[OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/abs/2406.09246)，arXiv:2406.09246v3，2024-09-05；CoRL 2024（PMLR 270，pp. 2679–2713）
- 项目主页：[openvla.github.io](https://openvla.github.io/)
- 模型：[openvla/openvla-7b](https://huggingface.co/openvla/openvla-7b)
- 源码：[openvla/openvla](https://github.com/openvla/openvla)，commit `c8f03f48`（2025-03-23）；主要文件为 `prismatic/models/vlas/openvla.py`、`prismatic/vla/action_tokenizer.py`、`prismatic/models/backbones/vision/dinosiglip_vit.py`、`prismatic/util/nn_utils.py`、`prismatic/conf/vla.py`、`vla-scripts/finetune.py`
- 后续工作：[OpenVLA-OFT](https://openvla-oft.github.io/)，RSS 2025
- 获奖信息：[CoRL 2024 Awards](https://2024.corl.org/program/awards)
