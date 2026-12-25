---
type: paper
title: "Planning with Diffusion for Flexible Behavior Synthesis (Diffuser)"
venue: "ICML 2022"
year: 2022
url: "https://arxiv.org/abs/2205.09991"
tags: [diffuser, diffusion-planning, world-model, trajectory-diffusion, model-based-planning, offline-rl]
created: 2026-12-25
updated: 2026-12-25
---

# Diffuser（Planning with Diffusion）：用去噪扩散直接做轨迹规划

> 未来清单把这条写作 **Diffusers (Diffusion Planning)**，对应论文 **Planning with Diffusion for Flexible Behavior Synthesis**（方法名 Diffuser），不是 HuggingFace 的 `diffusers` 库。

Diffuser 是 MIT/Google 的 Michael Janner、Yilun Du、Joshua B. Tenenbaum、Sergey Levine 的工作，2022-05-20 放到 arXiv（2205.09991，v2 2022-12-21），发表在 ICML 2022（long talk）。项目页：[diffusion-planning.github.io](https://diffusion-planning.github.io/)。代码：[jannerm/diffuser](https://github.com/jannerm/diffuser)。

核心思想：**把"规划"本身看成去噪**。它不显式学一个动力学模型再用轨迹优化器，而是直接训练一个**轨迹级别的扩散概率模型**，把状态-动作序列当作要生成的样本；采样时通过**奖励梯度引导（classifier guidance）**或**图像补全式 inpainting**条件化到目标、约束和奖励，去噪过程本身既是模型采样又是规划。

- 论文：[Planning with Diffusion for Flexible Behavior Synthesis](https://arxiv.org/abs/2205.09991)
- 项目页：[diffusion-planning.github.io](https://diffusion-planning.github.io/)
- 代码：[jannerm/diffuser](https://github.com/jannerm/diffuser)

本笔记依据论文摘要、项目页和公开资料写成，我没有运行代码或复现实验。

## 解决什么问题

传统的 model-based RL 流程是：

1. 用数据学一个近似动力学模型 `f(s, a) → s'`；
2. 用经典轨迹优化器（MPC、CEM、iLQR、MCTS 等）在模型里搜索最优动作序列。

论文观察，这个组合有很多实践问题：

- **模型误差和优化器不匹配**：动力学模型通常是单步回归、局部准确；轨迹优化器却是全局搜索/多步展开，容易被模型误差带偏（model exploitation）。
- **目标/约束需要重新设计优化器**：新奖励、新约束、新目标位置，通常要改代价函数、重新调优化器或手工设计启发式。
- **不是"生成式"的**：行为分布是多峰的（同一目标可以有多条轨迹），回归式模型会平均多个模态导致不可行。
- **离线数据难利用**：offline RL 里分布外动作容易被 Q 值过度乐观。

Diffuser 的出发点是"**把轨迹优化尽可能折叠进建模问题里**"：模型本身就学轨迹分布 `p(τ)`，采样就是规划；条件化靠引导/补全，不需要重新训练动力学或优化器。

## 方法

### 轨迹扩散模型

- **扩散对象**：长度为 `T` 的完整轨迹 `τ = (s_0, a_0, s_1, a_1, ..., s_{T-1}, a_{T-1})`，即把状态和动作沿时间维堆成一个二维数组（时间 × 特征）；训练在离线轨迹数据上。
- **网络**：一维/时间维 U-Net，核心是**时间维注意力（temporal attention）**，让轨迹中任意两个时间步交互；每个去噪步骤对整个轨迹去噪。
- **训练目标**：标准 DDPM 噪声预测，采样的目标是"从纯噪声去噪出一条合理轨迹"。
- **规划视界**：由初始噪声的长度决定，可以变长（variable-length planning）。

### 条件化：奖励引导和补全

Diffuser 采样时可以用两类条件，不需要重新训练模型：

1. **奖励梯度引导**：把奖励函数 `J(τ)`（如最终状态奖励、路径代价、能量消耗）对轨迹求梯度，在每步去噪后把采样往高奖励方向偏置；论文把它与 classifier guidance / 似然梯度联系起来，并采用基于回报的引导（类似 "return-conditioned" 的连续值引导）来处理多峰。
2. **Inpainting 条件化**：
   - 指定初始状态/终点状态（如在第 `t` 步的观测、目标位置）；
   - 指定约束（如避障、物体不应碰撞区域）；
   - 对应图像 inpainting 的扩散采样，在去噪过程中把已知位置替换为真实值；
   - 可以实现 goal-conditioned 规划、约束满足、组合多个子目标。

### 闭环执行（Receding-Horizon）

- 在模型生成的轨迹上**只执行第一步动作**，然后拿到真实观测、把当前状态作为新的起点重新采样规划（MPC 式闭环）；
- 这样既利用轨迹级多步规划，又能纠正真实环境的模型误差/扰动。

### 为什么这样好

- **多峰行为**：扩散模型天然表达多模态轨迹分布，不像确定性回归会平均不可行动作。
- **统一先验**：Diffuser 是"可能行为"的无条件先验；测试时任务不同只需换奖励/约束/目标引导，不用改模型。
- **灵活性**：同一模型可以按不同目标、约束、任务做行为合成（behavior synthesis），即"test-time flexibility"。
- **不确定性**：扩散采样的随机性可反映多解性。

## 实验

### 1. 离线强化学习 / Maze2D

- **Maze2D**（UMaze、Medium、Large）：在离线数据上训练 Diffuser，测试时给定目标位置做规划；只用稀疏奖励（到达目标）和轨迹数据，不需要 value function 学习。
- 对比：离线 RL 方法（TD3+BC、IQL、CQL、BCQ、BEAR 等）、行为克隆/规划方法；Diffuser 在 Maze2D 上明显更强（尤其 Large 这样稀疏/长程环境），证明轨迹扩散能利用离线数据做长时程规划。
- **D4RL**（HalfCheetah、Hopper、Walker2d、Ant 等连续控制）：在中等/专家数据上，Diffuser 作为规划器与基于价值/策略的 offline RL 方法比较，表现有竞争力（在部分任务上达到或超过；不同任务差异大）。注：论文主要定位是**规划/behavior synthesis**，不是纯 model-free offline RL。

### 2. 测试时灵活行为合成：积木堆叠

- 环境：模拟的积木堆叠（Block Stacking），状态是方块位置，动作是推方块。
- 用同一个无条件训练的 Diffuser：
  - **Unconditional stacking**：最大化堆叠高度，无额外约束；
  - **Conditional stacking**：在测试时加约束（如指定某个方块必须在某位置、避免某区域），用 inpainting + 奖励引导实现；
  - **Rearrange tasks**：重排方块到目标构型；
  - 这些测试任务不需要重新训练模型，只改引导条件。
- 论文展示同一个模型可以完成多种不同目标/约束的测试时任务，且能处理多模态解。

### 3. 消融和性质分析

- **时间注意力**重要：只用局部卷积/没有 temporal attention 的模型在多步规划上差很多。
- **规划水平（horizon）**：更长的规划 horizon 对长程任务有益，但扩散采样成本增加。
- **引导方式**：奖励梯度引导 vs inpainting 条件化的组合；论文讨论 guidance scale 和奖励平滑对规划质量的影响。
- **闭环重规划 vs 开环**：只执行第一步并重规划能适应真实环境/模型误差。
- **多峰轨迹**：论文可视化了扩散采样的不同轨迹模式，展示它不会像回归那样平均成一个"中间解"。

## 局限

- **推理慢**：需要多步去噪 + 每步梯度引导 + 重规划；和 [Diffusion Policy](2023-diffusion-policy.md) 一样有扩散采样开销，控制频率有限（论文没有像后来工作那样强调实时闭环）。
- **奖励/约束引导依赖可微/已知奖励**：奖励函数 `J` 需要能被定义和求梯度；对于只能从数据中学奖励或复杂接触/稀疏奖励任务，引导不好设计。Inpainting 可以处理硬约束，但对复杂物理约束不总是充分。
- **离线数据覆盖**：Diffuser 是从离线轨迹里学轨迹先验；如果数据里没有某种行为模式，引导很难凭空生成（Out-of-distribution 规划能力有限）。
- **模型只是轨迹级相关性，不显式学物理动力学**：训练目标是重建/去噪轨迹，不是学 `f(s,a)` 的动力学；在长程 rollout 中轨迹自洽性靠时间注意力和数据分布维持，不一定精确满足真实物理。
- **实验规模较小**：Maze2D、D4RL、Block Stacking 都在低维状态模拟环境；没有真实机器人实验，没有图像/像素输入（论文用的是低维状态；后来 PI 的 [Diffusion Policy](2023-diffusion-policy.md) 才把动作扩散用于真实视觉机器人操作）。
- **horizon 固定/内存**：轨迹长度 T 受网络和内存约束；长时程任务需要分层规划或更长模型，论文没有解决超长任务。
- **D4RL 结果不是全面 SOTA**：一些任务上 IQL/CQL/TD3+BC 更强；Diffuser 的优势主要在规划灵活性和 Maze2D 长程导航。

## 影响和后续

- **开启了"diffusion planning"方向**：把轨迹优化变成去噪生成，条件化靠 guidance/inpainting，影响了后来一大批工作：
  - **行为克隆/策略**：[Diffusion Policy](2023-diffusion-policy.md)（2023-03，PI/Tony Zhao 等）把扩散用在动作块生成上，成为机器人操作的重要范式；[TinyVLA](2024-tinyvla.md)、[π0](../models/pi0.md) 等 VLA 的扩散/流匹配动作头；
  - **生成式规划/世界模型**：[UniPi](../models/unipi.md)（视频生成 + 逆动力学）、[GR-1](../models/gr1.md)、[UWM](../models/uwm.md)、[UVA/UVAM](../models/uvam.md)、[Cosmos Policy](../models/cosmos-policy.md) 等用扩散建模未来/动作；
  - **测试时引导/规划**：Diffuser 的 reward guidance、inpainting 目标条件，与现代 [Kairos](../models/kairos.md) 的 "imagine→evaluate→refine"、[Cosmos Policy](../models/cosmos-policy.md) 的 best-of-N 规划有思想上的延续。
- **和 Diffusion Policy 的区别**：Diffuser 是**轨迹级规划**（状态+动作序列扩散、离线数据、测试时引导）；Diffusion Policy 是**策略级模仿**（观测到动作块扩散、下游机器人学习）。两者同源（Yilun Du/Sergey Levine 等）但任务设置不同。后续机器人 VLA 更多走 Diffusion Policy 路线（直接学策略），Diffuser 的轨迹规划更多在 ML/RL 和测试时引导里延续。
- **对离线 RL 的贡献**：Maze2D 长程导航上展示轨迹扩散 > 值函数 RL，说明"生成式轨迹先验 + 测试时引导"是 offline RL 的一条有效路线。

## 我的分析

- **Diffuser 最重要的洞察是"把规划器的结构和生成模型的结构对齐"**：传统 model-based RL 用局部一步动力学模型 + 全局优化器，二者不匹配；Diffuser 直接学全局轨迹分布，采样即规划，避免了两者失配。
- **Inpainting 用于约束/目标条件非常优雅**：指定起点、终点、必经点、避障区域，只需在去噪中替换已知位置的 token；这和图像 inpainting 完全同构，相当于把任务规约变成条件生成，不需要设计新规划器。
- **多峰轨迹是扩散相对回归的最大优势之一**：很多任务有多条合理路径（绕障碍从左/右），确定性回归会平均出穿障轨迹；扩散先验 + 引导可生成多样解。这也是后来 Diffusion Policy 成功的关键原因之一，Diffusion Policy 论文把它带到了真实机器人动作模仿。
- **限制也来自同一个地方**：轨迹扩散模型不显式学动作条件动力学，长时程/接触物理的保真度不足，且推理慢；今天 2025–2026 的 WAM（[UWM](../models/uwm.md)、[UVA](../models/uvam.md)、[Cosmos Policy](../models/cosmos-policy.md)、[Cosmos 3](../models/cosmos3.md)）更倾向于学视频/潜变量动力学 + 动作预测，而不是纯轨迹扩散规划。
- **实验定位**：低维状态、离线数据、测试时引导的多任务积木堆叠；没有真机/图像，所以它不是"能直接上机器人的方法"，但思想对后续机器人 Diffusion Policy 和世界模型规划影响很大。
- **读这篇的收获**：理解 classifier guidance/inpainting 用于规划的具体实现；理解"轨迹级 vs 动作级扩散"的区别；理解为什么后来 VLA 更偏向策略学习而不是规划式生成（速度和泛化）。

## 相关笔记

- 论文：[Diffusion Policy](2023-diffusion-policy.md)、[3D-VLA](2024-3d-vla.md)
- 模型：[UniPi](../models/unipi.md)、[UWM](../models/uwm.md)、[UVAM / UVA](../models/uvam.md)、[Cosmos Policy](../models/cosmos-policy.md)、[Kairos](../models/kairos.md)、[GR-1](../models/gr1.md)、[π0](../models/pi0.md)
- 专题：[WAM 概述](../topics/wam.md)、[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)

## 来源

- 论文：[Planning with Diffusion for Flexible Behavior Synthesis](https://arxiv.org/abs/2205.09991)，v1 2022-05-20，v2 2022-12-21；[HTML v2](https://arxiv.org/html/2205.09991v2)；ICML 2022 long talk
- 项目页：[diffusion-planning.github.io](https://diffusion-planning.github.io/)
- 代码：[jannerm/diffuser](https://github.com/jannerm/diffuser)
