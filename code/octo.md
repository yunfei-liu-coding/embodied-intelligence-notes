---
type: code
repo: "octo-models/octo"
commit: "241fb3514b7c40957a86d869fecb7c7fc353f540"
tags: [code, vla, octo, jax, diffusion, action-chunk, oxe, finetune]
created: 2026-12-25
updated: 2026-12-25
---

# Octo（octo-models/octo）

UC Berkeley RAIL 等机构开源的通才机器人策略（Generalist Robot Policy）代码，基于 JAX/Flax，在约 80 万条 Open X-Embodiment 轨迹上训练。Transformer 主干 + 扩散动作头，支持多相机、语言/目标图像条件、以及面向新观测和新动作空间的模块化微调。

本笔记依据 2026-12-25 的 `main` 分支（commit `241fb35`，2024-07-30，仓库已停止更新）和 README / 源码整理。

- 仓库：<https://github.com/octo-models/octo>
- 项目主页：<https://octo-models.github.io/>
- 权重：<https://huggingface.co/rail-berkeley>（`octo-base-1.5` 93M、`octo-small-1.5` 27M 等）
- 论文：Octo: An Open-Source Generalist Robot Policy（RSS 2024，arXiv:2405.12213）
- 许可证：MIT
- tag：`v0.1.0`、`v1.5`

## 解决什么问题

- **开源通才策略基线**：在 OpenVLA 之前，Octo 是 Open X-Embodiment 上最有代表性的开源多本体策略，OpenVLA 论文直接拿它作为基线（93M 参数）。
- **模块化 Transformer**：不同相机、语言、目标图像、本体状态都抽象成 tokenizer，新本体微调只需替换 tokenizer 和动作头，不必改主干。
- **扩散动作头 + 动作块**：一次预测 4 步连续动作，解决单步回归的多模态动作分布问题。
- **数据管线参考**：OXE 混合数据、重加权、语言指令改写、目标图像 relabeling 的完整实现；OpenVLA 的 RLDS 数据管线（`prismatic/vla/datasets/rlds/`）和本仓库的 `octo/data/` 高度相似。

## 目录结构和核心模块

```text
octo/
├── octo/
│   ├── data/
│   │   ├── dataset.py                 # 单数据集/交错混合数据集、增强
│   │   ├── obs_transforms.py、traj_transforms.py
│   │   ├── oxe/                       # oxe_dataset_configs、oxe_dataset_mixes、standardization_transforms
│   │   └── utils/                     # data_utils、goal_relabeling、task_augmentation、text_processing
│   ├── model/
│   │   ├── octo_model.py              # OctoModel：load_pretrained、create_tasks、sample_actions、save
│   │   ├── octo_module.py             # OctoTransformer：token 组装、BlockTransformer、readout
│   │   └── components/
│   │       ├── tokenizers.py          # ImageTokenizer、LanguageTokenizer
│   │       ├── block_transformer.py   # AttentionRule、timestep/task/readout 注意力掩码
│   │       ├── vit_encoders.py        # SmallStem16 等视觉编码器
│   │       ├── action_heads.py        # ContinuousActionHead、DiscreteActionHead、DiffusionActionHead
│   │       ├── diffusion.py           # 余弦噪声表、MLP 去噪网络
│   │       ├── film_conditioning_layer.py
│   │       └── transformer.py、unet.py
│   └── utils/                         # train_utils、train_callbacks、gym_wrappers、spec、visualization_lib
├── scripts/
│   ├── train.py、finetune.py
│   └── configs/                       # config.py、octo_pretrain_config.py、finetune_config.py
├── examples/                          # 6 个示例：推理、微调、rollout、真机 WidowX、dataloader notebook
└── tests/debug_dataset/               # 内置 Bridge debug 数据，用于冒烟测试
```

核心模块：

| 模块 | 作用 |
|---|---|
| `octo_model.py` | `OctoModel.load_pretrained("hf://rail-berkeley/octo-base-1.5")`，`get_pretty_spec()` 查看输入输出约定，`sample_actions(obs, task, rng)` 生成动作 |
| `octo_module.py` | 把每个时间步的观测 token、任务 token、readout token 拼起来；任务 token 可通过 `repeat_task_tokens` 在每个时间步重复以做跨模态注意力 |
| `block_transformer.py` | 定义注意力规则：任务之间互看；时间步内观测互看；只允许看当前或过去时间步；不同 readout 之间隔离 |
| `tokenizers.py` | `ImageTokenizer` 把图像经 SmallStem16（带 FiLM 语言调制）编码成 token 并加位置编码；`LanguageTokenizer` 用冻结的 T5-base 编码指令 |
| `action_heads.py` | 连续（MSE/L1）、离散（每维一个 token，256 bins）和 **DiffusionActionHead**（默认，20 步余弦调度，MLP 去噪）几种动作头 |
| `data/oxe/` | 数据集注册、`oxe_magic_soup` 混合配方、各数据集到统一的 7 维动作/状态空间的标准化 |

