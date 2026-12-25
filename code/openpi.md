---
type: code
repo: https://github.com/Physical-Intelligence/openpi
commit: 215abfb
tags: [vla, pi0, flow-matching, finetune, serving]
created: 2026-12-25
updated: 2026-12-25
---

# openpi

Physical Intelligence 开源的 VLA 训练和推理代码库，包含 π0、π0-FAST、π0.5 三个模型的预训练权重和微调示例。

本篇内容来自阅读源码和文档（commit `215abfb`，2026-08-25），还没有实际安装和运行。跑通后请补充“复现情况”和“踩过的坑”。

## 解决什么问题

openpi 把“拿预训练 VLA 微调到自己的机器人”这条链路做成了一套约定：

- **数据**：训练数据用 LeRobot 数据集格式；DROID 全量数据用 RLDS 格式，有单独的加载器。
- **模型**：`Pi0Config` 一个类覆盖 π0 和 π0.5（`pi05=True`），`Pi0FASTConfig` 对应 π0-FAST。JAX 和 PyTorch 两套实现。
- **归一化统计量**：状态和动作的均值、方差、分位数单独存成文件，随 checkpoint 一起保存。
- **推理服务**：模型跑在 GPU 机器上，机器人端通过 WebSocket 发观测、收动作。

## 目录结构和核心模块

源码在 `src/openpi/` 下，约 1.25 万行 Python（不含 `third_party`）。

| 模块 | 作用 |
|---|---|
| `training/config.py` | 所有训练配置。`TrainConfig` 是一个 dataclass，`_CONFIGS` 列出全部预定义配置 |
| `models/pi0.py`、`models/pi0_config.py` | π0 / π0.5 的 JAX 实现：注意力掩码、流匹配损失、采样 |
| `models/pi0_fast.py` | π0-FAST：动作经 FAST 分词后自回归预测 |
| `models/gemma.py`、`models/siglip.py`、`models/vit.py` | PaliGemma 主干和 SigLIP 视觉编码器 |
| `models_pytorch/` | PyTorch 实现。`transformers_replace/` 是对 transformers 库几个文件的替换版 |
| `transforms.py` | 数据变换：重排键名、归一化、图像缩放、分词、补齐维度 |
| `policies/` | 每个平台一个文件（`aloha_policy.py`、`droid_policy.py`、`libero_policy.py`），定义该平台的输入输出映射 |
| `policies/policy.py`、`policy_config.py` | `Policy.infer()` 和从 checkpoint 创建策略的 `create_trained_policy()` |
| `training/data_loader.py` | LeRobot 和 RLDS 两种数据加载 |
| `training/optimizer.py`、`sharding.py`、`checkpoints.py`、`weight_loaders.py` | 优化器、FSDP 分片、保存和恢复、加载预训练权重 |
| `serving/websocket_policy_server.py` | WebSocket 推理服务 |
| `scripts/` | `train.py`、`train_pytorch.py`、`serve_policy.py`、`compute_norm_stats.py` |
| `packages/openpi-client/` | 给机器人端用的轻量客户端，不依赖 JAX |
| `examples/` | ALOHA、DROID、LIBERO、UR5 的训练和评估示例 |

## 数据流

### 四层变换

openpi 最值得看的设计是把“原始数据到模型输入”拆成四层变换。训练和推理走同一套变换，这是保证两边输入一致的关键。

| 层 | 定义位置 | 何时执行 | 作用 |
|---|---|---|---|
| `repack_transforms` | 数据配置里 | 只在训练时 | 把数据集的键名改成和推理输入一致的键名 |
| `data_transforms` | `policies/*_policy.py` | 训练和推理 | 平台相关处理：选图、补齐缺失的相机、动作转增量或绝对值 |
| `Normalize` | `transforms.py` | 训练和推理 | 用统计量把状态和动作归一化 |
| `model_transforms` | `ModelTransformFactory` | 训练和推理 | 缩放到 224×224、分词、补齐到模型维度 |

