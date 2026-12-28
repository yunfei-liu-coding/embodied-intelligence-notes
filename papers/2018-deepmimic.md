---
type: paper
title: "DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills"
venue: "SIGGRAPH 2018 (ACM TOG)"
year: 2018
url: "https://arxiv.org/abs/1804.02717"
tags: [locomotion, motion-imitation, reinforcement-learning, ppo, physics-based-animation, mocap, humanoid, deepmimic]
created: 2026-12-25
updated: 2026-12-28
---

# DeepMimic：用 PPO + 参考动作奖励，让物理仿真角色学会翻跟头、回旋踢和受扰恢复

DeepMimic 是 Xue Bin Peng（UC Berkeley）、Pieter Abbeel、Sergey Levine、Michiel van de Panne（UBC）的工作，论文标题 *DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills*，2018-04-08 放到 arXiv（1804.02717，v3 2018-07-27），发表在 **SIGGRAPH 2018 / ACM TOG**。

它把「数据驱动的参考动作（motion capture/keyframe）」和「强化学习 + 物理仿真」结合起来：**给定一段参考动作，用 PPO 训练一个 torque 控制器去模仿它**，奖励由姿态、速度、末端、质心等相似度加权组成；同时可以加任务目标（如往指定方向走、把球扔到目标）。结果是在 Bullet 物理引擎里学会了**后空翻、侧翻、回旋踢、撑地起身、舞蹈**等高度动态技能，并能在扰动后自然恢复、支持多动作片段（multi-clip）组合和不同形态角色（人、Atlas 机器人、恐龙、龙）。

