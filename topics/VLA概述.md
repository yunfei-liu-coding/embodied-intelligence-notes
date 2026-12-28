---
type: topic
tags: [vla, overview, training, finetune]
created: 2026-12-25
updated: 2026-12-28
---

# VLA（视觉-语言-动作模型）概述

视觉-语言-动作模型（Vision-Language-Action model，VLA）是一类机器人策略模型：输入相机图像和语言指令，直接输出机器人的动作。名称来自 2023 年 Google DeepMind 发布的 RT-2。

本笔记是方向概述，梳理定义、发展脉络、主要设计选择和近期进展。具体模型的论文细节另写单篇笔记。内容主要依据两篇 2026 年的综述和一篇第三方笔记，文末列出来源；数字未逐条核对原始论文。

## 定义

VLA 的做法是：以一个在互联网图文数据上预训练的视觉语言模型（VLM）为起点，用机器人轨迹数据微调，让模型在输出文本之外也能输出动作。

用概率形式表示，VLA 学习的是：

```text
p(a | o, l)
```

其中 `o` 是当前观测，`l` 是语言指令，`a` 是动作。模型只根据当前输入决定动作，不显式预测动作执行后环境会怎样变化。这一点是它和世界动作模型的根本区别，见 [WAM 概述](WAM概述.md)。

## 发展脉络

### 早期：离散 token 路线（2022–2023）

- **RT-1**（2022，Google）：把机器人动作离散成 token，用 Transformer 做序列预测。这一阶段模型不是从 VLM 起步的。
- **RT-2**（2023-07，Google DeepMind）：第一个被称为 VLA 的模型。它把机器人数据、网页数据一起微调一个 VLM，动作被表示为文本 token。官方称模型表现出了语义泛化，例如能理解没见过的指令。缺点是推理慢，每个动作要逐个生成多个 token。

### 扩展：开源和连续动作（2024）

- **OpenVLA**：7B 参数的开源 VLA，基于 Llama 2，采用和 RT-2 类似的离散 token 输出。详见 [OpenVLA 论文笔记](../papers/2024-openvla.md)。
- **Octo**：用扩散模型作为动作头，输出连续动作。
- **TinyVLA**：探索小模型能否胜任 VLA。
- **π0**（2024-10，Physical Intelligence）：用流匹配动作专家输出连续动作块，控制频率 50 Hz。这个结构后来被很多模型采用。

### 主流化：双系统和大规模数据（2025）

- **π0.5**（2025-04）：多来源数据混合训练，演示了在未见过的家庭中完成长时任务。详见 [π0.5](../models/pi05.md)。
- **GR00T N1**（2025-03，NVIDIA）和 **Gemini Robotics**（2025-03，Google DeepMind）：基于自有 VLM 的开放或半开放模型。
- **Helix**（2025，Figure AI）：慢速视觉语言模型加快速动作模块的双系统结构。
- **SmolVLA**（2025，Hugging Face）：0.45B 参数，可以在消费级显卡上微调。详见 [SmolVLA](../models/smolvla.md)。
- **π0.6**（2025-11，Physical Intelligence）：引入真实世界的强化学习后训练，用优势标签告诉模型动作的好坏。

### 分化：训练路线出现分支（2026）

- **π0.7**（2026-04）：用结构化的条件信息描述每条训练轨迹，包括执行质量、速度和失误情况。
- **GR00T N1.7**（2026-07）和 **Xiaomi-Robotics-0** 等：在数据规模和训练配方上继续改进。
- **GEN-0 / GEN-1**（Generalist AI）：用大规模可穿戴设备采集的第一人称数据训练。
- **GR00T 2**（2026-11-09，NVIDIA）：改为基于世界动作模型的结构，见 [英伟达](../companies/英伟达.md)。
- **π1**（2026-12-16，Physical Intelligence）：不再从预训练 VLM 起步，改为以纯语言模型为起点，视觉和动作联合预训练。详见 [π1](../models/pi1.md)。
- **UniVLA、Qwen-VLA** 等通用模型：同时处理操作和导航。

从 RT-2 到能在未见过的家庭中工作的模型，大约用了三年。

## 代表模型一览

下面按开放程度和用途分组。参数量和训练数据以各家公开的资料为准，不同来源的说法不一致时在表后注明。

### 开放权重、可作为微调起点的模型