训练时在 `data_loader.transform_dataset()` 里按上表顺序拼接。推理时 `create_trained_policy()` 拼接输入变换，再逆序拼接输出变换：

```text
输入：repack → 注入默认 prompt → data_transforms → Normalize → model_transforms
输出：model_transforms → Unnormalize → data_transforms → repack
```

以 LIBERO 为例，一条样本经过的路径：

1. `RepackTransform` 把 `image` 改名为 `observation/image`。
2. `LiberoInputs` 取出第三视角图和腕部图，右腕图用全零数组补上，并把 `image_mask` 设为 `False`。
3. `Normalize` 归一化 `observation/state` 和 `actions`。
4. `ResizeImages`、`TokenizePrompt`、`PadStatesAndActions` 把状态和动作补到 32 维。

输出的 `LiberoOutputs` 再把动作截回前 7 维。

### 模型输入

变换完成后，字典被转成 `Observation` 对象（`models/model.py`）：

- `images`：三个固定键名 `base_0_rgb`、`left_wrist_0_rgb`、`right_wrist_0_rgb`，224×224 的 float32，取值范围 [-1, 1]。
- `image_masks`：和 `images` 同键名的布尔值，标记哪些图是真实的。
- `state`：已归一化的状态向量，补齐到 `action_dim`。
- `tokenized_prompt` 和 `tokenized_prompt_mask`：分词后的指令。

缺少某个视角时不需要改模型，用零数组占位并把掩码设为 `False` 即可。

### π0 / π0.5 的前向过程

`models/pi0.py` 里的 `Pi0` 类。主干是一个 PaliGemma（gemma_2b）和一个动作专家（gemma_300m），两者放在同一个 Transformer 里，用注意力掩码隔开。

`embed_prefix()` 处理图像和语言 token，`embed_suffix()` 处理状态和带噪动作 token。`make_attn_mask()` 用一个 `ar_mask` 构造注意力掩码，规则是：token 只能关注“块编号”小于等于自己的 token。

| 配置 | π0 | π0.5 |
|---|---|---|
| 状态输入 | 一个连续 token，放在后缀里 | 默认离散化后放进语言 token |
| 时间步注入方式 | 时间嵌入和动作 token 拼接后过 MLP | 用时间嵌入调制动作专家的归一化层（AdaRMS） |
| 语言最大长度 | 48 | 200 |
| 动作块长度 | 50 | 50 |

### 流匹配损失和采样

训练（`compute_loss()`）：

```text
noise     ~ N(0, I)
time     ~ Beta(1.5, 1) * 0.999 + 0.001
x_t      = time * noise + (1 - time) * actions
u_t      = noise - actions
loss     = mean((v_t - u_t)^2)
```

时间步的采样偏向接近 1 的一端，也就是偏向噪声多的一侧。仓库里的约定是 `time=1` 表示纯噪声、`time=0` 表示真实动作，代码注释说明这和 π0 论文的约定相反。

推理（`sample_actions()`）默认 10 步欧拉积分，从噪声积分到动作：

1. 先对前缀做一次前向，得到 KV cache。
2. 每一步只对后缀做前向，读取 KV cache。
3. 返回形状为 `(action_horizon, action_dim)` 的动作块。

### 归一化统计量

`scripts/compute_norm_stats.py` 遍历训练集，为每个键计算均值、标准差和 1%、99% 分位数，保存为 `norm_stats.json`。计算方法是分 5000 个区间的直方图，不需要把数据全部放进内存。

- π0 用均值和标准差做 z-score 归一化；π0-FAST 和 π0.5 用分位数归一化，把 q01 到 q99 映射到 [-1, 1]。
- 保存 checkpoint 时，统计量会被复制到 checkpoint 的 `assets/<asset_id>/` 目录下。推理时默认从 checkpoint 读取，保证和训练时一致。
- 微调时可以复用预训练模型的统计量。`docs/norm_stats.md` 列出了可用的 9 种机器人配置（ALOHA、DROID 版 Franka、UR5e、ARX 等）。前提是机器人的动作空间定义和预训练时一致。

