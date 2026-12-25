---
type: code
repo: "NVIDIA/Isaac-GR00T"
commit: "83485ee431d67abd90f3d7032e917df368bef05f"
tags: [code, vla, groot, nvidia, humanoid, finetune, flow-matching, dit, tensorrt, lerobot]
created: 2026-12-25
updated: 2026-12-25
---

# Isaac-GR00T（NVIDIA/Isaac-GR00T）

NVIDIA 开源的 GR00T N 系列视觉-语言-动作模型参考实现：模型代码、LeRobot 风格数据管线、微调脚本、策略服务、仿真/真机评测示例和 TensorRT 部署工具。当前 `main` 是 **GR00T N1.7 GA** 版本（VLM 主干换为 Cosmos-Reason2-2B / Qwen3-VL，动作头为流匹配 DiT）。

本笔记依据 2026-12-25 的 `main` 分支（commit `83485ee`，2026-12-08）和 README / 源码 / 文档整理。模型能力分析见 [GR00T N1.7 模型笔记](../models/groot-n17.md)。

- 仓库：<https://github.com/NVIDIA/Isaac-GR00T>
- 模型合集：<https://huggingface.co/collections/nvidia/gr00t-n17>
- 论文（N1 白皮书）：<https://arxiv.org/abs/2503.14734>
- 许可证：代码 Apache-2.0；权重 NVIDIA Open Model License（N1.7 允许商用）

## 版本与分支现状（2026-12）

| tag | 日期 | 说明 |
|---|---|---|
| `n1-release` | 2025-06-10 | GR00T N1 |
| `n1.5-release` | 2025-11-05 | N1.5 |
| `n1.6-release` / `n1.6.1-release` | 2026-04-14 / 2026-04-22 | N1.6，代码包 `gr00t_n1d6`，Eagle 主干 |
| `n1.7-release` | 2026-04-17 | N1.7 GA，代码包 `gr00t_n1d7`，Cosmos-Reason2-2B 主干 |

- N1.7 相对 N1.6 的代码变化：模型包从 `gr00t_n1d6` 改为 `gr00t_n1d7`；VLM 主干从 Eagle-Block2A-2B-v2 换成 `nvidia/Cosmos-Reason2-2B`（Qwen3-VL），transformers 4.51.3 → 4.57.3；`select_layer` 16 → 12、`tune_top_llm_layers` 4 → 0；state/action 维度 29 → 132，`action_horizon` 16 → 40；DiT 层数 32 → 16；支持多数据集路径与 `ds_weights_alpha` 混合权重；`--action-horizon` 改名 `--execution-horizon`。
- 需要 N1.6 时用 `n1d6` 分支。

## 解决什么问题

- **开源可商用的跨本体 VLA**：预训练权重 + 参考代码，N1.7 主打人形与双臂操作。
- **新本体微调闭环**：自带 `modality.json` 数据约定、`NEW_EMBODIMENT` 标签和 `register_modality_config`，把自家机器人接入只需要配一份 modality config 和 LeRobot 格式数据。
- **从训练到部署**：`Gr00tPolicy` 策略 API、ZMQ server/client、ONNX 导出、TensorRT 引擎构建，覆盖桌面 GPU、Jetson Thor/Orin 和 DGX Spark。
- **可复现的基准示例**：LIBERO、SimplerEnv（Bridge/Fractal）、RoboCasa、RoboLab、DROID、SO100、整身控制（SONIC）各有独立 README 和 setup 脚本。

## 目录结构和核心模块

