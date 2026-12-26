---
type: code
repo: https://github.com/dreamzero0/dreamzero
commit: ab790c198fbce33503358efbbd4187ce9a89adf3
tags: [wam, video-model, flow-matching, nvidia, le-robot, training, inference]
created: 2026-12-26
updated: 2026-12-26
---

# DreamZero 代码笔记

DreamZero 是 NVIDIA GEAR Lab 的 WAM（世界动作模型）工作，论文见 [models/dreamzero.md](../models/dreamzero.md)。本篇只记**代码仓库**：目录结构、推理服务、训练链路、接入新本体的步骤，以及读文档时发现的几处不一致。

阅读对象是 `dreamzero0/dreamzero` 的 commit `ab790c198fbce33503358efbbd4187ce9a89adf3`（2026-04-19）。代码 Apache 2.0，权重托管在 Hugging Face 的 `GEAR-Dreams/DreamZero-*`。

**本篇是源码和文档阅读，没有运行模型或训练。** 仓库要求至少 2 块 GPU，且只在 GB200/H100 上测试过；本机不具备条件。

## 解决什么问题

仓库把 DreamZero 的**推理服务、新本体微调、数据转换**放在一起：

- **推理**：`socket_test_optimized_AR.py` 启动多 GPU 的 WebSocket 推理服务，`test_client_AR.py` 做客户端冒烟；策略输出动作块和未来视频，服务端把生成的视频和输入观测落盘便于检查。
- **训练**：基于 Wan2.1-I2V-14B-480P（或 Wan2.2-TI2V-5B）做全量微调或 LoRA；Hydra 管理配置，DeepSpeed ZeRO stage 2 做分布式。
- **新本体接入**：把 LeRobot v2 数据集转成 GEAR 需要的 `meta/` 文件，注册 embodiment tag + modality config + transform，再从 `DreamZero-AgiBot` 检查点做 LoRA 微调（README 称约 30 分钟 play data 可适配新本体）。

和 [LeRobot](../code/lerobot.md) 的关系：DreamZero 的预训练数据发布为 **LeRobot v2.0** 格式（`DreamZero-DROID-Data`，约 131GB），转换脚本只补充 `meta/` 元数据，不改原始 parquet 和视频。

## 目录结构

| 路径 | 作用 |
|---|---|
| `groot/vla/model/dreamzero/` | 模型主体：`base_vla.py`；`backbone/identity.py`；`action_head/wan_flow_matching_action_tf.py`；`modules/` 下的 Wan 视频 DiT、动作块 DiT（`wan_video_dit_action_casual_chunk.py`）、VAE、文本/图像编码器、`flow_match_scheduler.py`、`vram_management.py`；`transform/common.py`、`dreamzero_cotrain.py` |
| `groot/vla/data/` | 数据集与 schema：`dataset/lerobot.py`、`lerobot_sharded.py`、`macro.py`、`metadata.py`、`registry.py`；`schema/embodiment_tags.py`、`schema/lerobot.py`；`transform/state_action.py`、`concat.py`、`video.py`、`language.py`；`conversion/gr1` |
| `groot/vla/configs/` | Hydra 配置：`conf.yaml`；`data/dreamzero/` 下的 `droid_relative.yaml`、`agibot_relative.yaml`、`yam_relative.yaml`、`base_48_wan_fine_aug_relative.yaml`、`droid_relative_wan22.yaml`；`model/dreamzero/vla.yaml`；`action_head/wan_flow_matching_action_tf*.yaml`；`transform/dreamzero_cotrain.yaml`；`deepspeed/zero2.json`、`zero3.json` |
| `scripts/data/` | `convert_lerobot_to_gear.py`（新本体元数据转换）、`convert_droid.py`、`convert_agibot.py`、`download_droid_hf.py` |
| `scripts/train/` | `droid_training_lora.sh`、`droid_training_full_finetune.sh`、`droid_training_full_finetune_wan21.sh`、`droid_training_full_finetune_wan22.sh` |
| `scripts/inference/` | `build_trt_engine.sh`（GB200 的 TensorRT 引擎） |
| 根目录脚本 | `socket_test_optimized_AR.py`（推理服务）、`test_client_AR.py`（客户端） |
| `eval_utils/` | `policy_client.py`、`policy_server.py`、`run_sim_eval.py`（DROID 仿真评测，调用托管 API）、`serve_dreamzero_wan22.py` |
| `docs/` | `DATASET_TO_GEAR_AND_TRAIN.md`（新本体完整步骤）、`DROID_CONVERSION.md`、`WAN22_BACKBONE.md` |

## 环境和权重