### 训练流程

`scripts/train.py` 的 `main()`：

1. 检查 batch size 能否被设备数整除，建立 `mesh`。
2. `create_data_loader()` 创建数据加载器，并把第一个 batch 的图像记到 Weights & Biases 供检查。
3. `init_train_state()` 创建模型，用 `weight_loader` 加载预训练权重。被冻结的参数转成 bfloat16。
4. `train_step()` 用 `nnx.value_and_grad` 只对 `trainable_filter` 选中的参数求梯度，更新后可选地维护一份 EMA 权重。

LeRobot 数据集通过 `delta_timestamps` 一次取出 `action_horizon` 步动作，组成动作块。`prompt_from_task=True` 时，用数据集的任务描述作为指令。

LoRA 微调的配置方式是给主干指定 `gemma_2b_lora`，再用 `get_freeze_filter()` 冻结 LoRA 以外的参数，同时关闭 EMA。

### 推理服务

`scripts/serve_policy.py` 启动 `WebsocketPolicyServer`，默认监听 8000 端口：

- 连接建立后，服务端先发送策略的元数据（例如 ALOHA 的初始位姿）。
- 之后每一轮：接收观测字典（msgpack 编码）→ `policy.infer()` → 返回动作和耗时统计。
- `GET /healthz` 用于健康检查。

机器人端安装 `openpi-client`，用 `WebsocketClientPolicy` 连接：

```python
from openpi_client import image_tools, websocket_client_policy

client = websocket_client_policy.WebsocketClientPolicy(host="localhost", port=8000)
observation = {
    "observation/image": image_tools.convert_to_uint8(
        image_tools.resize_with_pad(img, 224, 224)
    ),
    "observation/state": state,  # 不需要自己归一化，服务端会处理
    "prompt": task_instruction,
}
action_chunk = client.infer(observation)["actions"]
```

客户端的 `ActionChunkBroker` 把动作块拆成单步返回，队列用完才发起下一次推理。

## 怎么跑起来

### 环境要求

- NVIDIA GPU。官方给出的显存下限：推理 8 GB 以上，LoRA 微调 22.5 GB 以上，全量微调 70 GB 以上。
- 官方只在 Ubuntu 22.04 上测试过。
- Python 3.11 以上。`pyproject.toml` 固定了 `jax[cuda12]==0.5.3`、`torch==2.7.1`、`flax==0.10.2`、`transformers==4.53.2`，LeRobot 固定到某个 git 提交。

```bash
git clone --recurse-submodules https://github.com/Physical-Intelligence/openpi.git
cd openpi
GIT_LFS_SKIP_SMUDGE=1 uv sync
GIT_LFS_SKIP_SMUDGE=1 uv pip install -e .
```

### 可用的 checkpoint

权重存放在 `gs://openpi-assets`，首次使用时自动下载到 `~/.cache/openpi`，可用环境变量 `OPENPI_DATA_HOME` 修改位置。

| 类别 | checkpoint | 用途 |
|---|---|---|
| 基座模型 | `pi0_base`、`pi0_fast_base`、`pi05_base` | 作为微调的起点，在 1 万小时以上的机器人数据上预训练 |
| DROID | `pi0_fast_droid`、`pi0_droid`、`pi05_droid` | 零样本推理或继续微调 |
| ALOHA | `pi0_aloha_towel`、`pi0_aloha_tupperware`、`pi0_aloha_pen_uncap` | 零样本推理 |
| LIBERO | `pi05_libero` | 仿真评估 |

### 微调自己的数据