```text
Isaac-GR00T/
├── gr00t/
│   ├── configs/
│   │   ├── model/gr00t_n1d7.py        # Gr00tN1d7Config：主干、DiT、flow matching、可训练开关
│   │   ├── data/embodiment_configs.py # register_modality_config
│   │   ├── finetune_config.py         # FinetuneConfig 微调参数
│   │   └── training/training_config.py
│   ├── model/
│   │   ├── gr00t_n1d7/gr00t_n1d7.py   # Gr00tN1d7 / Gr00tN1d7ActionHead
│   │   ├── gr00t_n1d7/processing_gr00t_n1d7.py
│   │   ├── modules/dit.py             # AlternateVLDiT、DiT、SelfAttentionTransformer
│   │   ├── modules/qwen3_backbone.py  # Cosmos-Reason2-2B 主干封装
│   │   └── modules/embodiment_conditioned_mlp.py  # 按 embodiment_id 选 MLP
│   ├── data/
│   │   ├── embodiment_tags.py         # EmbodimentTag 枚举
│   │   ├── dataset/                   # sharded 数据集、fast_sharded_dataset、lerobot_episode_loader
│   │   ├── state_action/              # state_action_processor、action_chunking、pose、droid_frame
│   │   └── collator/collators.py
│   ├── experiment/                    # launch_finetune.py、launch_train.py、trainer.py、experiment.py
│   ├── policy/                        # Gr00tPolicy（gr00t_policy.py）、PolicyClient、ReplayPolicy
│   ├── deployment/                    # action_padding、vl_padding、modes
│   └── eval/
│       ├── open_loop_eval.py          # 离线回放对比 GT 动作，输出 MSE/MAE 和曲线
│       ├── rollout_policy.py
│       ├── run_gr00t_server.py        # ZMQ 策略服务端
│       ├── sim/                       # LIBERO、SimplerEnv、robocasa、robocasa365 适配
│       └── real_robot/SO100/
├── examples/                          # 每个基准/本体的微调+评测指南
│   ├── LIBERO/ SimplerEnv/ RoboCasa/ RoboCasa-GR1/ DROID/ SO100/ RoboLab/
│   ├── GR00TWholeBodyControl/         # 人形整身控制（SONIC）示例与视频
│   └── mask-guided-background-suppression/
├── scripts/
│   ├── deployment/
│   │   ├── standalone_inference_script.py
│   │   ├── trt/                       # export_onnx_n1d7.py、build_tensorrt_engine.py 等
│   │   ├── dgpu/ jetson/ spark/ thor/ orin/  # 分平台安装脚本和 Dockerfile
│   │   └── benchmark_inference.py
│   ├── lerobot_conversion/convert_v3_to_v2.py
│   └── eval/check_sim_eval_ready.py
├── getting_started/                   # policy、data_preparation、data_config、finetune_new_embodiment 等指南
├── demo_data/                         # 可直接跑的示例数据集（DROID、LIBERO、SimplerEnv、SO100）
├── docker/、tests/、tools/、uv.lock、pyproject.toml
└── AGENTS.md、CLAUDE.md、FAQ.md
```

### 模型结构（`Gr00tN1d7Config`）

| 部分 | 配置 |
|---|---|
| VLM 主干 | `nvidia/Cosmos-Reason2-2B`（Qwen3-VL），`backbone_embedding_dim=2048`，`select_layer=12`，默认 `tune_llm=False`、`tune_visual=False` |
| 图像预处理 | 训练裁剪 230×230，推理目标 256×256；可选 albumentations、颜色抖动、随机旋转、mask 背景抑制 |
| 动作头 | `AlternateVLDiT`（默认）或 `DiT`：16 层、32 头、head dim 48、hidden 1024，`use_alternate_vl_dit=True` |
| 流匹配 | `num_inference_timesteps=4`，噪声参数 `noise_beta_alpha=1.5`、`noise_s=0.999` |
| 状态/动作画布 | `max_state_dim=132`、`max_action_dim=132`、`action_horizon=40`、`state_history_length=1` |
| 多本体 | `max_num_embodiments=32`，`embodiment_id` 条件化 MLP，`state_dropout_prob=0.8`（模型默认，微调 CLI 默认 0.2） |
| 可训练模块 | 默认投影器、扩散头、VLLN 可训；主干冻结（`tune_llm`/`tune_visual` 默认 False） |
| 正则/掩码 | `strict_vl_padding_mask`、`strict_action_padding_mask` 默认沿用旧 checkpoint 的 False，新训练可选开启 |

N1.7 的动作空间改为**相对末端执行器动作（relative EEF）**，机器人和人类视频共用同一表示，这是能利用 EgoScale 2 万小时人类视频预训练的关键。

## 数据流

### 数据格式

GR00T 使用 **LeRobot v2 数据集格式 + `meta/modality.json`**：

```text
my_dataset/
  meta/info.json、episodes.jsonl、tasks.jsonl
  meta/modality.json     # state/action/video 的字段拆分与视频键映射
  data/chunk-000/        # 每步 state、action 的 parquet
  videos/chunk-000/      # 每回合 mp4
```

`modality.json` 描述拼接的 state/action 向量如何拆成 `x/y/z/gripper` 等命名域，以及有哪些相机键；`embodiment tag` 和 modality config 根据它解释数据。LeRobot v3 数据集需要用 `scripts/lerobot_conversion/convert_v3_to_v2.py` 转换。

