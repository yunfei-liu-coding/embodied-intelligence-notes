---
type: model
title: "GR00T N1: An Open Foundation Model for Generalist Humanoid Robots"
venue: "arXiv 2503.14734"
year: 2025
url: "https://arxiv.org/abs/2503.14734"
tags: [vla, lam, humanoid, nvidia, dual-system, flow-matching, dit, latent-action, foundation-model, open]
created: 2026-12-25
updated: 2026-12-28
---

# GR00T N1：NVIDIA 的开源人形机器人基础模型（双系统 VLA + 数据金字塔）

GR00T N1 是 NVIDIA 的工作（作者按字母序，项目 lead 为 Linxi "Jim" Fan 与 Yuke Zhu，参与包括 Johan Bjorck、Dieter Fox、Jan Kautz、Ajay Mandlekar、Soroush Nasiriany、Scott Reed、Seonghyeon Ye、Yuke Zhu 等），论文标题 *GR00T N1: An Open Foundation Model for Generalist Humanoid Robots*，2025-03-18 放到 arXiv（2503.14734，v2 2025-03-27）。

它是开放权重的人形机器人 VLA 基础模型：**双系统架构**（System 2 = NVIDIA Eagle-2 VLM 理解语言/视觉；System 1 = DiT + flow matching 生成高频动作，端到端联合训练），用**数据金字塔**训练（真实机器人遥操作 + 仿真 + 神经生成轨迹 + 人类第一人称视频），并把无动作标签的视频通过 **VQ-VAE latent action + IDM 伪动作** 纳入训练。公开模型 **GR00T-N1-2B 共 2.2B 参数**（VLM 1.34B），单张 L40 上采样 16 步动作 chunk 只需 **63.9 ms**。

