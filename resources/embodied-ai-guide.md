# Embodied-AI-Guide 导读与本仓库对应

来源：[TianxingChen/Embodied-AI-Guide](https://github.com/TianxingChen/Embodied-AI-Guide)（社区维护的中文具身智能指南，GitHub Stars 约 1.7 万，2026-12-25 查看；2026-01-15 完成内容重组）。本页是**摘要与索引**：保留对本仓库有用的术语、学习路线、FAQ、社区/会议/论文列表和趋势报告链接，不整段复制原文；原文采用**非商业使用**许可，引用时保留出处。详细技术内容见本仓库新整理的三篇专题：[硬件与传感器](../topics/hardware.md)、[控制与机器人学基础](../topics/control-foundations.md)、[软件基础设施 2026 更新](../topics/infrastructure.md)。

## 这份指南怎么用

设计理念是“一条主线 + 一张全景图”：

- **一条主线**：第 2 章用 RoboTwin 2.0 + XPolicyLab 走通“读论文 → 装环境 → 拿数据 → 训练 ACT → 评测”的完整生命周期；
- **一张全景图**：第 3–7 章按百科全书方式覆盖算法、基础设施、控制与硬件，用来判断每项技术解决什么问题、值不值得深入。

建议：**先动手跑通第 2 章，再按兴趣检索后续章节**，不必通读。

### 按背景选起点

| 你的背景 | 建议起点 | 推荐路径 |
|---|---|---|
| 完全新手 / 在校本科生 | 第 2 章动手教程 | 跑通流程 → 建立认知 → 算法篇 → 按兴趣深入 |
| 有 CV / NLP / 深度学习基础 | 第 4 章算法篇 | 重点看 Robot Learning 与 VLA → 基础设施 → 动手验证 |
| 有自动化 / 机器人学背景 | 第 4 章算法篇 | 了解版图 → 补齐学习与决策 → 熟悉仿真与数据生态 |
| 偏硬件 / 嵌入式 | 第 7 章硬件篇 | 硬件 → 控制 → 动手教程 |
| 想快速了解行业与选题 | 第 3 章认知资料 | 方法论 → 论文列表 → 年度趋势 |

## 术语速查表（20 条）

| 术语 | 一句话解释 |
|---|---|
| Manipulation / Locomotion | 操作（用手臂改变环境）与移动（用腿或轮子移动本体），两条主线 |
| Policy（策略） | 根据观测或历史信息生成动作的规则或模型 |
| IL / BC | 模仿学习利用示范学行为；行为克隆是以监督学习拟合动作的方法 |
| RL | 与环境交互、按奖励信号优化策略 |
| VLA | 直接把图像与语言指令映射为机器人动作的端到端模型 |
| VA | 以视觉为主输入、通常不以语言为条件的动作策略 |
| World Model | 学习环境动态、预测未来状态或观测的模型，可用于规划和数据生成 |
| WAM | 先用世界模型预测接下来会看到什么，再从预测中解出动作的一类策略 |
| Teleoperation | 人通过手柄、动捕或主从设备操控机器人采数据 |
| Demonstration | 一次完整任务执行记录，通常含观测、动作与时间戳 |
| Sim2Real Gap | 仿真与真实在物理、渲染、噪声上的差异 |
| Real2Sim | 把真实场景与物体重建进仿真以缩小差距 |
| Affordance | 物体上“可以被怎样操作”的区域或方式 |
| DoF | 描述系统构型所需的独立变量数，不一定等于关节数 |
| End-effector | 机械臂末端执行部件，如夹爪、吸盘、灵巧手 |
| FK / IK | 由关节角求末端位姿 / 由末端位姿反解关节角 |
| URDF | 描述连杆、关节与惯量的 XML，仿真与控制的通用输入 |
| MPC | 滚动时域内反复求解优化问题生成控制量 |
| WBC | 把控制目标扩展到躯干、腿、头等整个身体的全身控制 |
| SLAM | 同时定位与建图 |

## 新人常见问题（原指南 6 问摘要）

- **前置基础**：会 Python、了解深度学习、能在 Linux 装环境即可；机器人学与控制论不是前置条件，按需补（见[控制与机器人学基础](../topics/control-foundations.md)）。
- **没有真机器人**：大多数人从仿真 + 公开数据集开始；真机有助于发现标定、延迟、接触不确定性。低成本真机可看 LeRobot 的 SO-101 主从臂。
- **显卡要求**：ACT/Diffusion Policy 轻量策略 16 GB 显存够（RoboTwin 教程约 12 GB）；微调 π0/GR00T 等基座通常需 40 GB 以上或 LoRA；仅推理部署要求低得多。
- **先操作还是运动**：CV/深度学习背景上手操作更快（像带动作输出的监督学习）；控制/自动化背景在运动控制更有优势（依赖仿真 RL 与 Sim2Real）。技术栈差异大，建议先选一个做深。
- **与传统机器人学的关系**：不是替代；传统机器人学提供几何、动力学与控制底座，具身智能用学习解决泛化，真实系统几乎都是混合。
- **现在入场晚不晚**：相比语言模型，具身的数据、评测、本体三个层面都还没有公认答案，不依赖超大算力的研究空间依然多。

## 社区、媒体与学习资料

### 中文社区 / 自媒体

- 微信公众号：石麻日记、Lumina 具身智能、机器之心、新智元、量子位、具身智能研究室、具身纪元、Human Five、Xbot 具身知识库、具身智能之心、自动驾驶之心、3D 视觉工坊、将门创投、RLCN 强化学习研究、CVHub。
- 小红书博主（原指南列出）：WhynotTV、TianxingChen、穆尧_YaoMarkMu、许华哲 Harry、周博宇、高飞、李弘扬、朱政、丁琰、YY 硕、Mango-Man、RHOSLab #PI-李永露、正合时宜、心言任永亮、York Yang-Dyna Robotics、哲伦班长、吴翼、丁文超、陈思衡、韩晓光、梁俊卫。
- 社区与 wiki：[Simulately](https://simulately.wiki/)（仿真器 wiki）、[巨神研习社](http://www.jushenyanxishe.com/)、[Lumina 具身智能社区](https://lumina-embodied.ai/)。

### 英文 newsletter / 媒体 / 播客

- Import AI（Jack Clark，政策与产业）、The Batch（DeepLearning.AI）、Ahead of AI（Sebastian Raschka，训练细节）。
- Humanoid Daily、Machine Dawn、IEEE Spectrum Robotics、The Robot Report（商业化与供应链）。
- TWIML AI Podcast、The Robot Brains（Pieter Abbeel 主持）。

### 实验室与学术生态

- Robotics 实验室总结：[知乎 link1](https://zhuanlan.zhihu.com/p/682671294)、[link2](https://zhuanlan.zhihu.com/p/682692024)。
- 具身智能华人高引榜：[Will-Gao/Embodied_Intelligence](https://github.com/Will-Gao/Embodied_Intelligence)。

### 会议与期刊

- 机器人：Science Robotics、TRO、IJRR、JFR、RSS、RA-L、IROS、ICRA、CoRL。
- 视觉：CVPR、ICCV、ECCV；机器学习：NeurIPS、ICML、ICLR；AI/NLP：AAAI、ACL。

### 论文列表（持续跟进）

- Awesome Humanoid Robot Learning（Yanjie Ze）、Paper Reading List（DeepTimber）、Paper List（Yanjie Ze）。
- RoboScholar / Embodied AI Paper List（Tianxing Chen）、Awesome LLM Robotics、Awesome Video Robotic Papers、Awesome Embodied Robotics and Agent。
- awesome-embodied-vla / va / vln、Awesome Affordance Learning、Embodied AI Paper TopConf、Awesome RL-VLA、Awesome Efficient-VLA。
- Awesome Embodied Data（数据金字塔）：[项目页](https://jasper-aaa.github.io/embodied-data-pyramid/)、[repo](https://github.com/worldbench/awesome-embodied-data-pyramid)、[arXiv:2607.24744](https://arxiv.org/abs/2607.24744)。

### 年度趋势报告

- [1,228 篇 VLA 论文里的数据问题](https://labelstud.io/blog/vla-robot-data-problem/)（2026-06，实证分析：VLA 论文量同比增长 5 倍）。
- [VLA 数据集 / 基准 / 数据引擎综述](https://arxiv.org/abs/2604.23001)（2026-04），[repo](https://github.com/ziyaow1010/vla-datasets-benchmarks)。
- State of Robot Learning（2025-12）、许华哲“具身智能：2025 回望”、林天威“具身 VLA 的 2025：从 Demo 到通用的距离”（知乎）。

## 与本仓库笔记的对应

| 指南章节 | 本仓库对应笔记 |
|---|---|
| 第 2 章 动手教程（RoboTwin 2.0 + XPolicyLab） | [RoboTwin 2.0](../datasets/robotwin-2.md)、[ACT](../code/act.md)、[RoboDojo](../datasets/robodojo.md) |
| 算法篇 · Common Tools / Vision FM / Robot Learning / LLM | [VLA 概述](../topics/vla.md)、[数据](../topics/data.md)、[动作输出方式](../topics/action-output.md)、仓库 `models/`、`papers/` |
| 算法篇 · VLA 2026 进展与评测变严 | [VLA 概述](../topics/vla.md)（2026 训练路线分支）、[评测](../topics/eval.md) |
| 基础设施篇 · 仿真器 / 基准 / 数据集 / 工具链 | [软件基础设施 2026 更新](../topics/infrastructure.md)、[评测](../topics/eval.md)、[数据](../topics/data.md)、[Sim2Real](../topics/sim2real.md) |
| 控制篇 · 控制论 / 机器人学 / SLAM / WBC | [控制与机器人学基础](../topics/control-foundations.md)、[人形机器人与全身控制](../topics/humanoid.md)、[System 0/1/2](../topics/system-0-1-2.md) |
| 硬件篇 · 传感器 / 触觉 / 数采硬件 / 厂商生态 | [硬件与传感器](../topics/hardware.md)、[灵巧操作与双臂](../topics/dexterous-bimanual.md)、[数据](../topics/data.md) |

## 相关资源

- [GitHub 仓库清单](README.md)：按分类收录的具身智能、世界模型、仿真器与训练框架仓库及 star 数。
- [学习路线](../roadmap.md)：本仓库的阶段划分与进度。
- [人形机器人专题](../topics/humanoid.md)、[数据专题](../topics/data.md)、[评测专题](../topics/eval.md)

## 来源

- [TianxingChen/Embodied-AI-Guide](https://github.com/TianxingChen/Embodied-AI-Guide)（首页、[算法篇](https://github.com/TianxingChen/Embodied-AI-Guide/blob/main/topics/algorithm.md)、[基础设施篇](https://github.com/TianxingChen/Embodied-AI-Guide/blob/main/topics/infrastructure.md)、[控制篇](https://github.com/TianxingChen/Embodied-AI-Guide/blob/main/topics/control.md)、[硬件篇](https://github.com/TianxingChen/Embodied-AI-Guide/blob/main/topics/hardware.md)），2026-12-26 查看