| 项目 | 要求/默认 |
|---|---|
| Python | 3.11 |
| PyTorch / CUDA | PyTorch 2.8+，CUDA 12.9+；需要 `flash-attn` |
| GPU | 推理最少 2 块；只在 GB200、H100 上测试；GB200 可选装 Transformer Engine 和 TensorRT 10.13.2.6 |
| 底模 | `Wan-AI/Wan2.1-I2V-14B-480P`（约 28GB）+ `google/umt5-xxl` tokenizer；可用 5B 的 `Wan2.2-TI2V-5B` 替代（见 `docs/WAN22_BACKBONE.md`、`droid_training_wan22.sh`） |
| 检查点 | `GEAR-Dreams/DreamZero-DROID`（14B，推理用）；`GEAR-Dreams/DreamZero-AgiBot`（约 45GB，新本体微调用，默认路径 `./checkpoints/DreamZero-AgiBot`） |
| 预训练数据 | `GEAR-Dreams/DreamZero-DROID-Data`，约 131GB，LeRobot v2.0 |

## 数据链路

### DROID 预训练数据是怎么处理的

README 说明了 `DreamZero-DROID-Data` 相对 DROID 1.0.1 的改动：

- RLDS/TFDS → **LeRobot v2.0**；
- 用 Physical Intelligence 的 idle frame detector（`droid_sample_ranges_v1_0_1.json`）去掉空闲帧；
- 过滤没有语言标注的 episode；
- 只保留成功 episode（reward 非零）；
- 三个相机视角：`exterior_image_1_left`、`exterior_image_2_left`、`wrist_image_left`。

想复现或修改过滤策略，看 `docs/DROID_CONVERSION.md` 和 `scripts/data/convert_droid.py`。DROID 本身见 [datasets/droid.md](../datasets/droid.md)。

### 新本体接入：6 步

见 `docs/DATASET_TO_GEAR_AND_TRAIN.md`，核心是**不改原始数据，只补元数据 + 配置**：

1. **转换数据**：输入 LeRobot v2 数据集（`data/chunk-000/episode_*.parquet`、`videos/chunk-000/<camera>/episode_*.mp4`、`meta/info.json`），运行：
   ```bash
   python scripts/data/convert_lerobot_to_gear.py \
       --dataset-path /path/to/your_dataset \
       --embodiment-tag <EMBODIMENT> \
       --state-keys '{"joint_pos": [0, 6], "gripper_pos": [6, 7]}' \
       --action-keys '{"joint_pos": [0, 6], "gripper_pos": [6, 7]}' \
       --relative-action-keys joint_pos gripper_pos \
       --task-key annotation.task
   ```
   只写 `meta/`：`modality.json`（state/action/video/annotation 的键和切片）、`embodiment.json`、`stats.json`（mean/std/min/max/q01/q99）、`relative_stats_dreamzero.json`（相对动作统计）、`tasks.jsonl`、`episodes.jsonl`。`--state-keys`/`--action-keys` 是“子键名 → `[start, end]`”；省略时自动检测。`--action-horizon` 默认 24。
2. **注册 embodiment tag**：在 `groot/vla/data/schema/embodiment_tags.py` 的枚举和 `scripts/data/convert_lerobot_to_gear.py` 的 `VALID_EMBODIMENT_TAGS` 里加入新 tag。
3. **在 `base_48_wan_fine_aug_relative.yaml` 里加配置**：
   - `modality_config_<EMBODIMENT>`：video `delta_indices` 为 `[0..24]`（25 帧）、state `[0]`、action `[0..23]`（24 步）、language `[0]`；`modality_keys` 必须与 `modality.json` 的键完全一致（前缀 `state.`/`action.`/`video.`/`annotation.`）。
   - `transform_<EMBODIMENT>`：视频 ToTensor/Crop/Resize/ColorJitter/ToNumpy；state/action 先 `StateActionToTensor` 再 `StateActionTransform`（每个键都要写 `normalization_modes`，通常 `q99`）；`ConcatTransform` 指定拼接顺序；最后加 `${model_specific_transform}`。
   - 在文件底部的 `modality_configs`、`transforms`、`metadata_versions`（`'0221'`）、`fps` 四个 map 里注册新本体。
4. **新建数据配置** `groot/vla/configs/data/dreamzero/<EMBODIMENT>_relative.yaml`：`max_state_dim: 64`、`use_global_metadata: false`、`relative_action: true`、`relative_action_per_horizon: false`、`relative_action_keys`（不带前缀的子键名，且必须同时存在于 state 和 action）、`max_chunk_size: 5`、`dataset_shard_sampling_rate: 0.1`，数据集类为 `ShardedLeRobotMixtureDataset.from_mixture_spec`，`video_backend: decord`。
5. **新建训练脚本** `scripts/train/<EMBODIMENT>_training.sh`（模板见文档）：关键参数 `num_frames=33`、`action_horizon=24`、`num_views=3`、`num_frame_per_block=2`、`num_action_per_block=24`、`num_state_per_block=1`、`max_chunk_size=4`、`frame_seqlen=880`、`per_device_train_batch_size=4`、`max_steps=100000`、`pretrained_model_path=./checkpoints/DreamZero-AgiBot`、`++action_head_cfg.config.skip_component_loading=true`、`++action_head_cfg.config.defer_lora_injection=true`。文档特别提醒**对齐 3 个相机视角顺序**，否则迁移效果会受影响。
6. **训练**：`DATA_ROOT=/path/to/your_dataset bash scripts/train/<EMBODIMENT>_training.sh`。

