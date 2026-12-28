---
type: topic
tags: [agent, vlm, overview, tool-use, closed-source]
created: 2026-12-25
updated: 2026-12-28
---

# RUA（Robot-Use Agent）概述

Robot-Use Agent（RUA，机器人使用智能体）是指用通用多模态大模型，通过工具接口控制机器人的一类方法。模型本身没有经过机器人专项训练，依靠一套连接模型和机器人的软件层来获取观测、调用动作，并根据执行反馈调整下一步。

这个方向在 2026 年下半年兴起。本笔记是方向概述，依据一篇第三方综述、几项代表工作的论文和媒体报道写成。

## 定义

RUA 的思路来自电脑使用智能体（Computer-Use Agent）：模型看屏幕截图，决定点哪里、输入什么。RUA 把同样的做法搬到机器人上：模型看相机画面和机器人状态，决定下一步动作，或者写一段程序让机器人执行。

典型的 RUA 由三部分组成：

| 部分 | 作用 |
|---|---|
| 基座模型 | 通用多模态大模型，权重冻结，负责理解任务、规划和判断结果 |
| Harness（工具框架） | 提供观测、感知工具和运动接口，也可以检查模型生成的控制程序 |
| 机器人本体 | 机械臂、夹爪、底盘等硬件，在仿真中由仿真环境代替 |

运行时是一个循环：观测、规划、执行、验证。模型每执行一步，都要确认动作是否达到了目的。

和 VLA 的主要区别是：VLA 在机器人示范数据上训练或微调，直接输出高频动作；RUA 使用没有专门训练过的通用模型，输出工具调用、控制代码或末端目标位姿。

## 发展脉络

### 前身：语言模型控制机器人（2022）

- **SayCan**（2022，Google）：让语言模型从一组已有技能中选择合适的技能，再由系统估计每个技能当前能否成功。
- **Code as Policies**（2022）：让语言模型编写机器人控制代码。

这两项工作确立了“大模型负责高层规划，底层技能负责执行”的分工。当时认为大模型延迟高、空间理解弱，不适合直接控制动作。

### 铺垫（2026 年 7 月）

- **VIA**（斯坦福大学）：把机器人控制改写成“操作可视化界面”的智能体任务。
- **RoboDojo** 基准和排行榜上线，最初收录学习型策略，后来增加了由大模型直接控制机器人的赛道。

### 起点（2026 年 9 月）

- **GPT-6 Astra**（OpenAI）发布，演示了用自然语言指令直接控制机械臂，例如临摹《星空》、削黄瓜皮，没有事先提供示教数据。
- **《Robot-Use Agents》**（2026-09-07，MIT，Phillip Isola）：这篇随笔提出了 RUA 这个名称。文章的主要观点是：机器人是大模型可以调用的又一种工具，和计算器、网络搜索并列；机器人本体不需要改造，一次软件更新开放接口即可。
- RoboDojo 官方加入了 GPT-6 Astra 直接控制基线，得分 28.97。

### 系统涌现（2026 年 10 月–11 月）

- **10 月**：OpenRUA、HexaShell、PyRUA-Lean、RobotWorld 等项目集中出现。
- **11-03**：清华大学和 UC Berkeley 发布 **uni-robot-agent**（论文 arXiv:2611.01560），为 RUA 提供统一、模块化的工具框架。
- **11-10**：Anthropic 发布 **Claude Fable 5.2**，在 RoboDojo 上的得分提高到 64.9。
- **11-16**：Hebbian Robotics 推出公测（YC S26），走工程化路线。
- **11 月**：PEAR 用强化学习提升开源模型的机器人使用能力；苹果的 AMP1、Auriga、JustRUA 等系统和对照研究出现；ORA v0.1 开源。

### 训练开源模型（2026 年 12 月）

- **12-03**：RobotEra 发布 **Fast-RUA**（arXiv:2612.06021），用后训练让开源模型在本地实时运行。
- **12-02**：香港大学发布 **RoboWild** 基准，测试复杂真实场景下的表现。
- **12-17**：一篇较完整的 RUA 综述发布，梳理了 2026 年 7 月至 12 月的研究。

## 主要设计选择

### 模型和控制方式的分工

综述把模型对机器人的控制分为三个层次，它们可以在同一台机器人上共存：

