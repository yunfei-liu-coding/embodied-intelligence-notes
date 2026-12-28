---
type: model
title: "LARA: Latent Action Representation Alignment for Vision-Language-Action Models"
venue: "ICML 2026"
year: 2026
url: "https://arxiv.org/abs/2606.07100"
tags: [lam, latent-action, vla, representation-alignment, diffusion-transformer, dit, bigai, joint-training]
created: 2026-12-25
updated: 2026-12-28
---

# LARA：把 latent action 和扩散 VLA 的 DiT 中间特征对齐，联合训练互相纠偏

LARA（Latent Action Representation Alignment）是 BIGAI（北京通用人工智能研究院 State Key Lab of General AI）与北京大学的工作：Mengya Liu、Baoxiong Jia、Jiangyong Huang、Jingze Zhang、Siyuan Huang，论文标题 *LARA: Latent Action Representation Alignment for Vision-Language-Action Models*，2026-06-05 放到 arXiv（2606.07100，v2 2026-06-30），发表在 **ICML 2026**。

它针对 LAM 与 VLA 通常**分开训练**的问题：LAM 训练完冻结、VLA 只能被动用它的 latent action 表示，LAM 在 VLA 训练时得不到 grounding。LARA 提出一个**即插即用的联合优化框架**：在扩散 VLA 的 DiT 中间特征 `h_t^θ` 与 LAM 的连续 latent action `z_t` 之间做**表示对齐**（REPA 式 Cosine 相似度），让两边互相受益——LAM 在有动作轨迹时避免学到伪视觉变化，VLA 被 LAM 的前向动力学正则、减少「无效轨迹」幻觉。论文报告在 3 个仿真 + 1 个真机基准上，预训练平均 **~+10%**、后训练增强 **~+5%**、LAM 精炼 **~+15%** 的提升。

