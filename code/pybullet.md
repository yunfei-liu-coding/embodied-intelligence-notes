---
type: code
repo: "bulletphysics/bullet3"
commit: "d3afe76132fc76b0f9b2359cbaef47a3766e7fbb"
tags: [code, simulation, physics, physics-engine, bullet, pybullet, python, reinforcement-learning]
created: 2026-12-25
updated: 2026-12-28
---

# PyBullet / Bullet Physics SDK（bulletphysics/bullet3）

PyBullet 是 **Bullet Physics SDK** 的 **Python 绑定**，由 Erwin Coumans 与 Yunfei Bai 维护，定位是「面向游戏、机器人学与机器学习的物理仿真 Python 模块」。Bullet 本身是实时碰撞检测与多物理仿真 C++ SDK，用于 VR、游戏、视觉特效、机器人学与机器学习；PyBullet 在其上提供 `pip install pybullet` 即用的 Python API、URDF/SDF/MJCF 加载、机器人控制与 RL 环境示例（`pybullet_envs` / `deep_mimic`）。它是 2016–2022 年间机器人强化学习与操作仿真最常用的轻量引擎之一，论文 [CALVIN](../datasets/calvin.md) 明确使用 PyBullet 作为物理后端。

本笔记依据 2026-12-25 的 `master` 分支（commit `d3afe76`，最新 tag `3.25`）与仓库 README 整理，没有安装或运行仿真。

