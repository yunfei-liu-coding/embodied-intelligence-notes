---
type: model
title: "Learning to Act without Actions (LAPO)"
venue: "ICLR 2024 (Spotlight)"
year: 2023
url: "https://arxiv.org/abs/2312.10812"
tags: [lam, latent-action, unsupervised, world-model, inverse-dynamics, rl, procgen, vq, iclr]
created: 2026-12-25
updated: 2026-12-28
---

# LAPO（Latent Action Policies）：只从视频的「观测变化」里恢复动作空间、世界模型和策略

LAPO 是 Dominik Schmidt（Weco AI / UCL）与 Minqi Jiang（FAIR at Meta AI）的工作，论文标题 *Learning to Act without Actions*，2023-12-17 放到 arXiv（2312.10812，v2 2024-03-27），发表在 **ICLR 2024（Spotlight）**。

它的核心问题：**互联网上最多的具身行为数据是视频，但视频没有动作标签**，现有模仿学习/离线 RL 都需要 action/reward 标签。LAPO 提出：仅从观测到的状态变化中，用**逆动力学（IDM）+ 前向动力学（FDM）的预测一致性**学一个**连续 latent action 空间**，然后在此空间里做行为克隆得到 latent policy；再用极少量带动作标签的数据（约 200 条 transition）学一个 latent→true action decoder，或直接在线微调，就能把 latent policy 变成专家级策略。在 **Procgen 16 个程序化生成游戏**上，LAPO 学到的 latent action 空间**结构上对齐真实动作空间**（零动作标签）。

