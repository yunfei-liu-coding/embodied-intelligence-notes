---
type: code
repo: "moojink/openvla-oft"
commit: "e4287e94541f459edc4feabc4e181f537cd569a8"
tags: [code, vla, openvla, oft, finetune, lora, action-chunk, film, diffusion, libero]
created: 2026-12-25
updated: 2026-12-25
---

# OpenVLA-OFT（moojink/openvla-oft）

OpenVLA 作者 Moo Jin Kim 等人在 RSS 2025 发表的 **OFT（Optimizing Fine-Tuning）** 配方及其代码，基于 `openvla/openvla` 派生。核心改动只有三处：**连续动作头**（L1 回归或扩散）、**并行解码动作块**、**多视角图像与本体状态输入**（可选 FiLM 注入语言）。官方称相对原始 OpenVLA 推理快 25–50 倍、成功率更高，并在 LIBERO 上达到约 97%。

本笔记依据 2026-12-25 的 `main` 分支（commit `e4287e9`，2025-09-08）和 README / LIBERO.md / ALOHA.md / 源码整理。

- 仓库：<https://github.com/moojink/openvla-oft>
- 项目主页：<https://openvla-oft.github.io/>
- 论文：<https://arxiv.org/abs/2502.19645>（*Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success*，RSS 2025）
- 许可证：MIT
- 版本：无 tag/release，以 `main` commit 为准；`pyproject.toml` 版本 `0.0.1`

## 解决什么问题

原始 OpenVLA 的工程硬伤：

- 单步动作、自回归逐维生成 7 个 token，4090 上只有约 6 Hz，做不了 ALOHA 这类 50 Hz 双臂任务；
- 离散 bin 动作精度有限；
- 只吃单张第三视角图，没有腕部相机和本体状态；
- 语言条件只靠 LLM 的上下文，视觉特征本身不受语言调制。

OFT 的回应：

| 改动 | 做法 | 效果 |
|---|---|---|
| 动作块 + 并行解码 | 一次前向用双向注意力并行解出 `NUM_ACTIONS_CHUNK` 步的连续动作（需作者 fork 的 transformers） | 一次预测整段动作块，频率大幅提升 |
| 连续动作头 | `L1RegressionActionHead`（MLPResNet）或 `DiffusionActionHead`（DDIM，可选） | 去掉 256 bin 离散误差 |
| 多图 + proprio | `num_images_in_input` 支持第三视角 + 腕部相机，`ProprioProjector` 把本体状态投影到 LLM 维度 | 适配双臂与高精度操作 |
| FiLM 语言调制 | `FiLMedVisionTransformer` 用语言嵌入调制 ViT 中间层 | 更强的语言 grounding（OFT+） |
| LoRA 微调 | 默认 `use_lora=True, r=32`，训练中可把 LoRA 合并回基座保存 | 显存门槛降低 |

## 目录结构和核心模块

相对原始 openvla 新增或改动的部分：

```text
openvla-oft/
├── prismatic/
│   ├── models/
│   │   ├── action_heads.py        # L1RegressionActionHead、DiffusionActionHead、NoisePredictionModel
│   │   ├── film_vit_wrapper.py    # FiLMedVisionTransformer：用语言嵌入调制 ViT
│   │   ├── projectors.py          # ProprioProjector、NoisyActionProjector
│   │   ├── vlas/openvla.py        # predict_action（仍保留，评测主要走 openvla_utils）
│   │   └── vlms/prismatic.py      # 扩展 forward 支持 proprio / noisy_actions / timestep 嵌入
│   ├── vla/
│   │   ├── constants.py           # 平台常量按命令行参数自动选择（LIBERO/ALOHA/BRIDGE）
│   │   ├── action_tokenizer.py    # 保留原离散分词器，OFT 主路径不再使用
│   │   └── datasets/rlds/         # 原 OXE 数据管线
│   └── extern/hf/                 # HF 兼容层（基于 fork 的 transformers）
├── vla-scripts/
│   ├── finetune.py                # OFT 微调主脚本（新增动作头/FiLM/proprio/扩散等参数）
│   ├── merge_lora_weights_and_save.py  # 把 LoRA 合并进基座并导出
│   └── deploy.py                  # REST 服务
├── experiments/robot/
│   ├── openvla_utils.py           # get_vla / get_action_head / get_proprio_projector / get_vla_action
│   ├── robot_utils.py
│   ├── libero/                    # run_libero_eval.py、libero_utils.py、sample_libero_spatial_observation.pkl
│   └── aloha/                     # 真机 ALOHA：数据预处理、服务端、客户端、run_aloha_eval.py
├── SETUP.md / LIBERO.md / ALOHA.md
└── pyproject.toml
```

关键文件：