- 论文：[LARA: Latent Action Representation Alignment for Vision-Language-Action Models](https://arxiv.org/abs/2606.07100)（[HTML v1](https://arxiv.org/html/2606.07100v1)）
- 项目页：[lmy1001.github.io/ICML26_LARA](https://lmy1001.github.io/ICML26_LARA/)
- 代码：[lmy1001/LARA](https://github.com/lmy1001/LARA)（2026-12-25 查 `HEAD` 为 `bd0701a`）

本笔记依据论文 HTML v1 和项目页写成，我没有运行代码或复现实验。

## 解决什么问题

1. **LAM 与 VLA 解耦**：现有方法（如 [LAPA](lapa.md)、GR00T 用 latent action 标数据）通常先单独训好 LAM，VLA 训练时 LAM 固定或只在数据层面加标签；LAM 不知道下游 VLA 需要什么，可能学到「spurious visual changes」（相机运动、背景变化）而不是真正与动作有关的潜变量；
2. **VLA 缺动力学约束**：扩散 VLA 可能生成看起来合理但**动力学上无效/无效用的动作轨迹**（hallucination of functionally ineffective trajectories）；LAM 学的前向动力学（FDM）可以提供物理/因果正则；
3. 能否**一次联合训练，让两边互利**，并且作为 plug-and-play 模块适用于预训练、后训练增强和 LAM 精炼？

## 方法

### 1）Latent Action Model（LAM）

沿用 **Moto-GPT (Chen et al., 2025b)** 的设计：

- **IDM**：ViT encoder-decoder，从连续帧 `(I_t, I_{t+C})` 学连续 latent action `z_t`；
- **Vector Quantizer**：`z_t^q = Quant(z_t)`，VQ codebook 大小 **128**（离散 token）；
- **FDM**：`Î_{t+C} = FDM(I_t, z_t^q)`，重建未来帧；
- **LAM 损失（Eq. 3）**：`L_LAM = ||I_{t+C} − Î_{t+C}||² + ||sg[z_t^q] − z_t||² + β||z_t^q − sg[z_t]||²`（VQ-VAE 重建 + codebook + commitment，sg = stop-gradient）；
- 该 LAM 在 OXE（Open X-Embodiment）数据上先做重构预训练，再与 VLA 联合或为 VLA 提供对齐目标。

### 2）Diffusion-based VLA 与表示对齐

- VLA 结构：**frozen Eagle-2 VLM**（加 learnable adapters）提 vision-language tokens；**cross-attention DiT** 出动作；为适配多本体，用 per-embodiment MLP 投影 state/action（同 GR00T-N1）；
- 常规 REPA 式对齐（Eq. 5）是对齐一个**冻结**的预训练动作表示 `y_t^pretrain`：`L_RA = −E[CosSim(y_t^pretrain, f_ψ(h_t^θ))]`；
- 但 LARA 认为对齐目标应是**可更新的动作表示**，让 latent action 空间与 VLA 一起演化：
  **LARA 对齐损失（Eq. 6）**：`L_LARA(θ, φ, ψ) = −E[CosSim(z_t^φ, f_ψ(h_t^θ))]`，其中 `z_t^φ = z_t` 是 LAM 的**量化前连续 latent action**（在线、可反传梯度），`h_t^θ` 是 VLA DiT 的中间层特征，`f_ψ` 是投影头；
- **总目标（Eq. 7）**：`L(θ, φ, ψ) = L_ACT(θ) + w1 · L_LARA(θ, φ, ψ) + w2 · L_LAM(φ)`：
  - `L_ACT`：VLA 的 flow-matching / 动作生成损失；
  - `L_LARA`：双向表示对齐；
  - `L_LAM`：LAM 的重建 + VQ 损失（用 `I_{t+C}` 视频对）；
- **双向正则**：对 LAM，对齐让 `z_t` 与 DiT 特征一致，借助动作监督避免「伪视觉变化」；对 VLA，对齐把 LAM 的动力学结构注入 DiT 特征，减少无效轨迹。

### 3）三种用法（Plug-and-play）

1. **Pre-training**：在 OXE 无动作标签视频 + 动作数据上联合预训练 VLA + LAM（LARA full）；
2. **Post-training enhancement**：对已训练好的扩散 VLA（如 **GR00T-N1.6**）加 LARA 目标 + OXE 预训练 LAM 联合后训练（GR00T-N1.6-LARA）；项目页也展示了 π0.5 的后训练结果（附录 B.1）；
3. **LAM refinement**：用 LARA 对齐来优化 LAM，产生更准的 pseudolabel（LARA-LAM）给下游 VLA 用。

## 实验

评测：**LIBERO**（Spatial / Object / Goal / Long）、**SIMPLER-ENV**（Pick Coke Can / Object Movement / Open & Close Drawer）、**GR1-Sim-24(30)**（GR00T N1 的 24 个双臂仿真任务，每任务 30 条演示）、以及自建真机 **G1-Real(50)**（Unitree G1 人形，两个复合任务「Pick Green Tomato and Place in Green Basket」「Grasp Bottle and Pour to Cup」，每任务 50 次试验）。

### 1）预训练对比（Table 1，OXE-Constrained 对比）

| 方法 | LIBERO Spatial / Object / Goal / Long / Avg | SIMPLER Pick / Move / Drawer / Avg |
|---|---|---|
| OpenVLA | 84.7 / 88.4 / 79.2 / 53.7 / **76.5** | 16.3 / 46.2 / 35.6 / **32.7** |
| Octo | 78.9 / 85.7 / 84.6 / 51.1 / 75.1 | 17.0 / 4.2 / 22.7 / 14.6 |
| LAPA | 73.8 / 74.6 / 58.8 / 55.4 / 65.7 | — |
| Moto-GPT | — | 74.0 / 60.4 / 43.1 / 61.4 |
| LARA (DiT-only) | 84.5 / 90.0 / 86.5 / 76.5 / 84.4 | 62.3 / 84.0 / 21.0 / 55.8 |
| **LARA (full)** | **88.0 / 92.0 / 88.5 / 86.0 / 88.6** | **82.3 / 83.7 / 29.5 / 65.2** |

- LARA (full) 相比 LARA (DiT-only，无对齐的 vanilla DiT 预训练)：LIBERO Avg **+5.0%**、SIMPLER Avg **+16.8%**；LARA (full) vs LARA (DiT-only) 在 LIBERO Long 上从 76.5→86.0（+12.4%）、SIMPLER Pick 62.3→82.3（+32.1%）；
- 论文称 pre-training 平均 ~10% 提升；表中与 unconstrained 对比里的 π0-FAST、UniVLA 等数字被截断，我不逐项抄录。

### 2）GR1-Sim 与 G1 真机（Table 2）

| 方法 | GR1-Sim-24 Avg | G1-Real Pick-n-Place (Pick/Place/Full) | G1-Real Grasp-n-Pour (Grasp-Left/Grasp-Right/Pour/Full) | G1-Real Avg |
|---|---:|---|---|---:|
| LARA (DiT-only) | 6.4 | 74.0 / 78.4 / 58.0 | 58.0 / 78.0 / 93.1 / 54.0 | 56.0 |
| **LARA (full)** | **11.4** | 90.0 / 88.9 / 80.0 | 80.0 / 84.0 / 100.0 / 68.0 | **74.0** |
| GR00T-N1.6 | 47.0 | 90.0 / 84.4 / 76.0 | 78.0 / 80.0 / 87.2 / 68.0 | 72.0 |
| **GR00T-N1.6-LARA**（post-train 增强） | **48.5** | 92.0 / 91.3 / 84.0 | 86.0 / 76.0 / 94.4 / 68.0 | **76.0** |

- LARA 自己在真机 G1 上（50 条任务演示）从 DiT-only 的 56.0% 提到 **74.0%**（+32.1% relative）；GR1-Sim 从 6.4→11.4；
- **即插即用后训练**：GR00T-N1.6 + LARA（GR00T-N1.6-LARA）在 GR1-Sim 上 47.0→48.5（+3.2%），在 G1 真机 72.0→76.0（+5.56%），其中 Pick-n-Place Full 76→84、Grasp-Left 78→86、Pour 87.2→94.4；
- 项目页摘要口径：pre-training ~10%、post-training ~5%、LAM refinement ~15%。

### 3）LAM refinement（Table 3，SIMPLER）

用 Moto-GPT 架构在 OXE Fractal 数据上从零训两个 LAM，比较 latent token 给下游 VLA 的效果：

| 方法 | Pick | Move Near | Open Drawer | Close Drawer | Pick Coke Can | Avg |
|---|---:|---:|---:|---:|---:|---:|
| LAM | 36.3 | 61.0 | 25.7 | 38.0 | 53.0 | 42.8 |
| **LARA-LAM** | **41.0** | **63.7** | **29.3** | **53.7** | **59.7** | **49.5** |

- LARA-LAM 平均 **+15.7%** relative；其中 Close Drawer +41.3%；
- 项目页：attention map 可视化显示，LARA-LAM 的 latent action 更聚焦在机器人/操作区域，说明对齐减少了伪视觉变化。

### 4）消融（附录 B.2）

- 比较了不同的对齐损失设计（单向/双向、对齐目标用 `y^pretrain` 还是 `z_t`、权重 w1/w2 等）；论文结论是双向、用在线连续 `z_t` 对齐 DiT 特征最有效。

## 局限

- **计算约束下的大规模预训练未做**：论文自述因 compute 限制，**没有在所有开放数据集上做 full-scale 预训练**，留作 future work；
- **仿真对比中 LARA 的 baseline 设置受限**：主表是 OXE-Constrained 对比（自训可比模型），与 π0-FAST、UniVLA 等 SOTA 的对比数字在不同设置下，不一定直接可比；
- **真机规模小**：G1 真机只有 2 个复合任务 × 50 trials、1 种 Unitree G1 人形、每任务 50 条演示；没有与其他 VLA 的真机大对比；
- **依赖 Moto-GPT LAM 与 Eagle-2 VLM**：LAM 用 ViT encoder-decoder + VQ（codebook 128），VLM 冻结 Eagle-2；不同 LAM/VLM 组合的通用性未充分验证；
- **对齐的「互相受益」解释仍偏定性**：LAM 避免伪视觉变化的证据是注意力可视化/下游涨点，没有严格的因果分解/消融证明双向正则各自贡献多少；
- **额外训练开销**：需要同时跑 LAM（IDM+FDM）+ VLA + 对齐，且 LAM 需视频对 `(I_t, I_{t+C})`；虽然 plug-and-play，但不是零成本；
- **没有解决 action-free 数据在真实场景的分布差**：OXE 仍是带动作标签的数据集（LARA 用了其视频对做 LAM，动作标签做 VLA）；LAM 预训练可以只用视频，但整体效果仍依赖 OXE 这类高质量机器人数据；
- **结果数值绝对值仍有上限**：如 SIMPLER Drawer 只有 29.5（虽然 Move/Pick 高），GR1-Sim 11.4/48.5 也说明复杂双臂任务仍难；
- **还没有与 [LAPA](lapa.md)/[GR00T N1](gr00t-n1.md) 之外的 WAM/世界模型路线对比**：LARA 是 VLA 表示对齐，不是生成式未来预测/规划。

## 我的分析

- **LARA 的核心新意是「让 LAM 与 VLA 一起 co-evolve」**：之前 LAM 像「一次性标注器」——先 VQ-VAE 学好 latent action，再拿来给 VLA 打标签/做预训练目标，之后冻结；LARA 借用 REPA 的 representation alignment 思路，把 LAM 的 `z_t` 与 VLA DiT 中间特征用 CosSim 对齐，并且**两边都在线更新**（`L_ACT + w1 L_LARA + w2 L_LAM`）。这是一个非常自然的思想迁移（图像扩散的 REPA → 动作扩散的 LARA）。
- **和 [LAPA](lapa.md)/[GR00T N1](gr00t-n1.md) 的对比**：
  - LAPA：离散 latent action token → VLM next-token 预测；LAM 与 VLA 是**先后**关系；
  - GR00T N1：用 LAPA 式 latent action + IDM 伪动作给数据打标签，端到端训 VLA + DiT flow matching；
  - LARA：把 LAM 学到的连续 latent action 直接对齐到 DiT 的**中间特征**，联合训练/后训练/精炼 LAM 三种用法；
  - 三者代表 latent action 与 VLA 集成的三种程度：数据标注（GR00T）、目标 token（LAPA）、表示对齐（LARA）。
- **为什么「双向正则」有道理**：LAM 的 IDM/FDM 是在无动作标签视频上学「帧间变化」，容易把相机运动/背景变化当动作（LAPA 论文也观察到 environment-centric actions）；有 VLA 的动作轨迹监督（`L_ACT`）通过对齐反传到 `z_t`，相当于用动作标签去纠正 latent 空间语义。反过来，VLA 扩散生成的动作轨迹如果没有动力学约束可能「看起来对但物理上没用」，FDM 的重建损失/结构通过共享表示给 DiT 提供物理正则。这和 [DreamDojo](dreamdojo.md) 的 latent action + 视频扩散、[UWM](uwm.md) 的 latent action + 视频世界模型是同一大方向的 VLA 侧对应。
- **和 [UWM](uwm.md)/[UVAM](uvam.md) 等 WAM 的对比**：UWM/UVAM 学的是「动作条件视频/世界模型」用于生成与决策；LARA 学的是「VLA 动作策略 + LAM 表示对齐」用于直接执行任务。LARA 不是 WAM（不生成未来视频），但其 LAM 的 FDM 是一个前向视频预测器，为 VLA 提供动力学正则；这可以看作「WAM 的表示学习思想」引入 VLA。
- **数字解读要谨慎**：Table 2 中 LARA (full) 在 G1 真机 74.0% 高于 GR00T-N1.6 的 72.0%，但 LARA (full) 是完整 LARA 预训练 + 后训练，与 GR00T-N1.6 的 baseline 口径不完全一致（GR1-Sim 上 LARA 只有 11.4 vs GR00T-N1.6 47.0，差距巨大——说明 LARA (full) 在小数据 GR1 设置里还没做好）；GR00T-N1.6-LARA 48.5 vs 47.0 才是同 backbone 的 plug-and-play 提升。引用时建议注意。
- **局限本质**：LARA 是一个「方法/框架」论文而非 scaling 模型；compute 限制导致未做 full-scale 预训练，真机只有小规模验证。它最有价值的贡献是把 REPA 式表示对齐引入 latent action + diffusion VLA 的联合训练，给出了一种优雅的 LAM-VLA 耦合方案；后续若在大规模预训练/更多本体上验证，可能成为 latent action 与 VLA 结合的主流训练技巧。

## 相关笔记

- LAM：[LAPA](lapa.md)、[LAPO](lapo.md)、[GR00T N1](gr00t-n1.md)、[Genie](genie.md)、[DreamDojo](dreamdojo.md)
- WAM/世界模型：[UWM](uwm.md)、[UVAM / UVA](uvam.md)、[UniPi](unipi.md)、[Cosmos](cosmos.md)、[Cosmos 3](cosmos3.md)、[Mundo](mundo.md)
- VLA：[π0](pi0.md)、[π0.7](pi07.md)、[π*0.6](pistar06.md)、[OpenVLA 代码笔记](../code/openvla.md)、[OpenVLA-OFT 代码笔记](../code/openvla-oft.md)、[Isaac-GR00T 代码笔记](../code/isaac-groot.md)
- 论文：[RT-2](../papers/2023-rt2.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[HPT](../papers/2024-hpt.md)、[DAgger](../papers/2010-dagger.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[LARA: Latent Action Representation Alignment for Vision-Language-Action Models](https://arxiv.org/abs/2606.07100)，v1 2026-06-05，v2 2026-06-30；[HTML v1](https://arxiv.org/html/2606.07100v1)；ICML 2026；§3–§5、Eq. 3/6/7、Table 1/2/3
- 项目页：[lmy1001.github.io/ICML26_LARA](https://lmy1001.github.io/ICML26_LARA/)
- 代码：[lmy1001/LARA](https://github.com/lmy1001/LARA)（`HEAD` `bd0701a`，2026-12-25 查询）
- 数据出处：codebook 128、Eq. 6/7、LIBERO/SIMPLER/GR1-Sim/G1-Real 数字、+10%/+5%/+15%、Moto-GPT LAM 等均摘自论文 HTML v1 / 项目页。