### 推理

```text
observation（video 多视角历史帧、state 各字段、annotation 语言指令）
        │
        ▼ Gr00tPolicy / 处理器
Qwen3-VL 主干（Cosmos-Reason2-2B）→ 视觉-语言 token 序列
        │
        ├─ state_encoder(state, embodiment_id) → 状态特征
        ▼
AlternateVLDiT（flow matching，4 步去噪）
  ├─ 输入：噪声动作 + 时间步 + state 特征 + VLM 特征（embodiment_id 条件化）
  └─ 交替自注意力 / 跨注意力，关注 VLM token
        │
        ▼ action_decoder(..., embodiment_id)
动作块 {action_key: (B, T, D)}，T ≤ action_horizon=40，D 按 modality.json 细分
        │
        ▼ execution-horizon 步开环执行，耗尽后重新推理
```

### 微调

```text
launch_finetune.py
  ├─ FinetuneConfig：base_model_path、dataset_path、embodiment_tag、
  │   modality_config_path、tune_llm/tune_visual、learning_rate、global_batch_size 等
  ├─ 数据：fast_sharded_dataset（默认，仅解码所需帧）或 stock；支持多数据集与 ds_weights_alpha
  ├─ 仅更新 projector / diffusion model / VLLN（及可选上层 LLM / 视觉）
  └─ 保存 checkpoint（含 config.json、processor_config.json、statistics.json）
```

### 评测与部署

- `open_loop_eval.py`：在数据集上对比预测动作与 GT，输出 MSE/MAE 和可视化曲线图（`/tmp/open_loop_eval/`）。
- 闭环：`run_gr00t_server.py` 起 ZMQ 服务（默认端口 5555），环境侧用 `PolicyClient.get_action(obs)`；仿真适配在 `gr00t/eval/sim/`。
- TensorRT：`scripts/deployment/trt/` 把 VLM 与 DiT 分块导出 ONNX 并构建引擎，支持桌面 GPU 和 Jetson；README 称 batch-1 LIBERO 上 RTX PRO 6000 Blackwell 约 40 Hz、Jetson AGX Thor 约 28 Hz。

## 怎么跑起来

### 环境

- 硬件：推理 16 GB+ 显存 GPU（RTX 4090、L40、H100、Jetson Thor/Orin、DGX Spark）；微调推荐 40 GB+（H100 / L40）。
- 平台：x86 dGPU 用 CUDA 12.8 + Python 3.12；Jetson Thor/Orin 用 JetPack 7.2 / CUDA 13.2；DGX Spark 用 CUDA 13.0。
- 用 `uv` 管理环境，克隆时必须带 submodules，且需要 `git-lfs` 下载 `demo_data/` 的 parquet。

```bash
git clone --recurse-submodules https://github.com/NVIDIA/Isaac-GR00T
cd Isaac-GR00T
sudo apt-get install -y ffmpeg   # 注意 FFmpeg 必须 < 8（torchcodec 0.8.0 只支持 4–7）
curl -LsSf https://astral.sh/uv/install.sh | sh
uv sync --python 3.12
uv run python -c "import gr00t; print('GR00T installed successfully')"
```

**必须申请 Hugging Face 访问权限**：VLM 主干 `nvidia/Cosmos-Reason2-2B` 是 gated 模型，任何 GR00T checkpoint 首次加载都会拉它。

```bash
uv run huggingface-cli login   # 或 export HF_TOKEN=...
```

### 推理

```bash
# 单脚本离线推理：基础模型 + 自带 DROID 样本，对比预测动作和 GT
uv run python scripts/deployment/standalone_inference_script.py \
    --model-path nvidia/GR00T-N1.7-3B \
    --dataset-path demo_data/droid_sample \
    --embodiment-tag OXE_DROID_RELATIVE_EEF_RELATIVE_JOINT \
    --traj-ids 1 2 --inference-mode pytorch --execution-horizon 8

# Server / Client（部署和闭环评测都用这套）
uv run python gr00t/eval/run_gr00t_server.py \
    --model-path nvidia/GR00T-N1.7-3B \
    --embodiment-tag OXE_DROID_RELATIVE_EEF_RELATIVE_JOINT --device cuda:0
uv run python gr00t/eval/open_loop_eval.py \
    --dataset-path demo_data/droid_sample \
    --embodiment-tag OXE_DROID_RELATIVE_EEF_RELATIVE_JOINT \
    --host 127.0.0.1 --port 5555 --traj-ids 1 2 --execution-horizon 8
```

