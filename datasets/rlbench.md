---
type: dataset
title: "RLBench: The Robot Learning Benchmark & Learning Environment"
venue: "arXiv 1909.12271"
year: 2019
url: "https://arxiv.org/abs/1909.12271"
tags: [benchmark, simulation, manipulation, demonstrations, few-shot, multi-task, vrep, pyrep, imperial-college]
created: 2026-12-25
updated: 2026-12-28
---

# RLBench：100 个手工任务、无限演示（waypoint + 运动规划）、首个大型少样本操作挑战

RLBench 是 **Imperial College London（Dyson Robotics Lab）** 的工作：Stephen James*、Zicong Ma、David Rovick Arrojo、Andrew J. Davison，论文标题 *RLBench: The Robot Learning Benchmark & Learning Environment*，2019-09-26 放上 arXiv（1909.12271 v1；arXiv 条目未标注期刊信息）。

它的核心特点：
- **100 个完全独特的手工设计操作任务**，难度从 simple target reaching、door opening 到长程多阶段（如 open the oven and place a tray in it）；
- **统一的仿真场景**：V-REP（现 CoppeliaSim）里放一台 **Franka Emika Panda 7-DoF** 机械臂 + 木桌 + 3 个方向光；可一行代码换其他臂；
- **观测**：**过肩立体相机（over-the-shoulder stereo）+ 眼在手上单目相机（eye-in-hand monocular）** 的 **RGB、depth、segmentation mask**；本体感知含关节角度、速度、力矩与夹爪/末端位姿；
- **动作空间任选**：绝对/增量关节速度、关节位置、关节力矩、末端速度、末端位姿；
- **每个任务有文本描述 + 无限演示**：通过任务构建工具（基于 **PyRep**）在任务创建时指定一组 waypoints，用 **运动规划器** 生成专家演示（π*）；
- **任务/变体/episode 三层结构**：同一 task 有 V 个 variation（通常换目标物体或颜色）、每个 variation 有 E 个 episode（换物体位置）；
- 提出 **首个大规模 few-shot challenge**：给定 M 个训练任务 + N 个未见任务，系统只看每个未见任务的 K 条演示，就要能在**新配置**下完成这些任务；
- 开源工具链（PyRep）+ 任务仓库允许社区提交新任务。

