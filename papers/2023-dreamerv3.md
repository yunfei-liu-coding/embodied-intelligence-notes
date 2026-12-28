---
type: paper
title: "Mastering Diverse Control Tasks through World Models (DreamerV3)"
venue: "Nature 2025 / arXiv 2023"
year: 2023
url: "https://arxiv.org/abs/2301.04104"
tags: [wam, world-model, model-based-rl, dreamer, rssm, minecraft, scaling]
created: 2026-12-25
updated: 2026-12-28
---

# DreamerV3：一套配置征服 150+ 任务的世界模型强化学习

DreamerV3 是 Danijar Hafner、Jurgis Pasukonis、Jimmy Ba、Timothy Lillicrap 的工作，2023-01-10 放到 arXiv（2301.04104，v2 2024-04-17），2025 年以 *Mastering diverse control tasks through world models* 发表在 **Nature**（Nature 640, 647–653, 2025）。项目页：[danijar.com/project/dreamerv3](https://danijar.com/project/dreamerv3/)。代码：[danijar/dreamerv3](https://github.com/danijar/dreamerv3)（另有 `danijar/dreamerv3` JAX 版和 PyTorch 移植）。

论文的卖点非常硬核：**一个固定配置（fixed hyperparameters）的模型基强化学习算法，在超过 150 个不同任务上超过专门调参的专家算法**，并且是**第一个从零开始、无人类数据、无课程学习、仅靠稀疏奖励在 Minecraft 里挖到钻石**的算法。Dreamer 的核心理念是：先学环境的世界模型，然后在世界模型的"想象（imagination）"中优化行为。

- 论文：[Mastering Diverse Domains through World Models](https://arxiv.org/abs/2301.04104)（v1 2023-01-10；Nature 版标题 *Mastering diverse control tasks through world models*）
- 项目页：[danijar.com/project/dreamerv3](https://danijar.com/project/dreamerv3/)
- 代码：[danijar/dreamerv3](https://github.com/danijar/dreamerv3)

本笔记依据论文摘要、项目页和公开资料写成，我没有运行代码或复现训练。

## 解决什么问题

基于模型的强化学习（MBRL）理论上样本效率高，但长期存在"通用性"问题：

- 不同任务（Atari、DMControl、Minecraft、机器人操作、数据集控制）状态/动作/奖励尺度差异大；
- 现有 RL 算法到新领域要重新调超参数、奖励缩放、观测归一化、网络大小等，人工成本高；
- 世界模型的稳定训练困难：不同域需要不同的 symlog、KL 平衡、归一化技巧；一条配置很容易在某些域上崩掉。

DreamerV3 的目标：**用一套超参数和鲁棒性技术，让同一个世界模型 RL 算法在所有域上稳定工作，并展示 scaling law**（训练更久、模型更大，性能和样本效率稳定提升）。

## 方法

DreamerV3 沿用 Dreamer 系列框架（世界模型 + 想象中训练 actor-critic），但加入了一系列让训练跨域鲁棒的技巧：

### 1. 世界模型

- **RSSM（Recurrent State Space Model）**：确定性循环状态 + 随机离散状态（categorical latents，groups × classes），从图像/观测、动作和奖励中学习隐状态。
- **学习内容**：重建观测、预测奖励、terminal/discount、以及动作条件下的下一隐状态。
- **KL 平衡 / free bits**：在动力学分布和后验分布之间用 **KL balancing**；free bits 设为约 1%（0.01 nat），避免后验塌缩；离散分布用 1% uniform mixing（unimix）平滑。
- **表征学习技巧**：引入特征 dropout/symlog 观测、BatchNorm 等稳定大输入尺度；用 symlog 变换处理大范围奖励和观测。

### 2. 鲁棒性技术（论文核心）

- **Symlog 变换**：对奖励、观测、回报、critic 输出做 `symlog(x) = sign(x) log(|x|+1)`，让 0 附近线性、大数值压缩；逆变换为 symexp。使同一套损失权重能跨不同奖励尺度。
- **归一化**：
  - **Return normalization**：用当前回报的 5%–95% 分位数范围归一化 actor 优势/回报，而不依赖超参数设置；
  - **VL/percentile normalization** 让奖励预测等目标不随域变化爆炸；
  - 观测 symlog + 网络内 LayerNorm/RMSNorm 稳定输入。
- **KL balancing**：把 KL 损失拆成先验到后验、后验到先验两部分，用不同权重，使世界模型稳定而不过度拟合；free bits 保证最小信息量。
- **离散化/分类预测**：奖励、回报和 terminal 用 two-hot / categorical 表示预测，避免大值回归不稳。
- **Actor-critic 在想象中训练**：从 replay buffer 采状态，在世界模型 latent 中 imagined rollout（动作、状态、奖励），用 PMPO/REINFORCE 或确定性路径优化更新 actor；critic 用 symlog 目标。
- **鲁棒归一化**（RMSNorm、layer norm）和 **梯度裁剪、重放比例、batch size** 等统一设置。
- 整体是"**大量小的稳定化技巧 + 单一配置**"，而不是新算法范式。

### 3. 模型规模与计算 scaling

- 世界模型和策略网络可以放大（论文测试到约 4 亿参数级别）；**更大的模型不仅最终性能更高，数据效率也更高**。
- 增加梯度步数（更新更多）同样提升数据效率：即可以用更多计算换取更少环境交互。
- 这给出一个可预测的"用算力换性能"路径，类似语言模型的 scaling law。

## 实验与结果

- **150+ 任务**，覆盖多个域：Atari、DMControl、Minecraft（稀疏奖励）、DeepMind Lab、ProcGen、Crafter、Bsuite、数据集控制（如视觉控制）等；固定一套配置。
- **对比**： DreamerV3 在所有域上超过专门调参的方法（如 Atari 上的 Rainbow/IQN、DMControl 上的 DrQ/SR-SAC、Minecraft 上的 VPT 等），也大幅超过高质量 PPO 实现。
- **Minecraft 挖钻石**：
  - 稀疏奖励（只有挖到钻石才给奖励），需要从像素学：找树、砍树做工具、挖石头、做铁镐、找钻石、挖矿等长程依赖；
  - 无人类数据、无课程学习、无预训练；
  - 项目页说**第一次挖到钻石约在 3,000 万环境步**（相当于 17 天游戏时间/playtime）；论文里也报告了在不同起始条件下成功。
  - 这是一个世界模型想象规划在开放世界稀疏奖励任务上的里程碑。
- **Scaling**：展示模型大小和梯度步数增加带来的性能/数据效率提升曲线。
- **Nature 发表**：2025 年正式登上 Nature，说明"通用世界模型 + RL"得到主流科学界认可。

## 局限

- **Minecraft 成功率高但代价大**：30M 环境步才第一次挖到钻石，算力和时间成本高；不是"高效"算法，而是"通用且能扩展"。
- **奖励设计/探索仍是任务特定**：Minecraft 用了稀疏奖励 + 特定探索技巧（如进度奖励/内部奖励？论文使用了一些鲁棒技巧和预设的奖励课程/task reward，但宣称无课程——具体需读论文）；对真正无奖励的开放任务仍依赖设计。
- **世界模型的分辨率和任务范围有限**：Atari、DMControl、Minecraft 等大都低维动作/小图像；高分辨率真实机器人视觉操作、双臂/移动操作、接触丰富任务不在 150 任务里（虽然包含一些机器人仿真任务如 DMControl 的 Walker/Cheetah 等）。
- **模型规模仍远小于现代 VLA/视频模型**：最大 4 亿参数和 [Cosmos 3](../models/cosmos3.md)（32B+）、[GR-1](../models/gr1.md) / [UWM](../models/uwm.md) 的视觉模型不可比；scaling 曲线有限。
- **想象中训练依赖世界模型精度**：如果模型预测误差大（尤其在视觉复杂环境），actor-critic 会利用模型误差（model exploitation），策略在真实环境可能失效；DreamerV3 的鲁棒性技术缓解但没有根除。
- **没有语言/多模态能力**：DreamerV3 是世界模型 RL，不是 VLA；不能理解自由语言、没有互联网预训练；和 [UWM](../models/uwm.md)、[UVA/UVAM](../models/uvam.md)、[GR-1](../models/gr1.md)、[Cosmos 3](../models/cosmos3.md) 等用视频/机器人数据预训练的 WAM/VLA 不是一个路线。
- **复现与算力**：官方代码（JAX/TF）和 PyTorch 复现都有，但完整 150 任务 + Minecraft 的算力极大；普通团队通常只跑单个 DMControl/Atari 任务。

## 影响和后续

- **Dreamer 系列是 model-based RL 的标杆**：从 [PlaNet](2019-planet.md) → [Dreamer](2020-dreamer.md) → [DreamerV2](2021-dreamerv2.md) → DreamerV3（本文）→ Dreamer 4 / DreamerV3 后续（2025–2026 的工作，如 Dreamer 4 在 Minecraft 上做视频世界模型）。见 [DayDreamer](2022-daydreamer.md)（把 Dreamer 用到真实机器人）。
- **"单配置通用 RL"的思想**：归一化、symlog、KL balancing、离散隐状态等技巧被很多后来模型基 RL/世界模型工作采用；对机器人世界模型也有参考价值，如 reward/return 归一化、离散隐变量稳定训练。
- **和现代 WAM 的关系**：DreamerV3 是"世界模型在 latent 空间想象 + 优化策略"，与 Dreamer 系列的 RSSM 方法不直接用于 VLA，但它的"在想象中训练 agent"与 [UWM](../models/uwm.md)、[UVA/UVAM](../models/uvam.md)、[Cosmos Policy](../models/cosmos-policy.md)、[Kairos](../models/kairos.md) 的"预测未来/想象评估"在概念上呼应——区别是 Dreamer 用 latent state + 奖励，WAM 用视频/图像 + 动作。
- **Minecraft 挖钻石的象征意义**：当时被视为"开放世界稀疏奖励探索"的 AI 里程碑，被 Nature 报道；它证明了通用 RL 算法 + scaling 的潜力，但也暴露了算力/样本效率问题（30M steps）。
- **对当前具身智能的启发**：真正的 world model 需要能稳定训练、跨域不用调参；DreamerV3 的鲁棒性技术（symlog、return norm、KL balancing）对于多本体/多任务 VLA 或世界模型的训练稳定性仍有借鉴意义。

## 我的分析

- **DreamerV3 是"工程系统性 > 算法新颖性"的典型**：框架还是 Dreamer 的 RSSM + imagined actor-critic，贡献在于把一堆稳定化技巧系统整合，使**一个配置能在 150+ 不同域上训得起来**。这在 RL 领域非常难得，因为 RL 对超参数极其敏感。
- **"世界模型不是用来生成像素，而是在 latent 空间想象"** 和 [Kairos](../models/kairos.md) 的 "control-sufficient state"、[UWM](../models/uwm.md) 的 latent 视频扩散形成呼应；区别是 Dreamer 的 latent 是 RSSM 离散隐状态、优化的是奖励，而 2025–2026 的 WAM 用扩散/流匹配建模视觉或视频 latent、优化的是动作似然/预测。
- **Scaling 是论文的重要卖点**：在 RL 里展示"更大模型 + 更多梯度步 = 更高性能 + 更高数据效率"并非常见，DreamerV3 在 Nature 上发表也因为它给了"通用 RL 能 scale"的证据。对比 [Xiaomi-Robotics-1](../models/xiaomi-robotics-1.md) 的数据 scaling、[PEAR](../papers/2026-pear.md) 的 RL on agentic tasks，是不同层面的 scaling 故事。
- **局限也不应忽视**：30M 步 Minecraft、150 任务主要是游戏/仿真控制，没有语言、没有真实机器人操作、没有接触丰富双手；对具身智能的实际部署距离还远。它更多是"世界模型 + RL"的方法论和稳定性参考，不是能直接拿来控制机器人的 VLA。
- **读它的价值**：理解 model-based RL 的世界模型训练（RSSM、KL balancing、free bits、symlog、return normalization、imagination rollout）和为什么这些技巧对稳定性重要；如果将来训练多任务世界模型/VLA，里面的归一化与目标变换技巧可以直接借鉴。
- **和 DayDreamer 的关系**：DayDreamer（2022）是 DreamerV2 在真实机器人（A1 四足、UR5 等）上的应用，证明世界模型 RL 可以真机学习；DreamerV3 是更强的通用算法，两者一起看能理解这条线的全貌。

## 相关笔记

- 模型/论文：[PlaNet](2019-planet.md)、[Dreamer](2020-dreamer.md)、[DreamerV2](2021-dreamerv2.md)、[DayDreamer](2022-daydreamer.md)
- 现代 WAM：[UWM](../models/uwm.md)、[UVAM / UVA](../models/uvam.md)、[Cosmos Policy](../models/cosmos-policy.md)、[Kairos](../models/kairos.md)、[LingBot-VA](../models/lingbot-va.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Mastering Diverse Domains through World Models (arXiv:2301.04104)](https://arxiv.org/abs/2301.04104)，v1 2023-01-10，v2 2024-04-17；Nature 2025 版本 *Mastering diverse control tasks through world models*
- 项目页：[danijar.com/project/dreamerv3](https://danijar.com/project/dreamerv3/)（含 benchmark、scaling、Minecraft 视频）
- 代码：[danijar/dreamerv3](https://github.com/danijar/dreamerv3)
- 媒体报道：[Nature news](https://www.nature.com/articles/d41586-025-01019-w)
