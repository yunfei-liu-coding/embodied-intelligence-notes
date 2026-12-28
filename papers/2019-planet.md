---
type: paper
title: "Learning Latent Dynamics for Planning from Pixels"
venue: "ICML 2019"
year: 2018
url: "https://arxiv.org/abs/1811.04551"
tags: [wam, world-model, model-based-rl, planet, rssm, latent-planning, cem, dmcontrol]
created: 2026-12-25
updated: 2026-12-28
---

# PlaNet（Deep Planning Network）：从像素学 RSSM，在 latent 空间用 CEM 在线规划

PlaNet 是 Danijar Hafner、Timothy Lillicrap、Ian Fischer、Ruben Villegas、David Ha、Honglak Lee、James Davidson 的工作（DeepMind / Google Brain / Google Research / University of Michigan），2018-11-12 首次放到 arXiv（1811.04551，v5 2019-06-04），发表在 ICML 2019。论文标题 *Learning Latent Dynamics for Planning from Pixels*。

它是 DeepMind「从像素做 model-based RL」系列的第一篇：**只用 64×64×3 的相机图像**，学一个同时含确定性和随机性状态的 latent 动力学模型（RSSM），然后在 latent 空间里用 cross-entropy method（CEM）做**在线规划**（不开策略网络）。它是 [Dreamer](2020-dreamer.md) 的直接前身。

