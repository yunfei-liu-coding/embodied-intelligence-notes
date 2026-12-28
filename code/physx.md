---
type: code
repo: "NVIDIA-Omniverse/PhysX"
commit: "f87feb8a733d81fe168e427656bdcc11be104187"
tags: [code, simulation, physics, physics-engine, nvidia, physx, gpu, omniverse]
created: 2026-12-25
updated: 2026-12-28
---

# NVIDIA PhysX（NVIDIA-Omniverse/PhysX）

PhysX 是 **NVIDIA** 的物理仿真 SDK：面向 CPU 与 GPU 的可扩展多平台物理求解器，覆盖刚体动力学、关节/articulation、碰撞检测、布料/软体/粒子等，是 **Omniverse / Isaac Sim / Isaac Lab**、以及很多机器人学习仿真环境（如 SAPIEN 早期引擎、OmniGibson 等）的物理底座。仓库同时包含 PhysX SDK、`ovphysx`（OpenUSD 物理仿真的 C API + Python 绑定）以及 Blast（破碎）与 Flow（流体/火焰）库。

本笔记依据 2026-12-25 的 `main` 分支（commit `f87feb8`）、`physx/README.md` 与 `CHANGELOG.md`（最新 v5.13.0）整理，没有编译或运行仿真。

- 仓库：<https://github.com/NVIDIA-Omniverse/PhysX>
- SDK 页面：<https://developer.nvidia.com/physx-sdk>
- 文档：<https://nvidia-omniverse.github.io/PhysX/physx/index.html>
- 许可证：`physx/` 与 `ovphysx/` 源码为 **Apache-2.0**（各自 `LICENSE.md`）；SDK 二进制/`ovphysx` wheel 适用 NVIDIA Omniverse 条款；仓库首页另显示 NVIDIA BSD-3 风格版权许可声明——以具体子目录许可证为准
- 最新版本：**PhysX SDK v5.13.0**（`physx/CHANGELOG.md` 顶部）；`ovphysx` 0.8 / 0.8.1 对应 SDK 5.13.0；Omniverse PhysX Extensions 110.1 对应 SDK 5.9.0 / Isaac Sim 6.0.0

## 仓库结构（README）

| 目录 | 说明 |
|---|---|
| `physx/` | **PhysX SDK**：实时物理仿真引擎（C++，支持 CUDA GPU 加速） |
| `ovphysx/` | **ovphysx**：面向 **OpenUSD 物理仿真**的 C API + Python 绑定与 DLPack 张量互操作；`pip install ovphysx` |
| `blast/` | **Blast SDK**：破坏与断裂仿真（destruction and fracture） |
| `flow/` | **Flow SDK**：流体与火焰仿真（fluid and fire） |

### 关键版本对应（README）

- `ovphysx` 0.8.1 ↔ PhysX SDK 5.13.0；0.7 ↔ 5.12.0；0.6 ↔ 5.11.0；0.5 ↔ 5.10.0；0.4/0.3 ↔ 5.9.0；0.2 ↔ 5.8.0；
- Omniverse PhysX Extensions + SDK：110.1 + 5.9.0 ↔ Isaac Sim 6.0.0；110.0 + 5.8.0 ↔ Isaac Sim 6.0.0-dev2；109.0 + 5.7.0 ↔ 6.0.0-dev；107.3 + 5.6.1 ↔ Isaac Sim 5.1.0。

## 平台与构建（CHANGELOG v5.13.0）

- **运行平台**：Linux（在 Ubuntu 22.04、24.04 上用默认 GCC/Clang 测试）；Windows 10 或更高（64-bit）；
- **GPU 加速**：需要支持 **CUDA Toolkit 12.8** 的显卡驱动与 **Volta 及以上** GPU；
- **构建**：克隆仓库后进入 `physx/`，运行 `generate_projects.[bat|sh]` 选择平台生成工程，然后构建；GPU 二进制等依赖通过 NVIDIA **packman** 从 CloudFront 按需下载；
- C++ 源码（含 CMake 配置），`PHYSX_PRESET` 提供 CPU-only 预设（v5.13.0 修复了直接 CMake 配置时预设被忽略的问题）。

## 物理能力（SDK 概览）

