---
type: code
repo: "thu-ml/RoboticsDiffusionTransformer"
commit: "cd79363a1387e8f81c7724d070ef7e45fd23150f"
tags: [code, vla, rdt, diffusion-transformer, bimanual, aloha, pytorch, deepspeed, oxe]
created: 2026-12-25
updated: 2026-12-25
---

# RDT-1B（thu-ml/RoboticsDiffusionTransformer）

清华大学 TSAIL 组的 **RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation**（ICLR 2025，arXiv:2410.07864）官方 PyTorch 实现。10 亿参数（另发布 170M 小版本）的 Diffusion Transformer 模仿学习模型，在 100 万+ 多机器人回合上预训练，输入语言和最多三路图像，预测未来 64 步动作；用统一状态/动作向量兼容单臂、双臂、关节/末端、位置/速度等多种本体，在 ALOHA 双臂上用 6K+ 自采数据微调部署。

本笔记依据 2026-12-25 的 `main` 分支（commit `cd79363`，2026-01-21）和 README / 源码 / 配置整理。仓库没有 GitHub Release 或 tag。

- 仓库：<https://github.com/thu-ml/RoboticsDiffusionTransformer>
- 项目主页：<https://rdt-robotics.github.io/rdt-robotics/>
- 权重：<https://huggingface.co/robotics-diffusion-transformer/rdt-1b>、`rdt-170m`
- 微调数据：<https://huggingface.co/datasets/robotics-diffusion-transformer/rdt-ft-data>
- 许可证：MIT（代码、权重、数据均标注 MIT）

## 解决什么问题

- **双臂操作的统一基础模型**：当时多数 VLA/扩散策略只面向单臂，RDT 用一套统一动作空间同时表达单臂、双臂、轮式移动本体，目标是从大规模异构数据学到可迁移的双臂操作先验。
- **1B 参数级别的扩散 Transformer**：把 DiT 架构（adaLN + 交叉注意力条件注入）用于动作序列扩散，在 100 万+ episode 上预训练，规模在当时开源操作策略里最大。
- **少样本到新本体**：预训练权重 + 约 6K 条 ALOHA 自采数据微调即可部署，论文主打灵巧度、零样本泛化和少样本学习。
- **附带 ManiSkill / RoboTwin 对比**：给出 RDT 与 OpenVLA、Octo、Diffusion Policy 在 ManiSkill 5 个任务上的复现脚本和结果。

## 目录结构和核心模块

```text
RoboticsDiffusionTransformer/
├── configs/
│   ├── base.yaml                 # 模型/数据总配置：历史 2 帧、动作块 64、3 相机、state_dim 128
│   ├── state_vec.py              # 128 维统一状态/动作向量的槽位定义
│   ├── zero2.json / zero3.json   # DeepSpeed 配置
│   ├── dataset_control_freq.json、dataset_img_keys.json、dataset_stat.json
│   ├── pretrain_datasets.json、pretrain_sample_weights.json
│   └── finetune_datasets.json、finetune_sample_weights.json
├── data/
│   ├── preprocess_scripts/       # 70+ 个 OXE 数据集预处理脚本（按数据集拆分）
│   ├── preprocess.py、episode_transform.py、producer.py
│   ├── vla_dataset.py            # 流式读取磁盘 buffer 的 VLADataset
│   ├── hdf5_vla_dataset.py       # HDF5 微调数据集（自采 ALOHA 示例）
│   ├── hdf5_maniskill_dataset.py
│   ├── compute_dataset_stat.py、compute_dataset_stat_hdf5.py
│   └── agilex/ aloha/ bridgev2/ calvin/ openx_embod/ roboset/ rh20t/  # 各数据格式转换脚本
├── models/
│   ├── rdt/model.py              # RDT 主干：条件位置编码、adaLN Transformer 块、多模态条件注入
│   ├── rdt/blocks.py             # RMSNorm、MLP、FinalLayer、SwiGLU 等
│   ├── rdt_runner.py             # RDTRunner：adapt_conditions、conditional_sample、compute_loss、predict_action
│   ├── multimodal_encoder/       # t5_encoder、siglip_encoder、dinov2_encoder、clip_encoder
│   ├── ema_model.py、hub_mixin.py
├── train/                        # train.py（DeepSpeed 训练入口）、sample.py、dataset.py、image_corrupt.py
├── main.py                       # 训练主入口（accelerate + DeepSpeed）
├── scripts/
│   ├── agilex_model.py           # RoboticDiffusionTransformerModel：推理封装（step()）
│   ├── agilex_inference.py       # Mobile ALOHA 真机部署示例
│   ├── maniskill_model.py        # ManiSkill 推理封装
│   └── encode_lang.py、encode_lang_batch.py  # 预计算 T5 语言嵌入
├── eval_sim/                     # ManiSkill 评测：eval_rdt_maniskill、eval_openvla、eval_octo、eval_dp
├── docs/pretrain.md、docs/test_6drot.py
├── pretrain.sh、finetune.sh、finetune_maniskill.sh、inference.sh
└── requirements.txt、requirements_data.txt
```