- `prismatic/vla/constants.py`：按 `sys.argv` 里是否包含 `libero`/`aloha`/`bridge` 自动选常量，默认 LIBERO。LIBERO：`NUM_ACTIONS_CHUNK=8`、`ACTION_DIM=7`、`PROPRIO_DIM=8`、`BOUNDS_Q99`；ALOHA：`25 / 14 / 14 / BOUNDS`；BRIDGE：`5 / 7 / 7 / BOUNDS_Q99`。
- `prismatic/models/action_heads.py`：`L1RegressionActionHead` 把 LLM 隐藏态映射到动作块；`DiffusionActionHead` 用 `DDIMScheduler`（`squaredcos_cap_v2`）在动作空间做扩散，配套 `NoisyActionProjector` 把加噪动作投影进 LLM 隐空间。
- `experiments/robot/openvla_utils.py`：评测端统一入口——`get_vla`（加载 LoRA 权重、按需套 FiLM、读 norm_stats）、`get_action_head`、`get_proprio_projector`、`get_vla_action`（一次输出整个动作块）。
- `vla-scripts/finetune.py`：OFT 参数集中在 `FinetuneConfig` dataclass。

## 数据流

### 训练

```text
RLDS 数据集（如 libero_spatial_no_noops，已过滤近零动作）
  └─ batch：图像（1~3 张）、指令、proprio state、动作块（chunk_len × action_dim）
        │
        ▼
OpenVLA（Prismatic VLM，LoRA r=32）
  ├─ 多图各自编码后拼入序列；proprio 经 ProprioProjector 变成 1 个 token
  ├─ 若 use_film：语言嵌入调制 ViT 中间层
  ├─ 动作块（chunk × dim）作为"动作 token"位置输入，用双向注意力一次看到整块
  ▼
LLM 输出动作位置的隐藏态
  ├─ use_l1_regression：L1RegressionActionHead → 预测动作块，L1 loss
  └─ use_diffusion：随机时间步加噪 → NoisePredictionModel 预测噪声，MSE loss
        │
        ▼
反向传播（LoRA 参数 + 动作头/投影器/FiLM 等新模块）
```

### 推理

```text
当前观测（full_image、wrist_image、state、task）
  → get_vla_action(cfg, vla, processor, observation, instruction, action_head, proprio_projector)
  → 一轮并行前向输出 NUM_ACTIONS_CHUNK × ACTION_DIM 的连续动作块
  → 以 num_open_loop_steps（默认整块）开环执行，执行完再推理下一块
```

动作块长度即"每秒一次推理、块内开环"的节奏：ALOHA 25 Hz 下块长 25，即约 1 秒。

## 怎么跑起来

### 环境

```bash
conda create -n openvla-oft python=3.10 -y && conda activate openvla-oft
pip3 install torch torchvision torchaudio
git clone https://github.com/moojink/openvla-oft.git && cd openvla-oft
pip install -e .
pip install packaging ninja && pip install "flash-attn==2.5.5" --no-build-isolation
```

- `pyproject.toml` 指定了作者维护的 `transformers @ git+https://github.com/moojink/transformers-openvla-oft.git`（为了双向注意力并行解码），并用 `diffusers==0.30.3`，不要自己升级成官方版本。
- 显存：推理 LIBERO 约 16 GB、ALOHA 约 18 GB；训练按配置 27–80 GB 不等（batch 8/GPU 约 62 GB，batch 1/GPU 约 25 GB）。

### LIBERO 评测

```bash
git clone https://github.com/Lifelong-Robot-Learning/LIBERO.git && pip install -e LIBERO
pip install -r experiments/robot/libero/libero_requirements.txt
python experiments/robot/libero/run_libero_eval.py \
  --pretrained_checkpoint moojink/openvla-7b-oft-finetuned-libero-spatial \
  --task_suite_name libero_spatial
```

- 论文结果：四个任务套件分别约 97.1% 平均成功率；一个混合四个套件训练的 checkpoint 约 96.8%（`moojink/openvla-7b-oft-finetuned-libero-spatial-object-goal-10`）。
- 默认跑 500 次试验（10 任务 × 50 回合），`--center_crop True` 默认开启（训练用了 90% 随机裁剪）。

### LIBERO 微调

```bash
# 先下载 RLDS 版 LIBERO：git clone git@hf.co:datasets/openvla/modified_libero_rlds
torchrun --standalone --nnodes 1 --nproc-per-node 8 vla-scripts/finetune.py \
  --vla_path openvla/openvla-7b \
  --data_root_dir /PATH/TO/RLDS/ --dataset_name libero_spatial_no_noops \
  --run_root_dir /CHECKPOINT/DIR/ \
  --use_l1_regression True --use_diffusion False --use_film False \
  --num_images_in_input 2 --use_proprio True \
  --batch_size 8 --learning_rate 5e-4 \
  --num_steps_before_decay 100000 --max_steps 150005 --save_freq 10000 \
  --image_aug True --lora_rank 32
```

- `FinetuneConfig` 默认值：`use_l1_regression=True`、`use_diffusion=False`、`use_film=False`、`num_images_in_input=1`、`use_proprio=False`、`batch_size=8`、`lr=5e-4`、`max_steps=200_000`、`use_lora=True`、`lora_rank=32`、`merge_lora_during_training=True`。
- 推荐训到训练 L1 loss 低于 0.01 并趋平（LIBERO-Spatial 150K 步约 0.006）；LIBERO-Goal 上 50K 检查点反而最好。
- **同一个 GPU 训练、同一个 GPU 评测**：换卡可能掉点，可在目标卡上先用 `vla-scripts/merge_lora_weights_and_save.py` 把 LoRA 合进基座再评。
- ALOHA 真机流程见 `ALOHA.md`：`preprocess_split_aloha_data.py` 预处理 → 在 `constants.py` 改 `NUM_ACTIONS_CHUNK`（25 Hz 用 25，50 Hz 用 50）→ 微调（OFT+ 即加 `--use_film True`、3 张图、14 维动作、`BOUNDS` 归一化）→ 服务端/客户端分离部署。

