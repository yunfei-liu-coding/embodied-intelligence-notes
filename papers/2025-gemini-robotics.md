---
type: paper
title: "Gemini Robotics: Bringing AI into the Physical World"
venue: "arXiv 2025"
year: 2025
url: "https://arxiv.org/abs/2503.20020"
tags: [vla, gemini, embodied-reasoning, google-deepmind, aloha, dexterity, safety]
created: 2026-12-25
updated: 2026-12-25
---

# Gemini Robotics（含 Gemini Robotics-ER）

Gemini Robotics 是 Google DeepMind 于 2025-03-12 发布的机器人基础模型技术报告（arXiv:2503.20020，作者为 Gemini Robotics Team，团队名单很长，包括 Saminda Abeyruwan、Jean-Baptiste Alayrac、Anthony Brohan、Arunkumar Byravan、Serkan Cabi 等）以及配套博客。它包含两个模型：

- **Gemini Robotics**：基于 Gemini 2.0 的视觉-语言-动作（VLA）模型，在 Gemini 原有的文本、图像、音频、视频输出之外，把**物理动作**作为新的输出模态，直接控制机器人。
- **Gemini Robotics-ER**（Embodied Reasoning）：Gemini 2.0 的具身推理增强版，重点提升空间推理（指代、3D 检测、对应点等），让机器人研究者可以把它接到自己的低层控制器上，做 perception、state estimation、spatial understanding、planning、code generation。

配套博客：[deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/)

本笔记依据论文摘要/技术报告页面和官方博客写成，我没有访问模型 API 或运行实验。

## 为什么重要

Gemini Robotics 代表了 2025 年"大厂用通用多模态基础模型直接做机器人"的一条路线，和 [RT-2](../papers/2023-rt2.md)（Google 之前的 VLA）一脉相承，但有两个明显变化：

1. **规模从"机器人数据微调的 PaLI/PaLM-E"升级为"Gemini 2.0 级多模态基础模型 + 动作输出模态"**；
2. **分成 VLA 和 ER 两个模型**：一个端到端控制，一个做具身推理和代码生成，覆盖不同部署需求。

它和同期 [π0](../models/pi0.md)（Physical Intelligence，开源权重路线）、[Octo](../code/octo.md)/[OpenVLA](../code/openvla.md)（开源）形成对照：DeepMind 走闭源、强通用基础模型、强调 dexterity/interactivity/generality 和安全。

## 模型设计

### Gemini Robotics（VLA）

- **基座**：Gemini 2.0，继承其世界知识、多语言理解、对话式指令理解能力。
- **新输出模态**：物理动作，直接输出机器人可执行的控制。
- **训练数据**：主要用双臂平台 **ALOHA 2** 的数据；论文和博客也展示能控制 Franka 双臂平台；对更复杂的人形平台（Apptronik 的 Apollo），可以专门化训练/适配。
- **三个核心能力**（博客提出的评价轴）：
  - **Generality（通用性）**：处理未见过的任务、新物体、多样指令和新环境，开箱即用；论文报告在一个综合泛化 benchmark 上，平均性能是其他 SOTA VLA 模型的 **2 倍以上**。
  - **Interactivity（交互性）**：理解日常口语和不同语言的指令；持续监测环境变化并调整动作；物体滑落或被人挪动时快速重新规划（steerability）。
  - **Dexterity（灵巧性）**：精细双手操作，如折纸（origami folding）、把零食装进 Ziploc 密封袋等需要精度和多步骤的任务。
- 博客举的能力演示包括：按 "I am left-handed" 或自然语言偏好调整行为、人实时改变指令后重新规划、物体被拿走后的恢复。

### Gemini Robotics-ER（具身推理）

- **定位**：VLM，不是端到端策略；提供机器人 "大脑"，让研究者接自己的低层控制器。
- **能力**： 
  - 指代（pointing）：指出物体和物体部件；
  - 2D 检测/3D 检测：输出 3D 框；
  - 对应点（corresponding points）；
  - 空间推理和 code generation。
