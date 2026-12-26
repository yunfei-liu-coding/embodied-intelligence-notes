---
type: code
repo: https://github.com/huggingface/lerobot
commit: 9f4476652dc4371618fcbe1607620e2e3b9e46a2
tags: [imitation-learning, dataset, vla, framework]
created: 2026-12-25
updated: 2026-12-25
---

# LeRobot

Hugging Face 的机器人学习库（PyTorch，Apache-2.0）。本次阅读的版本是 0.7.2，Python 要求 3.12 以上。

本篇内容来自阅读源码和文档。2026-12-25 在本机（Apple M4 Pro，MPS）跑通了 SmolVLA 的 200 步冒烟微调和离线单帧推理，实测记录和踩坑见 [SmolVLA 笔记](../models/smolvla.md)。

数据集 v3 格式、processor 流水线、`lerobot-rollout` 的同步/RTC 延迟补偿，另见深入篇 [LeRobot 深度阅读](lerobot-deep.md)。

## 解决什么问题

LeRobot 把机器人学习的四个环节放进同一个框架：

- **数据**：`LeRobotDataset` v3.0 格式，数据托管在 Hugging Face Hub。
- **采集**：统一的 `Robot`、`Teleoperator`、`Camera` 接口，支持 SO-101、LeKiwi、Unitree G1 等硬件。
- **策略**：内置模仿学习、强化学习、VLA、世界模型、奖励模型几类策略。
- **训练和部署**：`lerobot-train`、`lerobot-eval`、`lerobot-rollout` 三个命令行入口。

## 目录结构和核心模块

源码在 `src/lerobot/` 下，下面按重要性排列。

| 模块 | 作用 |
|---|---|
| `scripts/lerobot_train.py` | 训练主流程，`train()` 函数是理解整个库的入口 |
| `datasets/` | `LeRobotDataset`、流式读取、数据集的合并和编辑工具 |
| `policies/` | 每个策略一个子目录（`act`、`diffusion`、`pi0`、`smolvla`、`groot` 等），`pretrained.py` 定义策略基类 |
| `processor/` | 数据处理流水线：归一化、分词、设备搬运、动作坐标转换 |
| `robots/`、`teleoperators/`、`cameras/` | 硬件接口 |
| `envs/` | 仿真环境：`aloha`、`pusht`、`libero`、`metaworld` |
| `rl/` | HIL-SERL 等强化学习算法 |
| `inference/` | 策略执行时的动作队列、延迟补偿等逻辑 |
| `configs/` | 训练、数据集、策略的配置类 |

策略基类是 `PreTrainedPolicy`（`policies/pretrained.py`），自定义策略主要实现三个方法：

- `forward(batch)`：训练时的前向计算，返回损失和日志字典。
- `select_action(batch)`：推理时根据观测返回一个动作。
- `update()`：可选，每次参数更新后同步内部状态，例如目标网络。

## 数据流

### 数据集格式

`LeRobotDataset` v3.0 的要点是“多个 episode 合并存成大文件，episode 的边界由元数据描述”：

- `data/`：逐帧的 Parquet 分片，存放状态、动作、时间戳等低维数据。
- `videos/`：按相机分片的 MP4，每个文件包含多个 episode。
- `meta/info.json`：特征、帧率和分片的路径模板。
- `meta/stats.json`：全局统计量，训练时用于归一化。
- `meta/tasks.parquet`：自然语言任务描述到整数 ID 的映射。
- `meta/episodes/`：每个 episode 的长度、任务和偏移量。

加载方式：

```python
from lerobot.datasets import LeRobotDataset

dataset = LeRobotDataset("lerobot/pusht", episodes=[0])
sample = dataset[100]  # 包含 observation.state、action、observation.image 等

# 取时间窗口：相对于当前帧的时间偏移（秒）
dataset = LeRobotDataset(
    "lerobot/pusht",
    episodes=[0],
    delta_timestamps={"observation.image": [-0.2, -0.1, 0.0]},
)
sample = dataset[100]["observation.image"]  # 形状为 [T, C, H, W]
```