### 模型结构（`configs/base.yaml`）

| 部分 | 配置 |
|---|---|
| 语言编码器 | `google/t5-v1_1-xxl`（4096 维，冻结），`lang_adaptor: mlp2x_gelu` |
| 视觉编码器 | `google/siglip-so400m-patch14-384`（1152 维，冻结），`img_adaptor: mlp2x_gelu`，最多 3 路相机 |
| 状态/动作 | `state_token_dim = 128`，`state_adaptor: mlp3x_gelu`；状态与动作共用同一向量空间 |
| 主干 | `hidden_size=2048`、`depth=28`、`num_heads=32`，多模态条件位置编码（`cond_pos_embed_type: multimodal`） |
| 扩散 | DDPM，1000 训练步、**5 步推理**，`squaredcos_cap_v2`，`prediction_type=sample`，`clip_sample=False` |
| 输入输出 | `img_history_size=2`（历史两帧）、`action_chunk_size=64`、`num_cameras=3` |
| 规模 | RDT-1B 约 1B 参数；RDT-170M 为小版本（消融用，显存友好） |

### 统一状态/动作向量（`configs/state_vec.py`）

128 维向量按槽位分段，左右臂各占一块，同一物理量保留足够槽位（如每个臂 10 个关节槽，6 自由度机械臂只填前 6 个）：

- `[0,10)` 右臂关节位置、`[10,15)` 右夹爪关节、`[15,25)` 右臂关节速度、`[25,30)` 右夹爪速度；
- `[30,33)` 右末端位置、`[33,39)` 右末端 6D 旋转、`[39,45)` 末端线速度/角速度；
- `[50,75)` 左臂对应字段；之后还有头/腰/底盘/高度等槽位（完整定义见源码）。

三条工程约定（README 反复强调）：

1. **单臂机器人填到右臂槽位**，和预训练数据对齐；
2. **旋转用 6D 表示**（`docs/test_6drot.py` 给转换示例），不用欧拉角/四元数；
3. **除夹爪宽度归一化到 [0,1] 外，不做物理量归一化**，保持各物理量单位语义（一般用国际单位），以促进跨本体泛化。

## 数据流

### 预训练数据管线（磁盘 buffer）

```text
OXE 等原始数据 → data/preprocess_scripts/* → 统一格式
      │
      ▼ producer（后台进程）按 configs/dataset_* 读取、转换、sha 均衡
磁盘 buffer（buf_path，≥400GB；512 chunks × 512 样本）
      │
      ▼ consumer（训练读取）随机抽样
  语言指令 → T5-XXL（或预计算嵌入）→ lang tokens
  历史 2 帧 × 最多 3 相机 → SigLIP → img tokens
  状态向量 → state token（作为去噪起始条件的一部分）
      │
      ▼
RDT DiT：带噪动作序列 x_t + t + lang/img 条件（交替注入，语言在末层注入）
      │
      ▼
预测 x_0（prediction_type=sample）→ DDPM 损失 → DeepSpeed ZeRO-2/bf16 反传
```

