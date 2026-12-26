---
type: topic
tags: [dexterous, bimanual, manipulation, hand, tactile, teleoperation, human-video, overview]
created: 2026-12-25
updated: 2026-12-26
---

# 灵巧操作与双臂：任务、手型、数据与方法

「灵巧操作」和「双臂」经常一起出现，但它们是两个不同维度：

- **灵巧操作**关注高自由度的手：多指抓握、手指配合、工具使用、精细放置、可变形物体操作；动作空间从 1 维夹爪变成 6–22 DoF 甚至 24 维手指关节。
- **双臂**关注两只手之间的协调：双手交接、一手固定一手操作、折叠衣物/装袋/装箱、相对位姿与同步。

这两者重叠在「双手 + 多指 + 可变形物体」的任务上（例如双手叠衣服、卷 T 恤），也是当前 VLA/人类数据工作最集中的难点。这篇专题整理仓库里的证据：任务类型、手型与平台、数据来源、训练方法、评测口径和未解问题。

本笔记是横向整理，依据仓库内 [ABC-130K](../datasets/abc-130k.md)、[AgiBot World](../datasets/agibot-world.md)、[UMI](../datasets/umi.md)、[EgoDex](../datasets/egodex.md)、[Open-AoE](../datasets/open-aoe.md)、[RoboTwin 2](../datasets/robotwin-2.md)、[EgoScale](../models/egoscale.md)、[GR00T 2](../models/groot2.md)、[GR00T N1](../models/gr00t-n1.md)、[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[π0.7](../models/pi07.md)、[π\*0.6](../models/pistar06.md)、[Gemini Robotics](../papers/2025-gemini-robotics.md)、[MolmoAct 2](../models/molmoact2.md) 等单篇笔记写成；我没有运行训练或真机实验。

## 一、任务版图：灵巧和双臂到底在考什么

| 任务类型 | 典型任务 | 仓库里的代表与数字 | 难在哪 |
|---|---|---|---|
| 可变形物体 | 卷/叠 T 恤、叠毛巾、叠毛衣、装箱、叠衣物堆叠 | [EgoScale](../models/egoscale.md) Shirt Rolling（每任务 100 条遥操作，Shirt Rolling 仅 20 条）；[UMI](../datasets/umi.md) 双臂叠毛衣 14/20 = 70%；[ABC-130K](../datasets/abc-130k.md) 最长 episode 469 秒（folding t-shirt pile and stacking）；[π0.7](../models/pi07.md) 叠多种衣物、把衬衫翻面 | 状态估计难、抓取点随布料形变、容易需要双臂配合、仿真难做（RoboTwin 2 明确不含布料） |
| 精细手指操作 | 从牌堆搓出一张卡、按颜色插卡槽、从钱包抽信用卡、LEGO 分类、插笔帽、拧瓶盖 | [EgoScale](../models/egoscale.md) Card Sorting；[ABC-130K](../datasets/abc-130k.md) 4 个高精度灵巧任务：信用卡抽取（ABC-VLA）、LEGO 分类、插笔帽、拧瓶盖（后三 ABC-DiT） | 高 DoF 动作、接触与摩擦、力/触觉要求高 |
| 工具使用 | 用夹子夹水果、拿工具再操作、组装纸箱、做三明治、削蔬菜/切西葫芦 | [EgoScale](../models/egoscale.md) Dexterous Tool Use: Tongs for Fruit Transfer；[π0.7](../models/pi07.md) 做浓缩咖啡、组装纸箱、削蔬菜、切西葫芦、换垃圾袋、做花生酱三明治；[GR00T 2](../models/groot2.md) 化学实验（戴手套人类示范迁移到 22-DoF 手） | 工具与目标的接触关系、多步骤切换、需要先抓工具再使用 |
| 双臂协调/交接 | 双手交替折衣、一手固定一手操作、双手交接、协调抓取后放架 | [GR00T N1](../models/gr00t-n1.md) 预训练 GR-1 真机协调双臂 76.6%（11.5/15）、未见物体+容器 73.3%（11/15）；[GR00T 2](../models/groot2.md) 传送带分拣 86%（GR00T 1.7 28%、π0.5 0%，NVIDIA 自报） | 两只手的相对位姿、时序配合、任务分解与失败恢复 |
| 长程组合任务 | 收拾餐桌、洗碗 7 步、装袋、折叠后堆叠 | [UMI](../datasets/umi.md) 洗碗 7 步长程 14/20 = 70%；[AgiBot World](../datasets/agibot-world.md) 任务平均约 30 秒、部分超过 2 分钟；[π0](../models/pi0.md) 叠衣服、收拾餐桌、装袋 | 长程误差累积、子目标切换、需要高层规划 |

**共同难点**：高 DoF 连续动作空间大且多模态；接触力与触觉信息不可见；可变形物体无法用刚体状态完整描述；双臂需要相对位姿与协调；真机评测成本高、方差大；仿真器对布料/液体/触觉支持弱。

## 二、本体与手：平行夹爪 → 多指灵巧手

| 平台 / 工作 | 手型与自由度 | 触觉 | 备注 |
|---|---|---|---|
| [UMI](../datasets/umi.md) | 手持/机器人平行夹爪（连续宽度） | 无 | 夹爪连续宽度可控制抓取力；双臂用两只夹爪，同一 SLAM 地图里定位，夹爪间相对位姿误差 RPE 10.1 mm / 0.8° |
| [ABC-130K](../datasets/abc-130k.md) | 两台 I2RT YAM 6-DoF 平行夹爪（部分 FlexPoint） | 否 | 30 Hz；被动 GELLO 风格 leader arm；低成本双臂路线 |
| [AgiBot World](../datasets/agibot-world.md) | 双臂 AgiBot G1；每只手 6 自由度手指灵巧手（也可装平行夹爪） | 腕部/手部视触觉（部分数据） | 100+ 台同构 G1；头部 + 左右腕三路相机；30 Hz；HIL 审核与错误恢复标注 |
| [EgoScale](../models/egoscale.md) | Galaxea R1Pro 双臂（固定 base 与 torso）+ **22-DoF Sharpa 灵巧手** | 否 | 跨本体验证到 Unitree G1 + 三指手 |
| [GR00T 2](../models/groot2.md) | 支持平行夹爪、灵巧手、人形；评测含 Dexter（双 22-DoF Sharpa 手）、Tianji + Wuji 灵巧手、ROBOTERA 手 | 笔记未提 | 遥操作数据里 Sharpa 灵巧手 2,890 h、Tianji+Wuji 1,256 h；动作输出是手臂和手的关节目标 |
| [π0](../models/pi0.md) / [π0.7](../models/pi07.md) | 平行夹爪为主（π0.7 明确写所有平台都是平行夹爪）；双臂 UR5e、双臂 Trossen、双臂 ARX/AgileX、移动双臂、BiPi 固定双臂 | 否 | π0 统一 18 维状态/动作（两条 6-DoF 臂 + 两个夹爪 + 移动底盘 + 升降躯干），不足补零；自采数据 9.03 亿时间步中双臂 7.97 亿（单臂 1.06 亿） |
| [Gemini Robotics](../papers/2025-gemini-robotics.md) | 主要训练本体 ALOHA 2 双臂；演示到 Franka 双臂、Apptronik Apollo 人形（需专门化） | 否 | 展示折纸、Ziploc 密封袋装零食等精细双手任务 |

几个观察：

- **手型决定动作空间**。平行夹爪是 1 维开合 + 6D 末端（或关节），多指手是 20+ 维手指关节；两者共用同一套 VLA 需要统一动作表示或本体适配器。π0 的做法是把异构本体补零到 18 维；GR00T N1/2 和 HPT 用本体专用编码器/输出头；EgoScale 用 per-embodiment MLP adapters。
- **高 DoF 监督可以迁移到低 DoF**：EgoScale 用 22-DoF 手部动作监督预训练，迁移到 Unitree G1 三指手时仍比无人类预训练基线绝对成功率 **>30%**；说明多指手数据不是只能服务同款手。
- **触觉仍是稀缺模态**：仓库里有明确触觉数据的主要是 [AgiBot World](../datasets/agibot-world.md)（视触觉）和仿真里的 [CALVIN](../datasets/calvin.md)（触觉图像 120×160×2）；EgoScale、EgoDex、Open-AoE、UMI 都没有触觉/力信号，π0/π0.7、GR00T 2 的评测也没有系统用触觉。

## 三、数据从哪来

### 1）真机双手遥操作

- **[ABC-130K](../datasets/abc-130k.md)**：**3,553 h**、**134,806 条**、**195 个任务**、**7 类 primitive**（Pick-and-Place、Fine Pick-and-Place、Folding、Insertion/Ejection、Tool Use、Sorting、Tying/Untying）；1,552 h 带 subgoal 标注；30 Hz；两台 YAM 6-DoF + 3 个 RealSense D405；多操作员 + 被动 leader arm（含被动 leader 上的 DAgger 干预）；任务时长 7 秒到 469 秒。
- **[AgiBot World](../datasets/agibot-world.md)**：**1,001,552 条 / 2,976.4 h / 217 任务 / 87 技能 / 106 场景**，100 多台同构 G1、3,000+ 物体、超 4,000 m² 采集场地；覆盖家庭、零售、工业、餐厅、办公；采集后人工审核成功/失败/错误恢复轨迹，并标注子任务分段与子步骤关键帧。
- **[MolmoAct 2](../models/molmoact2.md)**：**约 720 小时**（博客正文写 700 小时）双臂遥操作 YAM 数据（MolmoAct2-BimanualYAM），任务包括叠毛巾、扫描杂货、给手机充电、收拾餐桌；号称当时最大的开源双臂数据集；MolmoAct 2 因此开箱支持双臂。
- **[DROID](../datasets/droid.md)** 等 350 h 级单臂数据是另一个量级/形态：7.6 万条、350 h、86 任务、单 Franka；说明双臂数据直到 2025–2026 才规模化。
- 硬件成本对照（ABC/ABC 论文口径）：ALOHA 生态硬件约 $20,000、AgiBot G1 约 $30,000 级；ABC 用低成本 YAM 臂把双手数据门槛拉低。

### 2）人类第一人称视频（不需要机器人）

| 数据集 | 规模 | 手部信号 | 采集方式 |
|---|---|---|---|
| [EgoDex](../datasets/egodex.md) | 829 h / 338,000 条 / 194 桌面任务 / 9,000 万帧 / 2.0 TB / 1080p 30Hz | 采集时直接记录 3D 手和手指关节（每手 25 关节）；动作 **2 手 × (3 + 6 + 15) = 48 维**；逐关节置信度 0–1 | Apple Vision Pro，裸手，设备端 SLAM |
| [Open-AoE](../datasets/open-aoe.md) | 约 2,000 h / 500+ 贡献者 / 400+ 手机机型 / 400+ 场景 / 8,000+ 任务 | 原生 110D dense MANO + 48D wrist–fingertip 动作 + validity mask | 消费级手机 + App 在线质检 |
| [EgoScale](../models/egoscale.md) | 20,854 h 人类视频 + 829 h EgoDex | 相对腕部运动 + **retarget 到高 DoF（22-DoF）手的关节动作** | 头戴相机 + 双腕相机，30 FPS，SLAM + 手部姿态估计 |
| [GR00T 2](../models/groot2.md) | Human-1M 人类第一视角视频 **402,730 h**（10 万小时已开放），另 UMI 手持夹爪 **10,184 h / 2,897 任务** | 从人类视频迁移，不直接要求机器人动作 | 头戴/腕戴相机、手套、外骨骼（DexUMI） |

人类数据的价值不只是「量大」：

- [EgoScale](../models/egoscale.md)：人类数据量与验证 loss 满足 `L = 0.024 − 0.003·ln(D)`（R²=0.9983），真机平均任务完成分从 1k h 的 0.30 单调升到 20k h 的 0.71；最终在 5 个灵巧任务上平均成功率 **+54%**，并出现 **one-shot 任务迁移**（Fold Towel 训练 → Fold Shirt，仅 1 条机器人演示 + 每物体 100 条对齐人类轨迹）。
- [GR00T 2](../models/groot2.md)：在 **72 个 Dexter 任务**上，人类视频比例从 0% 到 100%，视频推演任务进度 64%→77%，真机任务进度 50%→70%（NVIDIA 自报，1% 和 10% 的数字在图中未在笔记里抄录）。
- 局限也明显：这些数据都没有触觉、力、精确深度；手部位姿来自设备追踪或估计（EgoDex 在遮挡/高速动作下标注会不完美；Open-AoE/ EgoScale 依赖 MANO 重建 + SLAM），存在 embodiment gap 与 retarget 误差。

### 3）仿真与合成数据

- **[RoboTwin 2](../datasets/robotwin-2.md)**：50 个双臂任务（Aloha-AgileX）、50 Hz 动作、MLLM 生成任务代码 + 运动规划生成轨迹，五类域随机化（杂物、1.1 万张纹理库、光照、桌面高度、语言模板）；论文基准为单任务 50 条干净示范，后续论文多用 `2500 干净 + 25000 随机化`。
- **RoboCasa / MimicGen**：厨房场景、100 任务（25 原子 + 75 长程组合）、MimicGen 自动合成 10 万条轨迹；GR00T N1 用 RoboCasa、DexMimicGen 等作为仿真层。
- **[ABC-Sim](../datasets/abc-130k.md)**：400 h / 20 任务，MuJoCo + Blender 重渲染；sim-real 相关性在 3 个匹配任务、12 个 checkpoint 上 r=0.85 / 0.91。
- **边界**：RoboTwin 2 明确不含布料、液体、柔性物体，接触力、摩擦、相机噪声都比真实简单；多指手/触觉的仿真资产和接触建模更缺。因此「双手 + 可变形物体 + 多指手」目前主要靠真机数据和人类视频，而不是仿真。

## 四、方法：怎么把灵巧和双臂做起来

### 1）大规模行为克隆 + VLA

- **[π0](../models/pi0.md)**：自采数据约 1 万小时 / 7 种机器人配置 / 68 个任务，其中双臂占 7.97 亿 / 9.03 亿时间步；18 维统一状态/动作（双臂 + 夹爪 + 底盘 + 躯干，不足补零），任务包含叠衣服、收拾餐桌、装袋——说明**双臂灵巧任务是 VLA 预训练的主力数据**，不是边角料。
- **[π0.5](../models/pi05.md)** / **[π0.7](../models/pi07.md)**：π0.7 在移动双臂、固定双臂 BiPi、双臂 UR5e、单臂 6-DoF 等平台演示；开箱任务包括做浓缩咖啡、组装纸箱、叠多种衣物、削蔬菜、切西葫芦、换垃圾袋、做花生酱三明治、把衬衫翻面，声称达到 π\*0.6 RL 微调专家水平，在差异大的衣物折叠和纸箱组装上吞吐量更高。
- **[ABC-130K](../datasets/abc-130k.md)**：ABC-DiT（2B）和 ABC-VLA（4.3B）在 3,553 h 数据上做双臂行为克隆，30 Hz 执行并采用异步 action prefix；单张 5090 上推理 **27.6 Hz（DiT）/ 57.2 Hz（VLA）**；在信用卡抽取任务上 ABC-VLA 作为 base 优于 ABC-DiT，说明架构 × 任务有交互。
- **[Gemini Robotics](../papers/2025-gemini-robotics.md)**：以 ALOHA 2 双臂数据为主训练，展示折纸、Ziploc 装零食等精细双手任务与交互恢复，但闭源；跨本体到 Franka 双臂、Apollo 人形需要专门化/微调。

### 2）人类数据预训练、retarget 与对齐

- **[EgoScale](../models/egoscale.md)** 三阶段：Stage I 在 20,854 h 人类视频 + 829 h EgoDex 上预训练（256 张 GB200、100K steps、全参数解冻）；Stage II 用 344 个桌面任务、约 50 h 人类 + 4 h 机器人做对齐 mid-training；Stage III 每任务 100 条遥操作演示后训练（Shirt Rolling 仅 20 条）。核心设计是监督动作定义为**相对腕部运动 + retarget 到高 DoF 手的关节动作**，并在手部动作空间上验证了高 DoF → 低 DoF 迁移。
- **[GR00T 2](../models/groot2.md)** 的 X-Adapt：人类戴手套、头戴 + 腕戴相机示范 → 目标机器人 Dexter（双 22-DoF Sharpa）完成 4 个化学实验任务，垫滤纸成功率 65%；UMI 夹爪示范 → YAM 玩具卡车装配 60%；可穿戴外骨骼手 DexUMI → Tianji + ROBOTERA 灵巧手完成任务；目标机器人自己不需要有这些任务的示范。注意这是项目页/博客自报口径，笔记未读白皮书。
- **无动作标签人类视频**（[Ego4D](../datasets/ego4d.md)、[GR00T N1](../models/gr00t-n1.md)、[LAPA](../models/lapa.md)）：用 VQ-VAE latent action 或 IDM 伪动作把视频纳入训练；GR00T N1 的数据金字塔含 2,517 h 人类视频，这是它覆盖无动作数据的关键。

### 3）动作与协调表示：双臂专用的细节

- **夹爪间相对位姿**是双臂协调的本体感知：[UMI](../datasets/umi.md) 去掉两只夹爪的相对位姿后，双臂叠毛衣成功率从 **70%（14/20）掉到 30%（6/20）**；两只夹爪在同一 SLAM 地图中定位，RPE 10.1 mm / 0.8°。
- **相对末端 SE(3) 轨迹 + 连续夹爪宽度**：UMI 采集/部署不需要外部标定，双臂只需再拿一只夹爪；夹爪宽度连续可调，便于控制抓取力和释放时机。
- **延迟匹配是动态任务的硬需求**：UMI 把 RGB 降采样到 10–20 Hz、按时间戳插值本体状态、丢弃过期动作并补偿执行延迟；不做延迟匹配动态抛掷明显抖动，做了之后动态抛掷分类 105/120 = **87.5%**；双臂用最近邻帧对齐相机，最大偏差 1/60 秒。
- **手部动作维度**：EgoDex 用 48 维（每手 3 位置 + 6 旋转 + 15 关节）；Open-AoE 同时给 110D dense MANO 与 48D wrist–fingertip；EgoScale 用相对腕部 + 22-DoF 手关节 retarget。高维手部动作更适合作为人类数据接口，部署时再 retarget 到目标手型。

### 4）在线纠错：模仿学习不够，需要 DAgger

[ABC-130K](../datasets/abc-130k.md) 的 box folding 是最清晰的证据：

1. 先在 10 小时「collapsed」单任务 box-folding 数据上 SFT，平均 progress 24%——模型懂了任务，但做不了精细调整；
2. 再用被动 leader arm 上的 DAgger 干预采 2 轮数据（每轮约 1–1.5 h，干预率 30%、15%）并继续训练，平均 progress 跳到 **85%**。

这说明对精细/可变形操作，仅靠 SFT 示范会卡在「知道要做什么但手不精细」，on-policy 干预数据性价比很高；同时「collapsed 单操作者数据」的对比也说明多操作者风格差异会伤害拟合。

### 5）仿真/合成数据做预训练与域随机化

- [RoboTwin 2](../datasets/robotwin-2.md) 真机迁移（COBOT-Magic 双臂 4 任务、RDT）：10 条真机 + 1,000 条随机化合成，比只用 10 条真机平均成功率 **+24.4 个百分点**；只用合成数据零样本，在两种未见背景上分别 **+21.0 / +20.5 个百分点**。
- RoboTwin 2 的 clean→hard 掉分也很直接：ACT 29.7→1.7、DP 28.0→0.6、DP3 55.2→5.0、RDT 34.5→13.7、π0 46.4→16.3；预训练过的策略抗扰动更好，但仍会掉 20–30 个点。
- [GR00T N1](../models/gr00t-n1.md) 的仿真 + 神经轨迹在低数据（10% 演示）下提升下游成功率；其真机 76.8% vs 仿真平均 45.0% 也提醒两套任务口径不可直接比较。

## 五、评测与指标

- **成功率**之外，灵巧/双臂更常用：
  - 分级任务完成分 / progress：EgoScale 按阶段 rubric；ABC box folding 用平均 progress（24%→85%）；RoboEval 对双臂操作不只记 pass/fail（MolmoAct 2 0.443 vs 0.405）。
  - 多阶段/子任务成功率：CALVIN 那种逐步核对（虽然 CALVIN 是单臂长程，可借鉴到长程双臂）。
  - 多次 trial 的均值/方差：ABC 每个评测任务 50 trials；ABC-Eval 覆盖 >100 小时真机评测日志 + 固定 rubric。
  - 样本数/试验口径：EgoScale 5 个任务、每任务 100 条演示（Shirt Rolling 20 条）；π0.7 报告与 π\*0.6 专家对比时用了吞吐量指标（衣物折叠、纸箱组装）。
- **现有评测平台**：
  - [RoboTwin 2](../datasets/robotwin-2.md) 是双臂 VLA 最常报的仿真基准（50 任务 Easy/Hard），但用平行夹爪、不含布料/液体；且论文基准与后续多任务协议不同，跨论文比较要先核对训练数据量。
  - **MolmoBot / RoboEval**（MolmoAct 2 使用）：MolmoBot 20.6% vs 10.3%；RoboEval 0.443 vs 0.405；Cortex AI 多策略评测 MolmoAct 2 平均分最高 0.51。
  - **Dexter 任务集（GR00T 2）**：72 个任务、内部评测；[GR00T N1](../models/gr00t-n1.md) 另在 GR-1 真机上评测 Pick-and-Place、Articulated、Industrial、Coordination 四类任务（平均 76.8%）。
  - **ABC 真机固定 3 任务**（throw bottles、load plates、turn mugs）+ 4 个高精度灵巧任务（信用卡、LEGO、笔帽、瓶盖）。
  - 注意：DROID/RoboArena/RoboLab 都是单臂；[LIBERO](../datasets/libero.md) 是单臂 Franka；世界模型评测 [WorldArena](../datasets/worldarena.md) 评的是视频/规划，不是灵巧操作本身。**「双臂 + 多指手 + 触觉」目前没有统一的公开榜单**，各工作自报任务集，横向比较要非常小心。
- **手部轨迹评测**：[EgoDex](../datasets/egodex.md) 用 best-of-K 3D 距离（K=1/5/10，取离真值最近的采样）；结果 K=1 时 BC 反而比扩散/flow 好约 15%，K=5/10 时 EncDec + flow matching 最好（最多好约 34%）——多模态手部轨迹用生成式模型 + 多采样评估更合适。

## 六、实践清单

### 选平台与接口

1. 先定手型（平行夹爪 / 6-DoF 手指手 / 22-DoF 灵巧手）、是否需要触觉、单臂还是双臂；这决定动作维度、数据成本和评测方式。
2. 动作接口优先选**相对末端轨迹 + 连续夹爪/手部关节**，并显式加入双臂相对位姿（UMI 证据：70%→30%）与时间戳/延迟处理。
3. 统一频率和相机：ABC 30 Hz、RoboTwin 2 50 Hz；双臂至少头/腕相机，AgiBot 用头 + 左右腕三路。

### 收数据

- 真机双手：低成本 leader-follower（YAM / GELLO 风格）+ 被动 leader DAgger；记录子任务分段、成功/失败/错误恢复、操作者 ID；注意多操作者风格差异（必要时采「collapsed」单风格数据做对比基线）。
- 人类第一人称：预算允许用 Vision Pro（EgoDex）或头戴+双腕相机（EgoScale）；低成本用手机 App（Open-AoE）；保证手部信号（MANO/3D 关节）与 validity mask。
- 无动作视频：用 VQ-VAE latent action / IDM 打伪标签，或只做视频/子目标预训练（π0.7 的 BAGEL 世界模型也可生成子目标图像）。
- 数据配比：真机负责 grounding，人类视频/合成负责覆盖；参考 EgoScale 的「人类预训练 → 50 h 人 + 4 h 机对齐 → 每任务 100 条」三阶段，或 ABC 的「3.5K h 双臂预训练 → 单任务 finetune → DAgger」。

### 训练与调参

- 大规模双臂预训练：π0 式统一动作空间（补零）+ 流匹配 VLA；或 ABC-DiT / ABC-VLA 式全栈开源配方（单 5090 可推理 27.6/57.2 Hz）。
- 手型差异大时用高 DoF 监督 + 本体 adapter（EgoScale），或目标本体输出头（GR00T 2/GR00T N1）；先验证高 DoF → 低 DoF 迁移。
- 精细任务卡在 20–30% progress 时，优先补 on-policy DAgger 干预（ABC 24%→85%），而不是继续堆 SFT 数据。
- 可变形物体/布料：目前不要指望仿真，优先真机/人类数据；刚体/桌面任务可混 RoboTwin 2 / RoboCasa 并做域随机化。

### 评测

- 报清楚：平台/手型/DoF、任务列表、每任务演示条数、trial 次数、rubric/成功定义、是否可变形物体、是否双臂协调、训练数据是否包含评测任务。
- 除了成功率，报分级 progress、失败模式（抓错、掉、卡住）、多阶段成功率；对手部多模态预测用 best-of-K。
- 双臂协调任务单独列（如交接、折叠、传送带分拣），不要用单臂分数代替；仿真分数（RoboTwin）只当预训练/扰动参考，真机结论需真机验证。

## 七、局限与未解问题

- **数据规模与同构性**：ABC 3,553 h、MolmoAct 2 720 h、AgiBot 2,976 h 都是同构双臂平台（YAM / G1）采集；AgiBot 的 100 万条虽大，但都是同款 G1 + 固定手型，跨到 Franka/UR5e/其他手型需要动作映射或只用视觉。
- **多指手数据仍稀缺**：GR00T 2 遥操作数据中 Sharpa 灵巧手 2,890 h、Tianji+Wuji 1,256 h，EgoScale 只用 22-DoF Sharpa 单机 5 个任务；相比之下平行夹爪数据（π0 的双臂 7.97 亿 timesteps、ABC、RoboTwin）大得多。
- **触觉/力控数据与评测缺位**：只有 AgiBot（视触觉）和 CALVIN（仿真触觉图像）有触觉；EgoScale、EgoDex、Open-AoE、UMI、π0、π0.7、GR00T 2 的评测都没有系统利用触觉/力。
- **人类数据噪声与 embodiment gap**：SLAM/手部姿态估计（EgoScale、Open-AoE）、Vision Pro ARKit 预测（EgoDex）都不是动捕真值；retarget 到不同手型的误差、遮挡（如叠毛巾）与高速动作都会影响监督；人类数据无触觉/力/精确深度。
- **仿真边界**：RoboTwin 2 不含布料、液体、柔性物体；接触力、摩擦、相机噪声简化；多指手/触觉的仿真资产和接触建模更缺；ABC-Sim 只在 3 个匹配任务、12 个 checkpoint 上验证 sim-real 相关性。
- **评测不统一**：没有公开的双臂 + 多指手 + 触觉统一榜单；GR00T 2 的 72 个 Dexter 任务、EgoScale 5 个任务、ABC 3 个固定任务都是内部/自报口径；π0.7 的「达到 RL 专家水平」更多是吞吐量和演示性对比。
- **证据规模有限**：EgoScale 的 +54% 来自 5 个任务、单机；one-shot 迁移只展示了 Fold Towel→Fold Shirt 一个例子；G1 三指手只 2 个任务；π0.7 的专家对比任务数有限。
- **成本与安全**：AgiBot G1 约 $30,000 级、ALOHA 约 $20,000 级，低成本 YAM（ABC）是进步；可变形物体/多指手的失败模式（卡住、撕裂、掉落）在真机上仍有安全与损耗风险。

## 相关笔记

- 双臂数据与博弈环境：[ABC-130K](../datasets/abc-130k.md)、[AgiBot World](../datasets/agibot-world.md)、[UMI](../datasets/umi.md)、[RoboTwin 2](../datasets/robotwin-2.md)、[RoboCasa](../datasets/robocasa.md)、[DROID](../datasets/droid.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 人类第一人称：[EgoDex](../datasets/egodex.md)、[Open-AoE](../datasets/open-aoe.md)、[Ego4D](../datasets/ego4d.md)
- 模型与论文：[EgoScale](../models/egoscale.md)、[GR00T 2](../models/groot2.md)、[GR00T N1](../models/gr00t-n1.md)、[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[π0.7](../models/pi07.md)、[π\*0.6](../models/pistar06.md)、[Gemini Robotics](../papers/2025-gemini-robotics.md)、[MolmoAct 2](../models/molmoact2.md)、[DAgger](../papers/2010-dagger.md)、[LAPA](../models/lapa.md)、[DreamDojo](../models/dreamdojo.md)
- 代码与引擎：[LeRobot](../code/lerobot.md)、[ManiSkill](../code/maniskill.md)、[MuJoCo](../code/mujoco.md)
- 其他专题：[数据](data.md)、[评测](eval.md)、[仿真到现实](sim2real.md)、[VLA 概述](vla.md)、[WAM 概述](wam.md)、[硬件与传感器](hardware.md)（视触觉/电子皮肤与触觉基础模型）

## 来源

本笔记是仓库内专题综述，数字与事实均转引自上述单篇笔记；各笔记标注的原始来源包括：

- ABC-130K（arXiv 2606.27375 与 abc.bot）；AgiBot World Colosseum（arXiv 2503.06669，v5）；UMI（arXiv 2402.10329，v3）；EgoDex（arXiv 2505.11709）；Open-AoE（arXiv 2607.14183）；RoboTwin 2.0（arXiv 2506.18088）；EgoScale（arXiv 2602.16710，v1）；GR00T N1（arXiv 2503.14734）；GR00T 2（NVIDIA 项目页与官方博客，2026-11，笔记未读白皮书）；π0（arXiv 2410.24164）；π0.5（arXiv 2504.16054）；π0.7（arXiv 2604.15483）；π\*0.6（arXiv 2511.14759）；Gemini Robotics（arXiv 2503.20020）；MolmoAct 2（arXiv 2605.02881）；RoboCasa（arXiv 2406.02523）。
- 具体版本、commit、表格口径和抓取时点以各单篇笔记的「来源」小节为准；GR00T 2 的数字为 NVIDIA 自报，引用前请核对项目页原文。