- 仓库：<https://github.com/bulletphysics/bullet3>
- 项目页：<https://pybullet.org/>（2026-12-25 查询 `pybullet.org/wordpress/` 返回 404）
- 文档：[PyBullet Quickstart Guide](https://docs.google.com/document/d/10sXEhzFRSnvFcl3XxNGhnD4N2SedqwdAvK3dsihxVUA/edit)（README 指向）
- 论坛/历史讨论：<https://bulletphysics.github.io/>
- 许可证：**zlib**（各源文件除非单独标注）
- 最新 tag：`3.25`（`git ls-remote --tags` 查询，2026-12-25）

## 仓库内容

- **Bullet Physics SDK**（C++）：实时碰撞检测与多物理仿真，覆盖刚体、多体关节、软体/约束等；原始面向 VR/游戏/特效，后被机器人学与 ML 社区广泛采用；
- **PyBullet**：官方推荐的 Python 绑定（README：「highly recommended to use PyBullet Python bindings for improved support for robotics, reinforcement learning and VR」）——`pip3 install pybullet --upgrade --user`；
- **示例环境**（README 命令）：
  - `python3 -m pybullet_envs.examples.enjoy_TF_AntBulletEnv_v0_2017may`（Ant 四足 RL 环境，加载 TensorFlow 策略）；
  - `python3 -m pybullet_envs.examples.enjoy_TF_HumanoidFlagrunHarderBulletEnv_v1_2017jul`（Humanoid Flagrun Harder）；
  - `python3 -m pybullet_envs.deep_mimic.testrl --arg_file run_humanoid3d_backflip_args.txt`（**DeepMimic** 人形动作模仿 RL；与本仓库论文 [DeepMimic](../papers/2018-deepmimic.md) 直接相关）；
- **VR**：支持 HTC Vive / Oculus Rift 的 Physics VR 沙盒（`App_SharedMemoryPhysics_VR`），可从 Python 通过 `SHARED_MEMORY` / `TCP` / `UDP` 连接（README 示例 `p.connect(p.SHARED_MEMORY)`）；
- **ExampleBrowser**：独立的 C++ 演示浏览器（鼠标可抓物体、Alt/Ctrl 切换 Maya 风格相机、F1 截图、ESC 退出、可录 MP4 需 ffmpeg）；
- **构建**：C++ 2003 编译器即可；测试于 Windows、Linux、Mac OSX、iOS、Android；提供 `build_cmake_pybullet_double.sh`、premake、Xcode、Visual Studio 脚本；也可通过 vcpkg `install bullet3`；
- **实验性 OpenCL GPGPU**：整个碰撞检测与刚体动力学可在 GPU 上执行（README 说在 AMD Radeon 7970 / NVIDIA GTX 680 或更好独显上测试过；**不支持 OpenCL CPU 设备**；OpenCL 驱动易编译失败）。

## PyBullet 的能力（基于 README / Quickstart）

- **连接模式**：`DIRECT`（无 GUI 快速批量）、`GUI`（可视化）、`SHARED_MEMORY` / `TCP` / `UDP`（与外部进程/VR 沙盒通信）；
- **模型加载**：URDF、SDF、MJCF（MuJoCo XML）、多体文件等（机器人、关节体、刚体）；
- **物理**：刚体动力学、关节/约束、接触与碰撞、软体（experimental 软体支持）、逆动力学 / 逆运动学、`stepSimulation` 推进；
- **传感器/渲染**：`getCameraImage` 返回 RGB / depth / segmentation（TinyRenderer 软件渲染 + 可用 GPU OpenGL 渲染）；支持关节状态、接触点、射线检测等；
- **多线程/并行**：`DIRECT` 模式下可在多进程/线程中跑多环境（Python 层并行），但**没有 Isaac Gym/MJX 那样的单 GPU 批量张量化**；
- **与 RL 生态**：`pybullet_envs` 是 OpenAI Gym 风格环境集合；DeepMimic 原实现也在该仓库基础上构建。

## 在具身智能 / 机器人学习生态中的位置

- **早期操作/强化学习基准的主力**：
  - 论文 [CALVIN](../datasets/calvin.md)（2021）用 PyBullet 做四环境、24 小时 play data 仿真；
  - 很多 2017–2022 的 RL/操作/机器人学习环境用 PyBullet 做快速原型；DeepMimic 的人形 RL 用 C++ Bullet；
  - 与 [SAPIEN](../datasets/sapien.md)（PhysX 后端）、[RLBench](../datasets/rlbench.md)（V-REP/CoppeliaSim）、[CALVIN](../datasets/calvin.md)（PyBullet）、MuJoCo 系（robosuite/LIBERO/dm_control）并列，是 2020 年前后最为广泛使用的四大物理仿真路线之一；
- **和 MuJoCo / PhysX 的定位差异**：
  - **PyBullet**：`pip install pybullet` 即用、Python 原生、轻量、URDF 友好、教学/RL 原型首选；CPU 单线程为主；
  - **MuJoCo**：高精度接触/关节、CPU 快；有 JAX 版本 **MJX** 支持批量；
  - **Isaac/PhysX**：GPU 大规模并行、与 Omniverse/渲染一体；需 NVIDIA GPU 与复杂安装；
- **近年项目使用变化**：2023 年后的主流 VLA/仿真基准（LIBERO、RoboCasa、SimGym/LIBERO 系列、RoboTwin、Isaac Lab、RoboLab）多基于 MuJoCo、Isaac/PhysX 或 SAPIEN；PyBullet 仍活跃于教学、RL 研究、轻量环境与遗留基准（如 CALVIN 复现、部分机器人仿真）；
- **和本仓库论文的对应**：仓库自带 `deep_mimic` 示例，对应 [DeepMimic](../papers/2018-deepmimic.md)（模仿学习/物理仿真人形控制）；CALVIN 论文用 PyBullet，见 [CALVIN](../datasets/calvin.md)。

## 局限

- **GPU/并行能力弱**：GPU 仅实验性 OpenCL（且不支持 CPU OpenCL 设备）；现代大规模并行仿真（比如同时跑数千环境）需要 MuJoCo MJX / Isaac Gym / PhysX；README 的 OpenCL 说明多年未变，成熟度有限；
- **维护节奏**：GitHub Issue Tracker 因被支持问题淹没而关闭（README 明说，直到清理完毕）；项目页 `pybullet.org/wordpress/` 2026-12-25 返回 404；日常核心开发活跃度低于 MuJoCo/Isaac；
- **物理精度与接触**：相比 MuJoCo 的接触/摩擦建模，PyBullet 在一些接触丰富/精细操作任务上精度与稳定性不同（社区经验各有取舍）；软体为实验性；无原生布料柔性体等现代特性；
- **渲染保真度**：TinyRenderer 软件渲染利于无 GPU 环境，但视觉保真度低；OpenGL 渲染依赖图形环境（headless 服务器不便）；
- **无反事实批量/可微**：没有原生 JAX/Torch 可微物理、也没有 Isaac Lab 规模的向量化环境 API；
- **Python API 不一**：直接调用 `p.connect` / `p.loadURDF` 等底层 API，缺少完整的场景管理/任务抽象；复杂机器人（关节索引、动力学参数、URDF 兼容）需手动处理；
- **软件许可证**：zlib 宽松许可便于商用，但第三方模型/URDF 的许可单独需查；
- **生态迁移**：2023 年后新 benchmark（LIBERO、IsaacSim/RoboLab、SAPIEN/ManiSkill）多转向 MuJoCo/Isaac/SAPIEN，PyBullet 不再是新研究的默认选择。

## 我的分析

- **PyBullet 是「机器人仿真平民化」的代表**：`pip install pybullet` + URDF + Python API 让它成为教学、课程、RL 入门和快速原型的事实标准之一（以及 Gym 时代的 `pybullet_envs`）；相比 MuJoCo 曾经的许可限制（2021 年被 DeepMind 收购、2022 年开源 Apache-2.0 之前）、PhysX 的 NVIDIA GPU 依赖，PyBullet 的零门槛是它长期流行的关键。
- **在物理引擎三件套里的对照**：
  - [MuJoCo](mujoco.md)：**高保真接触 + 机器人学习主流**（robosuite/LIBERO/Playground/MJX）；
  - [PhysX](physx.md)：**GPU 大规模 + Omniverse/Isaac + USD**（Isaac Lab/RoboLab/SAPIEN）；
  - **PyBullet**：**轻量 Python + URDF + 快速原型**（CALVIN、DeepMimic、pybullet_envs）；
  - 如果想选型：单机无 GPU 教学/轻量 RL → PyBullet；现代 VLA/操作基准与高精度接触 → MuJoCo(/MJX)；大规模 GPU 并行与渲染/数字孪生 → Isaac/PhysX。
- **和本仓库研究线的连接**：
  - [CALVIN](../datasets/calvin.md)（PyBullet 后端）作为语言条件长程操作基准；[DeepMimic](../papers/2018-deepmimic.md)（仓库自带 deep_mimic 示例、相关的动作模仿论文）——本仓库中物理引擎类与动作模仿/长程操作直接相关；
  - [SuperMimic](../papers/2026-supermimic.md) 等 2026 物理控制工作虽然可能用不同后端，但 DeepMimic→SuperMimic 的谱系中，PyBullet/Bullet 的 deep_mimic 是早期 RL 实现基础（论文 DeepMimic 用 Bullet，仓库示例 `deep_mimic.testrl` 即其实现之一）；
- **局限本质**：PyBullet 不是为 2026 年的大规模 VLA 数据/评测设计的；它的价值定位是「轻量、易用、Python 原生」的物理引擎与教学/原型工具；在 GPU 并行与高保真渲染上已落后于 Isaac/MuJoCo 生态，但作为历史上大量环境（CALVIN、DeepMimic、Gym 机器人环境）的底座，理解它仍有助于读懂这些基准与论文。

## 相关笔记

- 物理引擎：[MuJoCo](mujoco.md)、[PhysX](physx.md)
- 仿真基准/环境：[CALVIN](../datasets/calvin.md)、[RLBench](../datasets/rlbench.md)、[SAPIEN](../datasets/sapien.md)、[LIBERO](../datasets/libero.md)、[RoboLab](../datasets/robolab.md)
- 论文：[DeepMimic](../papers/2018-deepmimic.md)、[SuperMimic](../papers/2026-supermimic.md)、[DAgger](../papers/2010-dagger.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)
- 代码：[robosuite](robosuite.md)、[simpler-env](simpler-env.md)、[ManiSkill](maniskill.md)、[ROS](ros.md)、[ACT](act.md)
- 软件/硬件：[ROS](ros.md)、[UMI](../datasets/umi.md)、[ALOHA / ACT](act.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 仓库与 README：[github.com/bulletphysics/bullet3](https://github.com/bulletphysics/bullet3)（2026-12-25 HEAD `d3afe76`、tag `3.25`、PyBullet 推荐、示例环境、citation、zlib、OpenCL GPU 说明、VR/ExampleBrowser/构建方式）
- 项目页：[pybullet.org](https://pybullet.org/)（`/wordpress/` 2026-12-25 查询 404）；历史讨论 [bulletphysics.github.io](https://bulletphysics.github.io/)
- 文档：[PyBullet Quickstart Guide](https://docs.google.com/document/d/10sXEhzFRSnvFcl3XxNGhnD4N2SedqwdAvK3dsihxVUA/edit)
- 引用：[Coumans & Bai, PyBullet, a Python module for physics simulation for games, robotics and machine learning](http://pybullet.org)，2016–2021；论文 [CALVIN](../datasets/calvin.md) 明确使用 PyBullet。