已有本体配置可参考：`oxe_droid`（`droid_relative.yaml`，3 相机 + joint_position/gripper_position）、`agibot`（`agibot_relative.yaml`，3 相机，6 个 state 键/7 个 action 键）、`yam`（`yam_relative.yaml`，top/left/right 三相机，双臂左右 joint_pos/gripper_pos）。

### 训练流程和配置

- 配置系统：Hydra（`groot/vla/experiment/experiment.py`，`data=dreamzero/<name>`、`model=dreamzero/vla`、`model/dreamzero/action_head=wan_flow_matching_action_tf`、`model/dreamzero/transform=dreamzero_cotrain`）。
- 分布式：DeepSpeed ZeRO stage 2（训练脚本里 `training_args.deepspeed="groot/vla/configs/deepspeed/zero2.json"`；仓库也有 zero3 配置）。
- 模型部分：Wan 视频 DiT 作为主干，动作头走 `wan_flow_matching_action_tf`；文本/图像编码器和 VAE 冻结；动作块相关模块在 `wan_video_dit_action_casual_chunk.py`。
- README 给出的默认值：

| 参数 | 默认 | 说明 |
|---|---|---|
| `NUM_GPUS` | 4 | 使用的 GPU 数 |
| `per_device_train_batch_size` | 1 | 每卡 batch |
| `learning_rate` | 1e-5 | 学习率 |
| `max_steps` | 10 | **只是 sanity check**，完整训练要调大 |
| `warmup_ratio` | 0.05 | warmup |
| `weight_decay` | 1e-5 | 权重衰减 |
| `image_resolution_width` / `height` | 320 / 176 | 图像分辨率 |
| `num_frames` | 33 | 视频帧数 |
| `action_horizon` | 24 | 动作预测长度 |
| `save_lora_only` | true | 只保存 LoRA |
| `bf16` | true | 混合精度 |

## 推理链路

### 启动服务

```bash
CUDA_VISIBLE_DEVICES=0,1 python -m torch.distributed.run --standalone --nproc_per_node=2 \
    socket_test_optimized_AR.py --port 5000 --enable-dit-cache --model-path <path/to/checkpoint>
```

- 用 PyTorch distributed 把模型切到多块 GPU；**最少 2 块**。
- 服务端参数：`--port`（默认 8000）、`--model-path`、`--enable-dit-cache`（DiT 缓存，建议开）、`--max-chunk-size`、`--timeout-seconds`（默认 50000）、`--index`（输出目录编号）。
- 首次几次推理需要**数分钟预热**；之后 README 给的参考延迟是 **GB200 约 0.6 s、H100 约 3 s**（均开 DiT 缓存）。
- GB200 还可以通过 `build_trt_engine.sh` 构建 TensorRT 引擎，启动时设置 `LOAD_TRT_ENGINE=<checkpoint>/tensorrt/wan/WanModel_nvfp4.trt` 和 `DYNAMIC_CACHE_SCHEDULE=true` 加速。
- 冒烟：`python test_client_AR.py --port 5000`。
- 输出：生成的视频保存为 MP4 到 `{model_path}/real_world_eval_gen_{date}_{index}/{checkpoint_name}/`；输入观测保存在 `{output_dir}/inputs/{msg_index}_{timestamp}/`。

### 仿真评测

`eval_utils/run_sim_eval.py` 通过 API 调用**托管的** DreamZero-DROID 策略，在 `sim_evals` 环境中评测；需要先填表申请 API 访问权限，下载 `owhan/DROID-sim-environments` 资产。本仓库不提供本地跑完整 DROID 仿真的权重路径。

## 值得借鉴的实现