- 论文：[Learning Latent Dynamics for Planning from Pixels](https://arxiv.org/abs/1811.04551)
- 项目页：[danijar.com/project/planet](https://danijar.com/project/planet/)
- 代码：[google-research/planet](https://github.com/google-research/planet)（TensorFlow + TensorFlow Probability；2026-12-25 查 `HEAD` 为 `c04226b`）

本笔记依据论文正文（HTML v5）和公开资料写成，我没有运行代码或复现实验。

## 解决什么问题

从像素（高维、部分可观测）学一个**足够准、能用来做多步规划**的动力学模型，一直是难点：

1. 纯确定性 RNN 动力学在部分可观测环境下无法表达随机性（初始状态、遮挡、噪声都从 agent 视角看是随机的），多步预测会发散；
2. 纯随机 latent 状态空间模型（SSM）缺少长时记忆，难以记住出视野的信息；
3. 直接在像素空间做 MPC 太贵，需要压缩到紧凑的 latent 空间去搜索动作。

PlaNet 的答案：**RSSM（确定性循环状态 + 随机状态）+ latent overshooting（多步变分目标）+ latent 空间 CEM 规划**。

## 方法

### 动力学模型：RSSM（Recurrent State-Space Model）

- **确定性状态** `h_t = f(h_{t-1}, s_{t-1}, a_{t-1})`（GRU），负责跨多步记忆；
- **随机状态** `s_t ~ p(s_t | h_t)`（对角高斯先验），负责表达从 agent 视角的随机性；
- **编码器 / 滤波后验** `q(s_t | h_t, o_t)`：CNN 从当前图像和隐状态推断后验；
- **观测模型** `p(o_t | h_t, s_t)`：转置卷积重建图像（提供丰富训练信号，但**规划时不用**）；
- **奖励模型** `p(r_t | h_t, s_t)`：规划时用到的 reward 预测。

模型只有 64×64×3 图像输入，状态、动作、奖励全部从数据中学。

### 训练目标：ELBO + latent overshooting

- 基础是变分下界（ELBO）：重建项 + KL(后验 ‖ 先验)，加奖励预测的负对数似然；
- **latent overshooting**：标准 ELBO 只对 1 步预测施加 KL；PlaNet 提出对 1 ≤ d ≤ D 的**所有距离 d 的多步预测**都加 KL 约束（把 d 步 prior 预测与对应后验比较，取平均），让模型在 planning horizon 上都保持准确。它比 observation overshooting（解码多步图像）便宜得多，适用于图像领域；
- 实现上使用 TensorFlow Probability。

### 数据收集与训练循环

- 先用 **S = 5** 个随机动作的 seed episode 初始化数据集；
- 交替：训练 C = 100 个更新步 → 用当前模型规划、执行 **1 个 episode** 并加入数据集（执行时加 `ε ~ N(0, 0.3)` 的高斯探索噪声）；
- 动作重复 R 步（降低有效 planning horizon）：cartpole R=8，reacher R=4，cheetah R=4，finger R=2，cup R=4，walker R=2；
- 训练使用 replay 里的序列 chunk，batch 更新。

### 规划：latent 空间 CEM（在线）

- 维护一个对角高斯信念 `a_{t:t+H} ~ Normal(μ, σ²I)`，初始为零均值、单位方差；
- 每次迭代采 **J = 1000** 条候选动作序列，在模型 latent 空间里 rollout，评估预测奖励总和；
- 取 top **K = 100** 条重新拟合信念，共 **I = 10** 次迭代；
- 只执行均值序列的第一步（receding horizon / MPC），下一时刻**重新**从零均值单位方差开始（避免陷入局部最优）；
- planning horizon **H = 12**。

## 实验

**任务**：DeepMind Control Suite 的 6 个**纯图像**连续控制任务，只给 64×64×3 第三人称图像：

| 任务 | 难点 |
|---|---|
| Cartpole Swing Up | 长规划 horizon，车出视野时还要记住 |
| Reacher Easy | 只有重叠时给稀疏奖励 |
| Cheetah Run | 状态/动作空间大 |
| Finger Spin | 手指与物体接触动力学 |
| Cup Catch | 只有接住球时给稀疏奖励 |
| Walker Walk | 先站起再行走，落地碰撞难预测 |

**对比**：A3C（proprioceptive，100,000 episodes）、D4PG（pixels，100,000 episodes，finger 除外），以及用**真实 simulator 动力学**跑同样 CEM（作为上界估计）。Table 1（5 seeds × 10 trajectories 的最终性能）：

| 方法 | 模态 | Episodes | Cartpole | Reacher | Cheetah | Finger | Cup | Walker |
|---|---|---|---:|---:|---:|---:|---:|---:|
| A3C | proprio | 100,000 | 558 | 285 | 214 | 129 | 105 | 311 |
| D4PG | pixels | 100,000 | 862 | 967 | 524 | 985 | 980 | 968 |
| **PlaNet** | pixels | **1,000** | 821 | 832 | 662 | 700 | 930 | 951 |
| CEM + true simulator | state | 0 | 850 | 964 | 656 | 825 | 993 | 994 |

关键结论（论文正文）：

- 100 个 episode 内 PlaNet 就超过训练了 100,000 episodes 的 A3C（全部 6 个任务）；
- 500 episodes 后达到与 D4PG（100,000 episodes、pixels）相近的性能（finger 除外）；在 cheetah run 上相对 D4PG 最终性能提升 **26%**；
- 摘要/引言口径：**平均约 200× 更少的环境交互，计算时间相近**；单张 V100 上训练 10–20 小时（按任务）；
- CEM + 真实动力学在多数任务上更高（如 finger 825、cup 993），说明**学习到的 latent 模型仍有差距**，尤其是接触/稀疏任务。

**消融与诊断**：

- **模型设计**（Fig. 3）：RSSM（确定+随机）> 纯确定性 GRU > 纯随机 SSM；论文说**去掉随机部分 agent 根本学不会**，确定性部分负责长时记忆，随机部分给规划提供安全边际/处理部分可观测；
- **latent overshooting** 带来更长 horizon 的预测精度；
- **state diagnostics**：冻结动力学模型后，用线性/小网络预测真实位置、速度、奖励，开环预测仍准确，说明控制相关信息确实在 latent 里；
- **单 agent 全任务**：一个 PlaNet 不加 task ID、只靠图像推断当前任务，能学会全部 6 个任务，但比单任务 agent 学得慢。

## 局限

- **在线规划贵**：每步都要跑 10×1000 次 latent rollout，实时控制受限；这正是 [Dreamer](2020-dreamer.md) 改学 actor-critic 的动机。
- **规划 horizon 短（H=12）**：需要靠 action repeat 降低有效 horizon；长时程、稀疏奖励任务（如 humanoid）困难。
- **模型误差**：CEM + 真实动力学全面高于 PlaNet（finger 825 vs 700、cup 993 vs 930），说明 latent 模型在接触和稀疏奖励场景预测不准。
- **仍用图像重建**：64×64 简单背景下可行；复杂真实场景、纹理/背景干扰未验证。
- **任务与规模有限**：6 个 DMControl 仿真任务，无真机、无多任务语言条件、无大规模视频预训练。
- **不含现代 VLA/WAM 要素**：没有动作 token、没有 VLM、没有跨本体数据。

## 我的分析

- **PlaNet 的核心贡献是 RSSM**：把「确定性记忆 + 随机状态」拆开，既解决了部分可观测下多步预测的随机性问题，又能记住出视野的信息。这个结构被 Dreamer 系列一直沿用到 [DreamerV3](2023-dreamerv3.md)，也是后面 [DayDreamer](2022-daydreamer.md) 能上真机的模型基础。
- **latent overshooting 是「为规划而训练」**：普通 ELBO 只保证 1 步预测准，但规划需要 12 步都准。PlaNet 用多步 KL 直接对齐这个需求——这个思路和后来 [Kairos](../models/kairos.md) 的 control-sufficient state、[UWM](../models/uwm.md) 的 latent 预测目标问题意识相同：**世界模型该对控制相关的多步预测负责**。
- **PlaNet vs Dreamer 的分水岭**：PlaNet 是「学模型 + 搜索式规划」，Dreamer 是「学模型 + 学价值函数 + 解析梯度」。PlaNet 的性能上界受 CEM 的采样与 horizon 限制，计算随每步规划增长；Dreamer 把计算挪到训练时的 latent imagination，推理便宜且能传播更长的价值信息。两者在 Table 1 里 PlaNet 已经很强（1000 episodes 追上 D4PG 100,000 episodes），说明**从像素学 latent 动力学的数据效率优势是真实的**。
- **和 [SimPLe](2019-simple.md)、[World Models](2018-world-models.md) 的对比**：World Models 是 VAE + MDN-RNN + 在小 latent 里进化策略（dream 训练策略）；SimPLe 是视频预测 + PPO；PlaNet 是 RSSM + CEM 规则规划。PlaNet 的 latent 状态是为预测奖励/规划学出来的（有 reward model），而不是纯重建，结果上三者都在离散/连续控制上证明了「先学模型再行动」的样本效率。
- **对现代 WAM 的启发**：PlaNet 的「latent 空间规划」与今天的 [Cosmos Policy](../models/cosmos-policy.md)、[Lingbot-VA](../models/lingbot-va.md) 的「视频/latent rollout 作为规划」在精神上同源，区别是现代方法用大规模视频/动作数据预训练、不再依赖手工 reward model 和 CEM；但「模型要能准确预测多步 reward」「规划在 latent 而非像素」仍是核心工程问题。

## 相关笔记

- 论文：[Dreamer](2020-dreamer.md)、[DreamerV2](2021-dreamerv2.md)、[DayDreamer](2022-daydreamer.md)、[DreamerV3](2023-dreamerv3.md)、[SimPLe](2019-simple.md)、[World Models](2018-world-models.md)、[Diffuser](2022-diffuser.md)
- 模型：[UWM](../models/uwm.md)、[UVAM / UVA](../models/uvam.md)、[Kairos](../models/kairos.md)、[Cosmos Policy](../models/cosmos-policy.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Learning Latent Dynamics for Planning from Pixels](https://arxiv.org/abs/1811.04551)，v1 2018-11-12，v5 2019-06-04；[HTML v5](https://arxiv.org/html/1811.04551v5)；ICML 2019 (PMLR 97)
- 项目页：[danijar.com/project/planet](https://danijar.com/project/planet/)
- 代码：[google-research/planet](https://github.com/google-research/planet)
- 数据出处：Table 1、§5 实验设置与 §4 规划参数均摘自论文 HTML v5；200× 为论文引言原话（"on average 200× less environment interaction and similar computation time"）。
