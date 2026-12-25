---
type: code
repo: "openvla/openvla"
commit: "c8f03f48af692657d3060c19588038c7220e9af9"
tags: [code, vla, openvla, finetune, lora, rlds, pytorch]
created: 2026-12-25
updated: 2026-12-25
---

# OpenVLA（openvla/openvla）

OpenVLA 官方训练、微调和评测代码，从早期的 **Prismatic VLMs** 多模态预训练仓库派生而来。仓库提供三件事：把 VLM 改造成 VLA 的模型代码（`prismatic/`）、Open X-Embodiment 的 RLDS 数据管线、以及微调/部署/评测脚本（`vla-scripts/`、`experiments/`）。

本笔记依据 2026-12-25 的 `main` 分支（commit `c8f03f4`，2025-03-23，仓库已基本停止更新）和 README / 源码整理。模型结构和论文实验见 [论文笔记](../papers/2024-openvla.md)。

- 仓库：<https://github.com/openvla/openvla>
- 模型：<https://huggingface.co/openvla/openvla-7b>（另有 `openvla-v01-7b`、四个 LIBERO LoRA 检查点）
- 许可证：代码 MIT；权重基于 Llama 2，受 Llama Community License 约束
- 版本：没有 GitHub Release 或 tag，以 `main` commit 为准；`pyproject.toml` 版本号 `0.0.3`

## 解决什么问题

- **提供可复现的开源 VLA 配方**：预训练（`vla-scripts/train.py`）、LoRA 微调（`vla-scripts/finetune.py`）、全量微调、REST 服务（`vla-scripts/deploy.py`）、LIBERO 与 BridgeData V2 评测脚本。
- **把 RLDS/OXE 数据接进 VLA 训练**：内置数据集注册表、标准化（q01/q99）、图像增强、混采权重。
- **轻量推理接口**：模型通过 Hugging Face `AutoModelForVision2Seq` + `trust_remote_code` 加载，`predict_action()` 一步完成分词、生成、反离散化、反归一化。

注意：README 已标注 OFT（`moojink/openvla-oft`）是推荐的微调路线；本仓库更适合作为理解 OpenVLA 结构和复现论文的参考。

## 目录结构和核心模块

```text
openvla/
├── prismatic/                     # 核心库（Prismatic VLMs 遗产）
│   ├── models/
│   │   ├── backbones/vision/      # dinosiglip_vit.py（默认）、siglip、dinov2、clip 等
│   │   ├── backbones/llm/         # llama2.py、mistral.py、phi.py、prompting/
│   │   ├── vlms/prismatic.py      # PrismaticVLM：视觉+投影+LLM 组装
│   │   ├── vlas/openvla.py        # OpenVLA(PrismaticVLM)：predict_action()
│   │   ├── registry.py / materialize.py / load.py
│   ├── vla/
│   │   ├── action_tokenizer.py    # ActionTokenizer：256 bin 离散化
│   │   ├── datasets/rlds/         # OXE 配置、transform、mixture、obs_transforms
│   │   └── datasets/datasets.py
│   ├── preprocessing/             # 数据集下载、TFDS 物化、数据集实现
│   ├── training/strategies/       # FSDP / DDP 训练策略
│   ├── conf/                      # draccus 配置：models.py、datasets.py、vla.py
│   └── extern/hf/                 # 导出到 HF 用的 configuration/modeling/processing_prismatic.py
├── vla-scripts/
│   ├── train.py                   # FSDP 从头训练 / 继续训练
│   ├── finetune.py                # LoRA 或全量微调
│   ├── deploy.py                  # 本地 REST 推理服务（FastAPI + json_numpy）
│   └── extern/                    # convert_openvla_weights_to_hf.py、verify_openvla.py
├── experiments/robot/
│   ├── openvla_utils.py           # 模型/processor 加载、动作反归一化
│   ├── robot_utils.py             # 图像变换、随机种子等
│   ├── libero/                    # run_libero_eval.py、libero_utils.py、数据重生成
│   └── bridge/                    # run_bridgev2_eval.py、widowx_env.py
├── scripts/                       # 原 Prismatic 的 VLM 预训练/生成脚本（基本用不到）
└── pyproject.toml / requirements-min.txt
```