### 微调（HDF5 / 自采数据）

```text
自采 HDF5（每集：qpos、action、3 路图像、语言）
  → hdf5_vla_dataset.py 的 parse_hdf5_file / parse_hdf5_file_state_only
  → 把机器人动作填入 128 维统一向量（6D 旋转、夹爪归一化）
  → compute_dataset_stat_hdf5.py 统计每个槽位的 min/max/均值
  → main.py + DeepSpeed 加载 rdt-1b 权重微调（默认 lr 1e-4、constant、bf16、200K 步）
```

- 微调配置：`configs/finetune_datasets.json`、`finetune_sample_weights.json`、`dataset_control_freq.json`；模型结构参数在 `base.yaml`，不要随意改（否则和预训练 checkpoint 不匹配）。
- 显存不够时先预计算语言嵌入（`scripts/encode_lang_batch.py`），训练时加 `--precomp_lang_embed`，彻底避免加载 T5-XXL。

### 推理与部署

```text
RoboticDiffusionTransformerModel（scripts/agilex_model.py）
  step(images, instruction, state, lang_embeds)
  输入图像顺序固定：[ext_{t-1}, right_wrist_{t-1}, left_wrist_{t-1}, ext_t, right_wrist_t, left_wrist_t]
  → conditional_sample（5 步扩散）→ 64 步动作块
  → _unformat_action_to_joint() 把统一向量还原成机器人关节目标
  → 可选用 --use_actions_interpolation 做动作插值，按 --ctrl_freq（如 25 Hz）执行
```

## 怎么跑起来

### 安装

```bash
conda create -n rdt python=3.10.0 && conda activate rdt
pip install torch==2.1.0 torchvision==0.16.0 --index-url https://download.pytorch.org/whl/cu121
pip install packaging==24.0
pip install flash-attn --no-build-isolation
pip install -r requirements.txt
```

- `requirements.txt` 钉死：`deepspeed==0.14.2`、`accelerate==0.30.1`、`diffusers==0.27.2`、`transformers==4.41.0`、`timm==1.0.3`、`wandb==0.17.0` 等。
- 需要手动下载并软链两个编码器到仓库 `google/` 目录：`t5-v1_1-xxl`、`siglip-so400m-patch14-384`。
- 预训练还需在 `configs/base.yaml` 填 `dataset.buf_path`（至少 400 GB 磁盘）；只做微调/推理不需要。

### 微调到自己的数据

1. 按 README 注册数据集：在 `dataset_control_freq.json` 加控制频率，在 `finetune_datasets.json` / `finetune_sample_weights.json` 写数据集名，改 `data/hdf5_vla_dataset.py` 的 `HDF5_DIR`/`DATASET_NAME` 并实现 `parse_hdf5_file()`、`parse_hdf5_file_state_only()`，把动作填进 128 维统一向量；
2. 统计量：`python -m data.compute_dataset_stat_hdf5`；
3. 微调（`source finetune.sh`，核心命令）：

```bash
deepspeed --hostfile=hostfile.txt main.py \
  --deepspeed ./configs/zero2.json \
  --pretrained_model_name_or_path=robotics-diffusion-transformer/rdt-1b \
  --pretrained_text_encoder_name_or_path=google/t5-v1_1-xxl \
  --pretrained_vision_encoder_name_or_path=google/siglip-so400m-patch14-384 \
  --output_dir=checkpoints/rdt-finetune-1b \
  --train_batch_size=32 --sample_batch_size=64 \
  --max_train_steps=200000 --checkpointing_period=1000 --sample_period=500 --checkpoints_total_limit=40 \
  --lr_scheduler=constant --learning_rate=1e-4 --mixed_precision=bf16 \
  --dataloader_num_workers=8 --image_aug --dataset_type=finetune \
  --state_noise_snr=40 --load_from_hdf5 --report_to=wandb
```

