---
type: paper
title: "DayDreamer: World Models for Physical Robot Learning"
venue: "CoRL 2022"
year: 2022
url: "https://arxiv.org/abs/2206.14176"
tags: [wam, world-model, model-based-rl, dreamer, real-robot, online-learning, quadruped, manipulation]
created: 2026-12-25
updated: 2026-12-25
---

# DayDreamer：把 Dreamer 世界模型直接搬到真实机器人上在线学习

DayDreamer 是 UC Berkeley 的 Philipp Wu*、Alejandro Escontrela*、Danijar Hafner*、Pieter Abbeel、Ken Goldberg 的工作，2022-06-28 放到 arXiv（2206.14176，v1），发表在 CoRL 2022。项目页：[danijar.com/project/daydreamer](https://danijar.com/project/daydreamer/)。代码：[danijar/daydreamer](https://github.com/danijar/daydreamer)。

它的核心实验非常直接：**把 Dreamer（具体是 [DreamerV2](2021-dreamerv2.md) 的世界模型 + 想象中训练 actor-critic）用在 4 个真实机器人上，不做仿真、不用预训练、不用专家数据，直接在真实世界在线 RL 学习**，而且所有实验用**同一套超参数**。论文报告：

- 四足机器人从仰面躺倒状态开始，**1 小时内**从零学会翻身、站起、行走，且不需要人工重置；
- 被推倒/扰动后，能在 **10 分钟内**适应（顶住扰动或迅速翻身站起）；
- 两个机械臂仅从相机图像和稀疏奖励学会抓取放置多个物体，接近人类水平；
- 轮式机器人仅从相机图像学会导航到目标位置，自动解决机器人朝向的歧义。

- 论文：[DayDreamer: World Models for Physical Robot Learning](https://arxiv.org/abs/2206.14176)
- 项目页：[danijar.com/project/daydreamer](https://danijar.com/project/daydreamer/)
- 代码：[danijar/daydreamer](https://github.com/danijar/daydreamer)

本笔记依据论文摘要和项目页写成，我没有运行代码或复现机器人实验。

## 解决什么问题

深度 RL 通常依赖大量试错，真机上不现实；所以很多机器人学习依赖仿真器。但仿真器有 sim-to-real gap、建模不准、行为难以适应真实世界变化。Dreamer 系列在视频游戏上已经展示"学世界模型 + 在想象中规划"能用更少交互学到策略，但**能否用于真实机器人、能否在线学（边交互边学）** 还没有系统验证。

DayDreamer 要回答三个问题：

1. Dreamer 能否在真实机器人上从零开始、在线学习控制策略？
2. 同一套超参数能否通用于不同本体（四足、机械臂、轮式）？
3. 需要多少真实交互数据？

## 方法

### 世界模型 + 想象中训练

- 使用 **DreamerV2** 的骨干：
  - **RSSM 世界模型**：从相机图像、动作、奖励学习离散 latent 状态（先验/后验），预测下一步 latent、重建图像、预测奖励和终止；
  - **Actor-Critic 在 latent 想象中训练**：从 replay buffer 的真实状态出发，用世界模型 rollout 出 imagined 轨迹，用策略梯度和价值回归优化 actor/critic；
  - 不需要环境模型可微、不需要仿真器，模型误差主要靠 latent 预测和想象训练控制。
- 真实机器人上的改动/工程：
  - 相机图像输入（低分辨率），**稀疏奖励**（任务完成给奖励）；
  - **在线学习**：一边与机器人交互收集数据，一边更新世界模型和策略；
  - 没有仿真和预训练，随机初始化策略与世界模型；
  - 同一组超参数跨 4 个机器人平台。

### 4 个机器人平台

1. **四足机器人（Unitree A1）**：
   - 姿态随机或仰面躺倒，无外部重置；
   - 奖励：站起来/行走相关的稀疏奖励；
   - 用 1 小时真实交互学会翻身、站起和行走；
   - 外部扰动（推机器人）测试适应：约 10 分钟内学会抵抗扰动或快速起身。
2. **两个机械臂**：
   - 从相机图像直接学习抓取和放置多个物体；
   - 稀疏奖励；性能接近人类水平（项目页摘要说 approaching human performance）。
3. **轮式机器人**：
   - 只从相机图像学习导航到目标位置；
   - 相机视野下机器人朝向有歧义，Dreamer 在训练中自动学会处理（通过运动产生的视觉变化推断朝向）。

### 关键工程基础设施

- 作者开源了真实世界 Dreamer 的完整基础设施（环境封装、replay buffer、异步/实时训练、视觉编码器），强调"established a strong baseline"，让后续工作可以方便地在真机上跑 Dreamer。
- 同一超参数跨机器人是论文主打的鲁棒性声明。

## 局限

- **任务范围小**：四足翻身/站起/行走、抓取放置、轮式导航，都是相对低维/短时域的任务；没有长程多阶段、接触丰富双手操作、语言指令或移动操作组合任务。
- **奖励函数仍需人工设计**：虽然稀疏，但奖励何时给、给多少是人工设计的；没有解决无奖励/稠密奖励学习。
- **没有语言/多模态**：Dreamer 系列是世界模型 RL，不理解自由语言，不能利用互联网预训练。
- **1 小时学会行走的统计条件**：A1 从仰面躺倒开始、带特定奖励、无人工重置，存在硬件磨损与安全风险（四足机器人可能自伤、电机过热），长时间在线 RL 在真机上的安全边界论文没有系统讨论。
- **模型容量与视觉复杂度有限**：相机图像较低分辨率，场景/物体多样性有限；世界模型在复杂视觉、遮挡、动态环境下的准确度没有验证。
- **和现代 VLA/WAM 的差距**：DayDreamer 是真实机器人上的 model-based RL，在少量机器人任务上证明样本效率，但不是从大规模数据/互联网视频预训练得到的通用策略；和 [GR-1](../models/gr1.md)、[UWM](../models/uwm.md) 等用视频预训练的 WAM 路线不同。
- **复现门槛**：真机四足/双臂/轮式平台 + 异步 RL 基础设施；论文开源了代码，但硬件和时间成本高；没有给出全部任务的成功率数值/置信区间在摘要中（具体表格看论文）。

## 影响和后续

- **Dreamer 系列的真机里程碑**：DayDreamer 连接了 [DreamerV2](2021-dreamerv2.md)（游戏）和后来 [DreamerV3](2023-dreamerv3.md)（Nature、150 任务），证明"世界模型 + 想象规划"可以在真实物理系统上在线学习，不需要仿真器。
- **"同一套超参数跨机器人"**：这是 DayDreamer 最早的卖点，后来 DreamerV3 把它扩大到 150+ 任务；这种"通用鲁棒 RL"思路和今天的通用机器人基础模型（跨本体 VLA）形成呼应，不过 DayDreamer 是从零在线 RL，不依赖大规模离线数据。
- **四足 1 小时学会走**：成为媒体广泛报道的成果（BBC、MIT Tech Review、TechCrunch 等），说明 model-based RL 的样本效率在真实物理系统上有实际吸引力；也激发了后续四足/人形在线学习工作。
- **和 WAM 的关系**：DayDreamer 的"学世界模型 + 在想象中优化动作"与 2025–2026 的 [UWM](../models/uwm.md)、[UVA/UVAM](../models/uvam.md)、[Cosmos Policy](../models/cosmos-policy.md)、[Kairos](../models/kairos.md) 的"想象未来评估动作"有概念相似性；但 Dreamer 的 latent 是 RSSM 离散状态、奖励驱动，现代 WAM 是视频/扩散 latent、动作/视频数据驱动。
- **开源基础设施**：作者专门发论文/博客强调"release our infrastructure for future applications"，后续很多真机 Dreamer 复现基于它。

## 我的分析

- **DayDreamer 是"从零真机 RL"的强证据**：不靠仿真、不靠预训练、不靠示范，仅 1 小时交互学会四足行走，这在 2022 年非常突出；它说明世界模型的样本效率和鲁棒性（Latent imagination + replay）可以迁移到物理世界。
- **和 [DreamerV3](2023-dreamerv3.md) 的关系**：DayDreamer 用 DreamerV2 骨干 + 真机，DreamerV3 用更强的鲁棒性技术扩展到 150 个域并登上 Nature；两者合起来看，世界模型 RL 从"游戏/仿真"走到"真实机器人"再到"通用多域"的路线就完整了。
- **和当前具身智能主流的差异**：DayDreamer 是"每个机器人从零在线学一个任务/一组技能"，而 2025–2026 年的 VLA（[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[Xiaomi-Robotics-1](../models/xiaomi-robotics-1.md)）是"海量离线数据 + 通用策略"。DayDreamer 的代价是每个机器人需要在线试错时间（1 小时四足、机械臂更久），优点是无需大数据/仿真、可适应真实动力学；两者互补。
- **四足 1 小时 / 机械臂接近人类**：机械臂的"接近人类水平"是在特定抓放任务、稀疏奖励、多物体设置下；真机成功率、不同物体泛化、失败率没有在摘要中给出，读论文需要看具体实验表格和视频。
- **局限的现实意义**：DayDreamer 任务没有语言、没有多物体组合推理、没有灵巧手；它证明了世界模型 RL 的可行性，但距离通用机器人还很远。作为历史文献，它的价值是"真机在线 MBRL 的 baseline"和开源基础设施。
- **和 [UniPi](../models/unipi.md)/[GR-1](../models/gr1.md)/[UWM](../models/uwm.md) 对比**：DayDreamer 的"世界模型"是低维 latent 动力学用于 RL；UniPi/GR-1/UWM 的世界模型是视频/图像生成用于策略学习/规划。前者目标是奖励最大化，后者目标是动作/视频预测。两条线在 2026 年有合流趋势（如 [Kairos](../models/kairos.md) 提到 regret/物理代价，[Cosmos 3](../models/cosmos3.md) 统一理解和动作）。

## 相关笔记

- 论文：[DreamerV3](2023-dreamerv3.md)、[DreamerV2](2021-dreamerv2.md)、[PlaNet](2019-planet.md)、[Dreamer](2020-dreamer.md)
- 现代 WAM：[UWM](../models/uwm.md)、[UVAM / UVA](../models/uvam.md)、[Cosmos Policy](../models/cosmos-policy.md)、[Kairos](../models/kairos.md)、[UniPi](../models/unipi.md)、[GR-1](../models/gr1.md)
- 专题：[WAM 概述](../topics/wam.md)、[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)

## 来源

- 论文：[DayDreamer: World Models for Physical Robot Learning](https://arxiv.org/abs/2206.14176)，2022-06-28；CoRL 2022
- 项目页：[danijar.com/project/daydreamer](https://danijar.com/project/daydreamer/)（含机器人演示和媒体报道）
- 代码：[danijar/daydreamer](https://github.com/danijar/daydreamer)
