---
type: dataset
title: "SAPIEN: A SimulAted Part-based Interactive ENvironment"
venue: "arXiv 2003.08515 (CVPR 2020)"
year: 2020
url: "https://arxiv.org/abs/2003.08515"
tags: [simulator, physics, part-based, articulated-objects, partnet-mobility, physx, ray-tracing, embodied-ai, ucsd, cvpr]
created: 2026-12-25
updated: 2026-12-28
---

# SAPIEN：面向「关节物体/部件级交互」的物理仿真环境 + PartNet-Mobility 数据集（2,346 个关节物体、1.4 万可动部件）

SAPIEN 是 **UC San Diego、Stanford、Simon Fraser University、Google Research、UCLA** 的合作工作：Fanbo Xiang、Yuzhe Qin、Kaichun Mo、Yikuan Xia、Hao Zhu、Fangchen Liu、Minghua Liu、Hanxiao Jiang、Yifu Yuan、He Wang、Li Yi、Angel X. Chang、Leonidas J. Guibas、Hao Su（一作 Fanbo Xiang），论文标题 *SAPIEN: A SimulAted Part-based Interactive ENvironment*，2020-03-19 放上 arXiv（2003.08515 v1，**CVPR 2020**）。

它要回答「家用助手机器人需要什么样的仿真环境」：**物理真实的仿真 + 足够的关节物体（articulated objects）内容 + 可迁移到真实机器人**。SAPIEN 由三部分组成：
1. **SAPIEN Engine**：集成 **PhysX** 物理引擎与 **ROS 控制接口**的交互仿真器，支持刚体与关节约束，同步/异步两种模式，基于 **MoveIt** 的运动规划接口、C++/Python API；
2. **SAPIEN Asset / PartNet-Mobility**：**2,346 个 3D 关节模型、46 个常见室内物体类、约 1.4 万个可动部件**，带运动学关节（铰链/滑轨）与物理属性（摩擦、阻尼、密度等）标注；
3. **SAPIEN Renderer**：快速 **OpenGL 4.5** 光栅化渲染器（RGB/albedo/normal/depth/segmentation）+ 可选的 **NVIDIA OptiX 光线追踪**逼真渲染。

它同时给出了基于 SAPIEN 的基准：**可动部件检测（Part Detection）**、**运动属性识别（Motion Attribute Recognition，铰链/滑轨、轴、关节点、开合范围）**，以及**机器人交互任务**（开门、拉抽屉）：启发式 pipeline（95.3% / 81.8%）与 **SAC 强化学习**（训练在 2/4/8/16 个物体、测试未见物体，测泛化）。

