---
type: paper
title: "Dream to Control: Learning Behaviors by Latent Imagination"
venue: "ICLR 2020"
year: 2019
url: "https://arxiv.org/abs/1912.01603"
tags: [wam, world-model, model-based-rl, dreamer, rssm, latent-imagination, dmcontrol]
created: 2026-12-25
updated: 2026-12-28
---

# Dreamer（Dream to Control）：在 latent 想象中直接反传价值梯度

Dreamer 是 Danijar Hafner、Timothy Lillicrap、Jimmy Ba、Mohammad Norouzi 的工作，2019-12-03 放到 arXiv（1912.01603，v3 2020-03-17），发表在 ICLR 2020。论文标题 *Dream to Control: Learning Behaviors by Latent Imagination*。项目页：[danijar.com/project/dreamer](https://danijar.com/project/dreamer/)。代码：[danijar/dreamer](https://github.com/danijar/dreamer)。

它是 [PlaNet](2019-planet.md) 之后的下一代：仍然从图像学 latent 世界模型，但不再用在线规划（CEM），而是**学习一个价值函数，把价值函数对动作的解析梯度沿着世界模型中想象的轨迹反传，直接优化策略**。这样能处理稀疏奖励/长时程任务；在 20 个视觉控制任务上，论文报告它在数据效率、计算时间和最终性能上都超过已有方法。

- 论文：[Dream to Control: Learning Behaviors by Latent Imagination](https://arxiv.org/abs/1912.01603)
- 项目页：[danijar.com/project/dreamer](https://danijar.com/project/dreamer/)
- 代码：[danijar/dreamer](https://github.com/danijar/dreamer)

本笔记依据论文摘要和公开资料写成，我没有运行代码或复现实验。

## 解决什么问题

[PlaNet](2019-planet.md) 证明了从像素学 latent 动力学 + latent 空间在线规划可以解连续控制，但有两个问题：

1. **计算昂贵**：每步都要用 CEM 在线优化动作序列，在真实环境中慢、在长时程任务中搜索空间大；
2. **短视**：PlaNet 的规划 horizon 有限，对需要长时程推理的稀疏奖励任务（如 humanoid 行走、部分可观测任务）效果有限。

Dreamer 想回答：**世界模型学到之后，如何高效地从它导出长时程行为？** 答案不是在线规划，而是像 model-free actor-critic 一样训练价值函数和策略，但把 rollout 放在世界模型的 latent 想象里，**梯度通过 latent 动力学解析地反传**（而不是通过离散动作采样或在线环境）。

## 方法

### 世界模型（RSSM）

与 PlaNet 类似的循环状态空间模型：

- **确定循环状态 `h_t`**（GRU）+ **随机状态 `z_t`**（高斯）；
- 编码器从观测图像得到后验 `q(z_t | h_t, o_t)`；
- 动力学先验 `p(z_t | h_t)` 预测未来；
- 解码器重建观测；预测奖励（对稀疏奖励重要）和 continuation（episode 是否结束）；
- 训练损失：重建 + KL（posterior/prior 平衡） + 奖励/continuation 预测；用 **latent overshooting**（多步变分推断）提高长时预测精度（PlaNet 提出，Dreamer 继续用）。

### Latent Imagination + 解析梯度

- 从 replay buffer 采真实状态（`h_t, z_t`）；
- 用当前策略 `π(a | s)` 和世界模型在 latent 空间里想象固定长度 `H` 的轨迹：`(s_t, a_t, r_t, s_{t+1}, ...)`；
- 用价值函数 `v(s)` 估计每个想象状态的 value，用 TD/λ-return 计算目标；
- **Actor 优化**：不是 REINFORCE，而是**通过可微的世界模型和可微的价值函数，把 value 对动作的解析梯度反传到策略**（analytic gradients of learned state values back through imagined trajectories）；
- **Critic 优化**：回归 imagined λ-return；
- 世界模型参数在策略梯度回传时被冻结/stop-gradient（或部分更新），以防止策略利用模型误差；
- 这样不需要在线环境交互或 CEM 优化，就能在 latent 空间高效优化长时程策略。

### 探索

- Actor 输出高斯/混合分布，训练时加 entropy regularization 或探索噪声；
- 稀疏奖励任务靠 reward 预测头 + value 想象传播信号。

### 与 PlaNet 的差异

| | PlaNet (2019) | Dreamer (2020) |
|---|---|---|
| 行为导出 | 在线 CEM 规划（每步） | 学习 actor-critic，在 latent 中想象 |
| 计算 | 每步规划开销大 | 训练后策略前向，便宜 |
| 长时程 | 受限于规划 horizon | 学到的 value 函数传播长时信息 |
| 表现 | 接近 model-free | 数据效率/最终性能更强 |

## 实验

- **20 个视觉控制任务**：DeepMind Control Suite 的 20 个任务（包括 Cheetah、Walker、Hopper、Humanoid、Quadruped、Acrobot、Cartpole、Reacher、Finger、Pendulum 等，涵盖 sparse reward、接触动力学、部分可观测），从像素图像学习。
- 对比：PlaNet（online planning）、SAC、A3C、D4PG 等 model-free 方法；用相同数据/环境步预算。
- 结果：**Dreamer 在数据效率、计算时间和最终性能上超过现有方法**（摘要原话），尤其稀疏奖励/长时程任务上优势明显；Humanoid 等复杂任务能从像素学会行走。
- 论文做了消融：latent imagination 长度、价值目标（λ-return）、世界模型训练、像素重建 vs 奖励预测等；显示 latent imagination 和 analytic value gradients 是关键。

## 局限

- **连续动作假设**：Dreamer 使用可微的潜变量动力学反传梯度，主要针对连续动作空间（DeepMind Control、机器人关节）；离散动作（Atari）需要 REPARAM/REINFORCE 混合，效果不如连续控制（DreamerV2 才在 Atari 上做好）。
- **连续隐变量不稳定**：PlaNet/Dreamer 用高斯隐变量，训练中容易后验塌缩或 KL 失衡；DreamerV2 证明离散 categorical latent 在视觉游戏上更稳更强。
- **环境奖励必须可定义**：稀疏奖励也需设计；没有语言、多任务、真实世界泛化。
- **20 个仿真视觉控制任务**：没有真实机器人；高维真实世界（杂乱背景、可变物体、双臂/手）和自然图像复杂度未验证。
- **像素重建使世界模型偏向视觉细节**：重建损失在复杂真实图像上可能被背景/纹理主导，难以学控制相关动态；后来的工作用表征学习/对比学习或视频扩散替代。
- **样本效率仍不如人类**：相比人类学习，仍需很多环境步（论文强调比 model-free 少，但绝对数量仍大）；DreamerV2/V3 继续改进。
- **模型规模小**：论文模型相对现代 VLM/VLA 小，没有大规模数据预训练；这是 2019 年的世界模型 RL，与 2025–2026 的 WAM 路线差距大。

## 影响和后续

- **Dreamer 系列的基础**：Dreamer（2020）→ [DreamerV2](2021-dreamerv2.md)（离散 latent，Atari 人类水平）→ [DayDreamer](2022-daydreamer.md)（真机机器人）→ [DreamerV3](2023-dreamerv3.md)（单配置 150+ 任务，Minecraft，Nature）。Dreamer 的 latent imagination + analytic value gradient 是 Dreamer 系列的核心算法。
- **与 PlaNet 的关系**：PlaNet 证明 latent 动力学 + 规划；Dreamer 转向 actor-critic，使其更适合长时程和实时执行；两者都是 model-based RL 的经典。
- **"世界模型不必生成高保真像素，只需保留控制相关 latent"** 思想延续到 [Kairos](../models/kairos.md) 的 control-sufficient state、[UWM](../models/uwm.md) 的 latent 视频扩散；区别是现代 WAM 用动作/视频数据预训练，Dreamer 用奖励 RL 训练。
- **和模仿学习/VLA 的对比**：Dreamer 是"环境奖励驱动 + 在线 RL"；[Diffusion Policy](2023-diffusion-policy.md)、[π0](../models/pi0.md) 等 VLA 是"专家示范/离线数据 + 模仿/预训练"。Dreamer 路线适合在没有示范、但能定义奖励的环境里学习，VLA 适合有大量人类示教/跨本体的任务。

## 我的分析

- **Dreamer 的核心洞察是"把价值梯度通过世界模型反传"**：Actor 不需要在真实环境试错，也不需要像 PlaNet 那样每步 CEM；它在 latent 想象的轨迹上直接用 value 梯度更新策略，等于"在梦里做反向传播的 RL"。这比 REINFORCE 方差小，比在线规划便宜，是 Dreamer 相比 PlaNet 的关键提升。
- **和 [DreamerV2](2021-dreamerv2.md) 的对比**：Dreamer 用连续高斯 latent，主要面向连续控制；DreamerV2 改成离散 categorical + straight-through，解决了 Atari 离散动作/复杂视觉动态的建模问题。Dreamer 论文的 20 个 DMControl 任务是连续动作，所以它没有暴露连续 latent 的短板。
- **和 [PlaNet](2019-planet.md) 的对比**：PlaNet 的规划是 online CEM，每次决策要采很多候选轨迹；Dreamer 学一个 actor 后直接前向，推理便宜得多，训练时把计算放在世界模型的想象里。两者都依赖 RSSM，但 Dreamer 的价值函数/策略学习让它可以处理更长的 horizon。
- **"世界模型 + 想象"与 [World Models](2018-world-models.md) 的关系**：World Models 在 VAE + MDN-RNN 里"做梦"训练策略；Dreamer 用更强的 RSSM latent 动力学 + analytic gradient；[SimPLe](2019-simple.md) 用视频预测模型 + PPO。三者是 2018–2020 MBRL 的三条代表路线，Dreamer 系列最终走得最远（DreamerV3 Nature）。
- **对今天 WAM/VLA 的启发**：Dreamer 说明了"隐空间预测 + 可微价值/策略优化"的高样本效率；现代 WAM（[UWM](../models/uwm.md)、[UVA](../models/uvam.md)、[Cosmos Policy](../models/cosmos-policy.md)）更关注从大规模视频/动作数据学表示和动作，不依赖奖励函数；但 Kairos 的 regret/control-sufficient 思想和 Dreamer 的"控制相关 latent 状态"一脉相承。

## 相关笔记

- 论文：[PlaNet](2019-planet.md)、[DreamerV2](2021-dreamerv2.md)、[DayDreamer](2022-daydreamer.md)、[DreamerV3](2023-dreamerv3.md)、[SimPLe](2019-simple.md)、[World Models](2018-world-models.md)
- 模型：[UniPi](../models/unipi.md)、[UWM](../models/uwm.md)、[UVAM / UVA](../models/uvam.md)、[Kairos](../models/kairos.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Dream to Control: Learning Behaviors by Latent Imagination](https://arxiv.org/abs/1912.01603)，v1 2019-12-03，v3 2020-03-17；[HTML v3](https://arxiv.org/html/1912.01603v3)；ICLR 2020
- 项目页：[danijar.com/project/dreamer](https://danijar.com/project/dreamer/)
- 代码：[danijar/dreamer](https://github.com/danijar/dreamer)
