---
type: paper
title: "Perceiver-Actor: A Multi-Task Transformer for Robotic Manipulation (PerAct)"
venue: "CoRL 2022"
year: 2022
url: "https://arxiv.org/abs/2209.05451"
tags: [policy, vla, transformer, perceiver, voxel, 6dof, behavior-cloning, multi-task, language-conditioned]
created: 2026-12-25
updated: 2026-12-28
---

# PerAct（Perceiver-Actor）：把 6-DoF 操作变成「在 100³ 体素里检测下一个最佳动作」

PerAct 是 University of Washington 与 NVIDIA 的工作：Mohit Shridhar、Lucas Manuelli、Dieter Fox，论文标题 *Perceiver-Actor: A Multi-Task Transformer for Robotic Manipulation*，2022-09-12 放到 arXiv（2209.05451，v2 2022-11-11），发表在 **CoRL 2022**。

它把「语言条件的 6-DoF 多任务操作」重新表述成**动作检测**问题：把 RGB-D 观测体素化成 100×100×100 的体素网格，用 **Perceiver Transformer** 把语言目标 + 体素特征压进少量 latent 向量，然后**直接预测离散化的平移（体素）、旋转（每轴 bin）、夹爪开合、碰撞避免**，交给运动规划器在 observe-act 循环里执行。一个从零训练的 multi-task Transformer，在 **18 个 RLBench 任务 / 249 个变体** 和 **7 个真机任务 / 18 个变体（总共 53 条演示）** 上验证。

