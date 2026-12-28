---
type: paper
title: "OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies"
venue: "arXiv 2026"
year: 2026
url: "https://arxiv.org/abs/2610.02459"
tags: [rua, code-as-policy, ros2, coding-agent, zero-shot, harness, visuomotor-policy]
created: 2026-12-26
updated: 2026-12-28
---

# OpenRUA：只给 ROS 2 和终端，编码智能体就是零样本视觉运动策略

OpenRUA 来自 **伦敦大学学院（UCL）和卡内基梅隆大学（CMU）**：Zhaoyang Chu、Earl T. Barr、Claire Le Goues、Peter O'Hearn、Mark Harman、Federica Sarro、He Ye（通讯作者 He Ye）。论文标题 *OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies*，2026-10-01 放到 arXiv（2610.02459，v1）。

它的核心主张很激进：**不要给机器人大模型另造一套抽象层或专用工具库**。把 ROS 2 的文档和终端交给现成的编码智能体（Claude Code、Codex 等），它自己会看话题/坐标/相机标定，自己写 Python 程序读传感器、算三维坐标、调 MoveIt 2 / rclpy 控制机械臂、检查结果再重试。

一句话概括：**workspace-as-harness，zero abstraction；感知即文件 I/O，操作即写代码。**

- 论文：[arXiv:2610.02459](https://arxiv.org/abs/2610.02459)（[HTML v1](https://arxiv.org/html/2610.02459v1)）
- 代码：[github.com/terminalworld/OpenRUA](https://github.com/terminalworld/OpenRUA)（Apache 2.0）
- 交互演示与文档：[openrua.sh](https://openrua.sh/)
- 发布方式：`pip install -U openrua`；Docker 化桥接 5 个仿真器（robosuite、ManiSkill、RoboTwin、CALVIN、VLABench）、14 个 benchmark；真机用 `openrua connect`，电源、刹车、急停仍由人物理控制

本笔记依据论文摘要、HTML 片段、项目文档和第三方解读写成；**我没有运行 OpenRUA，也没有读完整篇论文（部分数字来自二手解读并已标注）。**

## 解决什么问题

2026 年下半年 RUA 集中出现，但大多数系统先造一层定制 harness：专门的动作原语、手写的技能封装、预设的工作流、MCP server 或 agent 编排器。OpenRUA 问的是：

> 这些 harness 工程是必要的吗？机器人行业用了几十年的 ROS 2 软件栈，本来就是给工程师用的；现代编码智能体能不能直接读懂它、使用它？

作者认为编码智能体已经在软件工程里学会读文档、探索代码库、写脚本、看报错、调试；把它放进一个只给了 ROS 2 文档和终端的空工作区，它应该能像坐在键盘前的 ROS 工程师一样干活。

对照：2022 年的 [Code as Policies](2022-code-as-policies.md) 需要人工设计原语和 API；后续 [VoxPoser](2023-voxposer.md)、[ReKep](2024-rekep.md) 也提供显式的感知/约束接口；OpenRUA 把“接口”缩到最小——**只有机器人原生的 ROS 2**。

## 方法

### 工作区即 harness

- **不提供**动作原语（没有 `pick()` / `place()`）、不规定 agent 流程、不做任务特化；
- 只提供：空的终端工作区、ROS 2 文档、相机/深度/关节状态的数据文件、以及常见 CLI（`ros2`、`rclpy`、MoveIt 2、本地文档）；
- 智能体自己决定：先 `ros2 topic list` / `ros2 action list` / `ros2 interface show` 探索可用话题、坐标系、控制器；再决定怎么感知、怎么动。

### 感知即文件 I/O，操作即编码

| 环节 | OpenRUA 的做法 |
|---|---|
| 感知 | 把相机 RGB、深度、`/joint_states`、力/触觉等话题 dump 成文件；智能体写 Python 处理原始数据（点云重建、深度反投影、分割、坐标变换），自己算出目标的三维坐标或度量值 |
| 操作 | 写并迭代 `rclpy` 脚本，调用标准接口：`FollowJointTrajectory`、夹爪 action、MoveIt 2 IK、笛卡尔速度伺服；脚本里加入检查、重试、闭环反馈 |
| 记忆 | 工作区文件持久化（图像、脚本、调试记录），不依赖模型上下文硬扛长程历史 |
| 执行反馈 | 动作后的新图像、关节状态、报错都写回工作区，下一轮读取 |

论文强调：智能体做的事情超出“会调用工具”，它在**现场造自己的感知和测量工具**，并把语言里的空间关系（“左边”“上面”）变成机器人能执行的坐标。

### 工程接口

- 支持 Claude Code、Codex 等现成编码智能体（论文主实验是 Claude Code + Claude Opus 5）；
- 仿真侧有 Docker 化的桥接：robosuite、ManiSkill、RoboTwin、CALVIN、VLABench，覆盖 14 个 benchmark；
- 真机侧 `openrua connect` 在现有 ROS 2 系统旁打开共享工作区，由智能体检查实时话题、设备、驱动容器；安全关键部分（电源、刹车、急停）保持人工物理控制。

## 实验和结论

论文在 **CaP-Bench、LIBERO-PRO、RoboCasa365** 三个基准上零样本评测（不给特权状态、不给 benchmark 的成功判据）。

### 主结果

| 设置 | 结果 | 备注 |
|---|---|---|
| CaP-Bench | **99.0%** | Claude Code + Claude Opus 5，零样本、无任务专用训练 |
| LIBERO-PRO | **87.0%** | 同上；LIBERO-PRO 含位置和指令扰动，论文用它反驳“VLA 在 standard LIBERO 90%+ 但扰动下降零” |
| RoboCasa365 | 已见单项任务 **61.1%**；已见组合任务 **26.3%** | 来自中国指挥与控制学会的解读，本页未在论文正文核对 |
| RoboCasa365 整体 / 未见组合 | 整体 **39.4%**；未见组合 **28.1%** | 来自第三方解读，且解读称低于 Harness VLA 的 57.1%（未见组合 13.8%）；**二手信息，未核实** |

一个值得注意的对比：纯 RUA 在**没见过**的复合任务上更强（解读称 28.1% vs 13.8%），但在**见过**的熟悉复合任务上反而不如“编码智能体调度已学习策略”的 Harness VLA（26.3% vs 61.0%）。这暴露了 RUA 的“泛化强、熟练度弱”。

### 涌现行为（1500 个 episode）

| 行为 | 占比 |
|---|---|
| 感知：自发写程序处理原始感知并算出度量值 | **96.80%** |
| 操作：自发构建运动控制客户端（如夹爪控制） | **95.87%** |
| 操作：自发写带传感器反馈的闭环控制程序 | **50.13%** |

也就是说，即使不提示，绝大多数回合里模型都会自己写感知代码和控制程序，一半回合会自己加闭环反馈。

### 失败分析

论文专门分析了 413 个失败 episode。但二手来源对归因口径不一致：有解读称约 58% 是**感知/几何错误**而不是“不会写代码”；也有解读称约 58% 是**任务成功判据/任务描述不明确**（如“拉开抽屉”没写距离，评分卡 140 mm）。本页没有核对论文附录 G，**建议以原文为准**。

## 局限

- **依赖强闭源模型**：主结果依赖 Claude Code + Claude Opus 5；没有给出同水平开源骨干的复现。
- **以仿真为主**：三个主 benchmark 是仿真；真机接口存在（`openrua connect`），但长程接触/力控真机任务没有像仿真那样系统评测。
- **无技能库的代价**：熟悉任务上的稳定性和效率不如封装好的技能/策略；写代码也带来延迟和 token 成本。
- **评测公平性**：论文对比的其他系统数字多引自各自论文，作者没有在统一环境下重跑（据二手解读）。
- **安全**：把整个 ROS 2 终端交给模型意味着它可能发出危险动作；真机需要外部急停、限位和隔离工作区。
- **ROS 2 生态绑定**：没有 ROS 2 的机器人/仿真器需要额外适配。

## 对我的启发

1. **“少造一层”也可以是有效设计**：uni-robot-agent 走“统一工具语义 + 五层模块化 harness”，OpenRUA 走“零抽象 + 原生 ROS 2”；两者都能让通用模型操作机器人，说明 harness 的抽象程度是设计空间，不是唯一答案。
2. **编码智能体的能力迁移**：模型在代码/终端里学会的探索、调试、查文档，直接迁移到机器人；这解释了为什么 RUA 进展这么快——蹭了 coding agent 的预训练。
3. **工作区即记忆**：用文件持久化图像、脚本、测量结果，比全文塞进上下文更稳，也便于审计和复现；做长程 agent 时值得借鉴。
4. **泛化 vs 熟练度**：RUA 强在没见过也能想办法，弱在熟悉任务的可靠性和速度；混合系统（RUA 规划 + VLA/技能执行）可能是现实路线（参见 [X-Harness](2026-x-harness.md)）。
5. **验证是下一道坎**：如果失败里有很大比例是“感知/几何”或“成功判据不清”，那么单纯换更强模型不够，需要更好的验证器、标定、状态估计和任务规格。

## 相关笔记

- 方向：[RUA 概述](../topics/RUA概述.md)、[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)、[System 0/1/2](../topics/System-0-1-2三层架构.md)
- 同期工作：[uni-robot-agent](2026-uni-robot-agent.md)、[Fast-RUA](2026-fast-rua.md)、[PEAR](2026-pear.md)、[X-Harness](2026-x-harness.md)
- 前身：[SayCan](2022-saycan.md)、[Code as Policies](2022-code-as-policies.md)、[VoxPoser](2023-voxposer.md)、[ReKep](2024-rekep.md)
- 基准：[RoboDojo](../datasets/robodojo.md)、[RoboWild](../datasets/robowild.md)、[LIBERO](../datasets/libero.md)、[RoboCasa](../datasets/robocasa.md)
- 代码：[terminalworld/OpenRUA](https://github.com/terminalworld/OpenRUA)（暂未单写代码笔记）

## 来源

- 论文：[OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies](https://arxiv.org/abs/2610.02459)，arXiv:2610.02459，2026-10-01
- 论文 HTML：[arxiv.org/html/2610.02459v1](https://arxiv.org/html/2610.02459v1)
- 代码与文档：[github.com/terminalworld/OpenRUA](https://github.com/terminalworld/OpenRUA)、[openrua.sh](https://openrua.sh/)
- 作者发帖（Open Robotics Discourse）：[OpenRUA: What if coding agents just used native ROS 2 directly?](https://discourse.openrobotics.org/t/openrua-what-if-coding-agents-just-used-native-ros-2-directly/60592)，2026-12-04
- 二手解读：
  - 中国指挥与控制学会：[大模型进展专栏第三十八期](http://www.c2.org.cn/h-nd-3509.html)，2026-11-24（RoboCasa365 61.1% / 26.3%）
  - 白拾的物理AI组会（B 站，AI 生成摘要）：[EP.945](https://www.bilibili.com/video/BV1PMUuzzEJJ/)，2026-12-15（涌现行为、413 次失败等；仅作线索）
  - 今日头条：[机器人不用单独训练大脑了？RUA 让钱换地方赚](http://m.toutiao.com/group/7723445321245688358/)（RoboCasa365 39.4% / 28.1% / 26.3%，二手，未核实）