Policy API 用法（见 `getting_started/policy.md`）：

```python
from gr00t.policy import Gr00tPolicy
from gr00t.data.embodiment_tags import EmbodimentTag

policy = Gr00tPolicy(model_path="...", embodiment_tag=EmbodimentTag.NEW_EMBODIMENT, device="cuda")
action, info = policy.get_action(observation)   # observation: video / state / language 嵌套字典
```

### 微调（新本体 SO100 示例）

```bash
# 单卡
CUDA_VISIBLE_DEVICES=0 uv run python gr00t/experiment/launch_finetune.py \
    --base-model-path nvidia/GR00T-N1.7-3B \
    --dataset-path demo_data/cube_to_bowl_5 \
    --embodiment-tag NEW_EMBODIMENT \
    --modality-config-path examples/SO100/so100_config.py \
    --num-gpus 1 --output-dir /tmp/test_finetune \
    --max-steps 2000 --global-batch-size 32 --dataloader-num-workers 4

# 多卡
uv run torchrun --nproc_per_node=8 --master_port=29500 \
    gr00t/experiment/launch_finetune.py ...（同上，--num-gpus 8）
```

- `FinetuneConfig` 关键默认值：`tune_llm=False`、`tune_visual=False`、`tune_projector=True`、`tune_diffusion_model=True`、`state_dropout_prob=0.2`、`learning_rate=1e-4`、`global_batch_size=64`、`max_steps=10000`、`save_steps=1000`、`data_loader="fast"`。
- 新本体流程：按 `getting_started/data_config.md` 注册 `ModalityConfig`（video/state/action/annotation 的键、`action_configs` 里用 `RELATIVE` 等），并**必须注册在 `EmbodimentTag.NEW_EMBODIMENT` 下**。
- 基准复现：LIBERO、SimplerEnv、RoboCasa、RoboLab、DROID、SO100 各自 README 给完整下载/微调/评测命令；仿真环境用对应 `setup_*.sh` 一次性安装，`scripts/eval/check_sim_eval_ready.py` 自检。

### 踩坑记录

- **GatedRepoError / 401**：没申请 `nvidia/Cosmos-Reason2-2B` 权限或没登录 HF 就会在加载模型时报错。
- **FFmpeg 8 不兼容**：`torchcodec==0.8.0` 只支持 FFmpeg 4–7；Ubuntu 25.10+/26.04 默认装 8，需要 `conda install -c conda-forge 'ffmpeg<8'` 并设 `LD_LIBRARY_PATH`。
- **每次 `uv run` 都打印 "Installing flash-attn..."**：`uv` 对 URL wheel 的重复校验，约 2–3 秒，不是重新编译。
- **CUDA 13（Thor/Spark）Triton 报错**：PyTorch 2.7 固定的 Triton 3.3.1 不认 CUDA 13，跑 `scripts/patch_triton_cuda13.sh`。
- **GB300（sm_103）**：Triton 3.3.1 不支持，`torch.compile` 会失败，用 eager 或 TensorRT。
- **embodiment tag 必须与数据集匹配**：pretrain tag 只用于基础模型零样本；finetuned tag（如 `LIBERO_PANDA`）配错数据集会报错。
- **`--execution-horizon` 不是模型预测长度**：它是每次推理后实际执行多少步，必须 ≤ checkpoint 的 `action_horizon`（基础模型 40），旧参数名 `--action-horizon` 已废弃仅兼容。
- **LIBERO 等嵌套 checkpoint 不能直接传 HF id**：需要先 `hf download --include ...` 到本地子目录再传 `--model-path`。
- **结果方差**：README 说非确定性图像增强会带来 5–6% 的运行间差异。
- **`state_dropout_prob` 要按任务调**：LIBERO 10-Long 用 0.2、SimplerEnv Bridge 0.8、Fractal 0.5；本体状态很关键时调低。
- **新训练建议开 strict padding mask**：旧 checkpoint 为了兼容默认关，但 padding 会让同批 prompt 长度影响动作（约 2% 动作幅度）。
- **ZMQ 5555 端口冲突**：`Address already in use` 时换 `--port`。
- **微调时间参考（batch 1）**：H100 115.5 ms/step，L40 190.5 ms/step，RTX PRO 6000 119.3 ms/step；最大本地 batch 分别为 409 / 213 / 502。

## 值得借鉴的实现

