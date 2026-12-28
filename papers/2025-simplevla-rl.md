---
type: paper
title: "SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning"
venue: "arXiv 2025"
year: 2025
url: "https://arxiv.org/abs/2509.09674"
tags: [vla, rl, grpo, verl, open-source, robotwin, libero]
created: 2026-12-25
updated: 2026-12-28
---

# SimpleVLA-RL：用 GRPO 做 VLA 的在线强化学习

SimpleVLA-RL 是清华大学、上海交大、北大、港大、上海 AI Lab 等单位合作的工作，2025-09-11 放到 arXiv（2509.09674v1）。作者包括 Haozhan Li、Yuxin Zuo、Jiale Yu、Yuhao Zhang 等，通讯作者包括宁丁、周伯文等。代码仓库 [PRIME-RL/SimpleVLA-RL](https://github.com/PRIME-RL/SimpleVLA-RL) 在 2025-05-27 开放，2025-10-01 增加 RoboTwin 2.0 支持。

它把 LLM 上成熟的 GRPO 强化学习搬到 VLA：在监督微调之后，让机器人在仿真环境里自己试错，只用"任务成没成"的 0/1 奖励继续训练。仓库基于 veRL 改造，是 2025 年 VLA + RL 方向少见的完整开源实现。

本笔记依据论文 v1 和代码仓库 commit `7c51662`（2026-01-06）写成。我没有运行过训练。

## 解决什么问题

VLA 的两条主要训练路径都有瓶颈：

- **监督微调（SFT）依赖大量人类遥操作轨迹**，采集贵、规模难扩；而且 SFT 只会模仿演示，遇到分布外场景泛化差，容易过拟合到训练任务。
- **LLM 领域的 RL（GRPO、DAPO 等）已经能显著提升推理能力**，但 VLA 的 rollout 不是生成一段文本就结束：策略每一步都要和环境交互、更新图像和状态，直到任务结束才拿到一个成败标签。中间还涉及多环境并行渲染、长轨迹采样、动作 token 的优势计算。

论文要回答：把 LLM 的在线 RL 配方用到 VLA 上，能不能在少数据、跨任务和真实部署上同时带来提升？需要改哪些地方？

## 方法

整体流程是两阶段：先 SFT 得到一个有基本成功率的策略，再用 SimpleVLA-RL 做在线 RL。

```text
SFT 模型 ──► 并行环境 rollout（采样 G 条轨迹）──► 0/1 结果奖励
                    │                                  │
                    └──── 动态采样过滤全成/全败组 ────► GRPO 更新（去 KL、clip higher）
```

### RL 算法

- **GRPO**：对同一个初始状态采 `G` 条轨迹，用组内归一化算优势 `A_i = (R_i - mean) / std`，不需要价值网络。
- **结果奖励**：轨迹成功记 1，失败记 0，整条轨迹的每个动作 token 共用同一个奖励。论文强调这样不需要设计过程奖励，可扩展、跨任务。
- **去掉 KL 正则**：跟 DAPO 一样不加 KL 惩罚，训练时不需要参考模型，省显存，也避免 KL 限制探索新行为。
- **优势加权裁剪**：`r_{i,t} = π_θ(a|s) / π_old(a|s)`，目标函数是 PPO 风格的裁剪替代目标。

### 三个提升探索的改动

论文消融发现 VLA 的 RL 特别依赖探索，因为示范数据里的动作模式很单一，策略容易收敛到少数几种解法。三个改动都来自 LLM RL 的最新实践：

| 改动 | 具体做法 | 解决什么 |
|---|---|---|
| 动态采样 | 丢弃组内全成功或全失败的组，重新采样直到 batch 里每组都有成功也有失败 | 组内奖励相同时优势为 0，梯度消失 |
| Clip higher | 裁剪范围从 [0.8, 1.2] 放宽到 [0.8, 1.28] | 上限太紧会压低低概率动作的概率提升，限制探索 |
| 更高采样温度 | rollout 温度从 1.0 提高到 1.6 | 让同一状态下采出更多样化的轨迹 |

### VLA 相关的工程改造

- **交互式 rollout**：和 LLM 一次生成不同，VLA 每个动作块之后都要读新观测，和环境闭环交互直到终止或到最大步数。
- **多环境并行渲染**：仿真环境渲染是采样瓶颈，仓库里做了多环境同步并行渲染和交互。
- **损失和优势计算**：把轨迹级奖励分摊到每个动作 token，按 token 计算 log prob、熵和 GRPO 损失，支持 FSDP 训练。
- **模型适配**：主要基于 OpenVLA-OFT，也支持 OpenVLA。

论文对 OpenVLA-OFT 的改造和官方版有差别，需要注意：

- 只用单视角图像、语言指令和本体状态，不用腕部相机；LIBERO 上甚至不用本体状态。
- 保留并行解码和动作分块，但动作输出改用 LLaMA 输出头的离散 token 加交叉熵；官方版是 MLP 连续动作加 L1 回归。
- 因此不能直接加载官方 checkpoint，他们在相同数据和超参下重新做了 SFT。

## 实验和结论

### 训练配置

- 硬件：8 张 NVIDIA A800 80GB 做全参数训练；README 说也测试过 2 节点 16 卡。
- 学习率 5e-6，训练 batch 64，每状态采样 8 条轨迹，mini-batch 128，clip 下限 0.2、上限 0.28，温度 1.6。
- 动作块数量：LIBERO 8，RoboTwin 1.0/2.0 为 25。
- 最大交互步数：LIBERO 512；RoboTwin 按任务 200、400 或 800。
- rollout 用随机采样，评测用贪心采样，每个基准测 3 次。

### 三个基准的结果

**LIBERO**（每个套件 500 条示范做 SFT，再在 500 个场景上 RL）：

| 方法 | Spatial | Object | Goal | Long | 平均 |
|---|---:|---:|---:|---:|---:|
| π0 | 96.8 | 98.8 | 95.8 | 85.2 | 94.2 |
| UniVLA | 96.5 | 96.8 | 95.6 | 92.0 | 95.2 |
| OpenVLA-OFT（SFT） | 91.6 | 95.3 | 90.6 | 86.5 | 91.0 |
| **OpenVLA-OFT + SimpleVLA-RL** | 99.4 | 99.1 | 99.2 | 98.5 | **99.1** |

平均从 91.0% 提到 99.1%，超过 π0 和 UniVLA；长程套件 LIBERO-Long 相对 SFT 提升 12 个百分点。

**RoboTwin 1.0**（每个任务 50 条示范 SFT，100 个场景 RL）：4 个双臂任务平均从 39.8% 提到 70.4%，提升 30.6 个百分点。

**RoboTwin 2.0**（每个任务 1000 条示范 SFT，1000 个场景 RL，12 个任务按步数分档）：

| 分档 | OpenVLA-OFT | SimpleVLA-RL | 提升 |
|---|---:|---:|---:|
| 短程（100–130 步） | 21.3 | 64.9 | +43.6 |
| 中程（150–230 步） | 47.1 | 72.5 | +25.4 |
| 长程与超长程（280–650 步） | 46.5 | 69.0 | +22.4 |
| **全部 12 任务平均** | 38.3 | **68.8** | +30.5 |

同表对比：π0 平均 49.2，RDT 33.3。RL 版本在所有长度档都超过 SFT 版和基线，超长程的"Blocks Rank Rgb"和"Put Bottles Dustbin"分别再涨 11.1 和 18.7 个百分点。

### 数据稀缺设置

每个 LIBERO 任务只用 1 条示范做 SFT（每个套件 10 条），再做 RL：

- 平均成功率 48.9% → 96.9%。
- LIBERO-Long 从 17.3% → 91.7%。
- 只用 1 条示范加 RL（96.9%）只比 500 条示范加 RL（99.1%）低 2.2 个百分点，也超过 500 条示范纯 SFT 的 91.0%。

### 泛化分析

每个 LIBERO 套件选 9 个任务训练、留 1 到 3 个任务不看：

- SFT 在训练任务涨到 90% 以上的同时，未见任务经常性能下降甚至掉到 0%，表现出灾难性遗忘。
- RL 在训练任务提升时，未见任务同步提升；例如 Spatial 的未见任务 1 从 43.3% 提到 71.8%，Object 的未见任务 2 提升 36.5 个百分点，Goal 的三个未见任务提升 5% 到 15%。

### 真实世界（仿真到现实）

双臂 AgileX Piper 平台，4 个 RoboTwin 2.0 任务，每任务 50 次试验。训练全程只用仿真数据（1000 条仿真示范 SFT + 1000 个仿真场景 RL），没有真实机器人数据：

| 方法 | Stack Bowls | Place Empty Cup | Pick Bottle | Click Bell | 平均 |
|---|---:|---:|---:|---:|---:|
| RDT（SFT） | 60.0 | 4.0 | 10.0 | 20.0 | 23.5 |
| OpenVLA-OFT（SFT） | 38.0 | 2.0 | 0.0 | 30.0 | 17.5 |
| **SimpleVLA-RL** | 70.0 | 10.0 | 14.0 | 60.0 | **38.5** |

平均从 17.5% 到 38.5%，超过 RDT。提升最大的 Stack Bowls 从 38% 到 70%；Pick Bottle 要求一次对准，SFT 为 0，RL 版做到约 14%。

### Pushcut 现象

在 RoboTwin 2.0 的 `move can pot` 和 `place a2b` 任务里，所有示范都是"抓取—移动—放置"。RL 训练后，模型自己发现可以直接把物体推到目标位置，省掉抓取步骤。论文叫它 "pushcut"（推的捷径），类比 DeepSeek-R1 的 "Aha Moment"：稀疏的结果奖励只约束任务成不成，不约束过程，所以模型有空间找到更省事的策略。

### 失败条件

论文在 5 个 RoboTwin 2.0 任务上比较不同初始 SFT 能力：

| 初始 SFT 示范数 | SFT 平均 | SFT + RL 平均 |
|---|---:|---:|
| 0 条 | 0 | 0 |
| 100 条 | 7.3 | 25.4 |
| 1000 条 | 28.2 | 50.4 |

没有任何示范时，base 模型成功率为 0，采不到成功轨迹，只有 0/1 奖励导致组内优势全为 0，RL 完全学不动。初始策略必须有非零成功率，RL 才能起飞。

## 局限

- **需要非零初始成功率**。0 示范 SFT 时 RL 完全无效；示范越少，RL 起点越低，最终上限也低。论文的"一条示范"实验是建立在 OpenVLA-OFT 预训练加一条示范已经有基础成功率的前提上。
- **只在仿真里做 RL**。真实实验是 sim-to-real，没有在真机上做在线 RL；仿真渲染的速度和真实感仍是瓶颈。
- **奖励只有 0/1**。长程任务里只知道最终成没成，不知道哪一步错；对需要多阶段纠错的任务，学习信号稀疏。
- **模型和基准有限**。主要验证 OpenVLA-OFT 和 OpenVLA，基准是 LIBERO 和 RoboTwin；对 π0 这类流匹配 VLA 没有直接实验。
- **改了模型结构**。为了效率把 OpenVLA-OFT 的连续动作头换成离散 token + 交叉熵，和官方实现不可直接互换，结论不能完全套到原版 OpenVLA-OFT。
- **推箱子式捷径不总是可接受**。pushcut 说明结果奖励会找到偏离人类预期的解法；在需要特定操作规范的任务里，可能需要过程约束。

## 开源实现

仓库是 veRL 的 fork，MIT 许可，约 1.1 万行 Python（以 `verl/` 为主）。

### 目录结构

| 路径 | 作用 |
|---|---|
| `verl/trainer/main_ppo.py` | 入口，初始化 Ray，`RobRewardManager` 发奖励 |
| `verl/trainer/ppo/ray_trainer.py` | RL 主循环：数据加载、rollout、优势计算、更新、评测、存 checkpoint |
| `verl/workers/fsdp_workers.py` | FSDP worker，调用 `generate_sequences`、`update_actor` 等 |
| `verl/workers/actor/dp_rob.py` | VLA 的 RL 损失、策略更新、`compute_log_prob`、`compute_entropy` |
| `verl/workers/rollout/rob_rollout.py` | VLA rollout：建环境、多环境并行渲染、生成动作、交互、存视频、收轨迹和 0/1 奖励 |
| `verl/utils/dataset/rob_dataset.py` | LIBERO / RoboTwin 的数据集构造 |
| `verl/utils/vla_utils/{openvla,openvla_oft}/` | 从官方代码搬来的模型实现 |
| `modified_codes/robotwin2/` | RoboTwin 2.0 适配代码 |
| `examples/run_openvla_oft_rl_libero.sh`、`run_openvla_oft_rl_twin2.sh` | 启动脚本 |
| `align.json`、`SETUP.md` | 运行环境配置和安装说明 |

### 怎么跑

1. 按 `SETUP.md` 建 conda 环境，安装仿真环境和基准（LIBERO 或 RoboTwin）。
2. 准备 SFT checkpoint。Hugging Face 集合 `Haozhan72/simplevla-rl` 提供 LIBERO、RoboTwin 2.0 的 OpenVLA-OFT SFT 权重。
3. 在 `align.json` 填 WandB key；在 `examples/run_openvla_oft_rl_twin2.sh` 里改 `EXPERIMENT_NAME`、`SFT_MODEL_PATH`、`CKPT_PATH`、`DATASET_NAME`、`NUM_GPUS`、`NUM_NODES` 等。
4. 启动：

```bash
bash examples/run_openvla_oft_rl_libero.sh
# 或
bash examples/run_openvla_oft_rl_twin2.sh
```

官方测试环境是单节点 8×A800 80GB 或多节点 16×A800 80GB。个人没有这个规模的显卡很难完整复现；可行的路子是在 LIBERO 上减少采样数和步数做小规模验证，或只读 `rob_rollout.py` 和 `dp_rob.py` 理解实现。

### 值得借鉴的实现

- **把交互式 rollout 接进 veRL 的抽象**：把 LLM 的"生成到停止符"换成"循环执行动作块直到成功或超时"，轨迹仍是 token 序列加最终奖励，后面的 GRPO 流程就能复用。
- **动态采样落地**：在 rollout 阶段直接过滤全成/全败组，保证每个训练 batch 的优势非零，这是 critic-free RL 能不能训起来的关键。
- **多环境并行渲染**：VLA RL 的吞吐瓶颈在仿真步进和渲染，把环境并行和模型推理解耦是工程重点。
- **只改该改的地方**：去 KL、clip higher、温度 1.6 都来自 DAPO 等 LLM RL 的经验，仓库把它们做成配置项，方便逐项消融。

## 我的分析

- **VLA 的 RL 和 LLM 的 RL 核心差别在 rollout**。算法本身几乎是现成的 GRPO，真正的工程量在环境并行、动作块和轨迹奖励对齐。想自己做 VLA RL，先读 `rob_rollout.py` 比读 GRPO 公式更有用。
- **"一条示范 + RL"比"堆示范"划算**，但前提是预训练模型已经会一点。这和 [π*0.6](../models/pistar06.md) 的结论一致：RL 能把已有能力磨快磨稳，不能凭空教会新技能。
- **结果奖励是双刃剑**。它让 pushcut 这种捷径被发现，训练也更简单；但在需要遵守操作规范或安全约束的任务里，纯 0/1 奖励可能学出人不想要的解法。
- **泛化实验值得单独看**。SFT 在训练任务上升的同时未见任务掉到 0，说明只报训练分布分数会高估 SFT；RL 在提升训练任务时没丢掉未见任务，是它相对 SFT 最有说服力的优势。
- **可复现性评分**：代码开源、SFT 权重公开、超参写在脚本里，工程可复现性在 VLA RL 工作里算高；门槛是 8 卡 A800 和仿真环境配置。

## 相关笔记

- 代码：[OpenVLA-OFT](../code/openvla-oft.md)（被 RL 的模型）、[OpenVLA](../code/openvla.md)、[LIBERO](../datasets/libero.md)
- 模型：[π0](../models/pi0.md)、[π*0.6](../models/pistar06.md)（另一种 RL 后训练路线，优势条件 + 真机数据）
- 论文：[FAST](2025-fast.md)、[RT-2](2023-rt2.md)、[Diffusion Policy](2023-diffusion-policy.md)
- 专题：[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning](https://arxiv.org/abs/2509.09674)，2025-09-11；[HTML v1](https://arxiv.org/html/2509.09674v1)
- 代码：[PRIME-RL/SimpleVLA-RL](https://github.com/PRIME-RL/SimpleVLA-RL)，commit `7c51662`，2026-01-06，MIT 许可
- 模型权重：[Hugging Face 集合 simplevla-rl](https://huggingface.co/collections/Haozhan72/simplevla-rl-6833311430cd9df52aeb1f86)