- 论文：[DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills](https://arxiv.org/abs/1804.02717)（[HTML v3](https://arxiv.org/html/1804.02717v3)）
- 项目页：[xbpeng.github.io/projects/DeepMimic/index.html](https://xbpeng.github.io/projects/DeepMimic/index.html)
- 代码：[xbpeng/DeepMimic](https://github.com/xbpeng/DeepMimic)（2026-12-25 查 `HEAD` 为 `1f915c5`）

本笔记依据论文 PDF v3 和公开资料写成，我没有运行代码或复现实验。

## 解决什么问题

物理角色动画（physics-based character animation）的老问题：

1. **纯轨迹回放/物理跟踪**：对参考动作亦步亦趋，遇到扰动就倒，不能适应环境变化；
2. **纯 RL + 手工奖励**：可以学技能但难以指定「动作风格/样子」，难以得到自然、像 mocap 的动作；
3. **已有 RL 模仿工作**（如 Duan et al. 2016）：仍难处理高度动态技能（翻跟头、spin），容易 artifacts；
4. **多技能**：一个策略如何覆盖多种动作、如何平滑切换。

DeepMimic 的答案：**用参考动作作为 imitation reward 的引导，用 PPO 学鲁棒 torque 控制器**；结合 task reward 可做交互任务；多种 multi-clip 集成方法做多技能。

## 方法

### 仿真与控制器

- **控制频率 30 Hz**，物理仿真 **1.2 kHz**，物理引擎 **Bullet**；
- 角色通过 **stable PD 控制器** 计算关节 torque 作为动作输出；
- 策略网络 `π_θ(a|s, g)` 与价值网络 `V_ψ(s, g)`：MLP 两层（1024、512）+ 线性输出，ReLU；高斯策略（固定对角协方差 Σ）；视觉任务（高度图）额外用卷积层；
- 用 **TensorFlow** 训练。

### 奖励：模仿 + 任务

模仿奖励（imitation reward）由四项相似度的指数函数加权和组成：

- **姿态 `r_p`**：关节旋转/位置与参考的偏差；
- **速度 `r_v`**：关节角速度/线速度偏差；
- **末端 `r_e`**：手/脚等末端位置偏差；
- **质心 `r_c`**：`r_c = exp(−10 ||p̂_c − p_c||²)`（参考质心与角色质心偏差）；
- 总模仿奖励 `r_I = w_p r_p + w_v r_v + w_e r_e + w_c r_c`（权重为实验超参）；
- 任务奖励 `r_T`（如行进方向、目标点、投球命中）可与 `r_I` 加权组合 → 交互式任务。

### Phase / 初始状态

- 策略输入包含参考动作的**相位变量 φ**（当前在 clip 中的时间位置），让策略知道「现在该到哪一步了」；
- 每个 episode 的初始状态 `s0` 从参考动作里**均匀采样**（不是固定从开头起），这样策略可以学到从任何阶段恢复/衔接，缓解「必须先从开头学会才能学后面」的问题（对 backflip 尤其重要：不会落地就永远拿不到高回报）；
- 这正是 [DAgger](2010-dagger.md) 式「覆盖 learner 会访问的状态」思路在 RL imitation 中的体现。

### 训练：PPO

- 用 **PPO clipped surrogate objective + GAE**；
- **60 million samples** 学会单个技能，约 **2 天 / 8 核 CPU**（纯 CPU 仿真 + 网络更新，**不用 GPU**）；
- 每次迭代在参考动作采样的初始状态上 rollout，固定 horizon 或终止条件结束。

### 多技能（multi-clip）三种方法

1. **Multi-clip reward（max 算子）**：奖励取 `max_k` 各 clip 的模仿奖励，一个策略覆盖多个动作；
2. **Multi-skill with user triggers**：策略条件化一个 skill 选择/trigger，用户可切换不同技能；
3. **Sequence via value functions**：训练单 clip specialists，用各自价值函数估计转移动态/可行性，串联成多技能序列。

### 扩展

- **形态重定向**：把 mocap 动作 retarget 到 Atlas 机器人（不同关节比例/自由度）；也支持 keyframed 动画（非 mocap）；
- **Vision-based**：用 heightmap 高度图 + 卷积让角色在复杂地形行走；
- **交互任务**：指定方向行走、把球扔到目标，展示「模仿风格 + 任务目标」结合；
- **扰动/恢复**：对角色施加外力/改变初始状态后，策略能自然恢复（论文强调 recovery strategies 不需手工设计）。

## 实验与结果

**角色**：humanoid（人类）、**Atlas 机器人**、T-Rex（双足恐龙）、Dragon（龙）。

**技能（Table 3 列了 20+ 个 humanoid 技能 + Atlas/T-Rex/Dragon）**：

- Locomotion：Walk、Run、Jog、Crawl、Jump、Landing；
- Acrobatics：Backflip、Frontflip、Sideflip、Cartwheel、Roll、Vault（1-hand/2-hand）、Spin、Headspin、Getup Face-Down/Face-Up、Dance A/B；
- Martial arts：Kick、Punch、Spinkick；
- Atlas：Backflip、Run、Spinkick、Walk；
- T-Rex: Walk、Dragon: Walk。

**性能**（Table 3 每项有平均/最大 reward、episode 长度、模仿质量指标等；例如 Walk 模仿质量 0.985，Atlas Walk 0.988，Dragon Walk 0.990；高动态技能如 Spinkick 0.748、Cartwheel 0.804、Frontflip 0.485）。整体上：

- 无扰动时动作「几乎与参考动作难以区分」（论文原话 near indistinguishable in appearance）；
- 有扰动/环境变化时，角色能自然恢复并完成任务；
- 多个角色形态（Atlas、恐龙、龙）验证了重定向/跨形态能力；
- 多技能、序列任务验证了 multi-clip 方法；
- 与 prior deep RL imitation（Duan et al. 2016）相比，运动质量和鲁棒性显著更好。

## 局限

- **纯仿真**：Bullet 物理 + 虚拟角色/Atlas 模型；没有真实机器人部署（虽然 Atlas 是仿真 Atlas）；
- **需要参考动作**：mocap clip/keyframe 作为输入，没有参考动作就没有技能；不是从视频学；
- **单技能训练昂贵（2018 年标准）**：每个技能 ~60M samples、2 天 × 8 CPU；多技能需要额外技巧（max 算子/trigger/序列）；
- **奖励手工设计**：`w_p, w_v, w_e, w_c` 权重、指数温度等是超参，需要调试；
- **物理接触与长时程**：高度动态动作（Frontflip 0.485）模仿质量仍不高；长时间连续动作、切换/组合仍困难；
- **无语言/无视觉理解**：任务目标是低维目标（方向、球目标），不是开放语言；
- **没有世界模型/规划**：纯 model-free PPO，样本效率低；这也是后来 SuperMimic 等 model-based 路线要解决的痛点；
- **没有大规模动作库 scaling**：每个 clip 单独训/少量组合，不是「一个大模型跟 264 小时动作」的通用 tracker。

## 我的分析

- **DeepMimic 是「动作跟踪 RL」的开山之作**：它定义了后来人形运动跟踪的基本配方——**reference motion + imitation reward（pose/velocity/end-effector/COM）+ PPO**。后续 DeepMimic 扩展、PHC、AMP、ASE、MaskedMimic、BeyondMimic、[SONIC](../models/sonic.md)、[SuperMimic](2026-supermimic.md) 都继承或改进了这套配方（SONIC 的 BeyondMimic dense tracking reward 就是其直系后代）。
- **和 [SuperMimic](2026-supermimic.md) 的对比**：
  - DeepMimic：每个技能单独训、model-free PPO、60M samples/技能、2 天 8-CPU；20+ 技能但没有一个统一的大 tracker；
  - SuperMimic：一个可微世界模型 + BPTT，一个策略覆盖 129,514 个 motions，1 GPU 3h 超过 SONIC 128 L40 × 7 天，真机 Unitree G1 零样本；
  - 本质上，DeepMimic 是「RL imitation 的概念/配方奠基」，SuperMimic 是 2026 年「model-based + compute efficiency + massive motion library」的集大成；两者共享「参考动作 + 模仿奖励 + 物理仿真 + 策略梯度」的骨架。
- **和 SONIC 的关系**：SONIC 是把 DeepMimic 式 imitation 配方 scale 到 611 小时动作 + 大 policy + 大算力的通用人形 tracker；DeepMimic 的 phase/初始状态采样/密集奖励等设计在 SONIC 里仍能看到。
- **为什么是 SIGGRAPH/图形学论文而非机器人论文**：目标角色动画的自然度/鲁棒性；但方法/评测（motion tracking reward、phase、retarget）被机器人 locomotion 社区几乎原样采用，是「图形学 → 机器人」少数直接打通的范式。
- **和 WAM/VLA 的关系**：DeepMimic 是 model-free policy 路线，不是世界模型；它只学「给定 phase + 参考动作片段 → torque」。它的 imitation reward 与 [Dyna](1991-dyna.md)/world model 无关，但「用参考动作作为 reward」的 idea 与 latent action / imitation 路线有亲缘关系——都是「如何利用已有运动数据」。
- **局限本质**：DeepMimic 证明了「RL + 物理 + reference motion」能出多样、鲁棒、自然的技能，但**没有解决 scaling & compute**：每个技能都要重新训、需要大量样本、没有统一通用 tracker。这正是 SONIC/SuperMimic 这一代工作的核心问题。

## 相关笔记

- 论文/模型：[SuperMimic](2026-supermimic.md)、[SONIC](../models/sonic.md)、[Dyna](1991-dyna.md)、[DAgger](2010-dagger.md)、[Dreamer](2020-dreamer.md)、[DayDreamer](2022-daydreamer.md)
- 代码：[unitree-rl-gym](../code/unitree-rl-gym.md)、[unitree-rl-lab](../code/unitree-rl-lab.md)、[mujoco](../code/mujoco.md)、[legged-gym](../code/legged-gym.md)
- 数据：[UMI](../datasets/umi.md)
- 专题：[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills](https://arxiv.org/abs/1804.02717)，v1 2018-04-08，v3 2018-07-27；SIGGRAPH 2018 / ACM TOG；[HTML v3](https://arxiv.org/html/1804.02717v3)；§4–§7、Table 3
- 项目页：[xbpeng.github.io/projects/DeepMimic/index.html](https://xbpeng.github.io/projects/DeepMimic/index.html)
- 代码：[xbpeng/DeepMimic](https://github.com/xbpeng/DeepMimic)（`HEAD` `1f915c5`，2026-12-25 查询）
- 数据出处：30 Hz 控制 / 1.2 kHz Bullet、60M samples / ~2 天 8 核 CPU / 纯 CPU、四类角色、Table 3 技能与模仿质量均摘自论文 PDF v3。