| 层次 | 模型输出 | 负责运动的部分 |
|---|---|---|
| 语言级 | 子目标或技能名称 | 技能控制器、VLA 或其他已训练的策略 |
| 代码级 | 组合感知、规划和验证的程序 | 技能程序、运动规划器、本地控制器 |
| 动作级 | 末端位姿、位移增量或路径点 | 逆运动学、轨迹生成和伺服控制器 |

动作级的响应最慢，但不需要预先准备技能库。实际系统常用混合方式：模型负责判断和恢复，抓取、插入等精细动作交给专用策略。

### Harness 的设计

Harness 决定模型能看到什么、能做什么。uni-robot-agent 把系统分成五层：Agent、Orchestration、Tools、Services 和 Backends。核心是统一的工具语义：不同机器人用相同的参数单位和反馈格式，这样不同机器人上积累的交互数据可以放在一起训练。

同一模型换用不同的 Harness，成绩差别很大。Qwen3.8-Flash-Next 在 RoboDojo 上用 RoboProbe 得 1.90 分，换用 uni-robot-agent 后得 31.39 分。

### 用不用特权信息

“特权信息”指仿真器才有的真实状态，例如物体的精确位姿，以及预设的任务技能。uni-robot-agent 的目标是只用相机标定和机器人描述等真实世界也能获得的信息。它的实验显示，给模型提供深度信息后成绩还会提高。

## 近期进展

### 代表工作

| 工作 | 时间 | 要点 |
|---|---|---|
| [OpenRUA](../papers/2026-openrua.md) | 2026-10 | 把 ROS 2 的文档和终端交给编程智能体，让它自己写程序读取传感器、请求动作、检查结果 |
| [uni-robot-agent](../papers/2026-uni-robot-agent.md) | 2026-11 | 统一、模块化的 Harness，开源，支持仿真和真机 |
| [PEAR](../papers/2026-pear.md) | 2026-11 | 用强化学习提升开源模型的机器人使用能力 |
| [Fast-RUA](../papers/2026-fast-rua.md) | 2026-12 | 基于 Qwen 27B 模型，调用三维感知工具，训练模型做简短推理 |

### 成绩

以下数字都是各论文自报，测试条件不同，不能直接横向比较。

| 设置 | 结果 |
|---|---|
| OpenRUA + Claude Opus 5（仿真） | CaP-Bench 99.0%；LIBERO-PRO 87.0% |
| OpenRUA + Claude Opus 5，RoboCasa365 | 见过的单项任务 61.1%；见过的组合任务 26.3% |
| uni-robot-agent + Qwen3.8-Flash-Next，RoboDojo | 31.39 分，成功率 25.0% |
| uni-robot-agent + GPT-6 Astra，RoboDojo | 51.90 分 |
| uni-robot-agent + Qwen3.8-Flash-Next，真机 19 项任务 | 53.50 分，高于微调后的 π0.5 的 47.75 分 |
| Fast-RUA，LIBERO | 30 轮强化学习后 88.76%，GPT-6 Astra 的参考值是 80.6% |
| Fast-RUA，RoboLab | 50.8% |
| Claude Fable 5.2，RoboWild | 13.28%（所有模型中最高） |

### 延迟的改善

早期 RUA 完成一个桌面任务可能需要几十分钟。Fast-RUA 通过调用三维感知工具和训练模型做简短推理，把每次工具调用的时间降到 1 秒以内，强化学习训练消耗约 0.7k GPU 小时。

## 主要问题

- **三维定位精度**。让通用模型直接输出夹爪的三维位置和朝向，误差较大。常见做法是提供三维感知工具，或把精细动作交给专用策略。
- **推理延迟和成本**。每一步都要调用大模型，需要处理大量图像和文字。
- **复杂场景的成功率低**。RoboDojo 的任务多是桌面上的抓取和放置。RoboWild 包含 38 个场景、4480 个物体实例和 341 个任务与本体的组合，最好的模型成功率只有 13.28%。
- **长程任务难**。任务步骤增多后，模型需要跟踪物体的新位置，成功率明显下降。
- **依赖闭源模型**。成绩最好的系统都依赖 GPT-6 Astra、Claude Fable 5.2 等闭源模型，无法直接训练。PEAR 和 Fast-RUA 在探索开源模型的后训练。
- **安全问题**。仿真中成功不等于安全，有报告指出失败的动作会撞到桌面。
- **没有统一标准和榜单**。各论文的任务子集、时间预算和提示词规则不同。