| 模块 | 作用 |
|---|---|
| `prismatic/models/vlas/openvla.py` | `predict_action(image, instruction, unnorm_key)`：构造单轮 prompt，生成 `action_dim` 个 token，查 `norm_stats` 反归一化 |
| `prismatic/vla/action_tokenizer.py` | 把 [-1,1] 动作切成 256 个 bin 中心，映射到词表最后 256 个 token（`vocab_size - discretized_action`），并提供反向解码 |
| `prismatic/models/backbones/vision/dinosiglip_vit.py` | DINOv2 + SigLIP 双塔，在通道维拼接 |
| `prismatic/vla/datasets/rlds/oxe/` | `configs.py` 注册数据集，`transforms.py` 把各数据集动作对齐成 7 维，`mixtures.py` 定义 Open-X Magic Soup 权重 |
| `prismatic/conf/vla.py` | 预定义 `vla_id`（如 `prism-dinosiglip-224px+mx-bridge`）及训练超参 |
| `experiments/robot/openvla_utils.py` | 评测时加载 processor/VLA、按数据集的 q01/q99 做反归一化 |

## 数据流

### 推理

```text
PIL 图像 + 指令
   │
   ├─ Processor（HF 导出版）：resize/crop 到 224 → DINOv2 + SigLIP → 通道拼接 → 投影
   ├─ 指令小写 → "What action should the robot take to {instruction}?" → Llama-2 prompt 模板
   ▼
OpenVLA 前向（Llama 2 7B）
   │  自回归生成 max_new_tokens = action_dim(unnorm_key) 个 token
   ▼
ActionTokenizer.decode_token_ids_to_actions：token id → bin index → bin center ∈ [-1, 1]
   ▼
用 norm_stats[unnorm_key]["action"] 的 q01/q99 反归一化 → 7 维连续动作
```

### 微调数据

```text
OXE 原始数据集（TFDS/RLDS）
   │  RLDSDataset / make_interleaved_dataset + OXE transforms
   │  （动作统一为 7 维、图像 resize 到 224、按 q01/q99 归一化到 [-1,1]）
   ▼
batch（RGB obs + instruction + action）
   │  ActionTokenizer 把动作转成 7 个 token id，拼在 prompt 之后
   ▼
仅对动作 token 位置计算交叉熵 → LoRA 或全量反传
```

- 图像增强：`--image_aug True` 时训练做随机裁剪，评测对应 `--center_crop True`（中心裁 90% 面积）。
- 数据集注册：新数据集需要改 `prismatic/vla/datasets/rlds/oxe/configs.py` 和 `transforms.py`，或者用自定义 PyTorch Dataset 替换 dataloader。
- 评测脚本从 `experiments/robot/<robot>/run_*_eval.py` 进入，加载模型后每步调 `get_action()`，再把动作交给 LIBERO/WidowX 环境。

## 怎么跑起来

### 环境与依赖

- Python 3.10，PyTorch 2.2.0，transformers 4.40.1，tokenizers 0.19.1，timm 0.9.10，flash-attn 2.5.5（仓库显式钉死版本，README 说明是为了绕开后续 transformers/timm 的破坏性改动）。
- 训练数据管线依赖 `tensorflow==2.15.0`、`tensorflow_datasets==4.9.3` 和 `dlimp`（从 `moojink/dlimp_openvla` 安装）。
- 只做推理可以跳过整套环境，直接 `pip install -r requirements-min.txt`，用 HF `AutoProcessor` / `AutoModelForVision2Seq` 加载。

```bash
conda create -n openvla python=3.10 -y && conda activate openvla
# 安装 PyTorch 2.2.0（CUDA 12.4 示例）
pip install -e .
pip install packaging ninja && pip install "flash-attn==2.5.5" --no-build-isolation
```

### 推理（最小示例）

```python
from transformers import AutoModelForVision2Seq, AutoProcessor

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

- 调用 `predict_action`（HF 版）而不是 `generate`：它封装了 prompt 模板、7 个 token 生成和反归一化。
- 必须传 `unnorm_key`，且要和微调数据对应；否则动作尺度不对。
- `deploy.py` 用 FastAPI 把模型包成本地 REST 服务，请求/响应用 `json_numpy` 编码 numpy 数组，客户端只需要 `requests` 和 `json-numpy`，适合机器人本体算力不够时远程推理。

### LoRA 微调（BridgeData V2 示例）

```bash
torchrun --standalone --nnodes 1 --nproc-per-node 1 vla-scripts/finetune.py \
  --vla_path "openvla/openvla-7b" \
  --data_root_dir <数据根目录> --dataset_name bridge_orig \
  --run_root_dir <输出目录> --adapter_tmp_dir <适配器临时目录> \
  --lora_rank 32 --batch_size 16 --grad_accumulation_steps 1 \
  --learning_rate 5e-4 --image_aug True