## 数据流

### 训练与推理

```text
观测字典（每个时间步）：
  image_primary 256×256、image_wrist 128×128、proprio、language_instruction / goal image
  + timestep_pad_mask（哪些历史步有效）、pad_mask_dict（哪个字段有效）
        │
        ▼
观测 tokenizer（每个相机一路）+ 任务 tokenizer（语言 T5-base；或目标图像）
        │ 按时间步分组，window_size=2（历史 2 帧）
        ▼
BlockTransformer（块式因果注意力）
  时间步 t：观测 token 互看 → 可看历史 → readout_action token 读取
        │
        ▼
DiffusionActionHead（readout 1 个 token → 条件）
  余弦噪声表 20 步去噪 → 动作块 4 × 7 维
        │
        ▼
sample_actions → 可执行整块 4 步，或只执行第 1 步（receding horizon），或时间集成
```

### 微调

- `examples/02_finetune_new_observation_action.py`：最小示例，新观测键 + 新动作空间。
- `scripts/finetune.py --config.pretrained_path=hf://rail-berkeley/octo-small-1.5`：完整配置。
  - 模式 `--config=finetune_config.py:<mode>,<task>`：`full`、`head_only`、`head_mlp_only` 三种冻结策略；任务 `image_conditioned`、`language_conditioned`、`multimodal`（图像目标与语言混合，`keep_image_prob=0.5`）。
  - 默认 50,000 步、batch 256、余弦学习率峰值 3e-4、warmup 2000、梯度裁剪 1.0、window_size 1。
- 新数据集需要填 `FINETUNING_KWARGS`（图像键、proprio 键、语言键、动作归一化方式及 `action_normalization_mask`、`standardize_fn`）。

### 预训练

- 数据：Open X-Embodiment 的 `oxe_magic_soup` 混合，预处理后约 1.2 TB（需 `rlds_dataset_mod` 下载转换）。
- 配置：`window_size=2`、`action_horizon=4`、主相机 256×256、腕部相机 128×128、batch 512、300,000 步；语言增强用 GPT-3.5 改写（`delete_and_rephrase`，改写概率 0.5）；T5 文本编码器冻结。
- 算力：TPUv4-128 pod，Octo-S 约 8 小时，Octo-B 约 14 小时。

## 怎么跑起来

### 环境（旧版本依赖）

```bash
conda create -n octo python=3.10 && conda activate octo
pip install -e .
pip install -r requirements.txt
# GPU：JAX 0.4.20 + CUDA 11
pip install --upgrade "jax[cuda11_pip]==0.4.20" -f https://storage.googleapis.com/jax-releases/jax_cuda_releases.html
# TPU：jax[tpu]==0.4.20
```

- 依赖 JAX 0.4.20、Flax、Optax、TensorFlow（读 RLDS/TFDS）和 `octo` 自己的 `Spec` 机制；`requirements.txt` 里包含 TF、orbax 等。
- **Apple Silicon 没法直接跑**：没有受支持的 CUDA JAX，CPU JAX 能加载小模型但速度很慢；本仓库此前在 M4 Pro 上未运行过 Octo。

### 冒烟测试与微调

```bash
# 在自带 debug 数据集上微调 Octo-Small
python scripts/finetune.py --config.pretrained_path=hf://rail-berkeley/octo-small-1.5 --debug

# 完整微调（图像条件）
python scripts/finetune.py --config.pretrained_path=hf://rail-berkeley/octo-small-1.5 \
  --config=finetune_config.py:full,image_conditioned
```

### 推理

```python
from octo.model.octo_model import OctoModel

model = OctoModel.load_pretrained("hf://rail-berkeley/octo-base-1.5")
print(model.get_pretty_spec())

task = model.create_tasks(texts=["pick up the spoon"])   # 或 create_tasks(goal_images=...)
action = model.sample_actions(observation, task, rng=jax.random.PRNGKey(0))
```

- `observation` 需要带 `timestep_pad_mask` 与 `pad_mask_dict`；`gym_wrappers.HistoryWrapper` 会自动补上。
- `examples/03_eval_finetuned.py` 给仿真 rollout 示例，`examples/04_eval_finetuned_on_robot.py` 给 WidowX 真机示例。

### 踩坑记录

