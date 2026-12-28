---
type: model
title: "Learning Latent Action World Models In The Wild"
venue: "arXiv 2601.05230"
year: 2026
url: "https://arxiv.org/abs/2601.05230"
tags: [lam, world-model, latent-action, v-jepa, meta, fair, in-the-wild-video, yt-temporal-1b, planning, cem]
created: 2026-12-25
updated: 2026-12-28
---

# Learning Latent Action World Models In The Wild：在野生视频上学 latent action 世界模型

这是 **FAIR at Meta**（+ Inria、NYU）的工作：Quentin Garrido、Tushar Nagarajan、Basile Terver、Nicolas Ballas、Yann LeCun、Michael Rabbat，论文标题 *Learning Latent Action World Models In The Wild*，2026-01-08 放到 arXiv（2601.05230，v2 2026-01-20，37 页 / 25 图）。

它把 latent action world model 从「简单机器人仿真 / 游戏 / 操作数据」扩展到 **in-the-wild 自然视频（YouTube/Temporal-1B、Kinetics、RECON 等）**：用冻结 **V-JEPA 2-L** 视频编码器得到表示 `s_t`，联合训练 **IDM `g_φ`（s_t, s_{t+1} → z_t）** 和 **世界模型（前向动力学）`p_ψ(s_{0:t}, z_t) → s_{t+1}`**；重点是**连续但受限的 latent action（信息正则 Sparse / Noisy）优于常见 VQ 离散化**，能捕获「人进入房间」这类复杂动作并在视频间迁移；在没有共同本体的情况下 latent action 会**局部化在相机相对空间**；训练一个小 controller 把已知动作映射到 latent action 后，**latent action 可以作为通用接口，用 CEM 规划达到与 action-conditioned 基线相近的性能**。