- **刚体动力学**：`PxRigidDynamic` / `PxRigidStatic` / kinematic actor、质量/惯性、锁定轴、聚合（aggregates）；
- **关节与 articulation**：D6 等关节（`PxDirectGPUAPI::getD6JointData()` 等 GPU API 可见）；
- **碰撞检测与宽相**：多种 broadphase（如 GPU broadphase `PxBroadPhaseType::eGPU`）、sweep-and-prune、scene query、接触管理（v5.13.0 大量修复 GPU 下 broadphase / 接触数据的边界问题）；
- **GPU 路径**：`PX_SUPPORT_GPU_PHYSX`、CUDA context、`PxSceneFlag::eENABLE_GPU_DYNAMICS`、`eENABLE_DIRECT_GPU_API`（Direct GPU API 允许直接在 GPU 上读写 actor/shape 数据，减少 CPU-GPU 同步）；
- **布料 / 软体 / 粒子**：v5.13.0 changelog 提及 `PxTetrahedronMeshGeometry`（四面体网格可变形体）、`PxParticleSystemGeometry`（粒子系统）以及布料/软体相关修复，说明 SDK 支持这些可变形/粒子模拟路径；
- **扩展库**：Blast（可破坏/断裂）、Flow（流体/火焰）；
- **序列化**：XML（RepX）/二进制 collection；v5.13.0 修复了畸形数值 token、高度场样本数不足、mesh cooking 失败等导致的越界/挂起问题（安全/健壮性 bugfix）。

## 在具身智能 / 机器人仿真生态中的位置

- **NVIDIA 官方生态**：Omniverse、**Isaac Sim**、**Isaac Lab**（大规模 GPU 并行机器人学习）、Isaac Lab Arena / RoboLab 等评测框架的底层物理都是 PhysX；
- **ovphysx**：把 PhysX 暴露给 OpenUSD 物理场景与 Python/DLPack，方便与 PyTorch/JAX 张量互操作——这是 2026 年 NVIDIA 把物理仿真「USD 化 + 张量化」的接口趋势；
- **历史/第三方集成**：论文 [SAPIEN](../datasets/sapien.md)（CVPR 2020）明确说其引擎集成 **PhysX**；很多游戏引擎（Unreal、Unity 等）的物理组件也基于 PhysX（NVIDIA 长期维护，5.1 起逐步开源，2026 年源码以 Apache-2.0 发布）；
- **与 MuJoCo 的对比**：MuJoCo 以 CPU 高精度接触/关节著称、社区生态广（robosuite/LIBERO/Playground 等）；PhysX 以 **GPU 大规模并行**、与 Omniverse/Isaac 渲染管线整合见长，是 2024–2026 年 GPU 并行操作 benchmark（Isaac Lab、RoboTwin、RoboCasa 等）的主要选择之一。

## 局限

- **GPU 加速门槛**：需要 NVIDIA GPU（Volta+）与 CUDA 12.8 驱动；macOS 上无法获得 GPU 加速，ARM 平台（如 Apple Silicon）也不在官方运行平台列表内（仅 Linux x86_64 / Windows x86_64）——对没有 NVIDIA 卡的开发者不友好；
- **构建复杂**：packman 按需从云下载 GPU 二进制，CMake 预设/生成工程步骤多；GPU 路径 bugfix 密集（v5.13.0 大量修复指向 GPU broadphase / Direct GPU API 的成熟度仍在提升）；
- **许可证不统一**：源码 Apache-2.0 但 SDK 二进制/`ovphysx` wheel 依赖 NVIDIA Omniverse 条款；商用与再分发需读各子目录 LICENSE；
- **物理精度/接触**：在关节体精细接触、可变形物体操作等场景与 MuJoCo 相比社区经验各异；且 PhysX 以游戏/实时交互起源，对高精度接触/摩擦/多物理耦合的机器人研究需求需具体验证；
- **API 较重**：C++/PxScene/PxPhysics 等对象生命周期与内存管理复杂，直接上手成本高于 PyBullet/MuJoCo；一般用户通过 Isaac Sim / Isaac Lab / Omniverse 间接使用；
- **ovphysx 较新**：0.x 版本迭代快（0.2→0.8 一年内），API 稳定性与文档尚在发展；
- **社区/第三方资源**：开源社区教程、预编译轮子、现成机器人模型远少于 PyBullet/MuJoCo；很多开源 VLA/操作研究仍以 MuJoCo/PyBullet 为主；
- **非实时保证**：物理求解速度快但不保证硬实时控制（hard real-time）；机器人硬件在环需额外工程。

## 我的分析