- **元数据与原始数据分离**：新本体转换只写 `meta/`（`modality.json`、`embodiment.json`、`stats.json`、`relative_stats_dreamzero.json`、`tasks.jsonl`、`episodes.jsonl`），不动 parquet 和 MP4，方便回滚和复用原始数据集。这和 LeRobot v3 的“文件存储 + 元数据索引”是同一思路。
- **本体是配置，不是代码分支**：tag + modality config + transform + stats + fps 五个注册点，把“机器人形态差异”收敛到 YAML；`normalization_modes` 强制每个 state/action 键显式声明，避免隐式默认。
- **相对动作单独做统计**：`relative_stats_dreamzero.json` 存 `action - reference state` 的统计，`relative_action_keys` 只对指定子键生效（这些子键必须同时出现在 state 和 action 中），比“整个动作向量都相对化”更灵活。
- **训练和推理脚本参数集中**：动作时域（`action_horizon=24`）、帧数（`num_frames=33`）、块大小（`num_frame_per_block`/`num_action_per_block`）、相机数（`num_views`）都在脚本/YAML 里显式给出；文档还给了一个关系式：`num_frames = len(video delta_indices) + num_frame_per_block * (blocks - 1)`。
- **推理服务把“生成的未来视频”落盘**：方便检查 WAM 失败是因为视频预测错了还是动作头错了（论文也观察到视频预测错误会传到动作）。
- **DiT 缓存 + TensorRT 的工程分层**：算法侧先上训练/推理优化（DiT cache、异步、真实画面替换），部署侧再用 TensorRT/量化；GB200 专属优化不写死在主路径里。

## 读文档发现的不一致和注意点

- **训练脚本名不一致**：README 写 `bash scripts/train/droid_training.sh`，但仓库里实际是 `droid_training_lora.sh` 和 `droid_training_full_finetune*.sh`；直接照抄 README 会找不到脚本，以仓库 `scripts/train/` 为准。
- **TensorRT 示例命令含硬编码路径**：README 的 GB200 示例里写了 `/mnt/aws-lfs-02/shared/seonghyeony/dreamzero/socket_test_optimized_AR.py` 和端口 8000，是作者环境残留，应替换为本地路径。
- **`max_steps=10` 只是冒烟**：README 和默认配置都是快速 sanity check，完整训练需要改 `max_steps`、`save_steps`、`per_device_train_batch_size` 等。
- **动作块长度口径**：论文部署时动作块是 48 步（30 Hz，1.6 s），仓库训练脚本/文档用 `action_horizon=24`；[models/dreamzero.md](../models/dreamzero.md) 也记录了这一点，原因仓库未说明。
- **相机顺序会影响迁移**：文档明确要求对齐 3 个相机视角顺序；新本体如果只有 1–2 个相机，需要自己改 `num_views` 并确认模型配置兼容。
- **`convert_lerobot_to_gear.py` 默认输入是 LeRobot v2 布局**（`episode_*.parquet/mp4`），不是 LeRobot v3 的 `file-*.parquet/mp4`；如果手头是 v3 数据，要先确认转换脚本是否支持或退回 v2。

## 复现情况

- [ ] 推理服务跑通（需要至少 2 块 GPU，H100/GB200）
- [ ] 训练脚本跑通（14B 全量或 LoRA；本机不具备条件）
- [ ] 新本体接入流程在真实 LeRobot v2 数据上走通

本地未做任何运行；以上判断来自 [README.md](https://github.com/dreamzero0/dreamzero/blob/ab790c198fbce33503358efbbd4187ce9a89adf3/README.md) 和 [docs/DATASET_TO_GEAR_AND_TRAIN.md](https://github.com/dreamzero0/dreamzero/blob/ab790c198fbce33503358efbbd4187ce9a89adf3/docs/DATASET_TO_GEAR_AND_TRAIN.md) 的阅读。

## 相关笔记

- 论文/模型：[DreamZero](../models/dreamzero.md)
- 方向：[WAM 概述](../topics/wam.md)、[世界模型与 WAM 的关系](../topics/world-model-wam.md)、[System 0/1/2](../topics/system-0-1-2.md)
- 数据集：[DROID](../datasets/droid.md)、[AgiBot World](../datasets/agibot-world.md)
- 代码：[LeRobot](../code/lerobot.md)、[LeRobot 深度阅读](../code/lerobot-deep.md)
- 公司：[NVIDIA](../companies/nvidia.md)

## 来源

- 代码：`dreamzero0/dreamzero`，commit `ab790c198fbce33503358efbbd4187ce9a89adf3`（2026-04-19）
- `README.md`、`docs/DATASET_TO_GEAR_AND_TRAIN.md`、`docs/DROID_CONVERSION.md`、`docs/WAN22_BACKBONE.md`
- 仓库文件列表：`groot/vla/model/dreamzero/`、`groot/vla/data/`、`groot/vla/configs/`、`scripts/`、`eval_utils/`、`docs/`
- 论文：[World Action Models are Zero-shot Policies](https://arxiv.org/abs/2602.15922)
- 预训练数据：[GEAR-Dreams/DreamZero-DROID-Data](https://huggingface.co/datasets/GEAR-Dreams/DreamZero-DROID-Data)