```

- README 给出的显存参考：batch 16 约 72 GB；降 batch、提梯度累积后最低约 27 GB 可按单卡跑。
- 数据集要以 RLDS 格式放在 `data_root_dir` 下，目录名即 `--dataset_name`（例如 `bridge_orig`）。
- 全量微调用 `vla-scripts/train.py --vla.type prism-dinosiglip-224px+mx-bridge --pretrained_checkpoint ...`，多卡 FSDP。

### LIBERO 评测

```bash
pip install -e ../LIBERO && pip install -r experiments/robot/libero/libero_requirements.txt
python experiments/robot/libero/run_libero_eval.py \
  --model_family openvla \
  --pretrained_checkpoint openvla/openvla-7b-finetuned-libero-spatial \
  --task_suite_name libero_spatial --center_crop True
```

### 踩坑记录

- **版本必须钉死**：transformers/timm/tokenizers 版本一变，Prismatic 的自定义建模代码就可能加载失败；评测结果也依赖 Python 3.10.13 / PyTorch 2.2.0 / flash-attn 2.5.5 / A100 的环境。
- **`--center_crop True` 别忘**：LIBERO 检查点用随机裁剪训练，评测不做中心裁剪会掉点。
- **关掉 `image_aug` 会出现“虚高”动作准确率**：`openvla-7b` 预训练已见过 Bridge v2，`--image_aug False` 时动作 token 准确率接近 100%。
- **频率和数据质量**：README 的排查建议是训练数据尽量在 5–10 Hz、避免停顿/极小动作、覆盖足够多样的初始状态；模型没有动作块，对高频和空闲动作敏感。
- **`scripts/` 是旧 Prismatic 代码**：`scripts/generate.py` 之类不能用 OpenVLA 权重生成自然语言（只训练了动作 token）。
- **模型导出**：训练产物是 Prismatic 风格 checkpoint，需要用 `vla-scripts/extern/convert_openvla_weights_to_hf.py` 转成 HF 格式，`verify_openvla.py` 验证一致性。

## 值得借鉴的实现

- **动作 token 化极其简单**：`ActionTokenizer` 只有几十行——`np.digitize` 分段、查词表末尾 256 个 token、解码时 `clip(index - 1, 0, 254)` 处理边界。想加新离散化方案（如 FAST、bin 数变化）可以直接套这个思路。
- **把数据集统计量存进模型配置**：`norm_stats` 按 `unnorm_key` 存在 checkpoint 配置里，推理时随模型走，避免了“动作归一化参数丢失”的常见工程问题。
- **配置与命令行解耦**：`draccus` dataclass 配置 + `prismatic/conf/vla.py` 注册 `vla_id`，实验变体通过名字切换，训练和导出脚本共享同一套配置。
- **训练/微调/部署/评测各自独立脚本**：`vla-scripts/` 和 `experiments/robot/` 分离，评测脚本同时支持 LIBERO 和 WidowX 真机，把“模型推理封装”集中到 `openvla_utils.py`，换 checkpoint 只改路径。
- **HF 兼容层放在 `prismatic/extern/hf/`**：自己实现 `configuration_prismatic.py` / `modeling_prismatic.py` / `processing_prismatic.py`，让用户无需安装整个训练仓库就能 `trust_remote_code` 推理，是开源模型发布的好习惯。
- **局限**：仓库已停更在 2025-03，没再跟进 transformers 新版本；新项目按 README 指引直接看 OpenVLA-OFT 更合适。

## 相关笔记

- 论文：[OpenVLA](../papers/2024-openvla.md)
- 代码：[OpenVLA-OFT](openvla-oft.md)（同作者的改进微调配方）、[LeRobot](lerobot.md)、[openpi](openpi.md)
- 模型：[π0.5](../models/pi05.md)、[SmolVLA](../models/smolvla.md)
- 数据集：[LIBERO](../datasets/libero.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 专题：[动作输出方式](../topics/action-output.md)、[VLA 概述](../topics/vla.md)

## 来源

- [openvla/openvla 仓库（main，commit `c8f03f4`，2025-03-23）](https://github.com/openvla/openvla)
- [README.md](https://github.com/openvla/openvla/blob/main/README.md)
- [vla-scripts/finetune.py](https://github.com/openvla/openvla/blob/main/vla-scripts/finetune.py)、[prismatic/vla/action_tokenizer.py](https://github.com/openvla/openvla/blob/main/prismatic/vla/action_tokenizer.py)、[prismatic/models/vlas/openvla.py](https://github.com/openvla/openvla/blob/main/prismatic/models/vlas/openvla.py)
- [OpenVLA 模型（Hugging Face）](https://huggingface.co/openvla/openvla-7b)
- [OpenVLA 论文](https://arxiv.org/abs/2406.09246)
