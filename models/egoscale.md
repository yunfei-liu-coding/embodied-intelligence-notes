---
type: model
title: "EgoScale: Scaling Dexterous Manipulation with Diverse Egocentric Human Data"
venue: "arXiv 2602.16710"
year: 2026
url: "https://arxiv.org/abs/2602.16710"
tags: [vla, hap, human-video, egocentric, dexterous-manipulation, scaling-law, flow-matching, nvidia, human-to-robot]
created: 2026-12-25
updated: 2026-12-28
---

# EgoScale：用 20,854 小时第一人称人类视频 scaling 灵巧操作 VLA

EgoScale 是 **NVIDIA、UC Berkeley、University of Maryland** 的工作：Ruijie Zheng、Dantong Niu、Yuqi Xie、Jing Wang、Mengda Xu、Yunfan Jiang、Fernando Castañeda、Fengyuan Hu、You Liang Tan、Letian Fu、Trevor Darrell、Furong Huang、Yuke Zhu、Danfei Xu、Linxi Fan（Ruijie Zheng 与 Dantong Niu 为共同一作；NVIDIA GEAR lab），论文标题 *EgoScale: Scaling Dexterous Manipulation with Diverse Egocentric Human Data*，2026-02-18 放到 arXiv（2602.16710 v1）。

它的核心主张：**灵巧操作的人类→机器人迁移本质上是一个 scaling 现象**。EgoScale 用 **20,854 小时带动作标注的第一人称人类视频**（比之前工作大 20×+）预训练一个 flow-based VLA，发现**人类数据量与验证 loss 呈对数线性 scaling law**（`L = 0.024 − 0.003·ln(D)`，R² = 0.9983），而且这个验证 loss **与真机性能强相关**；再经过轻量「对齐人-机 mid-training」（50h 人 + 4h 机）+ 少量机器人后训练，最终策略在 22-DoF 灵巧手上比无预训练基线**平均成功率 +54%**，并展现出 **one-shot 任务迁移**与**跨本体迁移**（Unitree G1 三指手 +30%+ absolute）。