1. 把数据转成 LeRobot 数据集格式。参考 `examples/libero/convert_libero_data_to_lerobot.py`。
2. 参照 `LiberoInputs` / `LiberoOutputs` 写自己平台的输入输出映射。
3. 参照 `LeRobotLiberoDataConfig` 写数据配置，并在 `_CONFIGS` 里加一个 `TrainConfig`。
4. 计算归一化统计量：

```bash
uv run scripts/compute_norm_stats.py --config-name pi05_libero
```

5. 训练：

```bash
XLA_PYTHON_CLIENT_MEM_FRACTION=0.9 uv run scripts/train.py pi05_libero --exp-name=my_experiment
```

6. 启动推理服务：

```bash
uv run scripts/serve_policy.py policy:checkpoint \
  --policy.config=pi05_libero \
  --policy.dir=checkpoints/pi05_libero/my_experiment/20000
```

### PyTorch 路线

PyTorch 实现和 JAX 实现共用配置和推理接口。区别在于：

- 用 `scripts/train_pytorch.py` 训练，多卡时用 `torchrun`，支持单机多卡和多机。
- 不支持 π0-FAST、混合精度训练、FSDP、LoRA 和 EMA。
- 需要先用 `examples/convert_jax_model_to_pytorch.py` 转换权重。
- 需要用 `src/openpi/models_pytorch/transformers_replace/` 下的文件覆盖已安装的 transformers 库中的对应文件。README 提醒，uv 的硬链接模式会让这次覆盖影响到 uv 缓存。

### 算力参考

`pi05_libero` 配置：batch size 256，学习率 5e-5，warmup 1 万步，共 3 万步。`pi0_fast_full_droid_finetune` 的注释写明：batch size 256、10 万步，在 8 张 H100 上约需 2 天。

### 踩过的坑

（运行后补充）

## 值得借鉴的实现

- **四层变换的划分**：把“改键名”“平台相关处理”“归一化”“模型分词”分开，每层只做一件事。训练和推理共用同一套变换，输出变换按输入变换的逆序排列。
- **统计量跟着 checkpoint 走**：归一化统计量保存在 checkpoint 内部，加载时不再依赖训练配置，避免微调后推理用了别的统计量。
- **用 `ar_mask` 表达注意力结构**：一个布尔序列就能描述双向、前缀语言模型、分块因果等多种注意力方式。π0 和 π0.5 都把动作 token 设为前缀看不到的块：动作 token 能关注图像和语言，反向则不能。
- **推理时复用 KV cache**：流匹配的多步采样中，图像和语言只前向一次。
- **机器人端和模型端分离**：客户端只依赖 `websockets`、`msgpack` 等少量包，机器人软件不需要安装 JAX。
- **以配置为中心**：`TrainConfig` 是纯 dataclass，通过 `tyro` 直接从命令行覆盖任意字段。

## 相关笔记

- 模型：[π0.5](../models/pi05.md)、[π1](../models/pi1.md)、[π0](../models/pi0.md)；π0-FAST 用的分词器见 [FAST 论文笔记](../papers/2025-fast.md)
- 方向概述：[VLA 概述](../topics/vla.md)
- 代码：[LeRobot](lerobot.md)（openpi 用它的数据集格式）
- 数据集：[LIBERO](../datasets/libero.md)、DROID（笔记待写）
- 公司：[Physical Intelligence](../companies/physical-intelligence.md)

## 来源

- 源码和文档：`Physical-Intelligence/openpi`，commit `215abfb`，2026-08-25
- `README.md`、`docs/norm_stats.md`、`docs/remote_inference.md`、`pyproject.toml`
- `src/openpi/training/config.py`、`data_loader.py`、`scripts/train.py`
- `src/openpi/models/pi0.py`、`pi0_config.py`、`model.py`
- `src/openpi/policies/policy.py`、`policy_config.py`、`libero_policy.py`
- `src/openpi/transforms.py`、`src/openpi/shared/normalize.py`
- `scripts/serve_policy.py`、`src/openpi/serving/websocket_policy_server.py`
- `packages/openpi-client/src/openpi_client/`
