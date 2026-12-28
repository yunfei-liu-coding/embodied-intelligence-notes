---
type: paper
title: "World Models (Recurrent World Models Facilitate Policy Evolution)"
venue: "NeurIPS 2018"
year: 2018
url: "https://arxiv.org/abs/1803.10122"
tags: [wam, world-model, model-based-rl, vae, mdn-rnn, cma-es, dream, carracing, vizdoom]
created: 2026-12-25
updated: 2026-12-28
---

# World Models：VAE + MDN-RNN 学世界模型，在「梦」里进化出控制器

World Models 是 David Ha 与 Jürgen Schmidhuber 的工作，2018-03-27 放到 arXiv（1803.10122，v4 2018-05-09），交互式论文页在 [worldmodels.github.io](https://worldmodels.github.io/)，正式发表于 NeurIPS 2018（NeurIPS 版标题为 *Recurrent World Models Facilitate Policy Evolution*）。

核心思想是把 agent 拆成三块：**V（VAE 视觉压缩）→ M（MDN-RNN 预测未来 latent）→ C（极小的线性控制器，用 CMA-ES 进化）**。它第一次清晰展示了：**可以在世界模型「幻觉」出的梦里训练策略，再迁回真实环境**，并且在 CarRacing-v0 上拿到超过此前所有方法的分数。

- 论文：[World Models](https://arxiv.org/abs/1803.10122)
- 项目页（交互式论文）：[worldmodels.github.io](https://worldmodels.github.io/)
- 代码：[hardmaru/WorldModelsExperiments](https://github.com/hardmaru/WorldModelsExperiments)

本笔记依据论文摘要与交互式论文页（含表格数字）写成，我没有运行代码或复现实验。

## 解决什么问题

2018 年前后 RL 的困境：

1. **model-free 方法样本效率极低**：从像素学 CarRacing/Atari 要大量交互；
2. **直接用大网络做策略难训**：credit assignment 问题使策略网络只能做很小；
3. 想利用「先理解世界、再决策」的直觉，但需要一个能压缩高维图像、预测未来的生成模型。

Ha & Schmidhuber 的答案：把复杂度放到**无监督训练的世界模型**（V、M）里，策略 C 只做很小的线性映射，用**进化策略**训练，甚至可以完全在 M 生成的「梦境」里训练 C。

## 方法

### V：V model（VAE）

- 每个时间步把 64×64 的帧压缩成一个 latent 向量 `z_t`（CarRacing `z ∈ R^32`，VizDoom `z ∈ R^64`）；
- 标准 VAE，重建损失 + KL；论文说尽管有损压缩，`z` 保留了帧的关键信息；
- VAE 参数量：CarRacing 4,348,547；VizDoom 4,446,915。

### M：MDN-RNN（混合密度网络 RNN）

- 用 RNN（LSTM）建模 `P(z_{t+1} | a_t, z_t, h_t)`，输出**高斯混合（MDN）**而不是确定性预测——环境本身有随机性，预测分布更合适；
- 采样时的 **temperature `τ`** 控制不确定性：`τ` 低 → 更确定、接近普通 LSTM；`τ` 高 → 梦境更多噪、更「危险」；
- VizDoom 里还同时预测终止标志 `d_{t+1}`：`P(z_{t+1}, d_{t+1} | a_t, z_t, h_t)`，这样梦里也会「死」；
- MDN-RNN 参数量：CarRacing 422,368；VizDoom 1,678,785。

### C：Controller

- 极小的**单层线性模型**：`a_t = W_c [z_t; h_t] + b_c`，输入是 V 的 `z_t` 和 M 的隐状态 `h_t` 拼接；
- 参数量只有 867（CarRacing）/ 1,088（VizDoom）；
- 用 **CMA-ES**（Covariance-Matrix Adaptation Evolution Strategy）进化参数，而不是反向传播；论文的理由：credit assignment 难时进化策略更稳健，且参数量只有几百到几千时 CMA-ES 很合适；
- 只有 C 能看到 reward。

### 训练流程（CarRacing）

1. 用随机策略收集 10,000 条 rollout；
2. 训练 VAE（V）把每帧编码成 `z ∈ R^32`；
3. 训练 MDN-RNN（M）建模 `P(z_{t+1} | a_t, z_t, h_t)`；
4. 用 CMA-ES 进化 C，最大化 rollout 的期望累计奖励。

### 训练流程（VizDoom: Take Cover，含「梦里训练」）

1. 随机策略收集 10,000 条 rollout；
2. 训练 VAE 得 `z ∈ R^64`；
3. 训练 MDN-RNN 建模 `P(z_{t+1}, d_{t+1} | a_t, z_t, h_t)`；
4. **在 M 生成的虚拟环境（dream）里**用 CMA-ES 进化 C 最大化生存时间；
5. 把在梦里学到的策略直接迁回真实 Gym 环境评测。

论文还讨论了 **iterative training**：可以用学到的策略继续收集数据、改进 M，形成「模型 → 策略 → 更多数据 → 更好的模型」循环；以及 **cheating the world model**：如果 M 不够准，C 会利用模型漏洞（比如在梦里找到游戏 bug 刷分），所以需要在梦里加入不确定性（调高 `τ`）来避免过拟合模型误差。

## 实验

### CarRacing-v0

**只给 64×64 像素**，100 个随机赛道评测。Table（100 random tracks）：

| 方法 | 分数 |
|---|---:|
| DQN | 343 ± 18 |
| A3C (continuous) | 591 ± 45 |
| A3C (discrete) | 652 ± 10 |
| 排行榜最佳（ceobillionaire，未发表） | 838 ± 11 |
| V only（只用 `z`，线性 C） | 632 ± 251 |
| V only + 隐层（用 `z`，MLP C） | 788 ± 141 |
| **Full World Model（`z` 和 `h`）** | **906 ± 21** |

- 只用 V 的 `z` 做线性控制只有 632，接近 A3C 水平；说明 `z` 只是单帧静态表示、没有预测能力；
- 把 M 的隐状态 `h` 拼进来（Full World Model）后到 906 ± 21，**超过人类排行榜最佳 838 ± 11**；论文据此宣称解决了该任务；
- 注意：CarRacing 的 C 是在**真实环境**里进化的（V、M 作为特征提取/预测器），不是纯梦里训练。

### VizDoom: Take Cover

任务：躲避对面怪物射来的火球，没有显式 reward，reward 用生存时间；每次 rollout 最长 2100 步（约 60 秒），平均 100 次连续 rollout 生存 > 750 步（约 20 秒）算解决。策略**只在梦里训练**，然后迁到真实环境：

| temperature τ | Dream 生存时间 | 真实环境生存时间 |
|---|---:|---:|
| 0.10 | 2086 ± 140 | 193 ± 58 |
| 0.50 | 2060 ± 277 | 196 ± 50 |
| 1.00 | 1145 ± 690 | 868 ± 511 |
| 1.15 | 918 ± 546 | **1092 ± 556** |
| 1.30 | 732 ± 269 | 753 ± 139 |
| 随机策略 | — | 210 ± 108 |
| Gym 排行榜 | — | 820 ± 58 |

- **关键发现**：`τ` 太低（0.1/0.5）时梦里分数极高但真实环境惨败——C 过拟合了 M 的确定性漏洞（论文提到 `τ=0.1` 时 M 退化成近似确定性 LSTM，火球根本不出现）；
- `τ = 1.15` 时梦更嘈杂但迁移最好，真实环境 **1092 ± 556**，超过排行榜 820 ± 58；`τ = 1.30` 更稳但更保守（方差更小）；
- 说明在梦中训练时，**世界模型的不确定性/温度是一个关键可调项**，适度加噪能让策略更鲁棒。

### 消融结论

- `h` 的加入大幅提升（632 → 906）：**M 的隐状态携带了时间/预测信息**，对控制有用；
- C 用隐层 MLP 比线性好一些（788），但仍不如加 `h`；
- 梦里训练的迁移高度依赖 `τ` 的选择。

## 局限

- **任务简单、规模小**：CarRacing、VizDoom 都是 2018 年的小游戏环境，64×64 像素，无真机、无多任务、无语言；
- **M 的容量有限**：RNN 世界模型只能记忆有限历史，长时程/复杂动力学难；
- **梦与现实差距**：`τ` 实验直接暴露了「策略会利用模型误差」的问题，iterative training 也只是缓解；
- **奖励与任务绑定**：C 只为单个任务进化；M 不包含 reward 建模（VizDoom 用生存时间，CarRacing 用游戏分数），跨任务泛化弱；
- **没有规划**：C 是反应式策略，不在 latent 里搜索/规划；
- **与现代 WAM 的差距**：没有扩散/Transformer、没有互联网视频预训练、没有动作 token；它是概念先驱而非可扩展方案。

## 我的分析

- **最大的贡献是「dream training」的范式**：先学一个可采样的世界模型，在里面训练策略，再迁回现实。这个 idea 直接影响了后来的 Dreamer 系列（[PlaNet](2019-planet.md) → [Dreamer](2020-dreamer.md) → [DreamerV2](2021-dreamerv2.md) → [DayDreamer](2022-daydreamer.md) 真机 → [DreamerV3](2023-dreamerv3.md)），以及今天视频生成/世界模型用于策略学习的一整条路线。
- **V、M、C 的分工**：把「感知压缩」和「未来预测」都放进无监督世界模型，让策略小到只有几百参数、用 CMA-ES 就能进化。这是一个非常干净的工程分解；但反面是 C 的能力上限低，无法表达复杂/多任务策略——后续 Dreamer 用 actor-critic 替代了 CMA-ES + 线性 C。
- **和 PlaNet 的对比**：World Models（2018）用 VAE + MDN-RNN + 进化策略；PlaNet（2019）用 RSSM + CEM 在线规划。两者都从像素学 latent 动力学，但 PlaNet 的 RSSM 同时有确定性和随机状态，并且**奖励被显式建模**，规划时直接优化预测奖励；World Models 的 C 是学出来的策略、不在 latent 里规划。数据量上 World Models 用 10,000 条随机 rollout 学 V/M，PlaNet 用 1,000 条带探索策略的 episode 在 6 个 DMControl 任务上就到 D4PG 水平——后续方法的样本效率明显更高。
- **和 SimPLe 的对比**：[SimPLe](2019-simple.md)（2019）用视频预测 + PPO 在 Atari 上做 model-based RL；World Models 是 VAE + MDN-RNN + CMA-ES 在小游戏上。两者都说明「学环境模型能省交互」，但 SimPLe 用像素级视频预测，World Models 用 latent 级预测 + 生成式采样。
- **温度 τ 的洞察今天依然成立**：训练策略时给世界模型加不确定性/噪声来防「reward hacking 模型漏洞」，和现在 WAM/视频生成模型里讨论的 compounding error、dream 与 real gap 是同一个问题；[DayDreamer](2022-daydreamer.md) 在真机上就强调 online 学模型来持续修正模型误差。
- **对现代 WAM/VLA 的位置**：它属于「世界模型 → 想象中训练策略」这条线；而现在的 WAM（[Cosmos Policy](../models/cosmos-policy.md)、[Lingbot-VA](../models/lingbot-va.md)、[UWM](../models/uwm.md)）更多是「用大规模视频/动作数据预训练一个可生成/可预测的世界表示，再直接出动作」，不再依赖 reward 和进化策略。但「压缩感知 + 预测未来 + 决策」的三段式仍是理解 WAM 的最直观入口。

## 相关笔记

- 论文：[PlaNet](2019-planet.md)、[Dreamer](2020-dreamer.md)、[DreamerV2](2021-dreamerv2.md)、[DayDreamer](2022-daydreamer.md)、[DreamerV3](2023-dreamerv3.md)、[SimPLe](2019-simple.md)、[Diffuser](2022-diffuser.md)
- 模型：[UniPi](../models/unipi.md)、[UWM](../models/uwm.md)、[UVAM / UVA](../models/uvam.md)、[Kairos](../models/kairos.md)、[Cosmos Policy](../models/cosmos-policy.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[World Models](https://arxiv.org/abs/1803.10122)，v1 2018-03-27，v4 2018-05-09；NeurIPS 2018（NeurIPS 版标题 *Recurrent World Models Facilitate Policy Evolution*）
- 项目页（交互式论文，含全部表格数字）：[worldmodels.github.io](https://worldmodels.github.io/)
- 代码：[hardmaru/WorldModelsExperiments](https://github.com/hardmaru/WorldModelsExperiments)
- 数据出处：CarRacing 906 ± 21（100 random tracks）、V only 632 ± 251 / 788 ± 141；VizDoom τ 表（dream vs 真实生存时间）、Gym 排行榜 820 ± 58；参数计数表均摘自交互式论文页。
