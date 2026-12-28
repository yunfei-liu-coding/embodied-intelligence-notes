---
type: dataset
title: "CALVIN: A Benchmark for Language-conditioned Policy Learning for Long-horizon Robot Manipulation Tasks"
venue: "arXiv 2112.03227 (RA-L 2022)"
year: 2021
url: "https://arxiv.org/abs/2112.03227"
tags: [benchmark, dataset, language-conditioned, long-horizon, manipulation, simulation, pybullet, play-data, imitation-learning, freiburg]
created: 2026-12-25
updated: 2026-12-28
---

# CALVIN：24 小时遥操作「玩耍」数据 + 1,158 条 5 步子任务链的长程语言条件操作基准

CALVIN（Composing Actions from Language and Vision）是 **弗莱堡大学（University of Freiburg）** 的工作：Oier Mees*、Lukas Hermann*、Erick Rosete-Beas、Wolfram Burgard（Oier Mees 与 Lukas Hermann 共同一作），论文标题 *CALVIN: A Benchmark for Language-conditioned Policy Learning for Long-horizon Robot Manipulation Tasks*，2021-12-06 放上 arXiv（2112.03227；v4 2022-07-13），发表于 **IEEE RA-L（Robotics and Automation Letters）**。

它要解决「通用机器人如何按自然语言指令、从多模态车载传感器出发、连续完成长程多任务」的评测问题：
- **数据**：**约 24 小时**遥操作**非结构化 play data**（约 **240 万交互 step**）跨 **4 个室内操作环境（A/B/C/D）**，带 **20K 条语言指令**；
- **任务**：**34 个任务、389 条独特语言指令**（每任务约 11 条同义句），**只对 1% 的数据标注语言**（模仿「真实世界里不可能给所有数据配语言」的设定）；
- **长程评测**：把 32 个任务当子目标，组合成 **1,158 条唯一的 5 步指令链**（已过滤不可行、循环、相似序列），机器人每完成一个子任务才切换到下一个语言指令；
- **传感器套件**：静态相机 + 夹爪相机 RGB-D（200×200 / 100×100）、触觉图像 120×160×2、本体内感知（EE 位姿、夹爪宽度、7 关节位置）；**PyBullet** 物理仿真；**7-DOF 连续控制 @ 30 Hz**；
- **基线**：MCIL（multi-context imitation learning）在短程 32 任务上最高 **53.9%** 成功率，但长程 5 步链上仅 **0.08%**（前 5 个子任务成功率 48.9%→12.9%→2.6%→0.5%→0.08%）——说明 CALVIN 非常难，留出大量研究空间。

