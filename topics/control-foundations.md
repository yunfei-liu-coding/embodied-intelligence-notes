---
type: topic
tags: [control, robotics, whole-body-control, wbc, slam, ros, retargeting, overview]
created: 2026-12-26
updated: 2026-12-26
---

# 控制与机器人学基础：从 PID 到全身控制

这篇整理 [Embodied-AI-Guide](https://github.com/TianxingChen/Embodied-AI-Guide) 的控制篇（2026-12-26 查看），并串起本仓库的 [人形机器人与全身控制](humanoid.md)、[System 0/1/2](system-0-1-2.md)、[Sim2Real](sim2real.md) 及代码笔记。核心观点：**控制负责高频稳定，学习负责复杂决策**；VLA 常以 10–50 Hz 输出目标位姿，底下以 500–1,000 Hz 运行控制器把电机拧到位。

原指南的建议是“按需补课”：先达到能跑通策略的最低要求，遇到机械臂抖、捏碎物体、末端到不了目标等具体问题再回头精读。我没有实际调试过这些控制器。

## 一、要学到什么程度

| 你的目标 | 需要掌握 | 建议投入（原指南参考） |
|---|---|---|
| 训练 VLA / 操作策略，机器人由厂商 SDK 驱动 | FK/IK 在做什么、关节空间 vs 末端空间、位置控制与阻抗控制适用条件 | 一周，够用即可 |
| 自己搭真机、调机械臂、做力控任务 | 上面全部 + PID 调参、坐标变换、手眼标定、实时性与延迟 | 一个月，边调边学 |
| 人形 / 四足运动控制、全身控制 | 再加刚体动力学、旋量代数、最优控制（LQR/MPC）、接触与摩擦建模 | 三个月以上，系统学 |
| 移动机器人自主定位导航 | 再加状态估计、EKF、图优化与 SLAM | 两个月以上 |

## 二、控制理论基础

### 1）经典控制

建立反馈直觉：建模、反馈回路、时域/频域、传递函数、前馈与反馈。**PID 是最低配工具**，三个常见现象比背推导更有用：

- 到位后反复抖：P 太大或 D 太小；
- 总差一点到不了：缺积分项或存在静摩擦；
- 启动猛冲：积分饱和，需要 anti-windup。

### 2）现代控制与最优控制

状态空间模型；最优控制把任务写成带代价函数的优化问题，LQR 是经典解析解，也是 MPC 的基础。推荐 CMU 16-745 Optimal Control（含 Julia 作业）。

### 3）先进控制

| 方法 | 解决什么 | 具身场景 |
|---|---|---|
| 鲁棒 / 自适应控制 | 模型参数不准或会变 | 抓起未知重量物体仍稳住 |
| 阻抗 / 导纳控制 | 控制力与位移关系而非硬位置 | 插拔、擦拭、人机协作；避免把物体捏碎 |
| 力位混合控制 | 某些方向控位置、某些方向控力 | 打磨：法向控力、切向控位置 |
| MPC | 滚动时域优化，显式处理约束 | 四足/人形步态、底盘避障 |

实际系统常见组合：**学习策略给目标 + MPC 处理约束 + 阻抗控制调接触响应**。切换控制模式本身不等于稳定或安全，接触任务要验证增益、力矩限幅与接触响应。

## 三、机器人学与工程底座

### 1）运动学与动力学

- **FK**：关节角 → 末端位姿，解唯一；**IK**：末端位姿 → 关节角，可能无解（够不着）或无穷多解（7 自由度冗余），工程上用数值求解器并加限位、避障、平滑约束。
- 策略输出「关节角」还是「末端位姿」（如 RoboTwin 的 `action_type=joint/ee`）有实际差异：joint 绕开 IK 但难跨本体迁移，ee 更通用但依赖可靠 IK。
- 动力学重点：斜对称矩阵、Twist、Exponential of Twist、旋量代数，是力控、MPC、WBC 的共同语言；相比欧拉角可避免万向节死锁与数值问题。
- 入门课程：Modern Robotics（Northwestern，Kevin Lynch，旋量体系 + Python 库）→ Advanced Robotics（Berkeley，Abbeel，连接控制与 RL/IL/Sim2Real）。

### 2）状态估计与 SLAM

桌面操作层常被相机外参替代；一旦移动（移动操作、四足、无人机）就是必修课。用 EKF 或图优化融合 IMU、相机、激光、轮速计：

| 体系 | 代表系统 | 特点 |
|---|---|---|
| VIO | VINS-Mono / VINS-Fusion | 成本低、依赖纹理，无人机/手持常用 |
| 视觉 SLAM | ORB-SLAM3 | 特征点法经典，支持单目/双目/RGB-D |
| LIO | LOAM / FAST-LIO | 精度高、对光照不敏感，室外大场景首选 |
| LIVO | FAST-LIVO2 | 激光与视觉互补，退化场景更鲁棒 |
| 端到端 | DROID-SLAM | 学习式稠密 SLAM，弱纹理好但吃显存 |

系统学习：SLAM Handbook、中文《视觉 SLAM 十四讲》、经典综述（arXiv:1606.05830）。

### 3）ROS 2 与常用库

新项目直接学 ROS 2（ROS 1 已停止维护）；仓库已有 [ROS 笔记](../code/ros.md)。常用库：

| 库 | 用途 |
|---|---|
| cuRobo | CUDA 加速 IK、碰撞检测与运动规划 |
| MoveIt 2 | ROS 生态最通用的运动规划框架 |
| mplib | 轻量规划库，不依赖 ROS，SAPIEN / RoboTwin 常用 |
| IKFast | 为特定机械臂生成解析 IK，速度极快 |
| Pinocchio | 高效刚体动力学库，MPC 与 WBC 常用底座 |

工程细节：多传感器时间同步（数据对不齐会让策略莫名变差）、[LeRobot](../code/lerobot.md)（SO-100/SO-101 低成本臂）。

## 四、全身控制（WBC）与人形运动

WBC 把控制目标从机械臂末端扩展到躯干、腿、手臂、头的整个身体，在完成任务时维持平衡。难点：腿式机器人靠足地接触维持平衡，常见非黏附接触只能提供推力、受摩擦限制，可能滑移或脱离；多接触任务还会用手、膝等部位接触环境。更细的控制栈、接口与代表系统见 [人形机器人与全身控制](humanoid.md) 和 [System 0/1/2](system-0-1-2.md)。

### 1）两条路线

| 路线 | 做法 | 优势 | 代价 |
|---|---|---|---|
| 模型式（MPC + WBC） | 简化模型（如线性倒立摆）在线优化，求解满足接触约束的关节力矩 | 可解释、可加硬约束、不需训练 | 依赖准确建模，复杂地形与富接触难写 |
| 学习式（仿真 RL） | GPU 并行几千环境跑 RL，再迁到真机 | 能学手工难设计的动态行为（跑、跳、翻滚） | 奖励难调，必须跨 Sim2Real Gap |

两者各有适用条件，也可以结合（如学习策略 + 传统 WBC/阻抗）。

### 2）新人入门路径（先跑通再读论文）

| 顺序 | 项目 | 为什么放这里 |
|---|---|---|
| 1 | GMT（General Motion Tracking，arXiv:2506.14770） | 门槛最低：只依赖 MuJoCo、附预训练权重，笔记本能看到 G1 跟着动捕数据动 |
| 2 | Unitree RL Lab / unitree_rl_gym | 厂商官方，模型与真机部署链路最可靠；有 G1/H1 从这里开始；见 [unitree_rl_lab](../code/unitree-rl-lab.md)、[unitree_rl_gym](../code/unitree-rl-gym.md) |
| 3 | ASAP | 讲清 Sim2Real Gap 怎么补：仿真训练后用真机数据学残差动作模型补偿物理误差 |
| 4 | BeyondMimic（arXiv:2508.08241） | 当前动作跟踪质量标杆（后空翻、冲刺、侧手翻），多个公开仓库的默认方法 |
| 5 | HOVER（NVlabs） | 通用神经全身控制器，理解“一个策略支持多种控制接口” |

### 3）训练框架与工具

| 工具 | 定位 |
|---|---|
| Isaac Lab | GPU 并行仿真与训练；见 [isaac-lab](../code/isaac-lab.md) |
| mjlab（arXiv:2601.22074） | 把 Isaac Lab 接口搬到 MuJoCo Warp，去掉 Isaac Sim 依赖，装起来轻 |
| HumanoidVerse | 支持 Isaac Gym / Isaac Sim / MuJoCo 多后端，ASAP 的训练底座 |
| MuJoCo Playground | 现成运动控制环境集合，适合快速验证 |

### 4）动作重定向与遥操作

人形 RL 主流是模仿人类动作，人体骨骼/自由度与机器人对不上，中间必须 **retargeting**：

- **GMR**（General Motion Retargeting）：实时把 AMASS / SMPL-X、BVH / FBX 动作转到 17+ 种人形，且调过参数使下游 RL 能训，目前事实标准；
- **TWIST**：教师-学生蒸馏做实时全身遥操作，人穿动捕设备驱动人形采数据。

原指南提醒：人形运动控制高度依赖**仿真并行采样**（一次训练几千并行环境、上亿步），比操作更吃显卡且几乎离不开仿真；只有消费级显卡时先从四足（自由度少、训练快）或操作方向入手；看到惊艳的人形演示先确认是自主还是遥操。

## 我的判断与实践建议

- **控制是“按需补课”最划算的部分**：只训 VLA 的人先把 FK/IK、关节/末端空间、位置/阻抗控制搞懂就够；要做真机叠加 PID、手眼标定、时间同步、延迟。
- **WBC 学习顺序**：GMT 看跑起来 → Unitree RL Lab 理解真机链路 → ASAP/BeyondMimic 理解 sim2real 与跟踪质量 → HOVER/SONIC 看通用控制器接口；仓库里对应 [SONIC](../models/sonic.md) 与 [SuperMimic](../papers/2026-supermimic.md) 的阅读笔记。
- **不要跳过机器人学基础**：旋量、雅可比、动力学库（Pinocchio）在力控/MPC/WBC 里反复出现；只学深度学习会卡在“为什么这个动作物理上不可行”。
- **选型先看生态**：操作看 SAPIEN / MuJoCo，运动控制看 Isaac Lab / mjlab（详见 [软件基础设施](infrastructure.md)）；换仿真器迁移成本通常高于换模型。

## 相关笔记

- 专题：[人形机器人与全身控制](humanoid.md)、[System 0/1/2 三层架构](system-0-1-2.md)、[Sim2Real](sim2real.md)、[软件基础设施](infrastructure.md)
- 代码：[ros](../code/ros.md)、[mujoco](../code/mujoco.md)、[isaac-lab](../code/isaac-lab.md)、[legged-gym](../code/legged-gym.md)、[rsl-rl](../code/rsl-rl.md)、[unitree-rl-gym](../code/unitree-rl-gym.md)、[unitree-rl-lab](../code/unitree-rl-lab.md)
- 模型/论文：[SONIC](../models/sonic.md)、[DeepMimic](../papers/2018-deepmimic.md)、[SuperMimic](../papers/2026-supermimic.md)

## 来源

- [Embodied-AI-Guide 控制篇](https://github.com/TianxingChen/Embodied-AI-Guide/blob/main/topics/control.md)，2026-12-26 查看
- Modern Robotics 课程：[主页与代码](https://hades.mech.northwestern.edu/index.php/Modern_Robotics)
- CMU 16-745：[Optimal Control](https://optimalcontrol.ri.cmu.edu/)
- 课程/仓库链接（SLAM、ROS 2、cuRobo、MoveIt 2、mplib、Pinocchio、GMT、ASAP、BeyondMimic、HOVER、mjlab 等）均来自原指南控制篇，2026-12-26 查看
- 本仓库相关笔记：[人形机器人与全身控制](humanoid.md)、[System 0/1/2](system-0-1-2.md)