数据集过大时可以用 `StreamingLeRobotDataset`，或在训练时加 `--dataset.streaming=true`，边下载边训练。

### 训练流程

`lerobot_train.py` 中 `train()` 的顺序：

1. 用 `make_accelerator` 和 `ParallelDims` 初始化分布式环境，所有并行参数都在配置里。
2. `make_train_eval_datasets` 创建训练集和验证集。主进程先下载，其他进程读缓存。
3. `make_policy` 根据数据集的元信息创建策略。
4. `make_pre_post_processors` 创建前处理和后处理流水线。
5. `accelerator.prepare` 包裹模型、优化器、DataLoader。
6. 进入循环：取一个 batch，前处理，`update_policy`，按频率记录日志、保存 checkpoint、评估。

`update_policy` 里值得注意的细节：

- 学习率调度器每个 micro-batch 调用一次，而不是每个 epoch。
- 梯度裁剪只在梯度同步的 micro-batch 上执行。
- fp16 下某一步因梯度溢出被跳过时，不调用策略的 `update()`。

DataLoader 默认使用 `EpisodeAwareSampler`，它保证同一个 batch 内的样本尽量来自同一 episode 的相邻帧，顺序只由随机种子和 epoch 决定。

### 处理器流水线

处理器（processor）负责把原始数据转换成模型需要的格式。每个 `ProcessorStep` 实现 `__call__` 和 `transform_features`，多个步骤串成 `DataProcessorPipeline`。

| 流水线 | 处理的数据 | 用途 |
|---|---|---|
| `RobotProcessorPipeline` | 不带 batch 维度的字典，例如 `{"joint_1": 0.5}` | 机器人硬件 |
| `PolicyProcessorPipeline` | 带 batch 维度的张量字典 | 训练和推理 |

典型的训练前处理流水线：重命名观测键，添加 batch 维度，分词，搬到 GPU，归一化。后处理流水线：搬回 CPU，反归一化。

推理时的完整链路是：`robot.get_observation()` → 前处理 → `policy.select_action()` → 后处理 → `robot.send_action()`。

### 推理时的动作队列

以 ACT 为例（`policies/act/modeling_act.py` 的 `select_action`）：模型一次输出一段动作（chunk），LeRobot 把前 `n_action_steps` 个动作放进队列，之后每一步从队列取出一个，队列空了才重新推理。如果配置了 `temporal_ensemble_coeff`，则改为对重叠的动作段做加权平均。

### 插件机制

第三方扩展通过包名自动发现，安装后不需要手动 import：

| 包名前缀 | 扩展类型 |
|---|---|
| `lerobot_robot_` | 机器人 |
| `lerobot_teleoperator_` | 遥操作设备 |
| `lerobot_camera_` | 相机和传感器 |
| `lerobot_policy_` | 策略 |
| `lerobot_env_` | 仿真环境 |
| `lerobot_dataset_` | 数据集存储后端 |

实现见 `utils/import_utils.py` 的 `register_third_party_plugins`。

## 怎么跑起来

### 安装

基础安装很小，按需安装 extras：

```bash
conda create -y -n lerobot python=3.12
conda activate lerobot
conda install ffmpeg -c conda-forge   # 视频解码依赖
pip install 'lerobot[training]'        # 训练策略
pip install 'lerobot[core_scripts]'    # 录制、回放、标定
pip install 'lerobot[all]'             # 全部功能
lerobot-info
```

### 训练

```bash
lerobot-train \
  --policy.type=act \
  --dataset.repo_id=lerobot/aloha_mobile_cabinet \
  --policy.push_to_hub=false
```

首次验证环境时可以加 `--steps=1000` 和 `--batch_size=8` 先跑一个短的训练。

训练结果保存在 `--output_dir` 下，checkpoint 在 `output_dir/checkpoints/<六位步数>/`，同时保存 `train_config.json`，可以据此复现训练。

### 仿真评估

```bash
lerobot-eval \
  --policy.path=lerobot/pi0_libero_finetuned \
  --env.type=libero \
  --env.task=libero_object \
  --eval.n_episodes=10
```

### 真机部署

