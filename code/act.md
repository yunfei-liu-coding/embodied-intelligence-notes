---
type: code
repo: "tonyzhaozh/act"
commit: "742c753c0d4a5d87076c8f69e5628c79a8cc5488"
tags: [code, imitation-learning, act, action-chunking, cvae, aloha, diffusion-policy]
created: 2026-12-25
updated: 2026-12-25
---

# ACT（tonyzhaozh/act）与 act-plus-plus（MarkFzp/act-plus-plus）

ACT 是 *Action Chunking with Transformers* 的官方实现，论文为 *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware*（RSS 2023，ALOHA 系统）。核心是 **CVAE + Transformer 一次预测 `chunk_size` 步动作**（动作块），再配合时间集成。仓库同时附带两个 MuJoCo/dm_control 双臂仿真任务（Transfer Cube、Bimanual Insertion）和整套数据采集/训练/评测脚本。

`act-plus-plus` 是 Mobile ALOHA 团队从 ACT 仓库 fork 的扩展版，保留 ACT 并加入 **Diffusion Policy、CNNMLP、VINN** 等策略、Mobile ALOHA 数据联合训练/镜像增强/数据压缩等脚本，是后续大量模仿学习工作的代码来源。

本笔记依据 2026-12-25 的两个仓库 `main` 分支整理：