- **端到端使用**：ER 可以做完整流程——perception、state estimation、spatial understanding、planning、code generation；在端到端设置下，成功率是 Gemini 2.0 的 **2–3 倍**。
- **代码 + 上下文学习**：当纯代码生成不够时，ER 可以从少量人类演示中做 in-context learning。博客的例子：看到咖啡杯，ER 推断出合适的二指抓把手方式和安全的接近轨迹。
- **可用性**：ER 面向 trusted testers（Agile Robots、Agility Robotics、Boston Dynamics、Enchanted Tools 等）开放；VLA 没有公开发布。

## 安全

DeepMind 在博客里专门讲了分层安全：

- 低层安全：碰撞避免、接触力限制、移动机器人动态稳定，由各本体特定的低层安全控制器保证；Gemini Robotics-ER 可以和这些控制器对接。
- 语义安全：Gemini Robotics-ER 能判断某个动作在当前情境下是否安全，并生成合适响应。
- **Robot Constitution / ASIMOV 数据集**：延续之前的"机器人宪法"（受阿西莫夫三定律启发，用自然语言规则引导机器人行为），发展出自动生成数据驱动 constitution 的框架；发布 **ASIMOV 数据集**（[asimov-benchmark.github.io](https://asimov-benchmark.github.io/)）用于评估机器人动作在真实场景中的安全影响。
- 内部有 Responsible Development and Innovation 团队和 Responsibility and Safety Council 审核。

## 评价和对比

- **泛化**：论文称 Gemini Robotics 在综合泛化 benchmark 上比其他 SOTA VLA **高出一倍以上**；但需要看论文里具体是哪些 VLA 基线、什么任务、什么训练数据。
- **ER 的具身推理**：相比 Gemini 2.0，在 pointing、3D 检测、2D 相关性等上大幅提升；端到端机器人任务成功率 2–3 倍。
- **灵巧性**：折纸、Ziploc 装零食、给零食装袋、整理桌面等真实任务。
- **交互性**：多语言、口语化指令、动态中断和重规划。
- **本体泛化**：ALOHA 2 → Franka 双臂 → Apptronik Apollo（人形）。
- 需要强调：**Gemini Robotics 是闭源模型**，论文没有公开权重、完整数据和训练细节；数字无法被社区独立复现。它主要是"大厂能力展示 + 技术报告"，不是开源基线。

## 局限

从博客、论文和模型性质能看到：

- **不开源**：没有权重、数据、API（只有 ER 对 trusted testers 开放）；学术界无法复现或在它基础上微调。对比 [OpenVLA](../code/openvla.md)、[π0](../models/pi0.md)、[SmolVLA](../models/smolvla.md)、[MolmoAct 2](../models/molmoact2.md) 的开放路线，Gemini Robotics 的定位是产品/研究预览。
- **主要训练本体是 ALOHA 2 双臂**："通用本体"能力是演示性的（Franka 双臂、Apollo 需要专门化），离"一个模型控制所有机器人"还有距离；和博客说的"designed to adapt to different robot types"要区分"zero-shot 通用"和"需要专门化/微调"。
- **端到端 VLA 的推理延迟**：博客强调交互性，但 Gemini 2.0 级别的模型很大，实际控制频率、云端/本地部署、延迟和成本没有公开细节；和 [π0](../models/pi0.md) 的 73 ms、[VLANeXt](../models/vlanext.md) 的轻量模型相比，部署门槛高。
- **安全评测仍不完整**：ASIMOV 是一个 benchmark 尝试，但语义安全、长程任务中的连锁风险、对抗性指令等没有解决；constitution 规则也依赖基座模型遵循，不能替代硬实时安全控制。
- **Generalization benchmark 的"翻倍"缺少独立验证**：闭源模型、自制 benchmark、和不同训练数据量的 VLA 对比，常见于大厂技术报告，读者应把它当作方向性证据而非精确结论。
- **动作输出空间**：技术报告没有公开所有细节（如连续动作头、action chunk 长度、是否流匹配）；不同本体需要不同的动作表示和控制器，统一输出模态的具体实现未公开。
- **ER 和 VLA 的分工**：ER 是 VLM + 代码 + 低层控制器的组合，存在感知-代码-控制接口的误差累积；ER 生成代码在复杂 3D 任务上的可靠性、失败恢复和延迟仍取决于具体实现。

## 我的分析

- **Gemini Robotics 最有意义的不是某个数字，而是"VLA + ER 双模型"的产品形态**：VLA 直接输出动作用于端到端控制；ER 输出空间理解和可执行代码，给已有机器人栈使用。这和 [Code as Policies](../papers/2022-code-as-policies.md)、[VoxPoser](../papers/2023-voxposer.md) 的"LLM 写代码 + 低层控制"以及 [π0.5](../models/pi05.md)/[π0.7](../models/pi07.md) 的分层策略在不同层面呼应：通用大模型同时充当"高层推理器"和"低层策略"。
- **"动作作为新模态"是对 RT-2 思路的延续**：RT-2 把动作写成 tokens 微调 PaLI-X/PaLM-E；Gemini Robotics 在 Gemini 2.0 上增加动作输出模态，规模、数据（ALOHA 2 高质量双臂）和工程都升级了。DeepMind 内部从 RT-1/RT-2/Bridge/ALOHA 到 Gemini Robotics 的路线很连续。
- **和 π0/π0.5 路线的差异**：π0 系列强调开源、高频（73 ms）、多机器人数据、连续 flow matching 动作头；Gemini Robotics 强调通用 Gemini 的语义理解、多语言、交互恢复和灵巧操作，但闭源、黑箱。两者都在证明"预训练大模型 + 机器人数据微调"的 VLA 路线能泛化，但部署形态很不同。
- **安全是这篇的独特内容**：ASIMOV 数据集和分层安全框架说明大厂在考虑 VLA 落地的合规问题；开源社区（除少数如 [SONIC](../models/sonic.md) 的全身控制安全）很少认真处理语义安全。对于将来做产品化的机器人 agent，Gemini Robotics 的 safety 分层值得参考。
- **对开源社区的实质贡献有限**：模型不开放；ER 只对 trusted testers 开放；ASIMOV 数据集是公开的，算是可以复用的部分。真正做研究更多会参考它的能力描述和安全框架，而不是代码。
- **和 2026 年后续**：Gemini Robotics 之后有 Gemini Robotics 1.5/2.0 等更新（不在本笔记范围）；X-Harness 论文里把 "Gemini Robotics ER-1.5" 作为 MolmoER 的对比基线，说明 ER 系列已成为具身推理类模型的一个参考点。

## 相关笔记

- 专题：[VLA 概述](../topics/vla.md)、[RUA 概述](../topics/rua.md)、[动作输出方式](../topics/action-output.md)
- 论文：[RT-2](2023-rt2.md)、[Code as Policies](2022-code-as-policies.md)、[VoxPoser](2023-voxposer.md)
- 模型：[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[π0.6](../models/pistar06.md)、[MolmoAct 2](../models/molmoact2.md)、[SmolVLA](../models/smolvla.md)
- 代码：[OpenVLA](../code/openvla.md)、[OpenVLA-OFT](../code/openvla-oft.md)、[Octo](../code/octo.md)
- 公司：DeepMind（暂无单独公司笔记）

## 来源

- 论文：[Gemini Robotics: Bringing AI into the Physical World](https://arxiv.org/abs/2503.20020)，2025-03-12
- 博客：[Gemini Robotics brings AI into the physical world](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/)，2025-03-12，作者 Carolina Parada
- 安全数据集：[ASIMOV benchmark](https://asimov-benchmark.github.io/)