## 和其他方向的关系

| 方向 | 和 RUA 的关系 |
|---|---|
| [VLA](VLA概述.md) | 分工不同：VLA 在训练分布内动作快而平滑；RUA 擅长新指令、新场景、长程推理和失败恢复。混合系统让 RUA 做规划，VLA 做执行 |
| [WAM](WAM概述.md) | 同上，WAM 可以作为 RUA 调用的操作技能。指令含糊时，WAM 的成功率下降明显 |
| [JEPA](JEPA概述.md) | 目前没有直接关系 |

## 延伸阅读

- 随笔：Robot-Use Agents（Phillip Isola，MIT，2026-09）
- 综述：[Robot-Use Agent 综述：从操作电脑到控制机器人](https://damodev.csdn.net/6b2364e3e5f4ca4eff9898ef.html)（2026-12-17）
- 论文：[OpenRUA](https://arxiv.org/abs/2610.02459)；[uni-robot-agent](https://arxiv.org/abs/2611.01560)；[Fast-RUA](https://arxiv.org/abs/2612.06021)
- 代码：[OpenRUA](https://github.com/terminalworld/OpenRUA)；[uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent)；[Fast-RUA](https://github.com/roboterax/Fast-RUA)；[RoboWild](https://github.com/xlang-ai/RoboWild)
- 基准：[RoboDojo 项目页](https://robodojo-benchmark.com/)；[RoboWild 项目页](https://robowild.xlang.ai/)

## 待写的单篇笔记

- [x] [OpenRUA](../papers/2026-openrua.md)
- [x] [uni-robot-agent](../papers/2026-uni-robot-agent.md)
- [x] [Fast-RUA](../papers/2026-fast-rua.md)
- [x] [RoboDojo 基准](../datasets/robodojo.md)
- [x] [RoboWild 基准](../datasets/robowild.md)

## 来源

- Hermit_Rabbit：[Robot-Use Agent 综述：从操作电脑到控制机器人](https://damodev.csdn.net/6b2364e3e5f4ca4eff9898ef.html)，2026-12-17
- OpenRUA：[OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies](https://arxiv.org/abs/2610.02459)，arXiv:2610.02459，2026-10-01；代码/文档：[github.com/terminalworld/OpenRUA](https://github.com/terminalworld/OpenRUA)、[openrua.sh](https://openrua.sh/)
- uni-robot-agent：[Democratizing Robot-Use Agents: A Unified Harness with Open Models](https://arxiv.org/abs/2611.01560)，arXiv:2611.01560，2026-11-03；项目页：[openrua.ai/uni-robot-agent](https://openrua.ai/uni-robot-agent)
- arXiv:2612.06021（Fast-RUA），2026-12-03；项目页：[roboterax.github.io/Fast-RUA](https://roboterax.github.io/Fast-RUA/)
- RoboDojo：[RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies](https://arxiv.org/abs/2607.04434)，arXiv:2607.04434，2026-07-08；项目页：[robodojo-benchmark.com](https://robodojo-benchmark.com/)
- RoboWild：[ROBOWILD: Can Frontier Models Generalize to Robot Use in the Wild?](https://robowild.xlang.ai/)，XLANG Lab，2026-12；项目页：[robowild.xlang.ai](https://robowild.xlang.ai/)
- 机器之心：[具身智能进入 Agentic Robotics 时代？清华、伯克利开源统一 RUA 框架](https://eu.36kr.com/zh/p/4065250996048773)，2026-11-12
- 新智元：[前沿模型的 Robot-Use，成功率仅 13%！离真正可用还有多远？](https://hub.baai.ac.cn/view/60263)，2026-12-02
- 中国指挥与控制学会：[大模型进展专栏第三十八期](http://www.c2.org.cn/h-nd-3509.html)，2026-11-24
- CSDN：[GPT-6 当老师，27B 学会用机器人：RUA 走到哪一步了](https://blog.csdn.net/Fx_demon/article/details/172794317)，2026-12-20