| 模型 | 时间 | 机构 | 参数量 | 动作输出 | 开放情况 |
|---|---|---|---|---|---|
| Octo | 2023-12（1.5 版 2024-05） | UC Berkeley 等 | 2700 万 / 9300 万 | 扩散动作头 | MIT 许可 |
| OpenVLA | 2024-06 | 斯坦福大学等 | 7B | 离散 token | 权重开放，基于 Llama 2 |
| OpenVLA-OFT | 2025-02 | 同上 | 7B | 连续动作块 | 同上 |
| π0 / π0-FAST | 2024-10 | Physical Intelligence | 约 3.3B（π0-FAST 约 3B） | 流匹配（π0-FAST 用离散 token） | 通过 openpi 开放 |
| π0.5 | 2025-04 | Physical Intelligence | 约 3.3B | 流匹配 | 通过 openpi 开放 |
| GR00T N1 | 2025-03 | NVIDIA | 2B | 流匹配 | 权重开放，非商用许可 |
| GR00T N1.7 | 2026 | NVIDIA | 3B | 流匹配 | 权重开放，允许商用 |
| SmolVLA | 2025-06 | Hugging Face | 4.5 亿 | 流匹配 | Apache 2.0 |
| MolmoAct | 2025-08（2 版 2026-05） | Ai2 | 7B（1 版）/ 5B（2 版） | 流匹配（2 版） | Apache 2.0 |
| X-VLA | — | — | 约 0.9B | — | — |
| VLA-Adapter | 2025 | — | 0.5B（Qwen2.5-0.5B 骨干） | — | — |

几点说明：

- **Octo** 不是从视觉语言模型起步的，它是一个用约 80 万条 Open X-Embodiment 轨迹训练的通用策略，规模较小。
- **OpenVLA** 用 Open X-Embodiment 中约 97 万条轨迹训练，覆盖 22 种机器人。OFT 版本改用连续动作块，并支持并行解码，推理速度明显提高。
- **GR00T N1.7** 的发布时间，两份资料的说法不同，一份记为 2026-04，另一份记为 2026-07。它的训练数据包含 13 个数据集、约 2160 万个数据点，以及 2 万小时人类视频。
- **SmolVLA** 用 LeRobot 社区的 481 个数据集、约 2.3 万条轨迹训练。
- **MolmoAct 2** 已并入 LeRobot。

### 闭源或只通过 API 提供的模型

| 模型 | 时间 | 机构 | 参数量 | 动作输出 |
|---|---|---|---|---|
| RT-2 | 2023-07 | Google DeepMind | 最大 55B | 离散 token |
| Helix | 2025-02（2.5 版 2026-09） | Figure AI | 7B 视觉语言模型 + 8000 万策略网络 | 连续动作 |
| Gemini Robotics | 2025-03（1.5 版 2025-09，2 版 2026-07） | Google DeepMind | 未公开 | 连续动作 |
| π0.6 | 2025-11 | Physical Intelligence | 约 5B | 流匹配 |
| π0.7 | 2026-04 | Physical Intelligence | 5B | 流匹配 |
| GEN-0 / GEN-1 | 2026 | Generalist AI | 未公开 | 未公开 |
| Xiaomi-Robotics-0 | 2026 | 小米 | 未公开 | 未公开 |
| DM0 | — | Dexmal · 阶跃星辰 | 约 2B | 未公开 |
| π1 | 2026-12 | Physical Intelligence | 主干 8B | 流匹配 |

几点说明：

- **Helix** 采用双系统结构：视觉语言模型以较低频率运行，把结果交给高速的动作模块。
- **π0.6 及之后的模型**没有再开放权重，只能通过 Physical Intelligence 的 API 使用。
- **GEN-0 / GEN-1** 用大规模可穿戴设备采集的第一人称数据训练。
- **π1** 不属于“预训练视觉语言模型 + 微调”的做法，放在这里便于对比，详见 [π1](../models/pi1.md)。

### 学术界的中小规模模型

2025 年出现了大量论文模型。下表按参数量列出其中一部分，这些数字来自 VLA-Adapter 模型卡的对比表。

| 参数量 | 模型 |
|---|---|
| 约 8.5B | Large-scale FlowVLA、UnifiedVLA |
| 7B | UniVLA、CoT-VLA、WorldVLA、TraceVLA、ThinkAct、VLAS、RoboDual、OpenHelix、ReconVLA、DeeR、RoboFlamingo |
| 4B | 4D-VLA、SpatialVLA |
| 3B | π0-FAST、NORA |
| 1.3B–1.5B | VPP、SuSIE |
| 0.6B 以下 | Seer（0.32B / 0.57B）、VLA-OS（0.5B）、VLA-Adapter（0.5B）、MoDE（0.44B） |

这些模型大多在 LIBERO 或 CALVIN 基准上报告成绩，各自的重点不同，例如推理速度、加入推理步骤、加入世界模型。其中 **WorldVLA**、**VPP** 同时出现在 [WAM 概述](WAM概述.md)中，它们把预测未来画面作为训练目标的一部分。

### 驾驶领域的相邻模型

NVIDIA 的 **Alpamayo**（2025-10，2 Super 版 2026-08）用驾驶轨迹和推理文本训练，参数量 34B，权重以 OpenMDW-1.1 许可开放。它是驾驶模型，不属于操作类的 VLA，列在这里供参考。

## 主要设计选择

一篇 2026 年的综述按模型的“生命周期”把 VLA 的设计分成七个方面。

| 方面 | 常见选择 |
|---|---|
| 输入和记忆 | 相机数量，是否输入机器人状态、深度、触觉，保留多少历史帧 |
| 结构 | 单一网络；慢速 VLM 加快速动作模块的双系统；多个模型组成的分层结构 |
| 动作输出 | 离散 token；扩散模型；流匹配 |
| 中间预测 | 子任务文本、推理过程、未来观测 |
| 预训练数据 | 遥操作机器人数据、人类视频、仿真数据、多机器人数据 |
| 后训练 | 在目标机器人上微调，强化学习 |
| 部署 | 动作块长度、异步推理、模型量化，用于满足实时控制 |