- 论文：[Learning to Act without Actions](https://arxiv.org/abs/2312.10812)（[HTML v2](https://arxiv.org/html/2312.10812v2)）
- 代码：[schmidtdominik/LAPO](https://github.com/schmidtdominik/LAPO)（2026-12-25 查 `HEAD` 为 `c3844f7`）

本笔记依据论文 PDF v2 写成，我没有运行代码或复现实验。

## 解决什么问题

- **网页级视频没有动作标签**：无法直接做 behavior cloning / offline RL；
- 之前的「从观测学模仿」（IfO，如 ILPO / Edwards et al. 2019；Torabi et al. 2018 等）要么需要一些带动作标签的数据训练 IDM，要么只在单个任务/单个 level 上有效，在视觉多样、程序化生成的环境里策略会 collapse；
- **理论问题**：给定观测转移 `(o_t, o_{t+1})`，能否**无监督地恢复动作空间的结构**（不只是预测下一帧），并用它学策略/世界模型？

## 方法

### 潜动作表示：IDM + FDM 的预测一致性

- **IDM（inverse dynamics model）** `q(z_t | o_t, o_{t+1})`：观察 `o_t, o_{t+1}` 预测 latent action `z_t`；
- **FDM（forward dynamics model / world model）** `p(o_{t+1} | o_t, z_t)`：只看 `o_t` 和 latent action `z_t`，重建 `o_{t+1}`；
- **关键**：FDM 看不到 `o_{t+1}`，只能通过量化的 `z_t` 接收转移信息——所以 `z_t` 必须编码「为了预测下一帧所需的动作信息」；IDM 只通过 VQ 量化瓶颈传信息给 FDM，形成**信息瓶颈**；
- 训练目标 = `o_{t+1}` 的重建损失 + **VQ 量化损失**（codebook/commitment，straight-through gradient）；因此 `z_t` 是**离散化的连续潜变量**；
- 这套「IDM→z→FDM 重建」与 [LAPA](lapa.md) 的 VQ-VAE 思想同源，但 LAPO 把它用作 **RL 的潜动作空间 + 世界模型**（FDM 就是可预测 `p(o'|o,z)` 的世界模型），而不只是给 VLM 预训练打标签。

### 潜动作策略与下游使用

1. **用自己的 IDM 给无动作视频每条 transition 打 latent action 标签**；
2. **在 `(o_t, z_t)` 上做 BC**，得到 **latent-action policy** `π_latent(o_t)`；
3. **部署/微调**（论文展示两条路）：
   - **Offline**：用少量（约 200 条）带真实动作标签的 transition 训练一个 supervised 的 **latent→true action decoder**，解码 latent policy 输出，即可超过 400 万步 PPO 的常规 RL；
   - **Online**：在真实环境里用 PPO 等通用 RL **只微调 latent policy 的最后几层**，能快速适配真实动作空间，恢复甚至超越专家策略。

### 实现细节（Table 1）

- latent action 是 **128 维连续向量**，被切分并量化成 **8 个离散潜变量**（每个 16 维 embedding）；
- VQ 用 2 个 codebook、每个 4 个离散 latents、每个 codebook 64 个 embedding（cfg 细节）；commitment cost 0.05、EMA decay 0.999；
- 策略与 IDM 用 **IMPALA-CNN**（4× channel multiplier）；FDM 用 ResNet U-Net（约 8M 参数）；
- 预训练数据：Procgen expert 数据约 **8M 帧**（专家由 PPO 训 50M 帧得到），只用观测 `(o_n, o_{n+1})`，不用动作/奖励。

## 实验

### 1）latent action 空间对齐真实动作结构（§6.1，Procgen 16 games）

- 用 UMAP 可视化每个 transition 的 latent action（按真实动作上色，忽略 NOOP）：
  - 在 **Dodgeball、Maze、Miner、Plunder、StarPilot** 等游戏里，latent actions 聚成**与真实动作良好对齐的清晰簇**——**零动作标签**就恢复了动作空间结构；
  - 在 **Climber、CoinRun、FruitBot、Jumper、Ninja** 等游戏里，结构更**碎片化**；作者认为这对应**部分可观测性更高**的游戏（像 CoinRun 画面只显示角色周围局部，移动时很多画面内容来自前一帧看不到的区域，导致 FDM 需要记住隐藏信息）；
- 定性展示：Miner 的 latent cluster 对应可解释的移动（FDM 对每个 cluster 生成的下一状态预测图），说明 FDM 确实学到了「动作 → 下一帧」的世界模型。

### 2）latent policy 的下游性能

- **离线解码**：latent policy + 约 **200 条**动作标签 transition 训练的解码器，**超过 4M 步 PPO 的常规 RL**；
- **在线微调**：微调 latent policy 最后几层 + 通用 RL，快速恢复（部分游戏甚至超过）专家性能；
- **对比 ILPO（Edwards et al. 2019）**：ILPO 在 Procgen 上不能稳定学到好的潜动作策略、容易 collapse；论文解释为 ILPO 用 policy 而非 IDM + 高维连续潜空间来解释转移，难以捕捉部分可观测的随机性，而 LAPO 用 IDM + 连续潜向量 + FDM 解决了这一问题（App. A.5 给了 ILPO 在单个 CoinRun level 的结果）。

### 3）分析

- Appendix A.5：ILPO 在超过单个 Procgen level 时崩溃，强调「跨 level/多样视觉的程序化环境」的难度；
- 与 FICC（Ye et al. 2023）的差异：FICC 从观测演示中蒸馏 dynamics，而不是 behavior；LAPO 的目标是同时得到 latent action policy、world model、IDM。

## 局限

- **只在 Procgen**：16 个程序化 2D 游戏，80×80 像素、15 个离散动作；没有机器人/连续高维控制/真实视频实验；
- **部分可观测性会破坏 latent 结构**：高 partial observability 游戏（CoinRun/Ninja 等）latent 空间碎片化，说明 FDM 难以恢复隐藏信息；
- **仍需少量动作标签或在线 RL**：latent policy 本身不能直接在真实环境执行（latent action 无物理意义）；要用 ~200 条标签 transition 解码或在线微调；如果完全没有动作标签/交互，只能停在 latent 空间；
- **需要数据是「专家级」演示**：8M 帧由 PPO expert 生成，用于 BC；不是任意互联网视频（噪声、任务混杂、镜头运动等未验证）；
- **潜在空间是连续/维度固定**：128 维切成 8 个离散潜变量，结构对齐依赖超参（codebook/embedding 数）；没有 scaling 到真实大规模视频；
- **没有语言/多任务接口**：单任务、无语言、无多视角；
- **世界模型 FDM 只用于学习 latent 表示**：没有用它做规划/MPC 或 model-based RL；
- **无真机、无视觉 VLA 规模**：是方法探索，不是可用模型。

## 我的分析

- **LAPO 的理论野心：证明「动作可以从观测变化中被恢复」**。与 LAPA/Genie 用 VQ-VAE 给视频打标签不同，LAPO 更强调 **IDM-FDM 循环一致性 + 信息瓶颈**，并直接检验「latent 空间是否恢复真实动作的簇结构」。这个视角在今天 latent action 研究中仍核心：latent action 到底是对齐真实动作语义，还是只是「能预测下一帧的任意编码」？LAPO 在 Procgen 上给了正面证据（部分游戏对齐、部分碎片化）。
- **和 [LAPA](lapa.md) 的对比**：
  - LAPA：VQ-VAE（NSVQ）→ latent action token → VLM 7B 预训练 VLA → 少量真机微调；
  - LAPO：IDM+FDM 循环重建 → 连续 latent（8×16d）→ BC latent policy → ~200 条标签解码 / 在线 RL 微调；
  - 两者核心思想相同（无动作视频 → 潜动作监督），但 LAPA 面向 VLA/语言操作/真机桌面，LAPO 面向 RL/Procgen 程序化环境；LAPA 用离散 token（方便 VLM next-token），LAPO 用连续潜向量（方便捕获随机性/部分可观测）。
- **和 [Genie](genie.md) 的对比**：Genie 用 ST-transformer + VQ 的 latent action（8 codes）来学「可玩的生成式环境」；LAPO 用 IDM+FDM 的 VQ latent action 来学 policy/world model/IDM。两者都验证「无动作标签学动作」，Genie 把 latent action 当**人机交互按键**，LAPO 把它当 **RL 潜动作空间**。
- **和 [SuperMimic](../papers/2026-supermimic.md)/[Dyna](../papers/1991-dyna.md) 的关系**：LAPO 的 FDM 就是一个前向世界模型 `p(o'|o,z)`，但它不用于 planning/rollout 控制，而只是用来塑造 latent 表示。这算是「世界模型作为表示学习工具」，而不是 model-based RL 的工具。未来可以结合：用 FDM/世界模型在 latent 空间做 planning。
- **局限本质**：LAPO 的核心假设是「专家、单任务、可观测 dynamics 明确」；对真实机器人/互联网视频，镜头运动、人/物体运动混杂、无明确动作边界，latent 空间是否对齐真实控制是未解问题；LAPO 在部分可观测 Procgen 上的碎片化已经预示了这一困难。
- **历史位置**：LAPO（ICLR 2024 Spotlight）是 latent action 这一波（LAPA 2024、Genie 2024、DreamDojo 2026、LARA 2026）里的「理论/方法最干净」的一篇；它把「从视频恢复动作」从直觉变成可分析的对象（action space clustering/identifiability）。对做 world model/robotics 基础模型的研究者，是理解 latent action 与真实动作关系的重要参考。

## 相关笔记

- LAM：[LAPA](lapa.md)、[Genie](genie.md)、[GR00T N1](gr00t-n1.md)、[DreamDojo](dreamdojo.md)
- 世界模型/WAM：[UWM](uwm.md)、[UVAM / UVA](uvam.md)、[UniPi](unipi.md)、[Mundo](mundo.md)、[Cosmos](cosmos.md)
- 论文：[Dyna](../papers/1991-dyna.md)、[DAgger](../papers/2010-dagger.md)、[World Models](../papers/2018-world-models.md)、[PlaNet](../papers/2019-planet.md)、[Dreamer](../papers/2020-dreamer.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Learning to Act without Actions](https://arxiv.org/abs/2312.10812)，v1 2023-12-17，v2 2024-03-27；[HTML v2](https://arxiv.org/html/2312.10812v2)；ICLR 2024 (Spotlight)；§3–§6、Table 1、App. A.5
- 代码：[schmidtdominik/LAPO](https://github.com/schmidtdominik/LAPO)（`HEAD` `c3844f7`，2026-12-25 查询）
- 数据出处：~8M 帧 / 50M PPO expert、128 维 latent / 8×16 离散潜变量、~200 条 labeled transitions 超过 4M PPO 步、16 个 Procgen 游戏与聚类分析均摘自论文 PDF v2。