- **Embodiment tag + modality config + modality.json 三件套**：用枚举标签选中一套"数据字段 → 状态/动作键 → 归一化方式"配置，模型侧再按 `embodiment_id` 选 MLP。新增机器人不碰模型代码，只加标签和配置，是跨本体工程最清晰的解耦方式。
- **相对 EEF 动作空间统一机器人和人类**：不追求统一的绝对关节空间，而是让不同本体都表达成相对当前位姿的增量，从而能把人类视频直接混进预训练。这是 N1.7 相比 N1.6 最有价值的思路。
- **流匹配 DiT 只需 4 步去噪**：配合冻结 VLM 主干、只训 DiT/投影器/VLLN，训练和推理成本都可控；`DiT`/`AlternateVLDiT` 通过配置切换。
- **策略 API 与部署分离**：`Gr00tPolicy` 统一本机和 ZMQ 服务两种调用形态，`PolicyClient` 让机器人本体和仿真客户端无需 GPU；`ReplayPolicy`（不给 model 给 dataset）可以在没有模型时验证环境接线。
- **分平台部署工程**：`scripts/deployment/` 下按 dgpu/jetson/spark/thor/orin 给出安装脚本、wheel、Dockerfile 和 TensorRT 导出/校验脚本，README 提供每个设备训练和推理的实测数字，方便做部署选型。
- **数据加载优化**：`fast_sharded_dataset` 只解码样本用到的视频帧并边加载边出样本，README 称 8×H100 上 BridgeV2 训练比旧 loader 快约 5 倍；同时保留 `stock` 保持旧采样顺序。
- **工程化细节**：`uv.lock` + 可选依赖、`AGENTS.md`/`CLAUDE.md`、测试目录、`scripts/validate_hf_config_alignment.py`、checkpoint 里落盘 `strict_*_mask` 等配置，说明团队把"可复现、可诊断"做进了代码层。
- **局限**：版本迭代快（N1 → N1.5 → N1.6 → N1.7 约一年四版，接口和包名变动大），强依赖 NVIDIA 生态（CUDA、TensorRT、Jetson），且基础模型依赖 gated HF 仓库；国内网络访问需要提前准备镜像/代理。

## 相关笔记

- 模型：[GR00T N1.7](../models/groot-n17.md)、[GR00T 2](../models/groot2.md)、[π0.5](../models/pi05.md)、[SmolVLA](../models/smolvla.md)
- 公司：[NVIDIA](../companies/nvidia.md)
- 代码：[Isaac Lab](isaac-lab.md)、[LeRobot](lerobot.md)、[openpi](openpi.md)、[OpenVLA-OFT](openvla-oft.md)、[SimplerEnv](simpler-env.md)
- 数据集：[LIBERO](../datasets/libero.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 专题：[动作输出方式](../topics/action-output.md)、[VLA 概述](../topics/vla.md)

## 来源

- [NVIDIA/Isaac-GR00T（main，commit `83485ee`，2026-12-08）](https://github.com/NVIDIA/Isaac-GR00T)
- [README.md](https://github.com/NVIDIA/Isaac-GR00T/blob/main/README.md)、[getting_started/policy.md](https://github.com/NVIDIA/Isaac-GR00T/blob/main/getting_started/policy.md)、[getting_started/finetune_new_embodiment.md](https://github.com/NVIDIA/Isaac-GR00T/blob/main/getting_started/finetune_new_embodiment.md)
- 源码：[gr00t/configs/model/gr00t_n1d7.py](https://github.com/NVIDIA/Isaac-GR00T/blob/main/gr00t/configs/model/gr00t_n1d7.py)、[gr00t/configs/finetune_config.py](https://github.com/NVIDIA/Isaac-GR00T/blob/main/gr00t/configs/finetune_config.py)、[gr00t/model/gr00t_n1d7/gr00t_n1d7.py](https://github.com/NVIDIA/Isaac-GR00T/blob/main/gr00t/model/gr00t_n1d7/gr00t_n1d7.py)、[gr00t/data/embodiment_tags.py](https://github.com/NVIDIA/Isaac-GR00T/blob/main/gr00t/data/embodiment_tags.py)
- [N1.7 模型合集（Hugging Face）](https://huggingface.co/collections/nvidia/gr00t-n17)、[GR00T N1 论文](https://arxiv.org/abs/2503.14734)
- [GR00T-WholeBodyControl（SONIC）](https://github.com/NVlabs/GR00T-WholeBodyControl)