### ALOHA 评测

```bash
# GPU 机器：启动 VLA 服务端（deploy.py 风格）
# 机器人机器：安装 requirements_aloha.txt，运行 run_aloha_eval.py
```

ALOHA 用 server–client 结构，机器人本机不必有能跑模型的 GPU。

### 踩坑记录

- **必须用作者的 transformers fork**：官方 transformers 没有并行解码所需改动，直接用会报错或退回慢路径。
- **平台常量按命令行字符串猜**：`constants.py` 用 `"libero" in " ".join(sys.argv).lower()` 判断平台；脚本名/参数里不含关键字会默认走 LIBERO，自己写脚本时要注意。
- **动作归一化别乱改**：ALOHA 是绝对关节角，必须用 `BOUNDS` 而不是 `Q99`，否则关节角会被裁掉。
- **评测结果对环境和设备敏感**：论文用 Python 3.10.14、PyTorch 2.2.0、自定义 transformers、A100 复现，换版本/换卡数字会漂。
- **no_noops 数据集**：LIBERO 微调用的是过滤掉近零动作的版本（`*_no_noops`），和原始 LIBERO 演示不同。

## 值得借鉴的实现

- **动作块并行解码**：把动作块当成 LLM 输入序列的一部分，用双向注意力在一次前向里解出所有动作位置，而不是自回归逐 token。要复用到自己的模型上，关键是 attention mask 和"动作 token 槽位"的设计（见 fork 的 transformers 与 `prismatic.py`）。
- **动作头可插拔**：L1 回归与扩散共用同一套 LLM 隐藏态接口，`use_l1_regression` / `use_diffusion` 开关切换；扩散动作头把"加噪动作 + 时间步嵌入"作为额外 token 拼进 LLM，而不是外挂一个独立扩散网络。
- **本体状态的最小侵入接入**：`ProprioProjector` 把 proprio 投影成一个 LLM token 拼进序列，改动量小，评测和训练代码共用同一逻辑。
- **FiLM 做语言 → 视觉调制**：`FiLMedVisionTransformer` 直接在 ViT 中间层用平均语言嵌入做 `(1+gamma)*x + beta` 调制，是给已有 VLM 增强语言 grounding 的低成本手段。
- **平台常量集中管理 + 自动探测**：把 chunk 长、动作维度、归一化方式按本体集中在 `constants.py`，虽然用 `sys.argv` 探测比较 hack，但比散落在各脚本里好维护。
- **训练/评测设备一致性提示**：README 明确写"同卡训练同卡评测、不行就在目标卡合并 LoRA"，这是 bf16 + LoRA 跨 GPU 精度漂移的真实经验。

## 相关笔记

- 代码：[OpenVLA](openvla.md)、[Robosuite](robosuite.md)（LIBERO 底层）、[LeRobot](lerobot.md)
- 论文：[OpenVLA](../papers/2024-openvla.md)、[SimpleVLA-RL](../papers/2025-simplevla-rl.md)（在 OpenVLA-OFT 上做 GRPO 强化学习）
- 模型：[π0.5](../models/pi05.md)、[SmolVLA](../models/smolvla.md)、[GR00T N1.7](../models/groot-n17.md)
- 数据集：[LIBERO](../datasets/libero.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 专题：[动作输出方式](../topics/action-output.md)、[VLA 概述](../topics/vla.md)

## 来源

- [moojink/openvla-oft（main，commit `e4287e9`，2025-09-08）](https://github.com/moojink/openvla-oft)
- [README.md](https://github.com/moojink/openvla-oft/blob/main/README.md)、[SETUP.md](https://github.com/moojink/openvla-oft/blob/main/SETUP.md)、[LIBERO.md](https://github.com/moojink/openvla-oft/blob/main/LIBERO.md)、[ALOHA.md](https://github.com/moojink/openvla-oft/blob/main/ALOHA.md)
- 核心源码：[prismatic/models/action_heads.py](https://github.com/moojink/openvla-oft/blob/main/prismatic/models/action_heads.py)、[prismatic/models/film_vit_wrapper.py](https://github.com/moojink/openvla-oft/blob/main/prismatic/models/film_vit_wrapper.py)、[prismatic/vla/constants.py](https://github.com/moojink/openvla-oft/blob/main/prismatic/vla/constants.py)、[vla-scripts/finetune.py](https://github.com/moojink/openvla-oft/blob/main/vla-scripts/finetune.py)
- [OFT 论文（arXiv:2502.19645）](https://arxiv.org/abs/2502.19645)、[项目主页](https://openvla-oft.github.io/)