- 论文：[EgoScale: Scaling Dexterous Manipulation with Diverse Egocentric Human Data](https://arxiv.org/abs/2602.16710)（[HTML v1](https://arxiv.org/html/2602.16710v1)）
- 项目页：[research.nvidia.com/labs/gear/egoscale](https://research.nvidia.com/labs/gear/egoscale/)

本笔记依据论文 HTML v1 和项目页写成，我没有运行代码或复现实验。

## 解决什么问题

人类行为是最大的可扩展数据源，但如何用它学**灵巧操作**（高自由度手）还不清楚：

1. **数据量还太小**：之前人类→机器人工作（EgoMimic、DexWild、EgoVLA 等）通常用几十到几百小时人类数据；
2. **手自由度低**：很多工作只做夹爪或低 DoF 手，缺少精细手指关节动作；
3. **人类数据噪声大、没有机器人本体感知**：人类演示来自头戴相机 + 手姿态/SLAM 估计，噪声大；没有 proprioception、动作也不对应机器人；
4. **缺少可预测的 scaling 规律**：人类数据越多是否越好？离线指标能不能预测真机性能？

## 方法

### 人类动作表示（统一到 wrist-level）

- 人类视频采集：**头戴相机 + 两个腕部相机**，30 FPS 第一人称 RGB；
- 用现成 **SLAM + 手部姿态估计** 管线恢复相机运动和手部轨迹；
- 监督动作 = **相对腕部运动（relative wrist motion）** + **重定向到高 DoF 灵巧手的高维手指关节动作（retargeted dexterous hand actions）**；
- 机器人侧：同样的 wrist-level 动作表示（relative wrist motion + hand actions），因此 VLM backbone、relative wrist motion、DiT action expert **完全共享**，只有 embodiment-specific MLP adapters 处理机器人 proprioception 与不同手部动作空间；
- 人类数据没有 proprioception 信号：论文设计上用可学习的「缺失 token」处理（no proprio 时替代），不改变模型结构。

### 模型：flow-based VLA（类似 GR00T N1）

- **VLM backbone** + **DiT action expert**（flow-matching 生成未来动作 chunk）；
- 输入：图像 `I_t` + 语言指令 `l_t` 编码为 vision-language embedding `φ_t`；机器人数据额外输入 proprioceptive state `q_t`；
- 多本体：输入/输出加轻量 **embodiment-conditioned MLP adapters**，用于 G1 + tri-finger hand 等少量附加本体；
- 视觉：头戴 + 两个腕部相机的视角对齐人-机感知。

### 三阶段训练

**Stage I：大规模人类预训练**

- 数据：**20,854 小时**第一人称人类操作视频（多数为 in-the-wild：覆盖 9,869 场景、6,015 任务、43,237 物体）+ **829 小时 EgoDex**（Apple Vision Pro 采集，194 个桌面任务，更精确的腕/手运动学信号）；
- 训练：**100K steps**、**256 张 GB200**、global batch 8,192、lr 5e-5，**全参数解冻**（包括 VLM backbone）以吸收大规模数据；
- 任务：预测 relative wrist motion + retargeted hand actions（flow-matching loss）。

**Stage II：对齐人-机 mid-training**

- 数据：**344 个桌面操作任务**，每任务约 **30 条人类轨迹 + 5 条机器人遥操作轨迹** → 约 **50 小时人类 + 4 小时机器人**；
- 采集配置与 Stage I 一致（同一相机配置、匹配桌面场景），用来把人类预训练的表示锚定到机器人传感/动作空间；
- 训练：50K steps、batch 2,048、lr 3e-5，**冻结 VLM backbone，只更新 vision encoder + DiT action expert**。

**Stage III：任务后训练**

- 在目标任务机器人演示上 fine-tune 10K steps、batch 512、lr 3e-5；
- 用 mid-training 时 vision encoder 冻结（否则解冻以适配新本体）。

### 机器人系统与评测任务

- **Galaxea R1Pro** 双臂轮式人形（固定 base 和 torso，专注双臂操作）+ **22-DoF Sharpa 灵巧手**；
- 5 个高灵巧任务（Fig. 3），每任务 **100 条机器人遥操作演示**（Shirt Rolling 因为可变形操作只需 20 条）：
  - Shirt Rolling：双手交替折叠/卷 T 恤成圆筒再放篮子；
  - Card Sorting：用手指从紧叠牌堆搓出一张卡，按颜色插入正确卡槽；
  - Dexterous Tool Use：Tongs for Fruit Transfer：先拿夹子，再转移水果；
  - 其余两个任务详见论文（本笔记未逐个抄录）；
- 指标：绝对任务成功率 + 细粒度任务完成分数（按阶段 rubric）。

## 实验结果

### 1）预训练 + mid-training 的总体提升（§3.2，RQ1/RQ2）

对比四个 checkpoint：from scratch / 只用 mid-training 数据预训练 / 只用大规模人类数据预训练 / 人类预训练 + mid-training。结论：

- **人类预训练 + mid-training 最好**，在五个灵巧任务上对比无预训练基线**平均成功率 +54%**（摘要口径）；
- 只用 mid-training 数据（50h 人 + 4h 机）预训练 / 只用人类预训练也都有提升，但两者结合最强——说明**大规模人类数据提供先验、对齐 mid-training 提供 grounding**，缺一不可；
- 所有任务上 human pretraining 都带来实质提升。

### 2）人类数据 scaling law（§3.3，RQ3）

用 1k / 2k / 4k / 10k / 20k 小时人类数据分别预训练（stage I），直接 post-train 到下游任务：

- **验证 loss 与数据量呈对数线性关系**：`L = 0.024 − 0.003 · ln(D)`（D = 人类预训练小时数），**R² = 0.9983**；
- **离线验证 loss 强预测下游真机性能**：平均任务完成分数从 **1k h 的 0.30 单调上升到 20k h 的 0.71**，**尚未饱和**；
- 小数据（1k–2k h）早期就过拟合；大数据量稳定单调提升；
- 论文由此论证：**大规模人类数据是可预测的监督源**，可以外推继续 scale。

### 3）对齐 mid-training 实现 one-shot 任务迁移（§3.4，RQ4）

- 后训练时只给**每任务 1 条机器人演示** + 对齐人类演示（每物体 **100 条**人类轨迹）；
- 观察到**涌现式 one-shot 迁移**：在 Fold Towel（mid-training 中见过的任务）上训练，能 one-shot 迁移到 **Fold Shirt**（新任务）；
- 项目页展示了 Midtrain Only / Human Pretrain / Human Pretrain + Midtrain 的对比（预训练 + mid-training 最好）。

### 4）跨本体迁移（§3.5）

- 在 **Unitree G1 + 三指手**上验证：人类预训练的策略相比无人类预训练基线，在两个评测任务上都有 **>30% 绝对成功率提升**；
- G1 从不 from scratch 训练，而是从人类预训练表示经 embodiment adapter + mid-training 适配——说明人类预训练提供了**embodiment-agnostic 的运动先验**，可复用到不同运动学/手型的机器人（尽管训练时用 22-DoF 手）。

### 5）手指动作空间设计（§3.6）

- 论文还研究了人类预训练时手部动作空间的设计（高 DoF 手 vs 低 DoF 手/夹爪 retarget）对下游的影响，发现用高 DoF 手监督能很好迁移到低 DoF 手（附录 D 有手部 retargeting 算法细节）。

## 局限

- **下游仍需真机数据**：摘要原话「Rather than replacing robot data, large-scale human demonstrations dramatically amplify its effectiveness」——每个任务仍需 100 条遥操作演示（Shirt Rolling 20 条）；mid-training 仍需 4h 机器人数据；
- **人类数据噪声与缺失信号**：SLAM + 手姿态估计在无约束野外采集下是噪声的；没有触觉/力/本体感知/精确深度；retarget 到 22-DoF 手也是估计值；
- **训练成本高**：256 张 GB200 × 100K steps（Stage I）+ 50K steps mid-training + 后训练，且需先收集/标注 20,854 小时人类视频；
- **评测规模有限**：5 个灵巧任务，单机（Galaxea R1Pro + 22-DoF Sharpa）；跨本体只有 G1 三指手 2 个任务；one-shot 迁移只展示了 Fold Towel→Fold Shirt 一个例子；
- **任务偏桌面双手操作**：Shirt Rolling 可变形物体、Card Sorting 精细手指等；无移动操作、无全身 loco-manipulation；
- **没有世界模型/规划**：EgoScale 是反应式 flow-based VLA，不预测未来世界、不做 planning；
- **人类数据来源/许可**：20,854h 中多数 in-the-wild 数据（统计与 DreamDojo-HV 相同：9,869 场景/6,015 任务/43,237 物体），加上 EgoDex（829h）；数据许可、采集设备/标注 pipeline 的可复现性需注意；
- **no saturation 但斜率小**：从 1k 到 20k 平均完成分 0.30→0.71，对数线性意味着每翻倍数据增益递减；要更高性能还需更多数据/更好表示；
- **尚未开源代码/权重**（截至 2026-12-25 未见代码仓库链接）。

## 我的分析

- **EgoScale 的关键结论是「人类→机器人 transfer is a scaling phenomenon」**：它第一次在灵巧操作（22-DoF 手）上给出大规模人类视频与下游真机性能的**定量 scaling law**（对数线性、R²=0.9983），并证明**离线验证 loss 能预测真机成功**。这对行业是很强的信号：人类第一人称视频（EgoDex/Open-AoE/Ego4D/EPIC 等）可以直接当作 VLA 预训练的监督源，而不只是视觉预训练。
- **和 [DreamDojo](dreamdojo.md) 的关系**：两者都来自 NVIDIA 系（DreamDojo 与 EgoScale 共享多位作者，如 Ruijie Zheng、Dantong Niu、Yuqi Xie、Linxi Fan、Yuke Zhu 等），且 in-the-wild 数据统计数字完全一致（9,869 场景 / 6,015 任务 / 43,237 物体）；区别是：
  - DreamDojo 是**世界模型**：在 44k 小时人类视频上做动作条件视频预测 + 真机后训练 + 实时蒸馏；
  - EgoScale 是**VLA 策略**：用 20,854 小时人类视频 + wrist/hand action 监督预训练 flow-based VLA + 对齐 mid-training；
  - 两者一个学「动作→未来视频」，一个学「观测+语言→机器人动作」，数据同源、方向互补。
- **和 [GR00T N1](gr00t-n1.md) 的对比**：GR00T N1 用 8,375 小时数据金字塔（真机 3,289h + 人类 2,517h + 仿真 1,743h + 神经 827h），其中人类数据只占 2.5k 小时且靠 latent action/IDM 伪动作打标签；EgoScale 用 20,854 小时人类数据直接监督 wrist+hand actions（无需 latent action 中间层），模型结构几乎相同（flow-based VLA + VLM + DiT + embodiment adapters），但**把人类数据规模放大了 8×**并给出 scaling law。可以看作 GR00T 谱系向「human-centric scaling」方向的延伸。比较数据量时注意口径：GR00T 是 8,375h 混合（真机主导），EgoScale 是 20,854h 人类 + 少量机器人（human 主导）。
- **和 [LAPA](lapa.md)/[LARA](lara.md) 的对比**：LAPA/LARA 走「无动作标签视频 + latent action」路线（人类视频无动作标注也能用）；EgoScale 走「**有动作标注的人类视频**」路线（SLAM + 手姿态 + retarget 得到 wrist/hand actions）——它的 20,854 小时是有动作监督的，说明高质量动作管线（EgoDex 类设备/算法）已经能把人类视频变成 dense action supervision。两者是「标注从哪来」的不同路线：人体姿态/重定向 vs 无监督 latent action。
- **为什么强调「aligned mid-training」**：人类手 22-DoF 和机器人手 22-DoF 空间看似对齐，但视觉/传感/动力学不同；mid-training 用 50h 人 + 4h 机在匹配桌面上 co-train 且冻结 VLM，低成本地把人类表示锚定到机器人；这也是 one-shot 迁移的来源（预训练见过大量折叠动作 → mid-training 对齐 → 1 条机器人演示就能迁移）。
- **局限本质**：EgoScale 证明了「scaling 人类数据」有效，但离「通用灵巧操作」还有距离：任务只有 5 个、单机为主、需要 100 条机器人演示后训练、本体动作是固定相对 wrist + retarget 手部关节；没有触觉/力控/世界模型。但与 [Data Scaling Laws](../papers/2024-data-scaling-laws.md)（单任务环境多样性 scaling）、[SuperMimic](../papers/2026-supermimic.md)（locomotion 可微世界模型 scaling）一起，2025–2026 年的具身智能正在从「模型技巧」转向**可测量的 scaling law**——EgoScale 是其中「人类数据维度的 scaling law」代表。

## 相关笔记

- HAP：[Emergence of Human to Robot Transfer in VLA Models](human-robot-transfer-vla.md)、[EgoVLA](egovla.md)、[EgoDex](../datasets/egodex.md)、[Open-AoE](../datasets/open-aoe.md)
- 模型：[GR00T N1](gr00t-n1.md)、[DreamDojo](dreamdojo.md)、[π0](pi0.md)、[π0.7](pi07.md)、[π*0.6](pistar06.md)、[LAPA](lapa.md)、[LARA](lara.md)
- 世界模型：[Cosmos](cosmos.md)、[Cosmos 3](cosmos3.md)、[Mundo](mundo.md)、[Puffin-World](puffin-world.md)
- 论文：[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[HPT](../papers/2024-hpt.md)、[RT-2](../papers/2023-rt2.md)、[Dagger](../papers/2010-dagger.md)、[SuperMimic](../papers/2026-supermimic.md)
- 数据/评测：[UMI](../datasets/umi.md)、[EgoDex](../datasets/egodex.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)、[DROID](../datasets/droid.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[EgoScale: Scaling Dexterous Manipulation with Diverse Egocentric Human Data](https://arxiv.org/abs/2602.16710)，v1 2026-02-18；[HTML v1](https://arxiv.org/html/2602.16710v1)；§2–§3、Eq.1、Figure 4/5、Appendix C/D
- 项目页：[research.nvidia.com/labs/gear/egoscale](https://research.nvidia.com/labs/gear/egoscale/)（Pipeline、模型架构、5 个任务、scaling 曲线 R²=0.9983、one-shot 迁移）
- 数据出处：20,854 h / 829 h EgoDex、9,869 场景 / 6,015 任务 / 43,237 物体、256 GB200 / batch 8,192 / lr 5e-5、344 任务 / 50h 人 + 4h 机、`L=0.024−0.003 ln D`、1k→20k 0.30→0.71、+54%、G1 >30% 绝对提升均摘自论文 HTML v1 / 项目页。