- 论文：[CALVIN: A Benchmark for Language-conditioned Policy Learning for Long-horizon Robot Manipulation Tasks](https://arxiv.org/abs/2112.03227)（[HTML v4](https://arxiv.org/html/2112.03227v4)）
- 项目页：[calvin.cs.uni-freiburg.de](http://calvin.cs.uni-freiburg.de/)（2026-12-25 抓取正文为空，本笔记依据论文原文与代码仓库）
- 代码：[github.com/mees/calvin](https://github.com/mees/calvin)（2026-12-25 查询 HEAD `fa03f01`）
- License：以论文/仓库为准（笔记未核验具体条款）

本笔记依据论文 PDF v1 写成，我没有下载数据或训练基线。

## 解决什么问题

- 通用机器人要能与人类共存：需要把**人类语言**与**感知/动作**联系起来，并学会一组**可组合的通用技能**以完成**无约束语言指令**下的长程任务；
- 现有视语数据集/benchmark 的局限：
  - 任务序列太短、动作空间小、语言简单；
  - 多数依赖专家演示（每种任务只展示一种解法）或需要事后众包给全部机器人数据配语言标签；
  - 缺少「**多模态高维输入 + 7-DOF 连续控制 + 长程组合任务 + 零样本新环境/新物体**」的统一开源基准；
- CALVIN 的定位：既有**多环境、大规模 play data**，又有**语言条件长程评测**与**多传感器配置**。

## 数据集与仿真环境（§III）

### 四个室内操作环境

- 4 个仿真室内操作环境 **A、B、C、D**：
  - 不同纹理；
  - 静态元素（**滑动门、抽屉、灯按钮、开关**）位置各不相同；
  - 桌子、机器人、静态相机位置在四个环境一致；
  - 为了降低语言条件多任务闭环控制的难度，**物体用单色基本几何形状**（unicolored primitive shapes）；论文表示未来会扩展更真实多样的物体；
- 物理用 **PyBullet** 仿真（支持大规模并行采集的高效渲染）。

### 非结构化 play data（不是专家演示）

- 采集 **24 小时**遥操作**非结构化玩耍数据**，覆盖 4 个环境，**约 240 万交互步**；
- 用 play data 的理由：任务无关、多样、便宜；包含探索性与次优行为，覆盖多模态解法空间（专家演示往往只演示一种解法）；
- 语言标注：
  - **34 个任务**、每任务约 11 条同义句 → **389 条唯一语言指令**；
  - 语言标注**自动生成**：从记录的环境状态用任务检测器程序化打标签（随机采样 64 帧窗口，检查任务是否在窗口首尾间完成、且前半段未完成该任务等）；
  - **只标注 1% 的交互数据**，模拟真实世界「不可能给全部机器人经验配众包语言」的情况；
  - 另提供 **MiniLM** 预计算语言嵌入：词表 30,522、任意句子 → **384 维**向量；论文鼓励用其他文本编码器。

### 观测与动作空间（§III-C Figure 3）

**观测空间**：

| 模态 | 尺寸 |
|---|---|
| 静态相机 RGB / Depth | 200×200 / 200×200 |
| 夹爪相机 RGB / Depth | 100×100 / 100×100 |
| 触觉图像 | 120×160×2 |
| 本体状态 | EE position (3) + EE orientation (3) + gripper width (1) + joint positions (7) |

**动作空间**：绝对笛卡尔位姿（EE position 3 + orientation 3）、夹爪动作 (1)；论文说支持绝对/相对笛卡尔动作与关节空间动作，鼓励研究不同观测/动作组合；**30 Hz** 连续控制。

## CALVIN 评测协议（§IV 附近）

CALVIN 的评测有多个维度：

1. **多任务语言条件（MTLC，32 tasks）**：在 32 个任务上做单步语言条件策略评测；
2. **长程多任务语言条件（LH-MTLC，5 steps × 1,158 chains）**：
   - 把 32 个任务当子目标，样本为**5 个连续子任务**组成的指令链；
   - 只保留从预定义初始状态可达的可行序列，并过滤循环（如 "move slider right"→"move slider left"→"move slider right"）、冗余、相似序列，得到 **1,158 条唯一指令链**；
   - 每条链开始前把机器人重置到中立位（避免初始位姿偏置，迫使 agent 完全依靠语言理解任务）；
   - 每个子任务使用当前子目标语言指令；**只有按环境状态指示成功完成当前子任务，才切换到下一个子目标**；
   - 论文报告「指令链内各位置的成功率」（1st–5th subtask success rate），并以此衡量长程组合能力；
3. **训练/测试环境划分**：
   - **D → D**：在环境 D 训练、环境 D 测试（同环境多任务）；
   - **A,B,C,D → D**：多环境训练 + 环境 D 测试；
   - **A,B,C → D**：只在 A/B/C 训练、**零样本迁移到未见环境 D**（最难的「新实体/新物体」泛化设定）；
4. **传感器组合**：静态相机 RGB / RGB-D、夹爪相机 RGB / RGB-D / RGB+触觉等一一对比；
5. **零样本语言新指令**：389 条同义句中测试集语言指令可能未见过（zero-shot to novel language instructions）。

## 实验结果（Fig. 6 表格）

Baseline：**MCIL（multi-context imitation learning）**——用 relabeling 把 play data 中每个访问过的状态当 reached goal，学 latent goal-conditioned policy；用约 1% 语言标注（其他用 goal image/其他 context）。表格节选（成功率 %）：

| 训练 → 测试 | 传感器（静态/夹爪/触觉） | 32 任务 | 1st | 2nd | 3rd | 4th | 5th |
|---|---|---:|---:|---:|---:|---:|---:|
| D → D | RGB / D / — | **53.9** | 48.9 | 12.9 | 2.6 | 0.5 | **0.08** |
| A,B,C,D → D | RGB / D / — | 35.6 | 28.2 | 2.5 | 0.3 | 0 | 0 |
| A,B,C → D | RGB / D / — | 38.6 | 20.2 | 0.2 | 0 | 0 | 0 |
| D → D | RGB / RGB-D / — | 54.2 | 28.5 | 3.2 | 0 | 0 | 0 |
| D → D | RGB / RGB / RGB | 46.1 | 28.2 | 4.6 | 0.3 | 0.08 | 0 |
| A,B,C,D → D | RGB / RGB / RGB | 40.7 | 14.4 | 1.8 | 0.08 | 0.08 | 0 |
| A,B,C → D | RGB / RGB / RGB | 30.8 | 21.1 | 1.3 | 0 | 0 | 0 |

（完整表含全部 15 行传感器/训练组合；以上为笔记节选，具体行以论文 Fig. 6 为准。）

要点：

- **MCIL 在短程（32 tasks）能到 53.9%**，但**长程 5 步链几乎完全失败**：最好情况第 5 步成功率仅 **0.08%**，第 1 步 48.9%，之后断崖下跌（12.9% → 2.6% → 0.5% → 0.08%）；
- 论文摘要原话：基于 multi-context imitation learning 的基线表现很差，说明「在 CALVIN 上学到把人类语言连接到世界模型」还有大量创新空间；
- **多环境训练（A,B,C,D→D）或零样本迁移（A,B,C→D）**下短程成功率下降（如 35.6%、38.6% vs 53.9%）——说明多环境数据虽多但跨环境泛化/零样本新环境仍困难；
- 传感器组合影响明显：加触觉、夹爪相机、深度等在不同设定下互有胜负；
- 论文观察到策略有时能正确执行积木操作，但**混淆红蓝积木颜色**——说明颜色/语言的细粒度绑定仍是问题；有时会犹豫导致重置；
- 评测自动、可复现：任务完成检测用环境状态指示器，能自动判断任意长度序列中任务是否完成。

## 局限

- **任务与物体简化**：为了降低难度，物体是**单色基本几何体**（红/蓝块、滑块、抽屉、门、灯开关、按钮等），场景是四个结构相同、纹理/开关位置不同的室内环境；不够真实多样（论文自己说未来再扩更真实物体）；
- **PyBullet 物理/渲染**：仿真保真度有限，与真机有差距；200×200/100×100 图像分辨率较低；
- **遥操作数据是 play data**：包含次优/探索行为，质量不齐；评估策略要学从 play 到任务驱动的映射，难度大；
- **语言只有 1% 标注**：虽然设计了「模拟真实标注稀缺」的意图，但低监督使得训练更难；且语言模板较简单（每任务约 11 条同义句，389 条总数），语言多样性有限；
- **基线弱**：论文只测 MCIL（53.9% 短程、0.08% 长程），并没有给出强 baseline 或 SOTA；对比其他方法需后续工作（如 HULC、RoboFlamingo、GR-1、π 系列等在 CALVIN 上刷榜）；
- **长程链是固定 5 步、从 32 任务子集筛选**：并非任意长度、开放目标；1,158 链从预定义初始状态可达筛选；
- **无真机验证**（论文阶段）：纯仿真 benchmark；
- **无触觉/力反馈以外的接触信号**（触觉只是 vision-based tactile image 模态，可选）；
- **评测仅成功率**：按步骤的成功率，不衡量轨迹质量、安全、能耗等。

## 我的分析

- **CALVIN 是「language-conditioned long-horizon manipulation」方向的奠基性 benchmark**（2021–2022，RA-L 2022）：它比 [LIBERO](libero.md)（2023）早，且两者评测设定一脉相承：
  - CALVIN 的 **LH-MTLC（1158 × 5 steps）**直接对应后来 LIBERO-Long/LIBERO-10 的 long-horizon 评测；
  - CALVIN 的 A/B/C→D **零样本新环境**也对应 LIBERO 的「换场景/物体」泛化设定；
  - 很多 VLA（如 [π0](../models/pi0.md)、OpenVLA、[GR00T N1](../models/gr00t-n1.md)、SmolVLA、[π0.5](../models/pi05.md)）在论文/评测中会用到 CALVIN 或其衍生设定，说明它是长期沿用的通用操作基准。
- **在「评测基准与仿真环境」分类里的角色**：
  - [RoboLab](robolab.md)（2026）：IsaacLab + LLM 生成场景/任务 + DROID 真机策略域外评测 + NPE 敏感度 + 失败诊断；
  - [WorldArena](worldarena.md)（2026）：世界模型感知/功能评测；
  - [RoboArena](roboarena.md)（2025）：分布式真机 pairwise 盲评；
  - [LIBERO](libero.md)/[LIBERO-Plus](libero-plus.md)/[RoboCasa](robocasa.md)/[RoboTwin 2.0](robotwin-2.md)：大规模/可扰动仿真基准；
  - **CALVIN**：强调长程语言条件组合链 + 多环境零样本迁移 + play data 少量语言标注的早期代表。
- **「只标 1% 语言」的启示**：CALVIN 在 2021 年就提出「真实世界不可能给所有机器人数据配语言」，只标 1%，并预计算 MiniLM 384d 嵌入；这与后来 [LAPA](../models/lapa.md) 的无动作标注预训练思路、以及大规模 VLA 用少量语言标注 + 大量无标注数据的实践高度呼应；同时和 HAP 只标 1%（或更少）的动作/语言监督形成「数据稀缺标注」的对照。
- **数据规模**：24h / 2.4M steps 在 2021 年是大的，但与 [ABC-130K](abc-130k.md)（3,553h）、[DROID](droid.md)（350h）、[AgiBot World](agibot-world.md)（3,000h）相比是小数据集；它的价值在基准设计与长程评测协议而非规模。
- **局限本质**：CALVIN 的「简化几何物体 + 固定 5 步链 + 低分辨率 + PyBullet」使它在今天看来容易过拟合/饱和（虽然后续方法在 CALVIN 上能到很高成功率），但它确立了「从多模态传感器 + 不完整语言标注 play data 学长程语言条件操作」的问题形式，影响持续至今。

## 相关笔记

- 评测基准与仿真环境：[LIBERO](libero.md)、[LIBERO-Plus](libero-plus.md)、[RoboTwin 2.0](robotwin-2.md)、[RoboCasa](robocasa.md)、[RoboLab](robolab.md)、[WorldArena](worldarena.md)、[RoboArena](roboarena.md)、[RLBench](rlbench.md)、[SAPIEN](sapien.md)、[SIMPLER](../code/simpler-env.md)
- 数据集：[ABC-130K](abc-130k.md)、[DROID](droid.md)、[AgiBot World](agibot-world.md)、[Open X-Embodiment](open-x-embodiment.md)、[Open-AoE](open-aoe.md)、[EgoDex](egodex.md)
- 模型：[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[GR00T N1](../models/gr00t-n1.md)、[OpenVLA](../code/openvla.md)、[Octo](../code/octo.md)、[LAPA](../models/lapa.md)
- 代码：[robosuite](../code/robosuite.md)、[simpler-env](../code/simpler-env.md)、[ManiSkill](../code/maniskill.md)、[OpenVLA-OFT](../code/openvla-oft.md)
- 论文：[HPT](../papers/2024-hpt.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[PerAct](../papers/2022-peract.md)、[RT-1](../papers/2022-rt1.md)、[DAgger](../papers/2010-dagger.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[CALVIN: A Benchmark for Language-conditioned Policy Learning for Long-horizon Robot Manipulation Tasks](https://arxiv.org/abs/2112.03227)，v1 2021-12-06 / v4 2022-07-13，RA-L 2022；PDF v1 §I–§V、Fig. 1/3/6/7、Table 4
- 项目页：[calvin.cs.uni-freiburg.de](http://calvin.cs.uni-freiburg.de/)（2026-12-25 抓取正文为空）
- 代码：[github.com/mees/calvin](https://github.com/mees/calvin)（2026-12-25 HEAD `fa03f01`）
- 数据出处：~24h play data / ~2.4M steps / 4 envs A-D / 20K 语言指令 / 34 tasks / 389 指令 / 1% 标注 / 1,158 chains / 32 tasks / 53.9%、48.9%、12.9%、2.6%、0.5%、0.08% 等均摘自论文 PDF v1 与表格；389 与「over 32 tasks」的早期数字以论文 Table 4/§III 为准（34 tasks、389 条为论文正文口径）。