- 论文：[SAPIEN: A SimulAted Part-based Interactive ENvironment](https://arxiv.org/abs/2003.08515)（[HTML v1](https://arxiv.org/html/2003.08515v1)）
- 项目页：[sapien.ucsd.edu](https://sapien.ucsd.edu/)（现为 SAPIEN / ManiSkill 生态入口；future.md 另列 sapien.hillbot.ai）
- 代码：[github.com/haosulab/SAPIEN](https://github.com/haosulab/SAPIEN)（2026-12-25 查询 HEAD `788fd0a`）

本笔记依据论文 PDF v1 写成，我没有运行仿真或复现实验。

## 解决什么问题

- 训练家用助手机器人，仿真环境必须同时满足四项：
  1. **物理真实**：刚体/关节约束、接触、摩擦、阻尼、密度等；
  2. **能模拟真实机器人**：机械臂、传感器、控制器可迁移到真机；
  3. **视觉真实**：减少视觉 sim-to-real gap；
  4. **足够内容**：场景、物体（尤其日常人类环境里的**关节物体**：门、抽屉、柜子、开关、水龙头等）要多样；
- 当时环境的不足：
  - 导航/静态环境（Habitat、Gibson、AI2-THOR 等）交互有限或几乎没有；
  - OpenAI Gym / RLBench、MuJoCo 等：物体以基本几何体/桌面操作任务为主，缺少大规模「带部件级可动关节」的室内物体；商业软件/非开源自定义受限（如 V-REP/PyRep）；视觉渲染较简化；
  - 缺少**大规模关节物体数据集**：内容决定了任务能覆盖多复杂；现有 RBO 仅 358 段视频、14 个物体等。

## SAPIEN 的三个组成部分

### 1）SAPIEN Engine

- 集成 **PhysX** 物理引擎（关节约束/刚体动力学）；
- **ROS control interface**：模拟机器人可用与真机相同的控制器/传感器接口——按同步/异步模式运行，**从仿真迁移到真机无需额外改动**；
- 运动规划：提供基于 **MoveIt** 的 motion planning，可生成无碰撞路径到目标 6-DoF 位姿；
- 支持 C++/Python API；可自定义渲染管线与传感器。

### 2）SAPIEN Asset：PartNet-Mobility 数据集

- **2,346 个 3D 关节（articulated）模型**，来自 **PartNet + ShapeNet**；
- **46 个常见室内物体类别**（门、抽屉、柜子、冰箱、马桶、微波炉等）；
- 约 **1.4 万个可动部件（movable parts）**；
- 标注：**运动学部件运动**（关节类型 hinge/slider、轴、关节点、运动范围）+ **动力学交互属性**（摩擦、阻尼、密度等）；
- 与已有部件运动数据对比：RBO 只有 358 段 RGB-D 视频、14 个物体；PartNet-Mobility 在规模上大幅扩展（论文 Table 2 对比）。

### 3）SAPIEN Renderer

- 默认 **OpenGL 4.5 + GLSL shader** 延迟光照渲染：输出 **RGB、albedo、normal、depth、segmentation**；OrenNayar 漫反射 + GGX 镜面模型；
- 可自定义渲染接口；演示了用 **NVIDIA OptiX 光线追踪**替换光栅化，产出物理精确的图像（代价是速度）；
- 论文图 1 展示 ray-traced 场景 + 机器人相机视角的 RGB、表面法线、深度、可动部件语义分割。

## SAPIEN 上的任务与基准

### A. 可动部件检测（Movable Part Detection）

- 任务：给定物体视图，检测**可动部件**（2D 部件 mask / 点云分割）；
- 数据/设定：PartNet-Mobility 渲染 20 个随机视角（512×512，上半球采样，简单环境光+方向光、无阴影）；用已知相机内外参？
- baseline：**Mask R-CNN**（2D 图像 + 深度）与 **PartNet-InsSeg / PointNet++**（3D 点云部件实例分割）；指标 **AP% @ IoU 0.5**（论文 Table 4）；
- 结论：部件检测本身仍具挑战（尤其细节/遮挡/几何多样性），为后续「部件级视觉理解」提供 benchmark（注：笔记未逐一抄录 Table 4 每行 AP）。

### B. 运动属性识别（Motion Attribute Recognition）

- 给定可动部件的 RGB-D 部分扫描（加部件 mask），预测 **14 维运动向量**：
  - `Tr, Tt`：该关节是旋转（rotational）还是平移（translational）的概率；
  - `pr(3), dr(3)`：铰链关节的 pivot 点和旋转轴；
  - `dt(3)`：滑轨轴方向；
  - `x_door, x_drawer`：门/抽屉部件位姿回归（门角度、抽屉长度）；
- 数据集：**640 个模型、10 个类别、779 个门 + 529 个抽屉**；
- baseline：**ResNet-50**（5 通道 RGB-D + 部件 mask）与 **PointNet++**（相机系 RGB 点云）；
- 指标：hinge/slider 分类精度、hinge origin 误差、hinge/slider 轴角度误差、门角度误差、抽屉长度误差（论文 Table 5）。

### C. 机器人交互任务

评测设定：

- 场景：一个 arena，左/右/前三台固定相机提供**点云、法线图、分割 mask**；机器人（悬浮夹爪 flying gripper）可访问自身 6-DoF 位姿等信息；
- 任务：**拉抽屉（drawer-pulling）** 与 **开门（door-opening）**；成功定义为夹爪把目标关节（抽屉滑轨/门铰链）移动到其运动范围的 **90%**；失败 = 没到阈值或反向移动。

**启发式方法（用真值视觉/分割）**：

- 抽屉：点云 + 真值分割检测把手抓取位姿 → 速度控制器拉到关节极限 → **95.3% 成功率**；
- 门：先抓把手开一个小角 → **PBVS（Position Based Visual Servoing）** 跟踪并 clamp 门边 → 旋转开门 → **81.8% 成功率**。

**强化学习（SAC）**：

- 用 **Soft Actor-Critic（SAC）** 在 2、4、8、16 个门/抽屉上训练，在**未见物体（不同尺寸/密度/运动属性）**上测试泛化；
- 三种状态表示：  -  **raw-exp**：整场景所有部件位置/速度；
  -  **mobility-exp**：运动轴的 6D 位姿 + 平均法线 + 目标关节当前角度/速度；
  -  **visual-exp**：前视 RGB-D + 目标部件分割 mask；
- 结果（Table 6）：
  - **开门**：训练物体越多，测试泛化越好，但仍明显低于训练：mobility-exp train 88.7→41.1（2→16 物体），test **22.9→32.8 度**（最终门角度，越大越好）；visual-exp test 21.7→29.6；raw-exp test 14.7→27.3；
  - **拉抽屉**：相对稳定，test 成功率约 **0.59–0.69**（mobility-exp 最高 0.69 @ 8 物体）；
  - 结论：门开启的 RL 泛化较弱、存在过拟合；训练更多场景/物体可提升测试性能；抽屉相对简单稳定；
  - 训练/测试对象是**未见模型**（不同尺寸/密度/运动学），对 sim-to-real 泛化有指示意义。

## 与后续生态的关系

- **SAPIEN 2 / SAPIEN 3**：项目的持续演进（后续版本集成更现代的光线追踪/Vulkan 渲染、改进的软体/接触/GPU 并行，支撑 ManiSkill 等）；本笔记记录的是 2020 论文 v1 的设计与实验。
- **ManiSkill / ManiSkill2 / ManiSkill3**：在 SAPIEN 上构建的大规模操作学习 benchmark（见 [ManiSkill](../code/maniskill.md) 代码笔记），继承 PartNet-Mobility 风格关节物体 + 物理仿真；
- **PartNet-Mobility / SAPIEN 资产**：成为后续「关节物体操作」「移动操作」「家务机器人（如 Household 操纵）」研究的通用资产来源，论文 PartNet-Mobility 被大量下载与再加工；
- 在 VLA/机器人学习生态里，SAPIEN 更多作为**仿真基础设施与关节物体数据集**被引用（与 MuJoCo、Isaac Gym/Lab、PyBullet 一起构成物理仿真基石）。

## 局限

- **任务/动作简化**：论文机器人交互以「悬浮夹爪（flying gripper）」为主，不是完整机械臂 + 夹爪 + 移动平台；门/抽屉两类任务、90% 关节范围成功判据较粗；
- **物理局限**：基于 PhysX 刚体/关节，**不支持软体/布料/流体**（论文也讨论到内容决定是否要 deformable 仿真）；接触/摩擦精度受 PhysX 与参数估计限制；
- **视觉 gap**：默认光栅化使用简单光照/无阴影，ray tracing 更好但更慢；与真实照片仍有 domain gap；
- **关节物体资产是 3D 模型整理而来**：来自 PartNet/ShapeNet，多为人工建模、质量/尺度/物理参数（摩擦/密度）是估计值，不一定匹配真实物体；
- **交互评测 baseline 很弱**：RL 只在 2–16 个训练物体上训练，测试门开启角度 20–30 度（满分 90 度？），远未解决；启发式依赖真值分割/视觉 servoing，不是端到端学习；未做真机 sim-to-real 实验；
- **数据许可与模型来源**：PartNet/ShapeNet 各有许可和署名要求；
- **论文是 2020 年的 v1**：后续 SAPIEN 2/3 与 ManiSkill 在渲染/物理/并行/任务覆盖上已大幅改进，直接引用 2020 数字需注明版本。

## 我的分析

- **SAPIEN 的历史定位**：它是 2020 年「**部件级交互仿真 + 关节物体数据集**」的代表，和 [CALVIN](calvin.md)（2021，语言条件长程操作但用简单几何体）、[RLBench](rlbench.md)（2020，PyRep 桌面任务）形成对比：
  - RLBench：固定小桌面、任务脚本化、重点在任务多样性（100 任务）；
  - CALVIN：简单几何体、大规模 play data、语言条件 + 长程链；
  - **SAPIEN**：真实形状的**关节物体**（门/抽屉等 PartNet-Mobility 2,346 模型）+ 部件级感知/运动属性任务 + 物理引擎/ROS 接口；
  - 三者合起来是 2020–2022 年仿真基准的三大类思路。
- **与机器人学习后半程的关系**：SAPIEN 本身不直接服务 VLA 端到端操作（论文早期），但：
  - **ManiSkill**（基于 SAPIEN）成为大规模并行操作 RL/模仿学习的重要平台；
  - PartNet-Mobility 资产被用于关节物体操作（如 2024–2026 的移动/家务操作 world model、EgoScale 式的灵巧操作仿真）；
  - SAPIEN 的「部件语义分割 + 运动属性 + 铰链/滑轨参数」是后续「affordance/关节估计/3D 场景理解」任务的标准形式。
- **启发式 vs RL 的对比很有启发**：用真值视觉的启发式达到 95.3%/81.8%，而端到端 SAC 泛化到未见物体只有 ~0.6 抽屉成功率、门 20–30 度——说明「能学」和「能泛化」之间差距巨大；论文明确说训练更多、训练物体多样能改进测试泛化，这与今天 [Data Scaling Laws](../papers/2024-data-scaling-laws.md) 的多样性讨论一脉相承。
- **SAPIEN 的工程意义**：同步/异步仿真模式、与 ROS 控制器相同接口、MoveIt 集成，这是想让 sim 上训练的 policy 直接迁移到真机的早期尝试（异步模式像真实世界时钟）；这一点与后来 Isaac Lab / MuJoCo 的 sim-to-real 生态思路一致。
- **局限本质**：SAPIEN 2020 论文是「仿真器 + 数据集 + 任务初始探路」，核心价值是**资产（PartNet-Mobility）与平台（SAPIEN 后续版本、ManiSkill）**；论文里的实验数字是早期 baseline，非常弱，不代表今天 SAPIEN 生态的能力。

## 相关笔记

- 评测基准与仿真环境：[RLBench](rlbench.md)、[CALVIN](calvin.md)、[LIBERO](libero.md)、[LIBERO-Plus](libero-plus.md)、[RoboTwin 2.0](robotwin-2.md)、[RoboCasa](robocasa.md)、[RoboLab](robolab.md)、[WorldArena](worldarena.md)、[RoboArena](roboarena.md)、[SIMPLER](../code/simpler-env.md)
- 代码：[ManiSkill](../code/maniskill.md)、[robosuite](../code/robosuite.md)、[simpler-env](../code/simpler-env.md)、[mujoco](../code/mujoco.md)
- 数据集：[ABC-130K](abc-130k.md)、[DROID](droid.md)、[AgiBot World](agibot-world.md)、[Open X-Embodiment](open-x-embodiment.md)
- 模型：[π0](../models/pi0.md)、[GR00T N1](../models/gr00t-n1.md)、[EgoScale](../models/egoscale.md)
- 论文：[DAgger](../papers/2010-dagger.md)、[HPT](../papers/2024-hpt.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[SAPIEN: A SimulAted Part-based Interactive ENvironment](https://arxiv.org/abs/2003.08515)，v1 2020-03-19，CVPR 2020；PDF v1 §1–§5、Table 1/2/4/5/6、Fig. 1/2/4
- 项目页：[sapien.ucsd.edu](https://sapien.ucsd.edu/)（现为 SAPIEN/ManiSkill 生态入口）
- 代码：[github.com/haosulab/SAPIEN](https://github.com/haosulab/SAPIEN)（2026-12-25 HEAD `788fd0a`）
- 数据出处：2,346 模型 / 46 类 / 14K 可动部件 / PhysX / ROS / MoveIt / OpenGL 4.5 / OptiX / 95.3%、81.8% / SAC 2–16 物体 / Table 6 门角度与抽屉成功率 / 640 模型、779 doors、529 drawers、14 维运动向量 / 20 视角 512×512 均摘自论文 PDF v1。