| 仓库 | commit | 最后提交 | 说明 |
|---|---|---|---|
| [tonyzhaozh/act](https://github.com/tonyzhaozh/act) | `742c753` | 2024-01-28 | 原版 ACT，论文复现与双臂仿真 |
| [MarkFzp/act-plus-plus](https://github.com/MarkFzp/act-plus-plus) | `26bab07` | 2024-01-10 | fork，增加 Diffusion Policy / Mobile ALOHA 相关代码 |

- 项目主页：<https://tonyzhaozh.github.io/aloha/>、<https://mobile-aloha.github.io/>
- 论文：ACT（arXiv:2304.13705）；Mobile ALOHA（arXiv:2401.02117）
- 许可证：均为 MIT（Copyright Tony Z. Zhao）
- 两个仓库都没有 GitHub Release/tag

## 解决什么问题

- **动作块（action chunking）**：人类示范里动作高度多模态（同一任务可能从不同方向抓取），单步回归会输出"平均动作"导致停顿或抖动。ACT 一次预测未来 100 步（默认 `chunk_size`），把多模态问题转化为长序列生成，同时保证块内动作连贯，降低每步推理频率。
- **CVAE 处理示范多模态**：训练时引入潜变量 z 编码"风格"，推理时从先验采样或直接取均值，让一个策略能表达多种示范方式。
- **低成本双臂硬件 + 完整链路**：ALOHA 用 ViperX 300 双臂 + 3D 打印夹爪 + 主从遥操作，仓库提供从 MuJoCo 生成示范、真机采集、训练到评测的完整流程。
- **Diffusion Policy 对照（act-plus-plus）**：同一套数据和训练框架下可切换策略类型，方便比较 ACT 与 Diffusion Policy（后者复用 robomimic 的 `r2d2` 分支实现）。

## 目录结构和核心模块

两个仓库结构基本相同，`act-plus-plus` 在标 ★ 的文件上有扩展。

```text
act/ 或 act-plus-plus/
├── imitate_episodes.py     # 主入口：训练、验证、评测（--policy_class ACT|Diffusion|CNNMLP|VINN）
├── policy.py               # ACTPolicy、CNNMLP、DiffusionPolicy 的 nn.Module 封装
├── detr/
│   ├── main.py             # build_ACT_model_and_optimizer：ResNet18 + Transformer + CVAE
│   ├── models/
│   │   ├── detr_vae.py     # DETRVAE：编码器(CVAE)/解码器，action_head、is_pad_head
│   │   ├── backbone.py     # ResNet 主干
│   │   ├── transformer.py  # Transformer 编码器/解码器
│   │   ├── latent_model.py # ★ 用于数据增强的隐式动作生成模型（Transformer）
│   │   └── position_encoding.py
│   └── setup.py            # 需 cd detr && pip install -e .
├── constants.py            # 任务配置、相机名、DT=0.02、夹爪标定与归一化函数
├── sim_env.py              # MuJoCo + dm_control 关节空间双臂仿真
├── ee_sim_env.py           # 末端空间仿真（用于脚本策略生成示范）
├── scripted_policy.py      # 脚本化专家策略（生成示范数据）
├── record_sim_episodes.py  # 生成 HDF5 示范
├── visualize_episodes.py   # 查看 HDF5/video
├── utils.py                # 数据加载、归一化统计、镜像等
├── compress_data.py ★      # 图像压缩（JPEG）
├── align.py ★              # 主从臂时间对齐
├── train_actuator_network.py ★  # 学习 ALOHA 执行器动力学模型
├── vinn_eval.py、train_latent_model.py ★  # VINN 基线、动作隐模型
├── replay_episodes.py、postprocess_episodes.py、truncate_data.py ★
├── dynamixel_client.py、dxl_test.py ★  # Dynamixel 舵机 SDK 与测试
├── byol_pytorch/ ★         # VINN 用的 BYOL 特征
├── assets/                 # ViperX 300 双臂 MJCF/STL 模型
└── conda_env.yaml / commands.txt ★
```

核心实现：

- **`detr/models/detr_vae.py::DETRVAE`**：ACT 模型本体。多相机图像经 ResNet18 提取特征、1×1 卷积投影；`qpos` 经线性层投影；Transformer 编码器处理图像 token 和本体 token；解码器用 `num_queries = chunk_size` 个可学习 query（类似 DETR 的 object query）一次输出整块动作 `a_hat` 和每个位置是否为 padding 的 `is_pad_hat`。
- **CVAE 结构**：训练时动作序列 + qpos + CLS token 进编码器，输出 `latent_dim=32` 的 `mu/logvar`，重参数化得到 `z`，再投影成 1 个 token 拼到解码器输入；推理时没有动作序列，从先验（0）取 `z`。
- **损失**：`loss = L1(a_hat, actions) + kl_weight * KL`。默认 `kl_weight=10`，`chunk_size=100`，`hidden_dim=512`，`dim_feedforward=3200`，`enc_layers=4`，`dec_layers=7`，`nheads=8`，`backbone=resnet18`，`lr=1e-5`，`lr_backbone=1e-5`，AdamW。
- **时间集成（`--temporal_agg`）**：每步都重新预测整块，把不同时刻对同一时间点的预测做指数加权平均（`exp(-m*k)`）。论文和 README 说明能显著提升平滑度和成功率，但推理成本更高（每步一次前向）。
- **`act-plus-plus` 的策略分支**：
  - `DiffusionPolicy`：多相机 ResNet 特征 + qpos 拼成条件向量，用 1D U-Net（`diffusion_policy` 配置）去噪动作块，依赖 robomimic 的 `r2d2` 分支。
  - `CNNMLP`：单步动作的 CNN+MLP 基线。
  - `VINN`：基于最近邻检索的基线（`train_latent_model.py`、`vinn_eval.py`）。
- **任务配置（`constants.py`）**：`sim_transfer_cube_scripted`、`sim_transfer_cube_human`、`sim_insertion_scripted`、`sim_insertion_human`，以及 Mobile ALOHA 的任务表；`DT=0.02`（50 Hz），相机名 `top`/`left_wrist`/`right_wrist`（真机用 `cam_high` 等）。夹爪行程、主从臂关节→位置的换算函数都写在这里。

## 数据流

### 训练

```text
HDF5 示范（/observations/qpos、/observations/images/<cam>、/action、/action_eef）
   │  utils.load_data：取每集前 K 帧、按 episode 拼 batch
   │  归一化：qpos/action 用数据集 mean-std；图像做 ImageNet 归一化
   ▼
ACTPolicy(qpos, image, actions, is_pad)
   ├─ 训练：DETRVAE forward(actions) → CVAE 编码出 z → 解码器输出 chunk x action_dim
   │         loss = L1 + kl_weight * KL（padding 位置不计 L1）
   └─ 推理：不传 actions → z 从先验取 0 → 输出整块动作（未标准化到真实单位）
        │
        ▼
每个 epoch 在验证集（或仿真环境）评估，保存 policy_best.ckpt / policy_last.ckpt 和归一化统计
```

### 推理与执行

```text
观测（多相机 RGB + qpos）
   ├─ 普通模式：每 chunk_size 步推理一次，块内动作依次执行
   └─ --temporal_agg：每步推理一次，把各次预测拼到时间轴 all_time_actions，
                     对当前时刻取指数加权平均作为要执行的动作
        │
        ▼
反归一化 → 关节位置目标（双臂 14 维：6 关节 x2 + 2 夹爪）→ 仿真/真机控制器
```

### 仿真演示数据流（复现论文）

```text
record_sim_episodes.py
  ├─ ee_sim_env + scripted_policy：末端空间脚本专家生成长轨迹
  └─ 转成关节空间（sim_env）轨迹并重放验证 → 保存 HDF5（图像、qpos、action）
        │
        ▼
visualize_episodes.py 检查 → imitate_episodes.py 训练 → --eval 在 sim_env 跑 50 次 rollout
```

## 怎么跑起来

### 环境

原版 README（Python 3.8.10）：

```bash
conda create -n aloha python=3.8.10 && conda activate aloha
pip install torchvision torch pyquaternion pyyaml rospkg pexpect \
  mujoco==2.3.7 dm_control==1.0.14 opencv-python matplotlib einops packaging h5py ipython
cd act/detr && pip install -e .
# act-plus-plus 的 Diffusion Policy 还需要：
# pip install -e https://github.com/ARISE-Initiative/robomimic/tree/r2d2
```

- `conda_env.yaml` 给的是 Python 3.9 / torch 2.0 / mujoco 2.3.3 / dm_control 1.0.9 / CUDA 11.8 的锁定版本；README 的 pip 版本是 mujoco 2.3.7 / dm_control 1.0.14，两者以 README 为准或自己对齐。
- 依赖较老：PyTorch 2.x、旧版 MuJoCo/dm_control；Apple Silicon 上装 `dm_control` 和 `mujoco` 可能需额外配置，真机代码还依赖 Dynamixel SDK。

### 复现仿真

```bash
# 1. 生成 50 条脚本示范
python3 record_sim_episodes.py \
  --task_name sim_transfer_cube_scripted --dataset_dir <保存目录> --num_episodes 50

# 2. 可视化
python3 visualize_episodes.py --dataset_dir <保存目录> --episode_idx 0

# 3. 训练 ACT
python3 imitate_episodes.py \
  --task_name sim_transfer_cube_scripted --ckpt_dir <ckpt目录> \
  --policy_class ACT --kl_weight 10 --chunk_size 100 --hidden_dim 512 \
  --batch_size 8 --dim_feedforward 3200 --num_epochs 2000 --lr 1e-5 --seed 0

# 4. 评测（同一命令加 --eval；可加 --temporal_agg、--onscreen_render）
python3 imitate_episodes.py ...同上... --eval
```

- README 给的参考成功率：Transfer Cube 约 90%，Bimanual Insertion 约 50%。
- 真机数据训练建议：至少 5000 epoch，或在 loss 平台后继续训 3–4 倍时间长度。
- 真实 ALOHA 数据需要 `aloha_scripts`（来自 [tonyzhaozh/aloha](https://github.com/tonyzhaozh/aloha)），Mobile ALOHA 数据用 `MarkFzp/mobile-aloha` 的脚本采集。

```bash
# 切换 Diffusion Policy（act-plus-plus）
python3 imitate_episodes.py --task_name sim_transfer_cube_scripted --policy_class Diffusion ...
```

### act-plus-plus 额外脚本

- `record_sim_episodes.py` 生成镜像数据（`sim_transfer_cube_scripted_mirror`）+ `postprocess_episodes.py` 做左右手镜像，可把数据从 50 条变 100 条；`replay_episodes.py` 做镜像数据回放校验。
- `compress_data.py` 把 HDF5 里的图像压缩成 JPEG 以节省存储。
- `align.py` 对齐主从臂时间戳；`train_actuator_network.py` 拟合 ALOHA 执行器动力学；`train_latent_model.py` / `vinn_eval.py` 做 VINN 基线。
- Mobile ALOHA 联合训练示例见 `commands.txt`：`--task_name all --policy_class ACT --chunk_size 50 --batch_size 24 --num_epochs 5000 --lr 1e-4`。

### 踩坑记录

- **`cd detr && pip install -e .` 别漏**：ACT 的模型定义在子包里，不单独安装会 `ImportError: detr`。
- **改动 `chunk_size` 要一致**：训练时 `--chunk_size` 决定 `num_queries`，评测和真机部署要使用同一值。
- **时间集成很慢**：开了 `--temporal_agg` 后每步都要跑一次模型，仿真验证明显变慢；真机部署需要 GPU 算力。
- **策略抖动/卡顿先想到"没训够"**：README 的 tuning tips 明确说 loss 平台后继续训，平滑度和成功率还会提升。
- **数据预处理必须同上**：HDF5 里的 qpos/action 归一化统计保存在 ckpt 目录；评测和部署要加载同一份 stats，否则动作幅度不对。
- **仓库已停更**：两个仓库最后提交都在 2024-01；新项目通常直接用 LeRobot 的 ACT/Diffusion Policy 实现（见 [LeRobot](lerobot.md)），本仓库更适合读原始实现和复现论文。

## 值得借鉴的实现

- **DETR 式 query 解码器直接输出动作块**：把"预测未来 K 步动作"写成"K 个 query 的回归问题"，配 `is_pad` 头自动处理不同长度示范，结构极简且一次前向出整块，是动作块路线的源头实现。
- **CVAE 只加一个 token**：训练时动作序列编码成 `z` 作为解码器的一个额外 token，推理时用先验；既保留多模态表达，又不给推理增加额外分支（对比 Diffusion Policy 需要多次去噪）。
- **时间集成**：把不同时刻对同一动作的预测做指数加权，简单几行代码换来平滑度提升；后来 LeRobot 把它做成了 `temporal_ensemble_coeff` 选项。
- **`is_pad` 双用途**：既做损失 mask，又让模型学会预测"块结束位置"，避免最后几步动作越界。
- **把任务、相机、夹爪标定集中到 `constants.py`**：跨仿真/真机共享同一份常量，减少"训练和部署夹爪范围不一致"的坑。
- **act-plus-plus 的策略插拔**：同一个训练循环通过 `--policy_class` 切换 ACT/Diffusion/CNNMLP/VINN，是简单有效的基准比较脚手架；`record → postprocess → replay` 的数据质检流程也值得借鉴。
- **局限**：紧耦合旧版 MuJoCo/dm_control 和 ALOHA 硬件常量；没有配置系统，参数全靠 argparse；没有现代数据格式（HDF5 直接存图像）；代码风格较研究化（`IPython.embed()` 调试残留、硬编码路径等）。这些正是 LeRobot、openpi 等后来者重构的部分。

## 相关笔记

- 代码：[LeRobot](lerobot.md)（ACT、Diffusion Policy 的现代实现）、[OpenVLA-OFT](openvla-oft.md)（同样使用动作块 + 并行解码）、[Robosuite](robosuite.md)、[MuJoCo](mujoco.md)
- 专题：[动作输出方式](../topics/action-output.md)、[VLA 概述](../topics/vla.md)
- 模型：[π0.5](../models/pi05.md)、[SmolVLA](../models/smolvla.md)
- 数据集：[Open X-Embodiment](../datasets/open-x-embodiment.md)、[LIBERO](../datasets/libero.md)

## 来源

- [tonyzhaozh/act（main，commit `742c753`，2024-01-28）](https://github.com/tonyzhaozh/act)
- [MarkFzp/act-plus-plus（main，commit `26bab07`，2024-01-10）](https://github.com/MarkFzp/act-plus-plus)
- 源码：[act 的 detr/models/detr_vae.py](https://github.com/tonyzhaozh/act/blob/main/detr/models/detr_vae.py)、[act 的 policy.py](https://github.com/tonyzhaozh/act/blob/main/policy.py)、[act 的 imitate_episodes.py](https://github.com/tonyzhaozh/act/blob/main/imitate_episodes.py)、[act-plus-plus 的 policy.py](https://github.com/MarkFzp/act-plus-plus/blob/main/policy.py)、[act-plus-plus 的 commands.txt](https://github.com/MarkFzp/act-plus-plus/blob/main/commands.txt)
- [ACT 论文（arXiv:2304.13705）](https://arxiv.org/abs/2304.13705)、[项目主页](https://tonyzhaozh.github.io/aloha/)
- [Mobile ALOHA 项目主页](https://mobile-aloha.github.io/)、[Mobile ALOHA 论文（arXiv:2401.02117）](https://arxiv.org/abs/2401.02117)
- [ALOHA 硬件仓库](https://github.com/tonyzhaozh/aloha)、[Mobile ALOHA 仓库](https://github.com/MarkFzp/mobile-aloha)
