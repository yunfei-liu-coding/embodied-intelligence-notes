---
type: model
title: "Cosmos 3: Omnimodal World Models for Physical AI"
venue: "arXiv 2026"
year: 2026
url: "https://arxiv.org/abs/2606.02800"
tags: [wam, world-model, omnimodal, mixture-of-transformers, nvidia, policy, forward-dynamics, inverse-dynamics]
created: 2026-12-25
updated: 2026-12-28
---

# Cosmos 3：把语言、图像、视频、音频和动作放进一个世界模型

Cosmos 3 是 NVIDIA 在 2026-06-01 发布的全模态世界模型技术报告（arXiv:2606.02800，v4 2026-06-23，作者为 NVIDIA 团队，非常长的作者列表）。

核心思想：用**统一的 mixture-of-transformers 架构**，同时处理和生成 **语言、图像、视频、音频、动作**，把之前分散的几类模型——视觉语言模型（VLM）、视频生成模型、世界模拟器（forward dynamics）、世界动作模型/策略（inverse dynamics、policy）——收进**同一个模型**。论文称它是"Physical AI 的通用骨干"，并开源代码、模型权重、合成数据和 benchmark（OpenMDW-1.1 许可）。

- 论文：[Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800)
- 项目页：[research.nvidia.com/labs/cosmos-lab/cosmos3](https://research.nvidia.com/labs/cosmos-lab/cosmos3/)
- 代码：[nvidia/cosmos](https://github.com/nvidia/cosmos)
- 权重：[HuggingFace nvidia/cosmos3](https://huggingface.co/collections/nvidia/cosmos3)
- 前作：[Cosmos Policy](cosmos-policy.md)（2026-01）、cosmos-predict1（见 future 列表）

本笔记依据论文摘要、HTML v4（架构/模型表/概览表）和项目页写成，我没有运行模型或复现实验。

## 解决什么问题

2026 年上半年，Physical AI 的模型基本是分裂的：

- **VLM/reasoner**：能理解图像视频、做空间和时间推理，但不能生成视频或动作；
- **视频生成模型**：能做 text-to-image、image-to-video，但不懂物理动作、不能控机器人；
- **世界动作模型 / VLA**：学视频和动作的联合分布（如 [Cosmos Policy](cosmos-policy.md)、[Fast-WAM](fast-wam.md)、[LingBot-VA](lingbot-va.md)），但没有统一到理解、生成、模拟、控制全流程；
- **音频生成**：独立模型，和视觉世界模型不互通。

Cosmos 3 的问题是：能不能用**一个共享的世界模型**，通过灵活的输入输出配置和统一 token 空间，把理解（reasoning）、生成（图像/视频/音频）、模拟（forward dynamics）和动作（policy、inverse dynamics）全部覆盖。

## 架构：双塔 Mixture-of-Transformers

### 模态编码与统一 token

- 输入序列长度为语言、视觉、音频、动作各自用 modality-specific encoder 编码到统一表示空间；非语言模态 token 前加可学习的 modality-specific embedding，让共享 transformer 参数和位置编码区分模态。
- 序列分两部分：
  - **AR subsequence（自回归）**：语言 token、ViT 编码的图像/视频 token，负责推理和理解；这些 token 路由到 transformer 解码层里**专用的 reasoner 参数集**。
  - **Diffusion subsequence（扩散）**：VAE 编码的视频/图像 token、音频 token、动作 token，负责生成；这些 token 路由到**独立的 generator 参数集**，但每一层仍通过 joint attention 和 AR token 交互。
- 生成时对 diffusion token 迭代去噪得到干净 token。
- 两个 tower 参数独立，通过 **dual-stream joint attention** 交互：AR subsequence 是因果注意力；DM subsequence 用 **full bidirectional attention**，key/value 是 AR+DM 的并集，所以每个扩散 token 能自由关注文本 prompt、其他条件 token 和扩散 token，保持时空一致性。

### 灵活的任务格式

通过排列 token 序列支持多种任务（所有任务一个格式）：

1. AR tokens 放在 diffusion tokens 前面；
2. 每个模态里，干净的 conditioning token 放在 noisy diffusion token 前面；
3. conditioning 和 diffusion 里 token 按视觉、音频、动作排序。

支持的能力：

- **Reasoning / VLM**：只有 AR subsequence，生成专用扩散参数不激活，像标准 VLM 一样做图文/视频问答、空间定位、时间推理、动作理解。
- **Text-to-Image**：AR 放语言 token，diffusion 放噪声图像 token。
- **Text-to-Video（+Audio）**：同上，替换为视频 token；音频可选追加在视觉 token 后联合生成。
- **Image-to-Video / Video-to-Video（+Audio）**：diffusion 里先放干净 conditioning 图像/视频帧，再放噪声目标视频 token。
- **Robot Policy**：指令 + 视觉上下文 → 动作；项目页展示模型输出带 `<think>` 推理的 2D 末端轨迹或结构化动作。
- **Forward Dynamics**：条件于观测和控制，rollout 未来视频，帮助 agent 预览结果、规划、评估和生成数据。
- **Inverse Dynamics**：看观察到的状态变化，反推解释场景变化的轨迹/控制。
- **Reasoning + Generation**：先推理并生成可执行轨迹，再用结构化意图生成对应的物理交互视频。

### 模型家族

三个尺寸，共享 dual-tower MoT：

| 变体 | LLM 层数 | Hidden | Attn heads | KV heads | Head dim | FFN | 初始化 |
|---|---:|---:|---:|---:|---:|---:|---|
| Cosmos3-Edge | 28 | 2,048 | 16 | 8 | 128 | 9,216 | 稠密 2B transformer，从头训练 |
| Cosmos3-Nano | 36 | 4,096 | 32 | 8 | 128 | 12,288 | Qwen3-VL 8B |
| Cosmos3-Super | 64 | 5,120 | 64 | 8 | 128 | 25,600 | Qwen3-VL 32B |

- **Nano 和 Super 从预训练的 Qwen3-VL 权重初始化**；Edge 是小模型从头训。
- 论文在此基础上后训练出专用变体，例如 **Cosmos3-Super-Text2Image**、**Cosmos3-Super-Image2Video**、**Cosmos3-Nano-Policy**（在 PEAR 论文的 RoboLab-120 对比里出现过，见 [PEAR](../papers/2026-pear.md)）。
- 后训练不改变架构，只需在目标数据上 fine-tune：合成数据生成（text2image、image2video）和机器人策略（policy post-training）。

### 训练策略

- **Reasoner**：大规模视觉语言预训练 → 在机器人、自动驾驶、空间智能等 Physical AI 任务上 SFT，先建立通用能力再逐步专精。
- **Generator**：图像、视频、音频大规模预训练 → 逐步加入动作、控制条件、合成数据。
- 两个通路共享 transformer 和 token 表示，但训练数据不同：reasoner 用配对视觉语言数据，generator 用重建目标的大规模多模态数据（图像/视频/音频/动作）。

## 结果

### 论文概览表（Table 1）

Cosmos 3 内部对比（Super / Nano）以及和专用模型的对比如下（摘自 HTML Table 1，部分列只对拥有该能力的模型有值）：

| 能力 | 指标 | Cosmos3-Super | Cosmos3-Nano | 对比 |
|---|---|---:|---:|---|
| Reasoning 通用 | 分数 | 73.7 | 69.6 | Gemini 3.1 Pro 77.5；Qwen3-VL-32B 72.8；Qwen3-VL-8B 68.9；Gemma-4-31B 69.8 |
| Reasoning 机器人 | 分数 | 57.8 | 55.1 | Gemini 3.1 Pro 58.2；Qwen3-VL-32B 52.6；Qwen3-VL-8B 48.5 |
| Reasoning 智能空间 | 分数 | 62.6 | 61.0 | Gemini 3.1 Pro 58.6；Qwen3-VL-32B 56.1 |
| Reasoning 驾驶 | 分数 | 79.3 | 76.0 | Gemini 3.1 Pro 47.2；Qwen3-VL-32B 40.7 |
| Text2Image | 分数 | 91.36* | 84.61 | Gemini 3 Pro Image 90.85†；Qwen-Image-2512 84.25 |
| Text2Video | 分数 | 80.0 | 79.4 | Veo-3.1 79.1†（同表相关行） |
| Image2Video | 分数 | 82.8 | 82.7 | Veo-3.1 82.6† |
| Audio | 分数 | 7.31 | 7.34 | — |
| Forward Dynamics Robot | 分数 | 26.0* | 25.5* | — |
| Robot Policy | 成功率/分数 | — | **39.7*** | — |

- `*` 表示后训练后的 Cosmos 3 变体；`†` 是闭源模型；灰色单元格是模型不具备的能力。
- 论文宣称：**Reasoning 在 Robotics、Smart Space、Driving 的平均分是 open models 第一**；**Text-to-Image 和 Image-to-Video 是 Artificial Analysis 上最好的开源模型**；**policy 模型在 RoboArena 上排名第一**（截至技术报告写作时）。
- 注意：不同能力/benchmark 的指标含义差异很大（如 FD Robot 分数 26.0，Policy Robot 39.7 是某个成功率或 normalized score），不能跨列直接比较。

### 和其他工作的对照

- 对比 [Cosmos Policy](cosmos-policy.md)（2026-01，基于 Cosmos-Predict2-2B 的隐帧注入策略）：Cosmos 3 是一个更大的统一模型家族，同时覆盖生成、模拟和策略，而不是单一策略模型。
- 在 [PEAR](../papers/2026-pear.md) 论文的 RoboLab-120 对比中，Cosmos3-Nano-Policy 以 36.8% 成功率排在通用策略前列（高于 π0.5 28.0%、DreamZero 25.7%、GR00T N1.6 7.2%，略低于 PEAR 的 37.3%）。
- 作为开源全模态世界模型，它的对比对象还包括 GPT/Gemini 系列闭源 VLM、Veo 视频生成、Qwen-Image 等。

## 局限

从论文和模型性质能看到：

- **各能力不是都领先闭源最佳**。Runtime/通用 reasoning：Super 73.7 低于 Gemini 3.1 Pro 77.5；Robotics reasoning 57.8 略低于 Gemini 3.1 Pro 58.2；Text-to-Image 的 91.36* 低于 Gemini 3 Pro Image 90.85 的表值（或接近，视指标）；论文自己说的是"open models 第一"，不是绝对第一。
- **模型规模大、推理成本高**。Super 基于 Qwen3-VL 32B 双塔（reasoner + generator 两套参数），Nano 8B 双塔；机器人策略需要每步生成和推理，推理延迟、显存、部署成本远高于专用小 VLA（如 [TinyVLA](../papers/2024-tinyvla.md) 14 ms、[π0](pi0.md) 73 ms）。论文没有公开所有后训练变体的推理延迟。
- **统一格式的工程复杂度**：AR + diffusion 双塔、modality embedding、token 排序规则、TPS modulation、双流 joint attention，训练和推理的工程门槛高；复现需要大量计算（项目页/报告没有单列训练算力）。
- **动作空间和机器人支持有限**。项目页展示 2D 轨迹、humanoid/机械臂等，但论文的 Robot Policy 分数只有 Nano-Policy 39.7（指标定义需查报告）；没有展示高精度接触操作、双臂/移动全身任务的完整真机评测；和专用 VLA/扩散策略相比，在单一操作任务上的绝对成功率未必更好。
- **Forward dynamics 的分数解读**。FD Robot 列显示 26.0*/25.5*，低于 Image2Video 的 82 级分数，说明**机器人动作条件视频预测**比普通视频生成难得多；世界模拟器的保真度对接触、力、遮挡仍有限。
- **数据透明度**。虽然发布 curated synthetic datasets 和 eval benchmark，但完整训练数据没有开源（受第三方数据和规模限制）；报告里很多对比来自内部评测或 leaderboard，跨任务的训练协议不同。
- **许可**：OpenMDW-1.1 是 Open Model 许可，不等同于 Apache/MIT；权重和数据使用可能有限制条款，商用前需要阅读。
- **评测争议**：Artificial Analysis、RoboArena 的排名随提交时间变化，技术报告声明的"第一"是当时快照；RoboArena policy 的评测任务、次数和控制频率需要独立复现。

## 我的分析

- **Cosmos 3 是 2026 年"世界模型即基础模型"路线的集大成者**：和 [Xiaomi-Robotics-1](xiaomi-robotics-1.md)（VLA 数据 scaling）、[MolmoAct 2](molmoact2.md)（开放 VLA）、[PEAR](../papers/2026-pear.md)（RL 后训练 agent）分属不同路线；NVIDIA 的答案是"一个 omni-modal 世界模型什么都能做"——理解、生成、模拟、控制都在一个模型里，靠统一 token 空间和 MoT 双塔完成。
- **架构上的核心是"AR 负责想，diffusion 负责生成，但每层 joint attention"**：这解决了"VLM 离散自回归不理解连续视频/动作"和"视频生成模型不会推理"的割裂。和 [VLANeXt](vlanext.md) WAM 变体（Wan2.2 骨干 + 动作专家）比，Cosmos 3 更彻底：用双塔统一所有模态，连理解也放在 AR tower 里，而不是外挂一个 VLM。
- **Forward/Inverse Dynamics 的区分很有价值**：FD 是给观测+控制 rollout 未来视频（世界模拟器），IDM 是从观察变化反推动作（学策略、标注数据、动作恢复）。这和 [UMI](../datasets/umi.md) 的 SLAM 动作恢复、[Cosmos Policy](cosmos-policy.md) 的隐帧注入、人类视频转机器人动作的 LAM 路线（future 里的 LAPO/LAPA）互相呼应；CAI 的统一模型可以同时做"动作→视频"和"视频→动作"。
- **开源权重 + 数据 + benchmark 的诚意**：和 Google Gemini Robotics 闭源形成对比；虽然非 Apache/MIT 但至少可研究、可微调。这会成为 2026 年世界模型/VLA 社区的重要基线；不过 32B 双塔对多数高校仍然太重，Nano/Edge 是更实际的选择。
- **"RoboArena 第一 policy"要谨慎**：policy 能力可能来自后训练变体 Cosmos3-Nano-Policy（39.7 in Table 1）；在 PEAR 的 RoboLab-120 上它是 36.8，相近水平；和任务分布高度相关，不能简单说"通用机器人控制超过专用 VLA"。对操作任务，π0.5、VLANeXt、MolmoAct 2 等可能在自己的数据/benchmark 上更好。
- **值得借鉴的工程点**：modality-specific embedding + 固定 token 排列实现多任务统一输入输出；AR vs diffusion 两套参数共享 attention；DM 用双向注意力看 AR+DM 全序列；条件 token 在 noisy token 之前；后训练不改编架构只换数据，衍生出专用模型。
- **待验证**：机器人任务的真实闭环控制延迟、成功率的统计置信度、不同任务/机器人本体的后训练成本、FD 的物理一致性；以及"一个模型全都能做"是否会在单一能力上被专用模型持续超越（目前 reasoning 已经被 Gemini 3.1 Pro 超过，说明统一模型还不是全面最优）。

## 相关笔记

- 模型：[Cosmos Policy](cosmos-policy.md)、[Fast-WAM](fast-wam.md)、[LingBot-VA](lingbot-va.md)、[DreamZero](dreamzero.md)、[GR00T N1.6](groot-n17.md)、[π0](pi0.md)、[π0.5](pi05.md)、[VLANeXt](vlanext.md)、[Xiaomi-Robotics-1](xiaomi-robotics-1.md)
- 论文：[PEAR](../papers/2026-pear.md)、[Diffusion Policy](../papers/2023-diffusion-policy.md)
- 数据/评测：[RoboCasa](../datasets/robocasa.md)、[RoboTwin 2.0](../datasets/robotwin-2.md)、[LIBERO-Plus](../datasets/libero-plus.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)
- 公司：[NVIDIA](../companies/英伟达.md)

## 来源

- 论文：[Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800)，v1 2026-06-01，v4 2026-06-23；[HTML v4](https://arxiv.org/html/2606.02800v4)
- 项目页：[research.nvidia.com/labs/cosmos-lab/cosmos3](https://research.nvidia.com/labs/cosmos-lab/cosmos3/)（含能力演示与 benchmark 入口）
- 代码：[nvidia/cosmos](https://github.com/nvidia/cosmos)
- 权重/数据：[HuggingFace nvidia/cosmos3](https://huggingface.co/collections/nvidia/cosmos3)