- 脚本里要改 `CUTLASS_PATH`、`WANDB_PROJECT`、hostfile 等；用预计算语言嵌入时加 `--precomp_lang_embed`。
- 收敛看 `overall_avg_sample_mse`（README 经验：越低效果越好），一般建议至少 150K 步；训练震荡时加 GPU 或梯度累积。
- 显存不够：换 RDT-170M、ZeRO-3 / offload、8-bit Adam（`use_8bit_adam=True`）、量化、梯度累积、预计算 T5 嵌入（FAQ 给完整排序）。

### 真机推理（Mobile ALOHA 示例）

```bash
# 先预计算语言嵌入（显存 <24GB 时设 OFFLOAD_DIR）
python scripts/encode_lang.py
# 推理
python -m scripts.agilex_inference \
  --use_actions_interpolation \
  --pretrained_model_name_or_path=<checkpoint 或 HF id> \
  --lang_embeddings_path=outs/lang_embeddings/your_instr.pt \
  --ctrl_freq=25
```

新机器人接入：在 `scripts/agilex_model.py` 里改 `_format_joint_to_state()`、`_unformat_action_to_joint()`、控制频率，并实现自己的硬件收发脚本（参考 `agilex_inference.py`）。

### ManiSkill 仿真评测

```bash
pip install --upgrade mani_skill     # 在 rdt 环境里安装，另需配置 Vulkan
python -m eval_sim.eval_rdt_maniskill --pretrained_path PATH_TO_PRETRAINED_MODEL
```

- 任务：`PegInsertionSide`、`PickCube`、`StackCube`、`PlugCharger`、`PushCube`；每方法 250 次试验（10 seeds × 25）。
- README 结果：RDT 平均 53.6%，Diffusion Policy 30.2%（从零训练 700 epoch），OpenVLA LoRA 微调 4.8%，Octo 微调后 0%；RDT 在 RoboTwin 2.0 leaderboard 上（不含用真值点云的 DP3）排第二，仅次于 π0。

### 踩坑记录

- **图像顺序是硬约定**：`step()` 输入必须按 `[ext_{t-1}, right_wrist_{t-1}, left_wrist_{t-1}, ext_t, right_wrist_t, left_wrist_t]`，顺序错或漏历史帧会明显掉效果。
- **别归一化物理量**：除夹爪宽度 min-max 到 [0,1] 外，其它量保持物理单位；自己额外做归一化会破坏跨本体语义（但必须按自己的单位填对槽位）。
- **夹爪宽度**：预训练对夹爪做了 min-max 归一化，新数据集统计量和夹爪范围要正确，否则动作幅度不对。
- **旋转必须转 6D**：欧拉角/四元数要按 `docs/test_6drot.py` 转；注意 6D 表示不唯一、映射不可逆。
- **单臂填右臂槽位**：填到左臂会和预训练数据分布不一致。
- **T5-XXL 显存大**：<24GB 卡基本都要预计算语言嵌入 + `--precomp_lang_embed`，否则加载编码器就 OOM（或整体 offload）。
- **`base.yaml` 模型结构不能乱改**：会加载不了预训练权重；训练参数走命令行。
- **样例数据是偏早期的 2024 年实现**：依赖 torch 2.1、flash-attn、deepspeed 0.14、旧版 transformers/diffusers；新环境需要按版本表配或容器化。
- **仓库维护节奏慢**：最后提交 2026-01，较新的 VLA 目录/基准集成较少；RDT 的后续影响力主要体现在 RoboTwin 等双臂基准上。

## 值得借鉴的实现