- **PhysX 的定位是「NVIDIA 具身仿真栈的物理内核」**：与 [MuJoCo](mujoco.md)（CPU 精度、通用机器人学习）、[PyBullet](pybullet.md)（易用 Python、轻量）并列为机器人仿真三大物理引擎：
  - **PhysX**：GPU 并行 + Omniverse/Isaac + USD/DLPack，主导大规模 GPU 并行学习与工业数字孪生；
  - **MuJoCo**：接触动力学精度 + 生态（robosuite、LIBERO、dm_control、MJX）；
  - **PyBullet**：安装即用、Python 原生、教育/RL 快速原型（[CALVIN](../datasets/calvin.md) 等）；
- **「USD + GPU 物理」对具身大模型的意味**：2026 年的趋势是把物理仿真变成**可微张量接口 + 开放式场景描述（USD）**，PhysX 5.13 的 Direct GPU API / ovphysx / DLPack 是这个方向的代表；与 [MuJoCo](mujoco.md) 的 MJX（JAX 可微/批量）形成 GPU 时代两条并行路径；
- **和本仓库其他条目的关系**：
  - [SAPIEN](../datasets/sapien.md) 2020 论文亲自集成 PhysX（说明 PhysX 早在 2020 就被学术界作为物理后端）；
  - [RoboLab](../datasets/robolab.md) 用 IsaacLab（PhysX 后端）做真机策略域外评测；[RoboTwin 2.0](../datasets/robotwin-2.md)、[WorldArena](../datasets/worldarena.md)、[RoboCasa](../datasets/robocasa.md) 也建立在 NVIDIA/Isaac 生态上；
  - NVIDIA 系列 [RoboLab](../datasets/robolab.md)、[Cosmos](../models/cosmos.md)、[DreamDojo](../models/dreamdojo.md)、[EgoScale](../models/egoscale.md)、[GR00T N1](../models/gr00t-n1.md) 等，物理基础设施主要靠 PhysX/Isaac + Omniverse；
- **不要混淆**：PhysX 只是物理/渲染引擎，不是 benchmark 或学习框架；论文/项目里说的 Isaac Lab、Isaac Gym（旧版）、SAPIEN、Omniverse 是不同层面的东西（Isaac Sim=仿真应用；Isaac Lab=机器人学习框架；PhysX=物理 SDK）；
- **局限本质**：PhysX 的能力强但绑定 NVIDIA GPU/Omniverse 生态，且源码/二进制许可需分别确认；对研究/教学/无 NVIDIA 卡的场景，MuJoCo 与 PyBullet 仍是更易用替代；对大规模 GPU 并行 RL/操作与工业仿真，PhysX 是事实标准。

## 相关笔记

- 物理引擎：[MuJoCo](mujoco.md)、[PyBullet](pybullet.md)
- 仿真基准/环境：[SAPIEN](../datasets/sapien.md)、[RoboLab](../datasets/robolab.md)、[RoboTwin 2.0](../datasets/robotwin-2.md)、[RoboCasa](../datasets/robocasa.md)、[LIBERO](../datasets/libero.md)、[CALVIN](../datasets/calvin.md)、[RLBench](../datasets/rlbench.md)
- 代码：[robosuite](robosuite.md)、[ManiSkill](maniskill.md)、[isaac-groot](isaac-groot.md)、[simpler-env](simpler-env.md)、[mujoco](mujoco.md)
- 软件/硬件：[ROS](ros.md)、[ALOHA / ACT](act.md)、[UMI](../datasets/umi.md)
- 模型：[Cosmos](../models/cosmos.md)、[DreamDojo](../models/dreamdojo.md)、[GR00T N1](../models/gr00t-n1.md)、[EgoScale](../models/egoscale.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 仓库与 README：[github.com/NVIDIA-Omniverse/PhysX](https://github.com/NVIDIA-Omniverse/PhysX)（2026-12-25 HEAD `f87feb8`；目录表、ovphysx/Omniverse 版本对应、组件许可证）
- 文档与 CHANGELOG：[physx/README.md](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/README.md)、[physx/CHANGELOG.md](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/CHANGELOG.md)（v5.13.0 平台/CUDA 12.8/Volta+、GPU API 修复条目）
- SDK 页面：[developer.nvidia.com/physx-sdk](https://developer.nvidia.com/physx-sdk)；用户指南：[nvidia-omniverse.github.io/PhysX/physx/index.html](https://nvidia-omniverse.github.io/PhysX/physx/index.html)
- 第三方引用：[SAPIEN 论文](../datasets/sapien.md) 明确其引擎集成 PhysX；Isaac Sim 6.0.0 对应 Omniverse PhysX Extensions 110.1 / SDK 5.9.0 来自仓库 README 表格。