- **仓库已停更**：最后提交 2024-07-30，JAX 版本、依赖和 checkpoint 格式都停留在 2024 年；今天在 CUDA 12/13 或新 PyTorch/TF 环境里跑需要自己降级或改依赖。
- **历史窗口和掩码必须正确**：`window_size=2` 时开头没有上一帧，`timestep_pad_mask` 要有 `False`；某个相机/语言缺失时 `pad_mask_dict` 对应键设为 `False`（键缺失等价于 `False`）。
- **动作归一化**：微调默认对所有维做 `normal` 归一化，但 `action_normalization_mask` 可屏蔽夹爪维（示例里 `[True]*6 + [False]`），避免夹爪被标准化。
- **推理速度**：README 给的是 4090 上 Octo-Base 13 it/s、Octo-Small 17 it/s（一次输出 4 步动作块），远快于原始 OpenVLA 的约 6 Hz 单步。
- **数据和计算资源**：预训练需要约 1.2 TB OXE 预处理数据和 TPU pod，个人复现不现实；实际价值在微调和读代码。
- **`--debug` 是验证环境的最快方式**：直接跑自带 `tests/debug_dataset` 的 Bridge 小样本。

## 值得借鉴的实现

- **Token 即接口（ModuleSpec + tokenizer）**：图像相机、语言、目标图像都写成 tokenizer，主干只认 token 组和注意力规则。新观测/新本体只需加 tokenizer，这是比"改模型代码"更清晰的扩展方式。
- **BlockTransformer 的注意力规则表**：把"谁能看谁"编码成 `AttentionRule`（任务与任务、时间步内、跨时间步因果、readout 隔离），配合 `pretty_print_attention_mask` 可视化，比手工拼 mask 更不容易出错。这套思路后来也被 GR00T 等模型借鉴（交替注意力）。
- **readout token 解耦多任务头**：动作头只读 `readout_action` 对应的一个 token，换动作头（连续/离散/扩散）不影响主干。
- **扩散动作头做成可插拔组件**：`DiffusionActionHead` 与 `MSEActionHead`、`TokenPerDimActionHead` 并列，同一套接口下对比不同动作建模方式，是研究 VLA 动作输出形式（见 [动作输出方式](../topics/action-output.md)）的好实验田。
- **数据增强和任务条件化策略配置化**：`delete_task_conditioning`（按概率丢掉语言/图像条件）、`delete_and_rephrase`（GPT-3.5 改写指令）、`goal_relabeling_strategy="uniform"` 都写在配置里，方便消融。
- **1.5 版本的改进细节**：每个时间步重复任务 token 以增强视觉-语言跨模态注意力；关闭扩散头 dropout；修复注意力 mask 的 off-by-one。这些是读多模态 Transformer 实现时的实用经验。
- **独立 PyTorch dataloader 示例**：`examples/06_pytorch_oxe_dataloader.ipynb` 说明 OXE/RLDS 数据加载可以脱离 JAX 复用到 PyTorch 项目（OpenVLA 后来正是这么做的）。

## 相关笔记

- 代码：[OpenVLA](openvla.md)（把 Octo 作为基线，并沿用 OXE/RLDS 数据管线）、[OpenVLA-OFT](openvla-oft.md)、[Isaac-GR00T](isaac-groot.md)、[LeRobot](lerobot.md)
- 模型：[π0.5](../models/pi05.md)、[SmolVLA](../models/smolvla.md)
- 数据集：[Open X-Embodiment](../datasets/open-x-embodiment.md)、[LIBERO](../datasets/libero.md)
- 专题：[动作输出方式](../topics/action-output.md)、[VLA 概述](../topics/vla.md)
- 论文：[OpenVLA](../papers/2024-openvla.md)

## 来源

- [octo-models/octo（main，commit `241fb35`，2024-07-30）](https://github.com/octo-models/octo)
- [README.md](https://github.com/octo-models/octo/blob/main/README.md)
- 核心源码：[octo/model/octo_module.py](https://github.com/octo-models/octo/blob/main/octo/model/octo_module.py)、[octo/model/components/block_transformer.py](https://github.com/octo-models/octo/blob/main/octo/model/components/block_transformer.py)、[octo/model/components/action_heads.py](https://github.com/octo-models/octo/blob/main/octo/model/components/action_heads.py)、[scripts/configs/octo_pretrain_config.py](https://github.com/octo-models/octo/blob/main/scripts/configs/octo_pretrain_config.py)、[scripts/configs/finetune_config.py](https://github.com/octo-models/octo/blob/main/scripts/configs/finetune_config.py)
- [Octo 论文（RSS 2024，arXiv:2405.12213）](https://arxiv.org/abs/2405.12213)、[项目主页](https://octo-models.github.io/)
- 权重：[rail-berkeley/octo-base-1.5](https://huggingface.co/rail-berkeley/octo-base-1.5)、[rail-berkeley/octo-small-1.5](https://huggingface.co/rail-berkeley/octo-small-1.5)