- **统一物理量向量 + 不归一化**：用固定槽位把不同本体的状态/动作映射到同一 128 维空间，并且坚持物理单位、只归一化夹爪。这和 π0/GR00T 的"按本体做归一化"是两条不同路线，对跨本体泛化有参考价值（尤其双臂/移动本体）。
- **条件位置编码与多模态交替注入**：`get_multimodal_cond_pos_embed` 给不同相机/历史帧/语言 token 构造位置编码，DiT 块交替注入图像和语言条件、语言在最后一层注入，是 DiT 类策略的典型工程实现。
- **小步数 DDPM 采样**：1000 步训练、只需 5 步推理（`squaredcos_cap_v2`，直接预测 sample 而非 noise），在扩散策略里兼顾质量与延迟，比默认多步 DDPM 更实用。
- **producer-consumer + 磁盘 buffer 的数据管线**：把原始数据集（70+ 预处理脚本）流式转换进固定大小磁盘 buffer，训练端只读 buffer；400GB 起的存储换来预训练时对 OXE 均匀采样的稳定性。做大规模异构数据训练时可以借鉴。
- **适配层极简（MLP adaptor）**：冻结 T5-XXL 和 SigLIP，只在 token 后用 2–3 层 MLP 接到 DiT 隐藏维；模型本体改动集中，训练可移植性强。
- **推理封装成模型类 + 明确适配点**：`RoboticDiffusionTransformerModel` 把预/后处理集中到 `_format_joint_to_state`/`_unformat_action_to_joint`，新机器人改动面小；`--use_actions_interpolation` 这种"动作插值"对低频块执行很实用。
- **显存优化 FAQ 写得像运维手册**：按收益列出 170M、ZeRO 等级/offload、8-bit Adam、量化、xFormers、梯度累积、预计算语言嵌入，以及何时该用 t5-base 替代，是给小显存用户的实战指南。
- **局限**：强依赖 T5-XXL + SigLIP 双编码器，部署显存和依赖重；仓库没有 release/版本标签，旧依赖组合升级麻烦；相比更新一代 VLA（π0.5、GR00T N1.7），缺少更系统的基准集成与工具链。

## 相关笔记

- 代码：[OpenVLA](openvla.md)、[OpenVLA-OFT](openvla-oft.md)、[Octo](octo.md)、[ACT / act-plus-plus](act.md)、[Isaac-GR00T](isaac-groot.md)、[ManiSkill](maniskill.md)、[LeRobot](lerobot.md)
- 模型：[π0.5](../models/pi05.md)、[GR00T N1.7](../models/groot-n17.md)
- 数据集：[Open X-Embodiment](../datasets/open-x-embodiment.md)、[LIBERO](../datasets/libero.md)
- 专题：[动作输出方式](../topics/action-output.md)、[VLA 概述](../topics/vla.md)

## 来源

- [thu-ml/RoboticsDiffusionTransformer（main，commit `cd79363`，2026-01-21）](https://github.com/thu-ml/RoboticsDiffusionTransformer)
- [README.md](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/README.md)、[configs/base.yaml](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/configs/base.yaml)、[configs/state_vec.py](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/configs/state_vec.py)
- 源码：[models/rdt/model.py](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/models/rdt/model.py)、[models/rdt_runner.py](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/models/rdt_runner.py)、[scripts/agilex_model.py](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/scripts/agilex_model.py)
- 论文：[RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation（arXiv:2410.07864）](https://arxiv.org/abs/2410.07864)、[项目主页](https://rdt-robotics.github.io/rdt-robotics/)
- 权重：[rdt-1b](https://huggingface.co/robotics-diffusion-transformer/rdt-1b)、[rdt-170m](https://huggingface.co/robotics-diffusion-transformer/rdt-170m)、[微调数据](https://huggingface.co/datasets/robotics-diffusion-transformer/rdt-ft-data)
- [RoboTwin 平台](https://robotwin-platform.github.io/)