- 论文：[RLBench: The Robot Learning Benchmark & Learning Environment](https://arxiv.org/abs/1909.12271)（[HTML v1](https://arxiv.org/html/1909.12271v1)）
- 项目页：[sites.google.com/view/rlbench](https://sites.google.com/view/rlbench)（2026-12-25 抓取正文为空，本笔记依据论文 PDF v1 与代码仓库）
- 代码：[github.com/stepjam/RLBench](https://github.com/stepjam/RLBench)（2026-12-25 查询 HEAD `02720bb`）

本笔记依据论文 PDF v1 写成，我没有运行环境或复现实验。

## 解决什么问题

- 机器人操作研究缺少**统一、大规模、可比较的 benchmark**：
  - OpenAI Gym / DeepMind Control Suite 等主要针对控制/RL 的简化任务；
  - 真实机器人 benchmark（picking/stowing challenge、ACRV Picking Benchmark、RoboCup@Home）难以复现或只覆盖单一任务类型（如抓取放置）；
  - 已有 sim 操作数据集（如 RoboTurk 等）任务数少、需要众包演示或真实-仿真混合标定；
  - 缺少能同时服务 **RL、模仿学习、多任务学习、几何视觉、尤其 few-shot** 的基准；
  - 需要**可扩展的任务创建工具**：能源源不断加入新任务 + 自动生成演示并验证。

## 环境与数据设计（§IV）

### 场景

- V-REP 场景固定：Franka Panda（7-DoF）固定在木桌上，3 个方向光；
- 几何/视觉较简单，任务物体统一摆在 workspace 中心；每个任务初始都假设「手中无物体」，所以工具类任务必须先学抓工具；
- 任务可通过 PyRep 快速搭建，视觉观测从立体相机 + 腕部单目相机取 RGB / depth / mask。

### 三层结构：task → variation → episode

- **Task**：100 个独特任务（如 reach target、door opening、open oven + place tray、water plants、stack blocks 等）；
- **Variation**：同一任务的语义变体（通常换目标物体/颜色）；每个 variation 有文本描述列表；
- **Episode**：同一 variation 的一次具体实例（通常换物体初始位置）；
- 每个 task 有 V 个 variations、每个 variation 有 E 个 episodes；演示可无限生成。

### 观测空间

- 视觉：过肩立体相机 RGB-D + 分割 mask，眼在手上单目 RGB-D + mask；
- 本体感知：关节角度、关节速度、关节力矩 + 末端执行器位姿（另有夹爪状态）；
- 面向不同研究方向（RL 可用状态/本体，视觉方法可用 RGB-D/分割，几何方法可用深度/相机位姿）。

### 动作空间

- 绝对或增量的：**关节速度、关节位置、关节力矩、末端速度、末端位姿**；
- 环境 API 遵循典型 agent-environment 交互形式（reset/step），每任务只有**完全稀疏的 +1 奖励**，仅在任务完成时给出。

### 演示生成（无限演示的来源）

- 任务搭建时由任务设计者指定一系列 **waypoints**；
- 用 **运动规划器** 对 waypoints 之间的运动进行规划，生成专家演示 π*；
- 因此不需要人工遥操作或众包采集——**每个任务/变体都能无限量生成成功演示**，直接支撑 demonstration-based learning（模仿、few-shot、多任务）；
- 用 PyRep 开源工具链搭建任务，并通过一系列工具验证，社区可提交新任务到 RLBench task repository。

## Few-shot Challenge

论文定义的目标（原文三条 aims 之一）：

> 给定 **M 个训练任务** 和 **N 个未见任务**，系统对每个未见任务看 **K 条不同演示**，之后要能在**新配置（new configurations）**下完成这些任务。

- 这被认为是**机器人领域首个大规模 few-shot challenge**；
- 与多任务学习/模仿学习/元学习（meta-learning）/几何计算机视觉（如 SLAM）等方向都能从此基准受益；
- 论文也讨论了 **Sim-to-Real Transfer**：仿真 Franka Panda 可一行代码换成真实实验室的机械臂配置，方便对比 sim-to-real 方法；
- 论文在「如何设计 benchmark/工具/任务仓库/挑战」上花了主要篇幅；**原始 RLBench 论文本身没有给出 baseline 实验结果表格**（它更像环境+benchmark 提案；后续大量工作如 PerAct、RVT、ACT 变体、PolarNet、HiveFormer 等在 RLBench 上刷榜，并引入 keyframe 设定等）。

## 影响力与后续演进

- RLBench 成为 2020–2026 年语言/视觉引导操作的通用仿真基准：
  - 例如 [PerAct](../papers/2022-peract.md) 用 Perceiver + 6-DoF 动作在 18 个 RLBench 任务上评测（keyframe 版本，100 demos per task）；
  - 许多 VLA、3D 策略、Diffusion Policy 变体、LLM planner 都在 RLBench 上报告结果；
  - 从「每任务 100 条演示」的设定逐渐标准化；
  - RLBench 后续基于 CoppeliaSim/PyRep，社区也衍生出带语言指令的版本与扩展任务。
- 与 [SAPIEN](sapien.md)（2020，关节物体/PartNet-Mobility）、[CALVIN](calvin.md)（2021，语言条件长程链）相比，RLBench 更早、任务更多（100 个手工任务）、演示无限且自动生成，是「多任务 + few-shot」范式的代表。

## 局限

- **视觉/场景简化**：单一固定场景（一张桌 + 3 光源 + 固定位置物体），物体初始都在 workspace 中心附近；视觉保真度有限（V-REP/CoppeliaSim 渲染）；几乎没有背景/家庭场景多样性；
- **任务物体多为基本几何/小道具**：几何外观简单，和真实家庭操作场景有差距；
- **动作空间/物理**：V-REP 物理引擎接触精度、摩擦力/柔顺性有限；无触觉/力传感（只有关节力矩）；无变形物体；
- **演示由运动规划生成**：轨迹整齐、少噪声、少多模态探索行为；与人类遥操作/真实数据分布不同；可能低估 imitation 难度（或高估对精确轨迹的需求）；
- **原始论文没有 baseline 数字**：很难直接定量比较早期方法（后面社区才补齐）；
- **评测口径随版本演化**：原始有 100 个任务；后来 PerAct 等工作用 keyframe; 使用 18 个任务子集、100 demos/任务，RLBench 版本间的任务数、相机配置、成功判定、帧率等差异需注明；
- **Few-shot 挑战本身**：论文提出 intended challenge，但后续社区没有形成统一的 few-shot 官方榜单；K/M/N 的选择需自己定；
- **无真机部署/验证**：一直是仿真 benchmark（Sim-to-Real 只是讨论方向）；
- **依赖 V-REP/CoppeliaSim + PyRep**：安装/配置/渲染环境较重，与 Isaac/MuJoCo 生态分离。

## 我的分析

- **RLBench 代表了「手工任务 + 自动演示」的 benchmark 路线**：与 [CALVIN](calvin.md) 的「play data + 1% 语言标注」、[SAPIEN](sapien.md) 的「部件级关节物体资产」形成三种早期策略：
  - RLBench：100 个手工设计任务、waypoint 运动规划生成无限精确演示、few-shot 评测（适合模仿学习/keyframe/3D 策略）；
  - CALVIN：大量非结构化 play data、稀疏语言借口、长程 5 步链（适合语言条件/长程组合）；
  - SAPIEN：真实形状关节物体 + 部件感知任务（适合部件理解/关节估计/仿真基础设施）。
- **和 [PerAct](../papers/2022-peract.md) 的关系**：PerAct 把 RLBench 作为主要基准，用 5×5×5 voxel + Perceiver 做 6-DoF 关键帧行为克隆，在 18 个任务上测 10/100 demos 的 few-shot 表现；这基本验证了 RLBench 提出的「few-shot / 多任务 / 3D 视觉」用途。
- **和后来的评测趋势对比**：
  - RLBench 是「任务多但场景单一」，而 [LIBERO](libero.md)/[LIBERO-Plus](libero-plus.md)/[RoboCasa](robocasa.md)/[RoboTwin 2.0](robotwin-2.md) 走向「更多场景变化 + 语言 + 扰动」；
  - [RoboLab](robolab.md)/[WorldArena](worldarena.md)/[RoboArena](roboarena.md) 则走向「真机/世界模型评测 + 诊断/敏感度/分布式」；
  - RLBench 的「few-shot 挑战」启发了后续对样本效率的评测，但 2025–2026 的 VLA 基准更强调 zero-shot 泛化（新物体/新场景/新语言）。
- **局限本质**：RLBench 是 2019 年的开创性环境/基准，核心价值在**任务库、自动演示生成机制与 few-shot 问题定义**；场景/物理/视觉简化明显，不适合单独衡量真实世界泛化；今天用它时需要说明版本（原始 100 任务 vs keyframe 18 任务等）和评测协议。

## 相关笔记

- 评测基准与仿真环境：[SAPIEN](sapien.md)、[CALVIN](calvin.md)、[LIBERO](libero.md)、[LIBERO-Plus](libero-plus.md)、[RoboTwin 2.0](robotwin-2.md)、[RoboCasa](robocasa.md)、[RoboLab](robolab.md)、[WorldArena](worldarena.md)、[RoboArena](roboarena.md)、[SIMPLER](../code/simpler-env.md)
- 论文：[PerAct](../papers/2022-peract.md)、[HPT](../papers/2024-hpt.md)、[DP3](../papers/2024-dp3.md)、[DAgger](../papers/2010-dagger.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)
- 数据集：[ABC-130K](abc-130k.md)、[DROID](droid.md)、[AgiBot World](agibot-world.md)、[Open X-Embodiment](open-x-embodiment.md)
- 模型/代码：[ACT](../code/act.md)、[robosuite](../code/robosuite.md)、[ManiSkill](../code/maniskill.md)、[simpler-env](../code/simpler-env.md)、[OpenVLA](../code/openvla.md)、[π0](../models/pi0.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[RLBench: The Robot Learning Benchmark & Learning Environment](https://arxiv.org/abs/1909.12271)，v1 2019-09-26；PDF v1 §I–§V、Fig. 1–5
- 项目页：[sites.google.com/view/rlbench](https://sites.google.com/view/rlbench)（2026-12-25 抓取正文为空）
- 代码：[github.com/stepjam/RLBench](https://github.com/stepjam/RLBench)（2026-12-25 HEAD `02720bb`）
- 数据出处：100 tasks / 过肩立体 + 腕部单目 / RGB-D+mask / 动作空间清单 / 稀疏 +1 奖励 / waypoint + 运动规划无限演示 / task-variation-episode 三层 / M、N、K few-shot 定义 / Franka Panda 7-DoF / PyRep / V-REP / 3 方向光均摘自论文 PDF v1。