真机上运行策略用 `lerobot-rollout --policy.path=<模型路径>`，具体参数见官方的 Policy Deployment 文档。

### ACT 的默认配置

| 参数 | 默认值 | 含义 |
|---|---|---|
| `n_obs_steps` | 1 | 输入的观测帧数 |
| `chunk_size` | 100 | 一次输出的动作数量 |
| `vision_backbone` | `resnet18` | 视觉骨干网络，默认加载 ImageNet 预训练权重 |
| `dim_model` | 512 | Transformer 隐藏维度 |
| `n_encoder_layers` | 4 | 编码器层数 |
| `n_decoder_layers` | 1 | 解码器层数 |
| `latent_dim` | 32 | CVAE 隐变量维度 |
| `kl_weight` | 10.0 | KL 损失权重 |
| `optimizer_lr` | 1e-5 | 学习率 |

### 算力参考

官方文档给出的估计值：约 50 个 episode（约 4.5 万帧）、640×480 图像、训练 5 个 epoch。

| 硬件 | batch | 耗时 |
|---|---|---|
| 单张 RTX 4090 或 3090（24 GB） | 8 | 约 30–60 分钟 |
| 单张 L4 或 A10G（24 GB） | 8 | 约 1–2 小时 |
| Apple Silicon（MPS） | 4 | 约 6–14 小时 |

ACT 的显存占用约 2–6 GB，属于官方分类里最轻的一档。

### 踩过的坑

- 要装 `lerobot[dataset,smolvla]`，只装 `lerobot[smolvla]` 时训练脚本导入数据集模块会报缺 `datasets`。
- Apple Silicon 的 MPS 可以跑 SmolVLA 训练和推理，batch 4 约 0.6 秒/步；macOS 上 `torchcodec` 找不到 FFmpeg 时自动回退 `pyav`，并有 `libavdevice` 重复符号告警，不影响运行。
- 数据集相机名和模型期望不一致时用 `--rename_map` 重命名；`svla_so100_pickplace` 只有 top/wrist 两路相机也能跑。
- 0.7.2 中 `--resume=true` 在已有 checkpoint 目录上报 `Optimizer config is required but not provided in TrainPipelineConfig`，本次改为新目录重跑。
- checkpoint 目录（`checkpoints/000200/pretrained_model/`）包含配置、权重、tokenizer 和前/后处理流水线；离线推理时用 `make_pre_post_processors` 加载前/后处理。
- `select_action()` 返回归一化动作，部署时要过后处理流水线反归一化。

## 值得借鉴的实现

- **配置即接口**：策略、数据集、环境都通过带 `type` 字段的配置类创建，命令行参数直接映射到配置字段，新增策略只需注册一个子类。
- **前处理和后处理与策略一起保存**：加载 checkpoint 时流水线一并恢复，训练和推理的数据处理不会不一致。
- **处理器与策略解耦**：归一化、分词、坐标转换等通用逻辑不在策略内部实现，策略只关心模型计算。
- **训练流程里的分布式细节处理**：例如恢复训练时数据顺序可以精确对齐，日志的耗时指标取各进程中的最大值。

## 相关笔记

- 模型：[SmolVLA](../models/smolvla.md)、[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[GR00T N1](../models/gr00t-n1.md)、[GR00T N1.7](../models/groot-n17.md)
- 代码：[ACT / act-plus-plus](act.md)（LeRobot 中 ACT、Diffusion Policy 的原始实现）、[LeRobot 深度阅读](lerobot-deep.md)、[DreamZero](dreamzero.md)
- 数据集：[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 公司：Hugging Face（笔记待写）

## 来源

- 源码和文档：`huggingface/lerobot`，commit `9f44766`，2026-12-24
- `README.md`、`docs/source/lerobot-dataset-v3.mdx`、`docs/source/introduction_processors.mdx`、`docs/source/installation.mdx`、`docs/source/hardware_guide.mdx`
- `src/lerobot/scripts/lerobot_train.py`、`src/lerobot/policies/act/`、`src/lerobot/policies/pretrained.py`、`src/lerobot/utils/import_utils.py`
