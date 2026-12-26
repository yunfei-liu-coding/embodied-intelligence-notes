---
type: topic
tags: [infrastructure, simulator, benchmark, dataset, tooling, physics-engine, overview]
created: 2026-12-26
updated: 2026-12-26
---

# 软件基础设施：2026 年的物理后端、基准、数据集与工具链

这篇整理 [Embodied-AI-Guide](https://github.com/TianxingChen/Embodied-AI-Guide) 的基础设施篇（2026-12-26 查看），重点放在**本仓库其他专题没有覆盖的 2026 年变化**。已有笔记更细的内容不重复：[评测](eval.md)、[数据](data.md)、[Sim2Real](sim2real.md)、[RoboTwin 2.0](../datasets/robotwin-2.md)、[RoboDojo](../datasets/robodojo.md)、[LeRobot](../code/lerobot.md)。

原指南把软件基础设施分成三层加一层工具链：**仿真器**决定能跑什么物理世界，**基准**决定怎么比较，**数据集**决定学到什么分布，**工具链**决定把策略接上环境要付多少工程成本。建议先跑通“一个仿真器 + 一个基准 + 一个数据集”的最小闭环。

## 一、仿真器选型

| 你要做什么 | 推荐起点 | 原因 |
|---|---|---|
| 单臂/双臂操作，尽快跑通全链路 | SAPIEN 系（RoboTwin 2.0、ManiSkill） | 装得快、任务现成、有预采集数据 |
| 四足/人形运动控制（RL） | Isaac Lab 或 MuJoCo Playground | 支持 GPU 并行采样，RL 吞吐高 |
| 精确接触动力学、控制研究 | MuJoCo | 接触动力学与控制接口成熟 |
| 照片级渲染、大规模场景 | Isaac Sim | Omniverse 光追，视觉 Sim2Real 差距小 |
| 与 ROS 打通、移动机器人 | Gazebo | ROS/ROS 2 集成深、传感器插件成熟 |

常见误区：以为“物理越真实越好”。早期最该优化的是**迭代速度**——十分钟跑完一轮训练+评测的环境，比物理完美但配三天的环境更有价值；做 Sim2Real 时再关心接触参数与渲染保真。

选型第一站：社区维护的仿真器 wiki [Simulately](https://simulately.wiki/)，按物理引擎、渲染、并行能力横向对比。

常见搭配（原指南表格）：IsaacGym → legged-gym / parkour；Isaac Sim → BEHAVIOR-1K + OmniGibson / ARNOLD / GarmentLab；MuJoCo → robosuite + robomimic / LIBERO / Meta-World / RoboCasa / Gymnasium-Robotics / RoboHive；SAPIEN → ManiSkill / RoboTwin 2.0；CoppeliaSim → RLBench / PerAct2 / COLOSSEUM；PyBullet → CALVIN / Ravens / VimaBench；Genesis → 跨平台（NVIDIA/AMD/Apple），已支持 LiDAR、深度与触觉传感器；GenieSim（智元）、Gazebo（Open Robotics）、SOFA（软体）。

## 二、2026 年：物理后端在重新洗牌

读 2024 年之前的教程要注意，很多安装命令已跑不通：

- **IsaacGym → Isaac Lab**：legged-gym、parkour 等仍基于 IsaacGym，可读代码学思路，新项目直接用 Isaac Lab。**Isaac Lab 2.x 是稳定线，3.0 仍在 beta**；新 Newton 后端尚未覆盖全部功能（可变形体、吸盘夹爪等仍需 PhysX），追求可复现就留在 2.x。
- **Newton**：NVIDIA、Google DeepMind、Disney Research 共同贡献给 Linux Foundation 的开源物理引擎，基于 Warp 与 OpenUSD，2026 年正式发布；把刚体、布料、颗粒等求解器收进同一框架，正在成为多个仿真器共同的物理底座。
- **MuJoCo Warp**：MuJoCo 的 GPU 并行实现，接触密集场景比早期 MJX 快 1–2 个数量级，MuJoCo Playground 已设为默认。限制：自由度较高（约 60 以上）时性能明显下降；暂不支持自动微分（求梯度仍用 MJX 的 JAX 实现）。
- **mjlab**：把 Isaac Lab 的 manager-based 接口搬到 MuJoCo Warp，**不依赖 Isaac Sim、安装轻量**，是 2026 年人形/四足 RL 值得考虑的新选项。

一句话：**做操作看 SAPIEN / MuJoCo，做运动控制看 Isaac Lab / mjlab，物理后端正向 Newton 与 MuJoCo Warp 收敛**。选定后别频繁换，迁移成本很高。

新增/值得注意的仿真器（均为原指南 2026 年口径，未逐一核实）：

| 项目 | 定位 |
|---|---|
| OmniSim | Apache-2.0，URDF 导入、HTTP/MCP Agent 控制、Newton CPU/GPU 物理、合成数据与可复现基准；Windows 有 beta 安装包 |
| RoboSimStudio（arXiv:2610.18835） | Apache-2.0 交互式 Real2Sim 工具包，基于 Newton，浏览器里搭建并反复修正操作任务仿真，可显式编辑求解器/接触/物理参数，自带布料、软体、绳索、颗粒、液体示例 |
| Alloy（arXiv:2611.16312） | Apache-2.0 Python 物理引擎，基于 MuJoCo Warp 与 Newton，同一场景仿真刚体、布料、软体、沙土、液体，含 Gymnasium 向量化环境与 MCP 服务器 |

## 三、基准：读数字前先对齐三个前提

读成功率时务必确认：**(1) 训练用了多少条演示、(2) 评测跑了多少 episode/几个随机种子、(3) 初始状态固定还是随机**。同一模型换一种设置，差二三十个百分点是常事。

本仓库已有的细笔记不重复；2026 年原指南补充的基准：

| 基准 | 一句话定位 |
|---|---|
| RMBench | 专门考察记忆能力的操作基准，按记忆复杂度分级（π0.6-MEM/π0.7 相关评测） |
| RoboQuest（arXiv:2610.10388） | 仿真厨房 10 个移动操作任务，所需信息被隐藏，要主动搜索与交互测试；开源 5,000 条演示与 π0.5 微调基线 |
| RescueBench（arXiv:2606.01848） | 基于 Unreal Engine / UnrealZoo 的四阶段搜救基准，五级难度，偏多模态探索、救援交互与空间记忆 |
| VLA-Arena（arXiv:2512.22539） | 在静态桌面之外补动态场景与安全约束 |
| LIBERO-Plus | 给 LIBERO 加七类扰动、扩成上万任务分五档难度，见 [LIBERO-Plus](../datasets/libero-plus.md) |
| RoboDojo / RoboArena | 统一仿真+真机评测 / 真机分布式双盲 pairwise；见 [RoboDojo](../datasets/robodojo.md)、[评测](eval.md) |

## 四、数据集：挑之前先问四个问题

**真实还是仿真？同构还是异构？有哪些模态（RGB/RGB-D/语言/触觉/声音）？有没有配套训练代码与采集流程？**

原指南补充的数据集（本仓库尚未单独建笔记）：

| 数据集 | 关键特点 |
|---|---|
| RoboMIND | 10.7 万真实演示、96 类物体、四种协作臂、任务按类别组织 |
| ARIO（All Robots in One） | 2D/3D/文本/触觉/声音五模态；操作+导航；仿真+真实；统一格式 |
| MimicGen / DexMimicGen | 基于 robosuite+MuJoCo 的少量演示扩增；DexMimicGen 面向双臂桌面，增强 Real2Sim2Real |
| FUSE Dataset | 遥操作轨迹；语言指令 + 复杂遮挡；多任务，多传感器融合友好 |
| BiPlay Dataset | 双臂轨迹；随机物体与背景；长视频切片带语言描述 |
| BridgeData V2 | 6 万轨迹，多环境多技能，目标图像/语言指令，遥操作+脚本执行 |
| RH20T | 人机交互数据，含人脸与语音等敏感信息（注意隐私合规），提供缩减版 |
| 白虎数据集 | 异构机器人、多场景多任务，面向跨平台评测与训练（OpenLoong） |
| Ego4D Sounds | 第一人称视频+环境声音，强调动作与声音对齐 |

已有单篇：Open X-Embodiment、AgiBot World、DROID、RoboCasa、RoboTwin 2.0、Ego4D、EgoDex、Open-AoE、UMI、ABC-130K，见 [数据](data.md) 汇总。

## 五、工具链：数据格式与策略部署

| 项目 | 定位 |
|---|---|
| LeRobot | Hugging Face 机器人学习栈：统一数据集格式 + 多策略训练代码。详见 [LeRobot](../code/lerobot.md) |
| XPolicyLab | 把多个策略收敛到同一套部署接口，策略与环境可各用自己的依赖环境、支持跨机器通信；适合同一批任务横向对比多模型。本仓库在 [RoboDojo](../datasets/robodojo.md) 里已提到 |

LeRobot 的三个实用能力（原指南口径）：LoRA/PEFT 微调是一等公民；**Real-Time Chunking（RTC）**可作为开关加在任意 flow matching 策略上缓解推理延迟；支持从 HF Hub 直接加载仿真环境。注意迭代快，**升级先看 release note**（例如已移除对 GR00T N1.5 的支持、只留 N1.7）。

RoboTwin 2.0 + XPolicyLab 的完整动手流程见原指南第 2 章：递归克隆子模块 → 下载/自采轨迹（`decode_image_bit` 读 HDF5 图像，别用 cv2/PIL 以免 RGB 通道静默颠倒）→ 在 `XPolicyLab/policy/ACT/` 走 install/process_data/train → `eval_policy.sh` 多任务评测，并提醒**单任务成功率不能直接和多任务平均比**，需对齐任务集合、数据量、配置、随机种子与动作表示。

## 我的判断

- 真正的 2026 变化是**物理后端收敛**：Newton 与 MuJoCo Warp 成为共同底座，mjlab 去掉了 Isaac Sim 的安装负担；新项目选型时优先看 Isaac Lab 2.x / mjlab / SAPIEN，别从 IsaacGym 教程起步。
- **评测正在变严**：LIBERO 接近饱和，LIBERO-Plus、VLA-Arena、RoboDojo、RoboArena 分别从扰动、动态与安全、仿真+真机统一、真机双盲 pairwise 补足；报告时要写清演示数、episode、种子与初始状态。
- **工具链的价值在对比时体现**：只跑一个策略用自带脚本即可；要在同一套任务横向比较 π0/GR00T/RDT 等，XPolicyLab 的统一部署接口 + LeRobot 统一数据格式能省大量胶水代码，但要注意版本破坏性变更。
- 本仓库已有 [评测](eval.md)、[数据](data.md)、[Sim2Real](sim2real.md) 专题，建议把这篇当作“2026 增量索引”，遇到具体项目再下钻到单篇。

## 相关笔记

- 专题：[评测](eval.md)、[数据](data.md)、[Sim2Real](sim2real.md)、[控制与机器人学基础](control-foundations.md)、[硬件与传感器](hardware.md)
- 代码：[mujoco](../code/mujoco.md)、[isaac-lab](../code/isaac-lab.md)、[maniskill](../code/maniskill.md)、[robosuite](../code/robosuite.md)、[lerobot](../code/lerobot.md)
- 数据集：[RoboTwin 2.0](../datasets/robotwin-2.md)、[RoboDojo](../datasets/robodojo.md)、[RoboArena](../datasets/roboarena.md)、[LIBERO-Plus](../datasets/libero-plus.md)
- 资源：[学习指南与社区资源](../resources/embodied-ai-guide.md)

## 来源

- [Embodied-AI-Guide 基础设施篇](https://github.com/TianxingChen/Embodied-AI-Guide/blob/main/topics/infrastructure.md)，2026-12-26 查看
- [Embodied-AI-Guide 首页（第 2 章 RoboTwin 2.0 + XPolicyLab 教程）](https://github.com/TianxingChen/Embodied-AI-Guide)，2026-12-26 查看
- [Simulately 仿真器 wiki](https://simulately.wiki/)
- 仿真器/基准/数据集链接（OmniSim、RoboSimStudio、Alloy、Genesis、RMBench、RoboQuest、RescueBench、VLA-Arena、RoboMIND、ARIO、MimicGen、DexMimicGen、FUSE、BiPlay、BridgeData V2、RH20T、白虎、Ego4D Sounds 等）均来自原指南，2026-12-26 查看
- 本仓库：[评测](eval.md)、[数据](data.md)、[RoboTwin 2.0](../datasets/robotwin-2.md)
