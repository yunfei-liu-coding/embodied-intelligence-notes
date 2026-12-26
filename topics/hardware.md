---
type: topic
tags: [hardware, sensor, depth-camera, tactile, force-control, data-collection, overview]
created: 2026-12-26
updated: 2026-12-26
---

# 具身智能硬件与传感器：深度相机、力觉、触觉与数采平台

这篇是把外部指南 [Embodied-AI-Guide](https://github.com/TianxingChen/Embodied-AI-Guide) 的硬件篇（2026-12-26 查看）整理成仓库内笔记，并串起本仓库已有的数据与灵巧手笔记。原指南的定位是“从实践出发，先做出能跑起来的最小系统”；**我没有采购或实测这些硬件，规格与结论以厂商页面和原指南为准**。

硬件决定“算法能不能变成真实世界里稳定可复现的系统”。对算法工程师，最直接相关的是**传感器能提供什么观测**和**数据怎么采**；嵌入式、机械和系统设计是让这两件事稳定工作的底座。

## 一、四类传感器与新人优先级

| 类别 | 典型器件 | 回答什么问题 | 新人优先级 |
|---|---|---|---|
| 视觉 | RGB 相机、深度相机 | 目标在哪、场景长什么样 | 必备 |
| 本体感知 | 关节编码器、IMU | 我自己现在是什么姿态 | 通常由本体自带 |
| 力觉 | 关节力矩、六维力/力矩传感器 | 我碰到东西了吗、用了多大力 | 做接触任务时必需 |
| 触觉 | 视触觉传感器、电子皮肤 | 接触点在哪、是否打滑 | 精细操作与研究方向 |

建议先跑通 RGB / 深度 / IMU 这类能直接进闭环的传感器，再引入触觉。触觉的采集、标定与泛化难度都远高于视觉，不适合作为第一个项目。

## 二、深度相机

按成像原理分三类，选型核心是**精度、工作距离与对材质适应性**：

| 原理 | 特点 | 常见型号 |
|---|---|---|
| 双目 / 主动立体 | 双目视差估计深度；主动投影改善弱纹理场景；受光照与距离影响 | RealSense D4xx、Orbbec Gemini 2 |
| 结构光 | 投射图案估计深度；适合部分近距离场景，强环境光会干扰 | RealSense SR300 |
| ToF / iToF | 帧率高、受纹理影响小；边缘易飞点，对反光和吸光材质不友好 | Azure Kinect、Orbbec Femto 系列 |

生态：Intel RealSense（librealsense、realsense-ros，开源代码默认支持最多）、奥比中光 Orbbec（国内供货与售后方便，覆盖三种原理）、Luxonis OAK-D（板载算力，可在相机端跑网络）。

**三个常见坑**：

- **透明与高反光物体**（玻璃杯、不锈钢）深度缺失或偏差，要结合成像原理与实测判断；
- **最小工作距离**因型号而异，末端安装前查规格并实测；
- **RGB 与深度要 align**，否则按彩色像素取的深度对应的是别的位置。

## 三、力觉与本体感知

- **关节力矩**：协作臂和人形常通过电流估计或串联弹性驱动（SEA）提供关节力矩反馈，是阻抗控制与碰撞检测的前提。
- **六维力/力矩传感器**：装在腕部，精度远高于电流估计；插拔、打磨、装配常用，代表厂商有 ATI、宇立仪器、坤维科技。
- **IMU**：角速度 + 加速度，是腿式与无人机姿态估计核心输入；单独用会漂移，通常需结合关节、视觉或激光抑制（VIO/LIO 见 [控制与机器人学基础](control-foundations.md)）。

## 四、触觉感知

触觉在装配、柔性物体、精细抓取和遮挡场景里往往比视觉更可靠。硬件两条主线：**视触觉（Vision-based tactile）** 与 **电子皮肤（E-skin）**。

| 路线 | 原理 | 优点 | 缺点 |
|---|---|---|---|
| 视触觉 | 摄像头观测弹性体/标记点形变，把触觉转成视觉信号 | 高分辨率、易与视觉融合 | 依赖视觉计算、受光照影响、光学与封装复杂 |
| 电子皮肤 | 柔性压力薄膜/纳米传感网络大面积覆盖 | 可大面积、高灵敏度、可伸缩 | 制造与成本高、数据量大、长期稳定性与漂移 |

研究主流硬件是 GelSight Mini 与 DIGIT，生态较成熟；但同型号两个传感器的标定、老化、个体差异都可能对不上，这是统一表征成为核心议题的原因。

### 触觉算法四类落点

原指南列了四类（完整链接见[指南原始硬件篇](https://github.com/TianxingChen/Embodied-AI-Guide/blob/main/topics/hardware.md)）：姿态/接触估计（in-hand、in-scene）、识别与分类（液体属性、透明玻璃）、触觉操控技能（插孔装配、线缆、精细手部、NeuralFeels 等）、统一表征/触觉大模型（如 Binding Touch to Everything，CVPR 2024）。

### 2026 年的“触觉基础模型”

问题根源是不同厂商传感器输出格式完全不同（弹性体形变图像 / 压阻阵列 / 六维力读数），一种传感器上训练的模型难迁移。2026 年几项工作先把异构信号投影到与硬件无关的共享表征再训练策略：

| 工作 | 看点什么 |
|---|---|
| FTP-1（Foundation Tactile Policy，arXiv:2606.13102） | 约 3,000 小时、跨 21 种传感器预训练；不同原理传感器各用一套编码器后投影到共享触觉 Transformer，声称可迁移到训练时没见过的传感器 |
| 𝒩₀-Foundation（`neoteai/N0-Foundation`） | 把每一帧触觉统一表示成传感面上的三轴力场以屏蔽硬件差异；配套开放数千小时 OpenNeoData |

数据工具：**TLabel**（`pip install tlabel`）是开源触觉数据标注与处理工具包，提供统一触觉数据格式，适配 GelSight、PaXini、Daimon、UniVTAC 等 10+ 传感器，被 FTP-1 官方推荐。仿真侧 Genesis 已内置基于 FOTS 的视触觉仿真。

> 以上工作与指标均为原指南转述的厂商/论文口径，我没有复现。仓库里 [灵巧操作与双臂](dexterous-bimanual.md) 也指出：现有真机数据集中带触觉的很少（AgiBot World 视触觉、CALVIN 仿真触觉），触觉评测仍缺位。

## 五、数据采集硬件

所有方案都在同一个权衡上取舍：**动作标注越精确，采集成本越高；设备越轻便，越需要额外的动作映射（retargeting）**。

| 范式 | 代表系统 | 动机与特点 |
|---|---|---|
| 主从遥操作 | ALOHA / Mobile ALOHA | 人操作主臂，从臂复现；动作标注最精确、可直接训练；一人一机实时操作，规模难上去 |
| VR / 动捕遥操作 | Open-TeleVision | VR 头显第一人称立体视觉 + 手部追踪，可远程操作人形；适合双臂与灵巧手 |
| 手持式采集 | UMI | 手持带相机夹爪直接演示，脱离机器人本体；便宜、场景多；要处理本体与视角差异 |
| 外骨骼示教 | AirExo | 穿戴与机器人同构的低成本外骨骼，关节角可直接映射 |
| 灵巧手采集 | DexUMI / 数据手套 | 难点是缩小人手与机器人手的形态差距 |
| 第一人称人类视频 | Ego4D / EPIC-KITCHENS | 放弃精确动作标注换低成本超大规模，通常作预训练数据 |

这些方案在仓库里都有更细的对照：[数据](data.md) 的遥操作对比、[UMI](../datasets/umi.md)、[EgoDex](../datasets/egodex.md)、[Open-AoE](../datasets/open-aoe.md)、[Ego4D](../datasets/ego4d.md)。原指南对新人建议：**优先用公开数据集，不要一上来自建采集系统**；真要采，最低成本起点是 LeRobot 生态的 SO-101 主从臂（整套千元级），先跑通“采 50 条 → 训练 → 评测”闭环。

## 六、硬件生态与常见厂商

原指南列了一批常用平台与厂商（完整链接见原文），按用途归类：

| 用途 | 常见选择 |
|---|---|
| 教育科研臂 / 数采 | 松灵 AgileX（PIPER、PIKA、Cobot Magic）、方舟无限 ARX（X5/X7/R5，Mobile ALOHA 与 RoboTwin 常用）、求之科技 AIRBOT、LeRobot SO-101 |
| 四足 / 人形本体 | 宇树（Go2、H1、G1）、云深处（绝影 X30、DR 系列）、波士顿动力（Spot、Atlas）、加速进化（Booster T1）、众擎（SE01/PM01/T800）、智元（远征/灵犀/精灵）、星动纪元、银河通用、星海图、优必选、魔法原子、开罗青龙（OpenLoong，开源硬件设计图纸） |
| 灵巧手 / 触觉零部件 | 灵心巧手（LinkerHand L20/L30）、灵巧智能 DexRobot（DexHand 021）、帕西尼（触觉传感器 + DexH13 灵巧手）、GelSight |
| 数据 / 仿真平台 | 松应科技、光轮智能、NVIDIA（机器人基建） |

本仓库已有单独笔记的公司：[宇树](../companies/unitree.md)、[云深处](../companies/deep-robotics.md)、[智元](../companies/agibot.md)、[优必选](../companies/ubtech.md)、[银河通用](../companies/galbot.md)、[星海图](../companies/galaxea.md)、[星动纪元](../companies/robotera.md)、[加速进化](../companies/booster-robotics.md)、[众擎](../companies/engineai.md)。

## 七、嵌入式、机械与系统设计（简表）

原指南建议按“入门单片机 → STM32 工程 → 电机驱动 → 嵌入式 Linux”推进嵌入式；机械设计对算法同学最关键的两个产出是**可制造的 CAD** 和**可用于仿真/控制的 URDF**（SolidWorks 生成 URDF）；系统设计关注接口、标定、调试策略、日志与安全。工程上真正卡人的往往是控制链路、延迟和标定，不是算法本身。

## 我的判断与实践清单

- **标定和时间同步是隐性性能**：手眼标定（Eye-in-Hand / Eye-to-Hand）、相机-深度对齐、多传感器时间同步，任意一项偏了，策略在仿真里完美、真机上“总差一点”，而且模型不会报错。
- **先简化模态**：先 RGB + 深度 + 本体跑通；接触任务再加腕部六维力或关节力矩；触觉放到最后，且优先考虑已有统一数据格式的工具（如 TLabel）和公开数据。
- **数采别急着自建**：先用 RoboTwin 预采集轨迹、UMI/EgoDex/Open-AoE 等公开数据验证方法，再用 SO-101 这类低成本主从臂采小规模真机数据补域差。
- **触觉的 2026 变化值得跟踪**：FTP-1 的跨传感器迁移和 𝒩₀ 的三轴力场统一表征如果真能成立，会改变“换一个传感器就要重训”的局面；目前都是论文/公司口径，缺第三方复现。
- **买硬件先看生态**：RealSense、Orbbec、ARX、松灵、宇树、LeRobot 的驱动/SDK/教程最全，出问题更容易搜到答案。

## 相关笔记

- 专题：[数据](data.md)、[灵巧操作与双臂](dexterous-bimanual.md)、[控制与机器人学基础](control-foundations.md)、[仿真到现实](sim2real.md)
- 数据集：[UMI](../datasets/umi.md)、[EgoDex](../datasets/egodex.md)、[Open-AoE](../datasets/open-aoe.md)、[AgiBot World](../datasets/agibot-world.md)、[DROID](../datasets/droid.md)
- 公司：[宇树](../companies/unitree.md)、[云深处](../companies/deep-robotics.md)、[加速进化](../companies/booster-robotics.md)、[傅利叶](../companies/fourier.md)
- 资源：[学习指南与社区资源](../resources/embodied-ai-guide.md)、[仓库清单](../resources/README.md)

## 来源

- [Embodied-AI-Guide 硬件篇](https://github.com/TianxingChen/Embodied-AI-Guide/blob/main/topics/hardware.md)，2026-12-26 查看
- [Embodied-AI-Guide 首页（术语、学习路线、FAQ）](https://github.com/TianxingChen/Embodied-AI-Guide)，2026-12-26 查看
- 触觉基础模型：FTP-1（[arXiv:2606.13102](https://arxiv.org/abs/2606.13102)、[repo](https://github.com/michaelyuancb/ftp1-policy)）；𝒩₀-Foundation（[repo](https://github.com/neoteai/N0-Foundation)）；TLabel（[repo](https://github.com/liesliy/tlabel)）
- 视触觉综述：[算法视角](https://ieeexplore.ieee.org/document/10563188)、[结构视角](https://link.springer.com/article/10.1007/s10846-021-01431-0)；电子皮肤综述：[Chem. Rev.](https://pubs.acs.org/doi/10.1021/acs.chemrev.4c00049)
- 本仓库相关笔记：[数据](data.md)、[灵巧操作与双臂](dexterous-bimanual.md)