- 论文：[Perceiver-Actor: A Multi-Task Transformer for Robotic Manipulation](https://arxiv.org/abs/2209.05451)（[HTML v1](https://arxiv.org/html/2209.05451v1)）
- 项目页：[peract.github.io](https://peract.github.io/)（含 Colab 教程）
- 代码：[peract/peract](https://github.com/peract/peract)（2026-12-25 查 `HEAD` 为 `02fb876`）

本笔记依据论文 HTML v1 / PDF v2 和项目页写成，我没有运行代码或复现实验。

## 解决什么问题

Transformer 在视觉/NLP 里靠大数据 scale，但机器人操作**数据少且贵**。问题：**在数据有限的操作任务里，Transformer 还能不能有优势？**

现有方法的问题：

1. **2D 图像-to-动作方法**（如 BC-Z 风格）：需要从图像里学手眼协调、6-DoF 旋转，数据效率低、多视角难融合；
2. **3D 方法**（如 C2FARM-BC）：用 3D 全卷积 + coarse-to-fine，感受野受限，且卷积网络容量有限；
3. 传统 pipeline 需要物体检测/分割/姿态估计，再学策略，误差逐级累积、泛化差。

PerAct 的主张：**体素化的 3D 观测 + 动作空间是一个很强的结构先验**；把「预测下一个 keypoint 动作」当成分类问题（检测动作），比直接回归连续动作高效得多。

## 方法

### 数据：keyframes + 3D 体素化

- 对每条演示，用启发式抽取 **keyframes**（关键帧动作）：**关节速度接近 0** 且**夹爪开合状态未变化**时的末端姿态（瓶颈位姿）；
- 每个演示数据转成「给定当前观测 + 语言目标，**预测下一个最佳 keyframe 动作**」；动作只在这些关键帧上定义，帧间交给运动规划器；
- **观测**：RGB-D 重建 → 每个像素/点反投影到 **100×100×100** 体素网格（覆盖工作台空间）；输入是一个体素序列（多视角拼接），每个体素有 RGB + 占用特征；
- **数据增强**：在 3D 体素空间做旋转/平移/颜色增强等（3D 增强在图像方法里很难做）。

### 模型：Perceiver-Actor

- **Perceiver IO**：输入 100³ = 1,000,000 体素；切成 **5×5×5 patches** 后得到 **20×20×20 = 8,000** 个 embedding，仍然很长；Perceiver 用一组**少量可学习 latent 向量**（如 2048/4096）做 cross-attention，把输入压缩到 latent 空间，再自注意力 + FFN 处理；这样 self-attention 深度与输入维度解耦，能处理百万级体素；
- **语言条件**：语言指令用预训练语言模型（CLIP 等）编码，作为额外 token 拼进 Perceiver 输入；
- **输出/动作空间**（全部离散，用交叉熵训练）：
  - **平移**：在 100³ 体素网格上 one-hot 预测「下一个动作的体素位置」；
  - **旋转**：每个旋转轴用 `R=5°` 的分箱做 one-hot（360/R = 72 bins × 3 轴）；
  - **夹爪**：开/合二分类；
  - **碰撞**：collide 二分类（碰撞避免）；
- **训练目标**：四项交叉熵之和（`L_total = -E[log V_trans] - ...`）；本质是分类器「检测动作」，类似 CLIPort，但观测/动作空间是 3D 体素而非 2D 像素；
- **执行**：预测出的离散 keyframe 动作转成末端 6-DoF 位姿，用运动规划器（如 RRT-Connect）执行；执行后重新体素化观测、再预测，直到任务完成或达到最大步数；
- **不建模记忆/物体姿态/符号状态**；只看当前观测（单步观察，隐式靠任务结构）。

## 实验

### 仿真（RLBench，18 个任务 / 249 个变体）

- 任务包含 prehensile 和非 prehensile 行为（open drawer、slide block、sweep to dustpan、meat off grill、turn tap、put in drawer、close jar、drag stick、stack blocks、screw bulb、put in safe、place wine、put in cupboard、sort shape、push buttons、insert peg、stack cups、place cups）；
- 每个任务有 pose/semantic 变体（2–60 个变体，如 stack blocks 的「stack 4 purple blocks」）；
- 训练：**10 或 100 条演示/任务**，评测 25 episodes/任务（18×25=450）；仅用 current observation，最多 25 步；无任何预训练/实例分割/物体位姿/符号状态；
- 基线：**Image-BC**（图像-to-动作 + FiLM + CLIP 语言，CNN/ViT 编码器，BC-Z 风格）、**C2FARM-BC**（3D 全卷积 coarse-to-fine SOTA，RLBench）、PerAct w/o Language、3D ConvNet；
- 结果：
  - **PerAct 相对最有竞争力的 C2FARM-BC**：在 36 个设置（18 任务 × 10/100 演示）中 **25/36 胜出**，平均提升 **1.33×（10 demos）**、**2.83×（100 demos）**；
  - Image-BC 在演示不足时几乎全 0；C2FARM-BC 增加演示反而在某些任务变差（容量受限 / 变体增加）；
  - 10 条演示下，变体少的任务（如 open drawer 3 变体）PerAct 可 >65%；
  - 变体多的任务（stack blocks 60 变体）需要更多数据（可能某些概念如 "teal color block" 未在训练出现）；
  - 三个高精度任务（insert peg、stack cups、place cups）multi-task PerAct 得分为 0，但**单任务 PerAct** 能达到 16/32/24%，说明是多任务优化/容量问题（见附录 H）。

### 真机（Franka Panda，7 个任务 / 18 变体，53 条演示）

从零训练一个 multi-task PerAct，不用 sim-to-real 或预训练，真机 7 个任务共 **53 条演示**（Table 2，每个任务少量 trial）：

| 任务 | 训练演示 | 测试次数 | 成功率 |
|---|---:|---:|---:|
| Press Handsan | 5 | 10 | 90% |
| Put Marker | 8 | 10 | 70% |
| Place Food | 8 | 10 | 60% |
| Put in Drawer | 8 | 10 | 40% |
| Hit Ball | 8 | 10 | 60% |
| Stack Blocks | 10 | 10 | 40% |
| Sweep Beans | 8 | 5 | 20% |

- 简单短时程任务（如按洗手液）用 handful 演示就能 >65%；
- 主要失败：夹爪开合预测错误导致进入未见状态；也观察到利用数据集偏置；可用 HG-DAgger 式修正、更多样数据/变体缓解。

### 其他分析

- **Global vs local receptive fields**（§4.3）：PerAct 的全局感受野 + 3D 体素相对 C2FARM 局部感受野的优势；
- **数据增强 / 演示增强**（附录 E/F）、敏感性分析（附录 G）、高精度任务（附录 H）、Q-prediction 可视化（附录 J）；
- **"Things that did not work"**（附录 K）与 **Emergent properties**：object tracking、multi-modal actions（附录 M）—— PerAct 只学「在哪里动作」，不需要完整表示物体也能追踪未见实例。

## 局限

- **依赖运动规划器 + 关键帧**：动作只在关键帧上预测，帧间由规划器执行；不是端到端密集控制，动态/高频任务难；
- **体素网格分辨率有限**：100×100×100 覆盖工作台空间 → 高精度任务（insert peg、stack cups）表现差；
- **只做当前观测、无记忆**：每步仅看当前观测，长时程/部分可观测任务可能失败；
- **离散动作空间**：平移体素 + 5° 旋转 bin + 二值夹爪；不适合连续高维灵巧手（7-DoF 以下末端操作）；
- **计算开销大**：100³ 体素 + Perceiver 8,000 patch embeddings；虽然比纯图像大，但附录 K 有「没 work 的方向」、推理速度慢（DP3 论文里提到 PerAct 约 2.23 FPS）；
- **从零训练、无预训练**：没有大规模多任务/互联网数据预训练；泛化到新物体/新场景有限；
- **真机实验规模小**：7 任务、53 演示、每任务 5–10 次测试；没有与强基线在真机上做大规模对比；
- **任务类型受限**：桌面、刚体/铰接物体为主；没有移动操作、双臂、灵巧手；
- **多任务优化问题**：高精度任务 multi-task 为 0、single-task 才非零，说明多任务训练可能负迁移。

## 我的分析

- **PerAct 的核心是「动作检测 + 3D 体素」的归纳偏置**：把操作当成在体素空间里「检测下一个动作在哪里」，像目标检测一样用 one-hot 分类；相比直接回归连续 6-DoF 动作，分类问题更好学，且多视角体素融合、3D 数据增强天然可用。这与 [DP3](2024-dp3.md) 的「稀疏点云 + 扩散」形成对照：**PerAct = 体素 + 离散关键帧分类；DP3 = 点云 + 连续扩散动作**。DP3 在真机 40 演示下 85%，且支持 22 维 Allegro 手；PerAct 真机 53 演示覆盖 7 任务但只做 6-DoF 末端 + 规划器，且推理慢（~2.2 FPS）。
- **和 [RT-1](2022-rt1.md)/[RT-2](2023-rt2.md) 的对比**：RT-1 用 130k episodes + 2D 图像 + 离散动作 token；PerAct 用每任务 10–100 条演示 + 3D 体素 + 离散体素动作。RT-1 强在「规模 + 语言泛化」，PerAct 强在「3D 结构先验 + 少数据多任务」；两者都证明 Transformer 可以吃机器人数据，但 PerAct 更强调 structural prior，RT-1 更强调 data scale。
- **和 [DP3](2024-dp3.md) 的差异**：两者都验证「3D 表示比 2D 泛化好」；PerAct 用体素 100³ + Perceiver + 关键帧 + 运动规划器，DP3 用稀疏点云 + MLP + 扩散 + 密集动作（action chunk）。PerAct 更早（2022），DP3 更简单高效；PerAct 的 3D 体素在 2022–2023 年是主流，后来被点云/3D 扩散/关键点表示部分取代（因为体素计算贵、分辨率有限）。
- **对 VLA 的启发**：PerAct 的「语言条件 + 3D 动作检测」是 VLA 的 3D 分支之一；后来 RVT、Act3D、3D Diffuser Actor、PolarNet 等都沿 PerAct 的路线；而 π0/OpenVLA 走的是 2D VLM + action expert。PerAct 的局限（慢、无记忆、高精度差）也解释了为什么后来的 3D 方法转向点云/稀疏表示或 2D VLM。
- **「不需要物体检测/姿态估计」很有意思**：PerAct 直接从体素学 per-voxel 特征并预测动作，不显式做物体中心表示；这和 [Mundo](../models/mundo.md) 显式场景程序/物理的路线形成对比——PerAct 是「隐式动作 centric」，Mundo 是「显式物体 centric」。前者简单、端到端，后者可编辑、物理可控，但都想要「操作的结构先验」。
- **局限本质**：PerAct 是「少量演示 + 多任务 + 6-DoF 桌面操作」的方法，不是通用 scaling 路线；它证明了 Transformer 在数据有限时靠 3D 归纳偏置能工作，但后续真正通用化还是要靠大规模预训练/数据（RT-1/RT-2、OpenVLA、π0、HPT 等）。在高精度任务上 multi-task 为 0 也说明：**归纳偏置不能替代数据/容量/优化**。

## 相关笔记

- 论文：[RT-1](2022-rt1.md)、[RT-2](2023-rt2.md)、[DP3](2024-dp3.md)、[Diffusion Policy](2023-diffusion-policy.md)、[Data Scaling Laws](2024-data-scaling-laws.md)、[HPT](2024-hpt.md)
- 代码：[ACT](../code/act.md)、[OpenVLA](../code/openvla.md)、[Octo](../code/octo.md)
- 模型：[π0](../models/pi0.md)、[π0.7](../models/pi07.md)、[Mundo](../models/mundo.md)
- 数据：[UMI](../datasets/umi.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[Perceiver-Actor: A Multi-Task Transformer for Robotic Manipulation](https://arxiv.org/abs/2209.05451)，v1 2022-09-12，v2 2022-11-11；[HTML v1](https://arxiv.org/html/2209.05451v1)；CoRL 2022；§3–§5、Table 1/2、附录 H/K/M
- 项目页：[peract.github.io](https://peract.github.io/)（100³ 体素 / 5×5×5 patch / 8,000 embeddings / Perceiver latent 说明）
- 代码：[peract/peract](https://github.com/peract/peract)（`HEAD` `02fb876`，2026-12-25 查询）
- 数据来源：18 RLBench tasks / 249 variations、10/100 demos、25 episodes/task、25/36 胜出、1.33×/2.83×、真机 7 任务 / 53 演示 / Table 2、高精度任务单任务 16/32/24% 均摘自论文 PDF v2 / HTML v1。