- 论文：[GR00T N1: An Open Foundation Model for Generalist Humanoid Robots](https://arxiv.org/abs/2503.14734)（[HTML v1](https://arxiv.org/html/2503.14734v1)）
- 项目页：[research.nvidia.com/labs/lpr/publication/gr00tn1_2025](https://research.nvidia.com/labs/lpr/publication/gr00tn1_2025/)；[developer.nvidia.com/isaac/gr00t](https://developer.nvidia.com/isaac/gr00t)
- 代码/权重：[NVIDIA/Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T)（N1 在 `n1-release` 分支）——仓库 main 已到 N1.7，见 [代码笔记](../code/isaac-groot.md)

本笔记依据论文 HTML v1、摘要和项目页写成，我没有运行代码或复现实验。

## 解决什么问题

人形机器人要成为通用具身智能平台，需要**机器人基础模型**能：

1. **处理多本体/多任务**：单臂、双臂、人形，语言条件多任务；
2. **吸收异构数据**：真机遥操作（贵、少）、仿真、人类视频（多但无动作标签）；
3. **实时输出连续高频动作**：同时又有强语义理解（VLM）；
4. **数据高效后训练**：新任务/新本体时少量演示就能适应。

## 方法

### 模型架构：双系统 VLA

- **System 2（VLM）**：**NVIDIA Eagle-2 VLM**（1.34B 参数）——图像 + 语言 → 多模态 token（含投影到共享维度的 vision/text tokens）；
- **System 1（DiT 动作模块）**：
  - **Diffusion Transformer** 以 flow-matching 生成动作；
  - 输入：**noised actions + 扩散 timestep + 机器人本体状态编码**（每个本体一个 **MLP 编码器**把不同维度的 state/action 投影到共享维度；Action Encoder 同时编码 timestep 与 noised action）；
  - 通过 **cross-attention** 条件化到 VLM 输出的 image/text tokens 上；
  - **action chunking**：一次生成 `A_t = [a_t, ..., a_{t+H-1}]`，实现里 **H = 16**；推理 63.9 ms/chunk（L40, bf16）；
- 两个系统"tightly coupled and jointly trained end-to-end"——不是冻结 VLM 分开训。

### 训练数据生成：三类数据源 + latent action / 伪动作

论文 Table 1：

| 数据源 | Latent Actions | Neural Trajectories | Simulation Trajectories |
|---|---|---|---|
| Real-Robot Datasets | ✓ | ✓ | ✓ |
| Simulated Robot Datasets | ✓ | ✓ | ✓ |
| Human Video Datasets | ✓ | — | — |

- **Latent Actions**：对无动作视频（人类 egocentric、神经轨迹），训练一个 **VQ-VAE** 从帧对 `(x_t, x_{t+H})` 抽取离散 latent action `z_t`（decoder 用 `z_t` + `x_t` 重建 `x_{t+H}`）——来自 LAPA 式做法（见 [LAPA](lapa.md)）；用于给人类视频和合成视频打「动作标签」；
- **Inverse Dynamics Model（IDM）**：从视频帧对预测伪动作，与 latent action 一起用于给无动作视频标注（模拟器/RoboTwin? 细节见附录 E）；
- **Neural Trajectories**：在 88 小时内部遥操作数据上微调**图像到视频生成模型**（Cosmos 等），用新语言指令 + 初始帧生成 **827 小时**（约 10×）「反事实机器人轨迹」；并用商用 MLLM 检测物体、生成物理可行的「把 {object} 从 {location A} 放到 {location B}」指令组合、过滤/重标注；
- **Simulation Trajectories**：用 **DexMimicGen** 自动生成仿真数据（RoboCasa 等），用于扩展数据金字塔中层。

### 数据金字塔（Table 7 总计）

| 大类 | 帧数 | 时长 | 说明 |
|---|---:|---:|---|
| 真实机器人 | 262.3M | 3,288.8 h | GR-1 Humanoid（88h）、AgiBot-Alpha（1,979.4h，30 视角）、RH20T-Robot 等 |
| 人类第一人称 | 181.3M | 2,517.0 h | Ego4D（2,144.7h）、Ego-Exo4D、Assembly-101、HOI4D、HoloAssist、RH20T-Human、EPIC-KITCHENS |
| 仿真 | 125.5M | 1,742.6 h | GR-1 Simulation Pre-Training |
| 神经生成 | 23.8M | 827.3 h | GR-1 Neural Videos |
| **合计** | **592.9M** | **8,375.7 h** | |

- 金字塔逻辑：底层是海量人类视频/网络数据（提供视觉与行为先验），中层是仿真/神经生成（扩展覆盖、可自动标注），顶层是真机（具身 grounding）；
- 预训练 + 后训练均使用同一个模型、同一套权重——一个新机器人本体只需替换 state/action 编码器（或冻结部分、加新投影）并少量微调。

### 训练细节

- **预训练**：在全部数据金字塔上采混合 batch 端到端训练；
- **后训练**：每个任务用 30/100/300 条演示在 RoboCasa（24 tasks）、DexMimicGen（9 tasks）、GR-1 仿真（24 tasks）以及真机 GR-1 上做 post-training，对比 Scratch / BC Transformer / Diffusion Policy；
- **Post-training with Neural Trajectories**：每个任务 co-train 3k 条神经轨迹（仿真，latent/IDM 动作）或 100 条（真机，IDM 动作），在低数据（10% 演示）下提升成功率；
- 代码/检查点/数据（模型权重、训练数据、仿真 benchmark）通过 GitHub/HuggingFace 发布。

## 实验结果

### 预训练 checkpoint 的直接评测（真机 GR-1）

两个任务，5 个物体 × 3 次 trial：

- **协调双臂**：物体故意放在左手左边，需要先左手抓 → 传给右手 → 放到架子；成功 **76.6%**（11.5/15）；
- **未见物体 + 未见容器**：成功 **73.3%**（11/15）；
- 说明大规模预训练让模型在没做 post-training 的情况下就具备泛化能力。

### 仿真（Table 2，每个任务 100 条演示，平均成功率）

| 方法 | RoboCasa (24) | DexMimicGen (9) | GR-1 (24) | Average |
|---|---:|---:|---:|---:|
| BC Transformer | 26.3% | 53.9% | 16.1% | 26.4% |
| Diffusion Policy | 25.6% | 56.1% | 32.7% | 33.4% |
| **GR00T-N1-2B** | **32.1%** | **66.5%** | **50.0%** | **45.0%** |

- 在 GR-1 任务上比基线高 **17%+**；随演示数（30/100/300）增加，GR00T N1 也一致最好。

### 真机（Table 3，GR-1 人形机器人，平均成功率）

| 方法 | Pick-and-Place | Articulated | Industrial | Coordination | Average |
|---|---:|---:|---:|---:|---:|
| Diffusion Policy (10% data) | 3.0% | 14.3% | 6.7% | 27.5% | 10.2% |
| Diffusion Policy (Full) | 36.0% | 38.6% | 61.0% | 62.5% | 46.4% |
| **GR00T-N1-2B (10% data)** | **35.0%** | **62.0%** | **31.0%** | **50.0%** | **42.6%** |
| **GR00T-N1-2B (Full)** | **82.0%** | **70.9%** | **70.0%** | **82.5%** | **76.8%** |

- Full data 下 GR00T N1 比 Diffusion Policy 高 **30.4%**；10% data 下高 **32.4%**；
- **GR00T-N1-2B 只用 10% 数据（42.6%）就接近 DP 用全量数据（46.4%，只低 3.8%）**——数据效率非常高；
- 8 个真机任务涵盖 Pick-and-Place、Articulated（开抽屉/门/微波炉等）、Industrial、Coordination。

### 神经轨迹 / Latent action 的作用

- **co-train 神经轨迹（3k/任务 仿真、100/任务 真机）在低数据（10%）下提升 RoboCasa、Pick-and-Place、Industrial 等任务的成功率**（Fig. 9）；
- 在仿真里对比 latent action 与 IDM 动作；真机只用 IDM 动作；
- latent action 让无动作视频（Ego4D 等 2.5k 小时人类视频 + 827h 神经视频）进入训练——这是数据金字塔下半部分能规模化的关键之一。

## 局限（§4.6 自述 + 补充）

- **短时程桌面操作**：论文明确说当前 GR00T N1 主要关注 short-horizon tabletop manipulation；长时程 loco-manipulation（全身移动+操作）留作未来，需要硬件、架构、训练语料进步；
- **VLM 空间推理有限**：论文预期更强的视觉-语言 backbone 能提升空间推理、语言理解、适应性——说明当前 Eagle-2 是小 VLM（1.34B），空间/物理推理有限；
- **数据金字塔依赖真机**：顶层 88 小时 GR-1 遥操作 + AgiBot 等需要大量遥操作；神经轨迹（827h）是从 88h 放大 10×，但本质仍是已有数据的反事实变化，不增加新技能；
- **latent action 的语义 gap**：VQ-VAE latent action 来自帧间像素变化，可能包含相机运动/人运动；IDM 伪动作质量也有限；
- **人形硬件/真机实验规模**：真机只在 Fourier GR-1 一种人形、8 个任务、内部遥操作；没有多本体真机对比、没有双臂/灵巧手大规模实验；也没有公开外部复现；
- **性能绝对值有限**：即便全量数据，真机平均 76.8%，GR-1 任务 50%、RoboCasa 32.1% 仍不高，离通用操作有距离；
- **后训练仍需演示**：新任务需要 30–300 条演示（或 10% 数据）；并非零样本；
- **没有世界模型/规划**：GR00T N1 是 VLA 策略，不预测未来视频/状态、不做 planning/rollout；
- **开源内容 vs 完整复现**：权重/数据/仿真 benchmark 公开，但完整训练（8k+ 小时数据、大规模 GPU）复现门槛高；后续 N1.5/N1.7 改进（见 [代码笔记](../code/isaac-groot.md)、[GR00T N1.7](groot-n17.md)）。

## 我的分析

- **GR00T N1 的意义是「开源 + 数据金字塔 + 双系统」三件套的落地**：它把 VLA 的双系统架构（[π0](pi0.md) 的 VLM 慢思考 + flow matching 快速动作专家）用人形场景 + 开放权重的方式实现出来，并系统展示了「真实机器人 + 仿真 + 神经生成 + 人类视频」如何混合训练。双系统本质是把 [RT-2](../papers/2023-rt2.md) 的 VLM 认知与 [Diffusion Policy](../papers/2023-diffusion-policy.md) 的高频连续动作结合——这是 2025 年 VLA 的主流形态。
- **数据金字塔最有价值的部分是「如何把无动作视频变成训练信号」**：用 VQ-VAE latent action（LAPA 式）+ IDM 伪动作，把 Ego4D 2,144h、EPIC-KITCHENS、HOI4D 等人类视频和 827h 神经视频纳入。这和 [LAPA](lapa.md)、[Genie](genie.md)、[DreamDojo](dreamdojo.md) 是同一套思想的多条实现；GR00T N1 特别之处在于它把这些和真机后训练放进一个模型/一套权重里（后训练时仍保留 VLM 的知识）。
- **和 [LAPA](lapa.md) 的关系**：LAPA 是纯 latent-action 预训练 VLA（LWM 7B，5 步微调映射到真实动作）；GR00T N1 把 latent action 作为数据金字塔中一层的标注机制（而非唯一预训练目标），并且用 DiT flow-matching 生成动作，而不是离散动作 token。两者是同一思想的不同工程选择：离散 token（LAPA）vs 连续 flow matching（GR00T）。
- **和 [DreamDojo](dreamdojo.md)/[Cosmos](cosmos.md)/[Mundo](mundo.md) 的关系**：
  - GR00T N1 是 **policy（VLA）**，不做未来生成；它用 Cosmos 等视频生成模型**生成训练数据**（神经轨迹），不是在线世界模型；
  - DreamDojo 是 **world model**，用 Cosmos-Predict2.5 预测未来视频 + 策略评估/规划；
  - Cosmos 是通用视频 WFM 平台；Mundo 是显式物理场景程序。
  - 可以理解为：Cosmos 提供生成先验 → GR00T 用它扩数据/学策略；DreamDojo 用视频世界模型做评测与规划。GR00T N1 代表「VLA 策略路线」，DreamDojo 代表「WAM 世界模型路线」。
- **数据效率的对比**：Table 3 里 GR00T-N1-2B 10% 数据 = 42.6%，DP 全量 = 46.4%；说明**预训练带来的先验让 VLA 在极少数据下接近 DP 全量**。这和 Data Scaling Laws 的「多样性 > 重复」、HPT 的「预训练 trunk」结论一致：预训练 + 微调范式在数据效率上有巨大优势。
- **局限本质**：GR00T N1 仍是「短时程桌面 + 单一 GR-1 本体」；没有长时程移动操作、没有 3D/物理显式表示、没有世界模型/规划。它最大的价值在于**开放生态 + 数据金字塔配方**，后续 N1.5（DiT → flow matching 改进/新本体）、N1.7、[DreamDojo](dreamdojo.md) 等都在这条线上迭代。

## 相关笔记

- LAM：[LAPA](lapa.md)、[Genie](genie.md)、[DreamDojo](dreamdojo.md)
- 代码/模型：[Isaac-GR00T 代码笔记](../code/isaac-groot.md)、[GR00T N1.7](groot-n17.md)、[π0](pi0.md)、[π0.7](pi07.md)、[π*0.6](pistar06.md)、[OpenVLA 代码笔记](../code/openvla.md)、[OpenVLA-OFT 代码笔记](../code/openvla-oft.md)、[Octo 代码笔记](../code/octo.md)
- 世界模型：[Cosmos](cosmos.md)、[Cosmos 3](cosmos3.md)、[Mundo](mundo.md)、[UWM](uwm.md)、[UVAM / UVA](uvam.md)
- 论文：[RT-2](../papers/2023-rt2.md)、[Diffusion Policy](../papers/2023-diffusion-policy.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[HPT](../papers/2024-hpt.md)、[Sonic](sonic.md)
- 数据：[Open X-Embodiment](../datasets/open-x-embodiment.md)、[AgiBot World](../datasets/agibot-world.md)、[DROID](../datasets/droid.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[GR00T N1: An Open Foundation Model for Generalist Humanoid Robots](https://arxiv.org/abs/2503.14734)，v1 2025-03-18，v2 2025-03-27；[HTML v1](https://arxiv.org/html/2503.14734v1)；§2–§4、Table 1/2/3/7
- 项目页/产品页：[NVIDIA GR00T N1](https://research.nvidia.com/labs/lpr/publication/gr00tn1_2025/)、[developer.nvidia.com/isaac/gr00t](https://developer.nvidia.com/isaac/gr00t)
- 代码/权重：[NVIDIA/Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T)（N1 分支 `n1-release`；另有 [代码笔记](../code/isaac-groot.md)）
- 数据出处：2.2B 总参数 / 1.34B VLM、63.9 ms/16 动作 chunk、88h→827h、8,375.7h 总计、Table 2/3 数字、76.6%/73.3% 均摘自论文 HTML v1。