几个关键点：

- **动作表示从离散转向连续**。离散 token 简单，但精度和频率受限；流匹配和扩散输出连续动作块，更适合多自由度机器人和高频控制。离散动作目前多作为辅助训练信号。
- **双系统成为常见做法**。慢速部分负责理解和推理，快速部分负责输出动作。
- **数据配方比模型规模更重要**。多个小于 1B 参数的模型（SmolVLA、X-VLA）在常用基准上超过了参数量更大的模型。

## 近期进展

### 训练数据的变化

机器人数据的规模从数万条轨迹增长到数万小时。同时，三类数据的比重在上升：

- 社区和众包采集的机器人数据。
- 人类第一视角视频。
- 机器人自主运行产生的数据，包括失败的尝试。

### 真实世界的强化学习

π0.6 之后，在真实机器人上做强化学习后训练成为可行的方法。典型做法是给每条轨迹打上质量标签，让模型学会区分好动作和差动作。

### 模型规模分成两组

近期的主流模型多在 3B 到 7B 参数之间；另一组在 1B 以下，目标是能在消费级显卡上运行和微调。

### 评测重点的转移

LIBERO、CALVIN 等仿真基准的分数已接近饱和。有证据显示，基准分数很高的模型在物体位置或相机位置稍有变化后就会失败。因此评测逐渐转向真机、长时任务和新场景。

## 主要问题

- **不建模世界的变化**。VLA 学到的是“当前画面对应什么动作”，对动作后果没有显式表示，在新环境中容易出错。这是世界动作模型要解决的问题。
- **微调动作会损伤视觉语言能力**。有工作报告，微调后模型在视觉语言基准上的分数明显下降。常用的缓解办法是在机器人数据之外同时训练图文数据。
- **基准分数不能可靠地反映真机表现**。各家的真机评测各自为政，没有统一的排行榜。
- **数据规模的表述不统一**。有的论文用轨迹数，有的用小时数，有的不报告，难以横向比较。

## 和其他方向的关系

| 方向 | 和 VLA 的关系 |
|---|---|
| [WAM](WAM概述.md) | 在 VLA 的基础上加入对未来的预测，让模型同时输出动作和未来状态 |
| [RUA](RUA概述.md) | 不训练机器人策略，用冻结的通用大模型通过工具接口控制机器人；VLA 可以作为被调用的技能 |
| [JEPA](JEPA概述.md) | 一种在表示空间做预测的世界模型，可以为策略提供预训练的表征，也可直接用于规划 |

## 延伸阅读

- 综述：[Vision-Language-Action Models: A Life-Cycle Survey of Design, Training and Deployment](https://arxiv.org/abs/2611.18372)（2026-11，43 页，覆盖 2022-12 至 2026-10 的 89 项工作）
- 入门介绍：[Vision-language-action model](https://handwiki.org/wiki/Vision-language-action_model)（HandWiki）
- 第三方笔记：[Vision-Language-Action Models](https://liqing.io/mindflow/Topics/VLA-Survey)（2026-06，覆盖 65 篇论文，数字引用时需回到原文核对）
- 模型对比：[VLA models compared: OpenVLA, π0, GR00T, SmolVLA, and more](https://voxel51.com/blog/vla-models-compared)（2026-11-03，侧重开放模型的微调条件和显存需求）
- 模型对比表：[VLA-Adapter 论文](https://arxiv.org/abs/2509.09372)（模型卡列出了 2024–2025 年约 20 个模型在 LIBERO 和 CALVIN 上的成绩）
- RL 后训练：[SimpleVLA-RL](../papers/2025-simplevla-rl.md)、[π*0.6](../models/pistar06.md)

## 待写的单篇笔记

- [x] [RT-2](../papers/2023-rt2.md)
- [x] [OpenVLA](../papers/2024-openvla.md)
- [x] [π0](../models/pi0.md)、[π0.7](../models/pi07.md)、[π*0.6](../models/pistar06.md)；π0.6 待写
- [x] [GR00T N1.7](../models/groot-n17.md)
- [x] [SmolVLA](../models/smolvla.md)

## 来源

- arXiv:2611.18372，2026-11-13（v3：2026-12-13）
- handwiki.org：Vision-language-action model
- liqing.io：Vision-Language-Action Models，2026-06-17
- Voxel51：[VLA models compared](https://voxel51.com/blog/vla-models-compared)，2026-11-03
- arXiv:2509.09372（VLA-Adapter 论文及其模型卡的对比表）
- ETRI：[VLM/VLA 기반 피지컬 AI 로봇 행동·이동지능 기술 동향](https://ettrends.etri.re.kr/ettrends/223/0905223012/)，2026-12
- 本库已有笔记：[π0.5](../models/pi05.md)、[π1](../models/pi1.md)、[英伟达](../companies/英伟达.md)
