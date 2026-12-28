---
type: code
repo: "ros/ros_comm"
commit: "30483a9f218f1545eec16d3934bf3cb042e2cb5b"
tags: [code, middleware, ros, ros2, robotics, framework, dds, dds-rmw, ros1-eol]
created: 2026-12-25
updated: 2026-12-28
---

# ROS / ROS 2（Robot Operating System）

ROS（Robot Operating System）不是操作系统，而是一套**机器人软件开发框架与软件库、工具集合**：提供节点通信（话题/服务/动作/参数）、坐标变换、传感器/控制抽象、可视化、录制回放、仿真与导航/操作栈等。2026 年的如今 ROS 生态已完全由 **ROS 2** 主导：最新 LTS 为 **Lyrical Luth**（2026 年 5 月），上一个 LTS **Jazzy Jalisco** 支持到 2029 年 5 月，**Humble Hawksbill** 支持到 2027 年 5 月；**ROS 1** 最后版本 **Noetic** 已于 **2025 年 5 月 31 日 EOL**，`ros/ros_comm`（ROS 1 核心仓库，future.md 所列代码链接）已归档（Archived）。

本笔记依据 2026-12-25 的 [docs.ros.org](https://docs.ros.org/)（Lyrical Luth 文档首页）、[ros.org](https://www.ros.org/) 首页、`ros/ros_comm` 归档 README 与 `ros2/ros2`、`ros2/rclcpp`、`ros2/rclpy` 的 HEAD 查询整理，没有安装或运行 ROS。

- 项目页：<https://www.ros.org>
- 文档：<https://docs.ros.org/>（Lyrical Luth 文档首页）
- ROS 1 核心仓库（已归档）：<https://github.com/ros/ros_comm>（2026-12-25 HEAD `30483a9`）
- ROS 2 元仓库：<https://github.com/ros2/ros2>（2026-12-25 HEAD `f248de1`）
- 客户端库：<https://github.com/ros2/rclcpp>（HEAD `e116786`）、<https://github.com/ros2/rclpy>（HEAD `15013a7`）
- 许可证：以各软件包为准（ROS 2 核心多为 Apache-2.0，部分 BSD/MIT）

## 当前状态与版本（2026-12-25 查询 docs.ros.org / ros.org）

| 发行版 | 状态 | 备注 |
|---|---|---|
| **Lyrical Luth**（`lyrical`） | **最新 LTS**（2026 年 5 月） | docs.ros.org 推荐的官方 LTS，文档主入口 |
| **Jazzy Jalisco**（`jazzy`） | LTS，支持至 **2029 年 5 月** | 之前的 LTS |
| **Humble Hawksbill**（`humble`） | LTS，支持至 **2027 年 5 月** | 仍被大量教程/项目使用 |
| **Kilted Kaiju**（`kilted`） | 非 LTS（2025 年 5 月） | 中间发行版 |
| **Rolling Ridley**（`rolling`） | 滚动开发版 | 面向最新开发 |
| **Makoa Mata-mata**（`makoa`） | 下一代（计划 2027 年 5 月） | — |
| **ROS 1 Noetic** | **EOL 2025-05-31** | `ros/ros_comm` 仓库归档 |

- 支持安装/使用平台（Lyrical 文档目录）：**Ubuntu**（二进制/源码）、**Windows**（二进制/源码）、**RHEL/Fedora**（RPM/源码）、**macOS**（源码）、**Raspberry Pi**；
- 中间件（RMW）实现：**DDS** —— Eclipse **Cyclone DDS**、eProsima **Fast DDS**、RTI **Connext DDS**、GurumNetworks **GurumDDS**；以及 **非 DDS** 的 **Zenoh** 绑定；支持在同一系统混用多个 RMW。

## 核心概念（ROS 2）

- **节点（Node）**：独立进程/组件；通过**话题（Topic，发布/订阅）**、**服务（Service，请求/响应）**、**动作（Action，长时任务带反馈）**、**参数（Parameter）** 通信；
- **中间件抽象**：`rcl`（C 公共接口）+ `rmw`（ROS Middleware Interface，对接 Cyclone/Fast/Connext/Gurum DDS 或 Zenoh）；不同 DDS 实现各有 QoS 支持与特性；
- **客户端库**：**rclcpp**（C++）与 **rclpy**（Python）——绝大多数用户日常写节点用它们；
- **QoS**：可靠性、持久性、历史深度、截止时间、租约等，DDS 的核心能力在 ROS 2 中显式暴露；
- **坐标变换与时间**：`tf2` 树；仿真时间 `/clock`、`use_sim_time`；
- **构建与包管理**：`colcon`、`ament`/`ament_cmake`/`ament_python`、`rosdep`、`vcstool`；
- **常用工具**：`rviz2`（3D 可视化）、`rqt`（GUI 插件）、`rosbag2`（录制/回放）、`ros2` 命令行工具（topic/service/action/param/launch/bag）；
- **常用机器人栈**：`Navigation2`（Nav2，移动导航）、**MoveIt 2**（机械臂运动规划）、**ros2_control**（硬件抽象与控制器管理）、**Gazebo**（gz-sim 仿真，已更名并独立于 ROS 生态，但仍通过 ROS 2 桥接）等——这些是 ROS 2 生态中的大型项目，不是单一仓库。

## ROS 1 vs ROS 2（要点）

| 维度 | ROS 1 | ROS 2 |
|---|---|---|
| 状态 | Noetic 2025-05-31 EOL；`ros_comm` 已归档 | 活跃；Lyrical Luth（2026-05）最新 LTS |
| 通信 | 自研 TCPROS/UDPROS + ROS Master（单点） | DDS 去中心化发现（或 Zenoh），无 Master |
| 客户端库 | roscpp / rospy | rclcpp / rclpy |
| 实时/安全 | 非实时、无内置安全 | 支持实时调优、DDS Security/SROS2（可选） |
| 平台 | 主要是 ROS 1 支持的 Linux/Ubuntu（现已 EOL） | Ubuntu/Windows/RHEL/macOS/RPi；支持 macOS 源码构建（含 Apple Silicon 原生探索） |
| 工具链 | roscore、roslaunch、rosbag | ros2 launch、rosbag2、rviz2、rqt |

- 对机器人学习/具身智能项目而言，2026 年新项目应以 ROS 2 为默认；看到 `ros_comm` / `roscore` 就是 ROS 1（已弃用）。

## 在具身智能 / 机器人学习中的位置

- **真实机器人硬件/软件层的标准中间件**：机器人底盘、机械臂、相机、夹爪厂商通常提供 ROS 2 驱动或 SDK；**ros2_control** 管理真实硬件控制器；**MoveIt 2** 做运动规划；**Nav2** 做移动导航；
- **与仿真和学习的连接**：
  - Isaac Sim /[Isaac Lab/PhysX](../code/physx.md)、MuJoCo（经 ROS 2 bridge/相关包）、Gazebo、PyBullet 等仿真可通过 ROS 2 接口接入；
  - 经典游戏/仿真（V-REP/CoppeliaSim、PyRep、[RLBench](../datasets/rlbench.md) 的 V-REP）与 [SAPIEN](../datasets/sapien.md) 早期都提供 **ROS control 接口**（SAPIEN 2020 论文明确支持 ROS 控制接口与 MoveIt 运动规划，见 [SAPIEN](../datasets/sapien.md) 笔记），方便策略从仿真迁移到真机；
  - VLA/LLM 高层规划器（如 SayCan 类）在真机上部署时通常经 ROS 2 话题/服务下发 task 指令；
- **数据采集**：`rosbag2` / **LeRobot** 等工具把真实机器人演示录成数据集（[ABC-130K](../datasets/abc-130k.md)、[DROID](../datasets/droid.md) 等数据平台底层会涉及 ROS/机器人中间件，具体是否用 ROS 以各项目为准）；
- **与 Gradio/ML 的互补**：ROS 2 负责硬实时之外的**控制、通信、调度与可视化**；学习框架（PyTorch/JAX）负责策略推理；典型架构是「ROS 2 节点 + 学习策略推理服务（Python）」。

## 局限

- **ROS 1 已 EOL**：Noetic 2025-05-31 停止支持，`ros/ros_comm` 归档；直到今天还有大量旧教程/代码基于 ROS 1，迁移成本高；
- **ROS 2 复杂度**：DDS 的发现/QoS/多播/网络配置对新手不友好；不同 DDS 实现（Cyclone/Fast/Connext/Zenoh）行为差异与兼容性坑；
- **非硬实时**：虽然 ROS 2 支持 real-time 调优（executor、CPU 亲和性、实时内存分配、`ros2_control` 实时循环等），但不是硬实时（hard real-time）RTOS，安全关键控制（强实时/功能安全）需要 RTOS/确定性中间件或 EtherCAT 等工业总线；
- **不是物理引擎/学习框架**：ROS 只做中间件与工具；物理仿真要 Gazebo/Isaac/MuJoCo/PhysX，学习要 PyTorch/JAX，评测要 benchmark（[LIBERO](../datasets/libero.md)、[RoboArena](../datasets/roboarena.md) 等）；
- **Python 性能**：rclpy 在需要高频确定性控制时不如 C++ rclcpp 或直接 SDK；很多 VLA 研究把推理放 Python、控制放 C++/ros2_control；
- **学习曲线陡**：概念多（节点/话题/服务/动作/QoS/tf2/launch/colcon/ament）且生态庞大（Nav2/MoveIt2/ros2_control/Gazebo），部署到真机涉及大量工程；
- **版本碎片化**：Humble（Ubuntu 22.04）、Jazzy（24.04）、Kilted（24.04，非 LTS）、Lyrical（新 LTS）各自包/API 有变动；不同机器人驱动兼容哪个 ROS 2 版本需确认；
- **安全默认关闭**：DDS Security/SROS2 是可选的，默认通信未加密认证，生产部署需自行启用；
- **跨机房/云边协同**：跨网络部署需处理 DDS 发现范围、VPN/桥接等，云端仿真与真机联调不是开箱即用。

## 我的分析

- **ROS 一直扮演「机器人界的 Linux 发行版」角色**：它本身不提供物理仿真或学习算法，但定义了机器人软硬件的**通信与控制接口标准**；在具身智能 stack 里，它处于最底层的「真机接入与调度」层——上层是 [MuJoCo](mujoco.md)/[PhysX](physx.md)/[PyBullet](pybullet.md) 物理引擎与 [Isaac Sim/Lab]、仿真基准（[LIBERO](../datasets/libero.md)、[CALVIN](../datasets/calvin.md)、[RLBench](../datasets/rlbench.md)、[RoboLab](../datasets/robolab.md)），再往上是策略模型（VLA/WAM）与数据基础设施（[DROID](../datasets/droid.md)、[ABC-130K](../datasets/abc-130k.md)）。
- **2026 年的现状**：ROS 1→ROS 2 的迁移已基本完成（Noetic 2025-05-31 EOL）；ROS 2 LTS 以 2 年为节奏更新（Humble→Jazzy→Lyrical），Jazzy 支持至 2029、Humble 至 2027、Lyrical 是最新 LTS；DDS 生态之外出现 **Zenoh** 等非 DDS RMW，说明社区在探索更轻量的中间件；
- **具身智能研究者的关系**：做大模型策略（VLA/WAM/世界模型）的人不一定直接写 ROS 节点（训练/推理多在 PyTorch/JAX + 仿真器中），但一旦上真机做部署、数据采集与遥操作，几乎一定会遇到 ROS 2（驱动、ros2_control、MoveIt2、rosbag2）；[UMI](../datasets/umi.md)/[ALOHA](../code/act.md) 类硬件及 [ABC-130K](../datasets/abc-130k.md) 自建轻量 ZMQ 通信框架而非 ROS，也是因为 ROS 2 对研究团队较重（论文 ABC 把自研框架类比 ROS 的轻量框架）——这是工程权衡而非否定 ROS 的地位；
- **局限本质**：ROS 2 的生态位是**标准化中间件**，长处与短处都由此而来：生态广、驱动多、工具全，但非硬实时、概念重、版本碎片；对「把 VLA 送上真机」的团队，常见搭配是"ROS 2（硬件/调度）+ 推理服务（Python/Triton）+ 学习/评测栈（PyTorch/Isaac/MuJoCo）"。

## 相关笔记

- 物理引擎：[MuJoCo](mujoco.md)、[PhysX](physx.md)、[PyBullet](pybullet.md)
- 仿真基准/环境：[SAPIEN](../datasets/sapien.md)、[CALVIN](../datasets/calvin.md)、[RLBench](../datasets/rlbench.md)、[LIBERO](../datasets/libero.md)、[RoboLab](../datasets/robolab.md)、[RoboArena](../datasets/roboarena.md)
- 代码：[robosuite](robosuite.md)、[ManiSkill](maniskill.md)、[simpler-env](simpler-env.md)、[isaac-groot](isaac-groot.md)、[ACT / ALOHA](act.md)
- 软件/硬件：[UMI](../datasets/umi.md)、[ALOHA / ACT](act.md)
- 数据：[ABC-130K](../datasets/abc-130k.md)、[DROID](../datasets/droid.md)、[AgiBot World](../datasets/agibot-world.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 模型：[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[GR00T N1](../models/gr00t-n1.md)、[EgoScale](../models/egoscale.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 项目页与文档：[ros.org](https://www.ros.org/)（Jazzy/Jazzy+Lyrical 卡片）、[docs.ros.org](https://docs.ros.org/)（Lyrical Luth 最新 LTS、Jazzy 支持到 May 2029、Humble 到 May 2027、Rolling、Lyrical 文档目录/平台/RMW 列表）、[Lyrical Luth 文档首页](https://docs.ros.org/en/lyrical/)
- ROS 1 归档：`ros/ros_comm`（2026-12-25 HEAD `30483a9`；README：“Archived - ROS 1 End-of-life … ROS Noetic officially reached end of life on May 31st, 2025”）
- ROS 2 代码：`ros2/ros2`（HEAD `f248de1`）、`ros2/rclcpp`（HEAD `e116786`）、`ros2/rclpy`（HEAD `15013a7`）
- 文档/发行版事实：Lyrical Luth（May, 2026）、Kilted Kaiju（May, 2025）、Makoa Mata-mata（May, 2027）、Humble/Jazzy 支持期、RMW 实现（Cyclone DDS、GurumDDS、RTI Connext DDS、Fast DDS、Zenoh）、支持平台（Ubuntu/Windows/RHEL-Fedora/macOS/RPi）均摘自 2026-12-25 抓取的 docs.ros.org 页面。