- 论文：[Learning Latent Action World Models In The Wild](https://arxiv.org/abs/2601.05230)（[HTML v2](https://arxiv.org/html/2601.05230v2)）
- 项目页/代码：future.md 里给出的 `yuchensun.github.io/latent-action-worlds/` 与 `yuchensun/latent-action-worlds` 在 2026-12-25 查询时分别是 **404 / GitHub 仓库不存在**，论文 HTML 也没有公开链接，所以本笔记只基于 arXiv 论文。

本笔记依据论文 HTML v2 写成，我没有运行代码或复现实验。

## 解决什么问题

世界模型可预测「动作的后果」，但通常需要**动作标签**，难以 scale。Latent action model（LAM）能从视频里学动作空间，但已有工作主要针对：

- 简单机器人仿真（如 Procgen / DeepMind Control）
- 视频游戏（[Genie](genie.md)）
- 操作数据（[LAPO](lapo.md)、[LAPA](lapa.md)、AdaWorld 等）

In-the-wild 视频（YouTube / Kinetics / RECON）带来新的挑战：

1. **环境噪声/外源变化**：树叶摇动、相机抖动、路人经过等，都可以被 IDM 编码进 latent action，造成「cheating」或假动作；
2. **没有共同本体（no common embodiment）**：不同视频里动作的语义完全不同（人走路 vs 相机移动 vs 手操作），latent action 如何对齐；
3. **信息泄漏 / 复制下一帧的风险**：若 latent action 容量太大，IDM 可以编码整张 future frame；
4. **怎么评估**：没有动作标签，如何知道自己学到了「动作」而不是「重建捷径」。

## 方法

### 表示与模型

- **编码**：视频 `V` 表示成 `s_{0:T-1}`——用**冻结的 V-JEPA 2-L** 帧因果视频编码器（frame causal encoder）在 latent 空间操作；
- **IDM `g_φ`**：`z_t = g_φ(s_t, s_{t+1})`，预测 latent action；
- **世界模型 `p_ψ`**：预测 `s_{t+1}`，损失 `L_t = ||s_{t+1} − p_ψ(s_{0:t}, z_t)||_1`；
- `p_ψ` 实现为 **ViT-L + RoPE** 位置编码；用 **AdaLN-zero** 做 latent action 条件（按帧条件化）；
- **latent action `z_t`：128 维连续向量**（default）；
- IDM + 世界模型**联合训练**，teacher forcing；数据 **YouTubeTemporal-1B**（Zellers et al., 2022），训练时冻结 V-JEPA、只训 IDM/世界模型。

### 对 latent action 的信息约束（三种数据编码）

- **Sparse（稀疏）**：L1 稀疏正则（默认 `λ_l1 = 0.01`）；
- **Noisy（加噪）**：向 latent action 加噪声（`β = 5×10⁻⁵`）；
- **Discrete（离散）**：VQ（vector quantization），类似 Genie/LAPA/UniVLA 的做法——作为对比。

关键发现（摘要）：**连续但受限的 latent action 能捕获 in-the-wild 视频的复杂动作，而常见 VQ 离散化做不到**（例如「人进入画面」这种动作，Sparse/Noisy 能重建，Discrete 不能）。

### 评估协议（无动作标签下如何检验）

1. **Future leakage**（Table 1）：人为制造「场景切换」（把视频两端交换），看预测误差是否上升。若 latent 完美编码下一帧，切换 scene 不会有误差 spike；所有模型误差 **>2×**，说明没有 cheating；
2. **Action transfer / cycle consistency**（Table 2）：在视频 1 上推断 latent action，应用到视频 2；再反推/应用回视频 1。误差只小幅增加，说明 latent action **可迁移且可重新推断**；2 秒预测 LPIPS 在 Kinetics（人类活动）和 RECON（导航）上只增加 1.03–1.34×；
3. **Action localization**：可视化 latent action 对画面 patch 的 attention / 影响，发现学到的动作**相对相机局部化**（例如让某位置的人向左移动），因为缺少共同本体时动作通常局部作用于空间某区域；
4. **Action transfer examples**：把「人进入房间」等动作从一个视频迁移到另一个视频，能把环境变化跨视频转移。

### 规划：latent action 作为通用接口

- 训练一个 **Controller `c(a, s)`**：把已知动作（真实机器人动作 + 可选历史表示）映射到 latent action；只有动作时用 MLP，有动作 + 历史 representation 时用 cross-attention adapter；训练损失 L2；
- **规划**：给定初始帧 + 目标帧（goal state `s_g`），在 horizon `H=3` 上用 **CEM** 优化动作序列：
  `ŝ_{i+1} = p_ψ(ŝ_i, c(a_i, ŝ_i))`，最小化与 `s_g` 的距离；
- 评测任务：V-JEPA 2 家族的规划任务（用 `Δxyz` 目标距离度量）；
- 基线：**V-JEPA 2-AC**（用已知动作训练的 action-conditioned 模型）、Terver et al. 2025 的 V-JEPA 2 最佳模型（上界）。

**结果**：

- 论文说：虽然计划性能低于专门设计的模型，但**学习到的 latent action 世界模型用 CEM 规划可达到与 V-JEPA 2-AC（用真实动作训练）相近的性能**——说明 latent action 可以作为通用接口替代真实动作；
- 有趣的是：**更高容量的 latent action 虽然 rollout 预测质量更差，但规划性能反而最好**；Noisy latent action 的相对规划表现尤其好；
- 附录 D 还比较了用 domain-specific 数据（机器人操作）加入到训练后的效果；在导航任务上也有规划结果。

### 数据/模型/时间 scaling（§8）

- 在 YouTubeTemporal-1B 上增加模型大小、训练时间、训练数据：
  - **IDM 预测**在自然视频上随三者增加都变好；
  - **DROID 上的规划性能**则更 nuanced：**训练时间**显著提升；**模型大小**只在 noisy latent action 时有效；**训练数据**没有显著趋势；
  - 这与 Ye et al. 2025 类似（规划性能随模型 scale 提升不大）；
  - 论文结论：scaling 对「预测/IDM」有效，但对下游 planning 的规律还需进一步研究。

## 局限（§9 自述）

- **固定信息约束系数**：目前 latent action 的信息量约束系数是静态的，而每个视频/动作的复杂度不同（有的甚至是确定性的）；理想情况应按视频复杂度自适应调节，以得到更好校准的 latent action；
- **没有直接在 latent action 空间做 planning 分析**：论文只把 latent action 通过 controller 映射到「真实动作」再规划，还没研究「直接采样 latent action」「在 latent action 空间做 CEM/树搜索」的效果（附录给了初步分析）；
- **规划性能仍低于 domain-specific 模型**：只在相似设置下接近 V-JEPA 2-AC，且 H=3 短 horizon；
- **无共同本体时 latent action 是相机相对局部化的**：跨视频动作迁移/规划需 controller 结合 camera/scene 信息（仅动作不够，target latent 随相机位置变化）；
- **cheating/leakage 没有完全消除**：Table 1 只是「必要非充分」检验；高容量 latent 仍能重建更多场景（质量极差）；
- **训练数据 YouTubeTemporal-1B 是自然人类视频**：与机器人操作的动作空间差异大；DROID 规划说明可以迁移，但没有真机操作/闭环控制实验；
- **没有语言/任务条件**：世界模型只是 `p(s_{t+1}|s_{0:t}, z_t)`，goal 由目标帧表示，没有语言接口；
- **V-JEPA 2-L 冻结编码器**：表示能力受限于冻结 encoder；没有端到端视觉表示学习；
- **没有公开代码/项目页**（截至 2026-12-25）。

## 我的分析

- **这篇是 latent action 路线目前最系统的「野生视频」研究**：它没有提出一个新 SOTA 模型，而是**系统回答了 latent action 能否在 in-the-wild 视频上成立、应该用什么约束、如何评估、能否用于规划**这几个关键问题。其结论对很多相关路线有直接意义：
  - **连续 + 信息约束 > VQ 离散**：这与 Genie/LAPA/UniVLA 的离散 codebook 路线形成对照；论文给的解释是 in-the-wild 动作复杂、离散 codebook 容量/结构不够（「人进入画面」无法用几个离散 code 重建）；
  - **不用共同本体也能学动作**——动作会变成「相机相对、空间局部化」的变换；这与 [UWM](uwm.md)/[LAPO](lapo.md) 的「动作空间对齐」问题意识一致，也解释了为什么在 DROID/机器人任务上需要 controller 做映射；
  - **评估三件套（leakage / transfer / cycle）**非常值得借鉴：在无动作标签时检验 latent action 质量，不能只看重建/感知指标。
- **和 [LAPO](lapo.md) 的对比**：LAPO 用 IDM+FDM+Q 在 Procgen 上恢复离散动作空间结构；LATW 在自然视频上做同样的事，但用**连续+稀疏/加噪**约束，并且加上了**强评估协议 + planning**。两者都发现部分可观测/复杂场景下 latent 空间会碎片化/变难；LATW 更进一步测试了跨视频 action transfer 和 CEM planning。
- **和 [Genie](genie.md) / [LAPA](lapa.md) / [LARA](lara.md) 的关系**：Genie 用离散 codebook（8 codes）做可玩环境；LAPA 用 VQ-VAE token 做 VLA 预训练；LARA 做 LAM-VLA 联合表示对齐；LATW 则指出**在 in-the-wild 视频上离散 VQ 不如连续受限**。这提示「离散 latent action 更适合游戏/低复杂度操作，连续 latent 更适合野生视频」，未来可能需要混合粒度或自适应约束（论文 Limitation 1 也这么讲）。
- **和 [Dyna](../papers/1991-dyna.md)/[PlaNet](../papers/2019-planet.md)/[Dreamer](../papers/2020-dreamer.md) 的关系**：LATW 的世界模型是在 V-JEPA 表示空间做一步/多步预测 + CEM 规划，和 PlaNet/Dreamer 在 latent 空间做 planning 一脉相承，只是 latent 是 V-JEPA 的视觉表示（非任务 RL 表示），latent action 是无监督 IDM 学的（非真实动作），因此它是「Dyna + latent action + 自监督视频表征」的组合。
- **对 WAM 的启发**：现在 WAM 主流是像素/视频扩散（[Cosmos](cosmos.md)、[DreamDojo](dreamdojo.md)、[Puffin-World](puffin-world.md)）或 VLA latent action（[LARA](lara.md)）；LATW 提供另一条「**latent 空间世界模型 + 无监督 latent action + CEM planning**」路线，且证明在非机器人视频上也能规划到接近 action-conditioned 的性能。其瓶颈也很清楚：没有动作标签时动作是相机相对/局部化的、规划 horizon 短、controller 依赖真实动作数据训练、没有语言/任务条件——这些正是后续 WAM 要解决的。
- **数字口径注意**：论文的「规划接近 V-JEPA 2-AC」是短 horizon (H=3)、在 V-JEPA 2 家族的规划任务上；具体数值在附录 C（未逐项抄录）；scaling 里「数据/模型没显著提升 planning」也是作者自己指出的反直觉结果。

## 相关笔记

- LAM：[LAPO](lapo.md)、[LAPA](lapa.md)、[LARA](lara.md)、[GR00T N1](gr00t-n1.md)、[Genie](genie.md)、[DreamDojo](dreamdojo.md)
- WAM/世界模型：[UWM](uwm.md)、[UVAM / UVA](uvam.md)、[UniPi](unipi.md)、[Cosmos](cosmos.md)、[Cosmos 3](cosmos3.md)、[Mundo](mundo.md)、[Puffin-World](puffin-world.md)
- 论文：[Dyna](../papers/1991-dyna.md)、[World Models](../papers/2018-world-models.md)、[PlaNet](../papers/2019-planet.md)、[Dreamer](../papers/2020-dreamer.md)、[Diffuser](../papers/2022-diffuser.md)、[ACVP](../papers/2015-acvp.md)
- VLA：[π0](pi0.md)、[π0.7](pi07.md)、[π*0.6](pistar06.md)、[OpenVLA 代码笔记](../code/openvla.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Learning Latent Action World Models In The Wild](https://arxiv.org/abs/2601.05230)，v1 2026-01-08，v2 2026-01-20；[HTML v2](https://arxiv.org/html/2601.05230v2)；§3–§9、Table 1/2、Appendix A/C/D
- 公开代码/项目页：future.md 给出的 `https://github.com/yuchensun/latent-action-worlds` 与 `https://yuchensun.github.io/latent-action-worlds/` 在 2026-12-25 查询时分别返回仓库不存在 / 404（GitHub Pages 未建立），本笔记未使用代码仓库信息。
- 数据出处：V-JEPA 2-L 冻结编码器、128 维连续 latent、Sparse `λ_l1=0.01` / Noisy `β=5e-5`、Table 1（误差 ×2.1–2.5）、Table 2（transfer LPIPS ×1.03–1.34）、H=3 CEM、YouTubeTemporal-1B 均摘自论文 HTML v2。
