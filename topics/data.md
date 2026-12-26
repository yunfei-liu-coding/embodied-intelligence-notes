---
type: topic
tags: [data, dataset, teleoperation, data-collection, mixture, scaling-law, cross-embodiment, overview]
created: 2026-12-25
updated: 2026-12-26
---

# 具身智能的数据：采集、遥操作、清洗混合与跨本体泛化

机器人策略的数据问题不是「多采一点」这么简单。它同时是成本问题（真机遥操作贵）、结构问题（不同机器人动作空间不一样）、监督问题（人类视频没有动作标签）和评测问题（真机验证慢且贵）。

这篇专题把仓库里的数据集笔记和涉及数据的论文串起来，回答四个问题：

1. **数据从哪来、各要多少钱**：真机遥操作、手持夹爪、人类可穿戴/视频、仿真与合成；
2. **遥操作方案怎么选**：VR 手柄、主从 leader 臂、手持夹爪、人类第一人称采集；
3. **采完怎么洗、怎么混、怎么 scale**：动作空间对齐、归一化、过滤、混合权重、数据金字塔、scaling law；
4. **跨本体泛化怎么做**：动作空间统一、本体专用适配器、人类到机器人的迁移，以及同构与异构的取舍。

本笔记是横向整理，依据仓库内 [DROID](../datasets/droid.md)、[AgiBot World](../datasets/agibot-world.md)、[ABC-130K](../datasets/abc-130k.md)、[UMI](../datasets/umi.md)、[OXE](../datasets/open-x-embodiment.md)、[EgoDex](../datasets/egodex.md)、[Open-AoE](../datasets/open-aoe.md)、[Ego4D](../datasets/ego4d.md) 以及 [Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[HPT](../papers/2024-hpt.md)、[OpenVLA](../papers/2024-openvla.md)、[EgoScale](../models/egoscale.md)、[GR00T N1](../models/gr00t-n1.md) 等单篇笔记写成；我没有运行训练或复现实验。数字口径以各单篇笔记标注的论文版本和日期为准。

## 一、数据从哪来：四类来源对照

| 来源 | 代表 | 规模（各笔记口径） | 采集硬件门槛 | 动作监督 | 主要短板 |
|---|---|---|---|---|---|
| 真机遥操作（同构平台） | [DROID](../datasets/droid.md) | 7.6 万条 / 350 h / 564 场景 / 86 任务 / 18 套平台 / 50 采集者 | Franka Panda + Robotiq 2F-85 + 3 路 Zed 相机 + Meta Quest 2，15 Hz | 关节空间 + 末端空间动作、夹爪 | 单臂、桌面为主；分布式采集与标定管理成本高 |
| 真机遥操作（大规模同构） | [AgiBot World](../datasets/agibot-world.md) | 1,001,552 条 / 2,976.4 h / 217 任务 / 106 场景 / 100+ 台 G1 | 同构 AgiBot G1，含灵巧手与视触觉；ABC 论文对比中提到其约 $30,000 级机器人 | 30 Hz 动作、子任务分段、错误恢复标注 | 设备贵、场景自建；同构平台 |
| 真机遥操作（低成本同构） | [ABC-130K](../datasets/abc-130k.md) | 134,806 条 / 3,553 h / 195 任务 / 7 类 primitive | 两台 I2RT YAM 6-DoF + 3 个 RealSense D405 + 被动 GELLO 风格 leader arm | 30 Hz 动作；1,552 h 带 subgoal 标注 | 桌面双手、三面白墙围栏降低背景多样性 |
| 手持夹爪 | [UMI](../datasets/umi.md) | 单任务演示；配合[Data Scaling Laws](../papers/2024-data-scaling-laws.md) 采了 40,000+ 条演示 | 3D 打印夹爪约 $73 + GoPro 及配件约 $298，合计约 $371；无需机器人 | SLAM 恢复的夹爪 6D 位姿 + 连续夹爪宽度；SLAM 精度约 6.1 mm / 3.5° | 需要 SLAM 与运动学过滤（约 90% 有效）；主要验证单臂夹爪 |
| 人类第一人称（专用设备） | [EgoDex](../datasets/egodex.md) | 829 h / 338,000 条 / 194 桌面任务 / 9,000 万帧 / 2.0 TB / 1080p 30 Hz | Apple Vision Pro，裸手采集 | 采集时随视频记录 3D 手/手指关节位姿 + 语言标注 | 设备贵、桌面场景；遮挡或极快动作时手部标注不完美 |
| 人类第一人称（众包手机） | [Open-AoE](../datasets/open-aoe.md) | 约 2,000 h / 500+ 贡献者 / 400+ 手机机型 / 400+ 场景 / 8,000+ 任务 | 消费级智能手机 + 采集 App | 原生手部信号、相机轨迹、MANO、原子动作、validity mask | 视角与相机自运动不稳定；FOV/畸变/曝光差异大；隐私与许可管理 |
| 人类第一人称（被动视频） | [Ego4D](../datasets/ego4d.md) | 3,670 h / 931 位佩戴者 / 74 个地点 / 9 个国家 | 7 种现成头戴相机 | 叙事文本、手-物交互等标注；**无逐关节手部 3D 位姿** | 做动作监督需后处理（手部重建、latent action） |
| 人类第一人称（大规模预训练） | [EgoScale](../models/egoscale.md) | 20,854 h + 829 h EgoDex | 头戴相机 + 两个腕部相机，30 FPS | SLAM + 手部姿态估计；监督为相对腕部运动 + 重定向到高 DoF 手的关节动作 | 数据噪声大、无触觉/力/本体感知，动作靠估计与 retarget |
| 仿真与合成 | [ABC-Sim](../datasets/abc-130k.md)、[GR00T N1](../models/gr00t-n1.md)、[RoboTwin 2](../datasets/robotwin-2.md) | ABC-Sim 400 h / 20 任务；GR00T N1 仿真 1,742.6 h + 神经生成 827.3 h | GPU 与仿真器；无需真机 | 自动生成的动作与子目标；ABC 验证 sim-real 相关性 | 保真度、任务分布有限；ABC 的 sim-real 相关性只在 3 个匹配任务、12 个 checkpoint 上验证（strict success r=0.85，progress r=0.91） |

几个直接结论：

- **真机遥操作买的是「动作质量 + 本体 grounding」**。DROID 用统一硬件 + 分布式采集换场景多样性；AgiBot 和 ABC 用同构平台把规模推到百万条/三千小时级，但场景、平台多样性受限。
- **手持夹爪是成本最低的真机级数据通道**。UMI 整套硬件约 $371，没有机器人；代价是只采夹爪示教，需要 SLAM 恢复位姿和运动学过滤。
- **人类第一人称数据已经能规模化，但标注质量分层明显**：EgoDex（Vision Pro 直接追踪）> Open-AoE（手机 App + 后处理流程）> Ego4D（被动视频、无手部位姿）；EgoScale 则用 20,854 h 的头戴+双腕相机把「人类数据预训练」做成了 scaling law。
- **仿真不能替代真机，但能补覆盖**：GR00T N1 的 8,375.7 h 数据金字塔里，仿真 1,742.6 h + 神经生成 827.3 h，真机仍是顶层 grounding。

## 二、遥操作与采集方案对比

| 方案 | 工作原理 | 代表与配置 | 优点 | 缺点 |
|---|---|---|---|---|
| VR 手柄遥操作 | 手柄给出 6D 末端位姿与夹爪开合，直接控制机械臂 | [DROID](../datasets/droid.md)：Meta Quest 2，6D 末端 + 连续夹爪，Polymetis 控制器，**15 Hz**；[HPT](../papers/2024-hpt.md)：Oculus Quest 采相对位姿 + kinesthetic teaching，每任务约 100 条演示，控制 10 Hz | 硬件现成、动作直接、部署到移动平台方便 | 操作者手眼分离、精细/动态任务难；DROID 里整套平台要标定与搬场景 |
| 主从 leader-follower | 操作者拖动一个低惯量 leader，follower 机器人跟随 | ALOHA / GELLO 路线；[ABC-130K](../datasets/abc-130k.md)：两台 YAM + 被动 GELLO 风格 leader arm（含被动 leader 上的 DAgger 干预） | 关节映射直观、适合双手与精细操作；被动 leader 可叠加纠错示范 | 每台 follower 要配一套 leader；硬件成本随双臂上升（ABC 论文提 ALOHA 生态约 $20,000 级） |
| 手持夹爪采集 | 人拿着带相机的夹爪直接做操作，离线 SLAM 恢复位姿 | [UMI](../datasets/umi.md)：GoPro + 3D 打印夹爪，约 $371；腕部鱼眼 + 侧视镜；无机器人、无需外部标定 | 便宜、可在野生环境采；观测与部署夹爪同构 | 只记录夹爪、不含机械臂动力学；需要 SLAM、运动学过滤；精度受 SLAM 限制 |
| 可穿戴人类采集 | 头戴/手机记录人的第一人称操作，天然无机器人 | [EgoDex](../datasets/egodex.md)：Apple Vision Pro 直接 3D 手部追踪；[Open-AoE](../datasets/open-aoe.md)：手机 App + 边缘在线质检；[Ego4D](../datasets/ego4d.md)：头戴相机被动记录 | 规模大、成本低、场景最野生；能覆盖真实日常生活 | 无机器人本体感知；手部位姿靠设备或估计；手→机器人需要 retarget 或 latent action |
| 仿真与合成采集 | 仿真器或重渲染生成示范、自动标注 | [ABC-Sim](../datasets/abc-130k.md)：MuJoCo + Blender，400 h / 20 任务；[GR00T N1](../models/gr00t-n1.md)：DexMimicGen 仿真 + 图像到视频模型生成神经轨迹 | 自动、可扩、可带真值；能测未见任务 | 存在 sim-real gap；神经轨迹是从已有数据放大的反事实变化 |

### 采集协议上的共同经验

- **统一硬件、频率和相机视角**：DROID 的 18 套平台全用同一规格 Franka + Robotiq 2F-85 + 3 路 Zed 相机，控制 15 Hz；ABC 全部是 YAM 臂 + 3 个 RealSense D405，30 Hz。统一硬件降低了混合训练时的异质性。
- **主动制造多样性，而不是在一个场景反复采**：DROID 采集约每 20 分钟换一次场景，每个 episode 从场景的潜在任务里随机抽一个，采集 GUI 还会随机要求扰动（推底座、移动相机、改灯光、增减物体）——这是为了把「场景/视角/任务多样性」写进采集协议。
- **「人在回路」审核与失败标注**：AgiBot World 采集后人工标记成功/失败/错误恢复，并保留子任务分段与错误恢复轨迹；[ABC-130K](../datasets/abc-130k.md) 也用被动 leader 上的 DAgger 干预补纠错数据（box folding 先用 10 h 数据 SFT 到平均 progress 24%，再采 2 轮、每轮约 1–1.5 h 干预，最终 85%）。
- **多操作者是一致性风险**：ABC 论文为 box folding 专门采「collapsed」单操作者风格数据；DROID 对每条 episode 众包 3 条语言标注（95% 成功 episode 有 3 条）。采集时至少记录操作者 ID 与时间戳。
- **人类采集的质量门**：Open-AoE 在手机端拍摄时就检查手可见性、佩戴条件、光照、运动质量；线下再做检测切片和大模型质检。EgoDex 用 Vision Pro 的设备端 SLAM 与多相机追踪，但仍承认遮挡（如叠毛巾）和高速动作会导致标注不完美。

## 三、清洗、混合配比与 scaling

### 1）异构数据先对齐，再混

[OXE](../datasets/open-x-embodiment.md) 把 34 个实验室的 60 个数据集、22 种本体、527 种技能、160,266 个任务统一成 RLDS 格式，但**不是直接混**：

- **筛选**：OpenVLA 只保留操作任务、至少一路第三人称相机、单臂末端执行器控制的数据，统一到「单张图 + 7 维动作」；最终约 97 万条轨迹、27 个数据集。
- **动作语义对齐**：OXE 不同子集里的 7 维动作可能分别是绝对位置、增量或速度；下游要按子数据集分别确认语义和归一化方式。
- **按数据集归一化**：OpenVLA 对每个数据集的每一维动作用 1% 和 99% 分位数映射到 [-1, 1]，而不是 min-max；这样能抵抗离群值，推理时还要带目标数据集的 `unnorm_key` 反归一化。
- **过滤坏数据**：OpenVLA 过滤了 Bridge 数据集里的全零动作（论文说对避免评测卡住很重要）；UMI 采集后要做运动学可行性过滤，Data Scaling Laws 里约 90% 的演示经 SLAM 过滤后有效。
- **训练中途调整配比**：OpenVLA 发现 DROID 的动作 token 准确率一直上不去，于是在最后三分之一训练里把 DROID 移出混合，把权重分给其他数据集。

### 2）混合配比怎么定

| 工作 | 混合组成 | 关键做法 / 数字 |
|---|---|---|
| [OpenVLA](../papers/2024-openvla.md) | OXE 筛选后 27 个数据集、约 97 万条轨迹 | 沿用 Octo 规则，任务和场景更多样、重复度低的数据集加权；权重较高：BridgeData V2 13.3%、Fractal 12.7%、Kuka 12.7%、DROID 10.0%、BC-Z 7.5%、FMB 7.1%、Language Table 4.4%、Stanford Hydra 4.4% |
| [HPT](../papers/2024-hpt.md) | 默认 27 个 RT-X 数据集 / 16k 轨迹；scaled 到 52 个数据集 / 270k 轨迹 / 155M 样本 | 组成包括 41 个 OXE 数据集、7 个仿真数据集、3 个人类视频数据集、1 个野外部署数据集；验证 loss 随数据集/轨迹数稳定下降 |
| [GR00T N1](../models/gr00t-n1.md) 数据金字塔 | 合计 592.9M 帧 / 8,375.7 h | 真实机器人 3,288.8 h、人类第一人称 2,517.0 h、仿真 1,742.6 h、神经生成 827.3 h（Table 7 总计） |
| [EgoScale](../models/egoscale.md) 三阶段 | Stage I 20,854 h 人类 + 829 h EgoDex；Stage II 344 任务约 50 h 人类 + 4 h 机器人；Stage III 每任务 100 条遥操作演示（Shirt Rolling 20 条） | 先纯人类预训练 → 对齐人-机 mid-training（匹配桌面场景）→ 任务后训练；人类数据主导、机器人数据只做接地 |

### 3）数据 scaling law 的几条实证结论

- **单任务模仿学习：多样性 > 重复**（[Data Scaling Laws](../papers/2024-data-scaling-laws.md)）。实验用了 40,000+ 条演示、15,000+ 次真机 rollout。固定 16 环境 × 64 物体、把总演示数从 64 加到 6,400，两个任务都在约 **800 条演示**饱和；在环境-物体对设置下，8/16/32 对的饱和点分别是 400/800/1600 条。推荐配置是「尽量多环境 × 每环境一个独特物体 × 每对 50 条演示」，例如 **32 个环境-物体对 × 50 条 = 1600 条**，报告约 **90% 成功率**；4 名采集者一个下午可采完两个任务。论文还拟合了幂律 `Y = β·X^α`，但只有 6 个数据点，作者承认外推（例如预测到 0.99 分数需要约 1,191 对）还不确定。
- **跨任务 VLA 预训练：人类数据量也有 scaling law**（[EgoScale](../models/egoscale.md)）。用 1k/2k/4k/10k/20k 小时人类数据预训练，验证 loss 与数据量满足 `L = 0.024 − 0.003·ln(D)`，**R² = 0.9983**；离线验证 loss 强预测真机表现，平均任务完成分从 1k h 的 **0.30** 单调升到 20k h 的 **0.71**，尚未饱和（但斜率小，每翻倍数据收益递减）。最终在 22-DoF 灵巧手上相对无预训练基线平均成功率 **+54%**。
- **多本体预训练也要 scale**（[HPT](../papers/2024-hpt.md)）：模型从 1M 到 1B 参数、数据从 27 到 52 个数据集、270k 轨迹，验证 loss 随参数/数据/epoch/batch 稳定下降；微调后在多个基准和真机 Sweep Leftover 上达到 76.7 ± 3.3%。
- **看哪个离线指标**：[ABC-130K](../datasets/abc-130k.md) 在自己的 7,000 小时内部语料上发现，**验证 action error 与真机表现相关（r = −0.89），而验证 loss 几乎不相关（r = −0.04）**；Data Scaling Laws 也提醒 MSE 与真机性能相关性不稳定（整体 r = −0.98，但单看新物体泛化只有 r = −0.73）。离线 loss 降了不等于真机变好。

注意口径：Data Scaling Laws 是**单任务**策略的 scaling，HPT 是**多本体预训练**的 scaling，EgoScale 是**人类数据→机器人**的 scaling，ABC 是**同构平台行为克隆**的 scaling 验证；四者不能直接横向比较曲线斜率。

## 四、跨本体泛化

跨本体（cross-embodiment）要解决的是：同一个策略（或同一份预训练权重）怎样迁移到不同机械臂、夹爪/灵巧手、相机配置、控制频率和本体状态维度上。当前有四类做法：

### 1）统一动作空间 + 筛选数据

最直接的做法是把数据裁剪到一种共同格式，再混在一起预训练：

- **[OXE](../datasets/open-x-embodiment.md)**：把 60 个数据集映射成统一 7 维末端执行器动作（平移 3 + 旋转 3 + 夹爪 1），训练 RT-1-X（35M）和 RT-2-X（55B），用来验证跨本体联合训练的迁移收益；RT-2-X 未开权重。
- **[OpenVLA](../papers/2024-openvla.md)**：只保留单臂 7 维末端动作 + 第三人称相机 + 语言，得到 27 数据集 / 约 97 万条；本质是用**筛数据**换取可统一。
- **代价**：放弃双臂、灵巧手、移动底盘和非 7 维数据集；OXE 的 22 种本体里大量数据不会被这类 7 维 VLA 用上。

### 2）模型结构适配异构本体

- **[HPT](../papers/2024-hpt.md)**：每个本体一个 **stem**（把异构观测 tokenize 成短序列）+ 共享 **trunk** transformer + 每个任务/本体的 **head**；预训练只训 trunk，迁移到新本体时重初始化 stem/head。论文做了 52 个数据集、270k 轨迹，微调提升 20%+。
- **[GR00T N1](../models/gr00t-n1.md)**：预训练/后训练同一个模型，**新本体只需替换 state/action 编码器**（或加新投影）并少量微调；每个任务 30/100/300 条演示后训练，10% 数据时 42.6% 接近 Diffusion Policy 全量 46.4%。
- **[EgoScale](../models/egoscale.md)**：flow-based VLA（VLM + DiT 动作专家），用 **per-embodiment MLP adapters** 适配本体状态和手部动作；用高 DoF（22-DoF）手部动作监督预训练后，能迁移到低 DoF 三指手——在 Unitree G1 三指手上比无人类预训练基线绝对成功率提升 >30%。

### 3）在观测/动作接口上消除本体差异

- **[UMI](../datasets/umi.md)**：腕部鱼眼相机 + 相对末端 SE(3) 轨迹 + 连续夹爪宽度，采集与部署使用同一夹爪、同一相机相对位置，**无需全局坐标系和相机-机器人-世界标定**；换机器人时只要装同款夹爪。双臂靠夹爪间相对位姿做本体感知（去掉后叠毛衣成功率从 70% 掉到 30%）。
- **[ABC-130K](../datasets/abc-130k.md)**：选择单一同构低成本平台（YAM + 3 相机），统一动作空间换数据一致性，再在 195 个任务上做宏大规模；其 sim-real 验证也依赖同构。
- **AgiBot World**：100+ 台同构 G1、统一 30 Hz 与三路视角、106 个自建场景，换的是「场景与任务覆盖」而不是本体种类。

### 4）人类→机器人迁移（最跨本体的「本体」）

人类手和机器人手之间的 embodiment gap 最大，但数据也最多：

- **[EgoDex](../datasets/egodex.md)**：Apple Vision Pro 直接采 3D 手/手指关节，提出「human hand as universal end-effector」，但当前仍存在 prohibitive embodiment gap，论文列出 4 条桥接路线；其 829 h 数据已被 EgoScale 用作预训练的一部分。
- **[EgoScale](../models/egoscale.md)**：把人类视频监督定义为**相对腕部运动 + retarget 到高 DoF 灵巧手的关节动作**，在 20,854 h 数据上预训练，再经 50 h 人类 + 4 h 机器人的对齐 mid-training；最终在 5 个高灵巧任务上平均成功率 +54%，并展示 **one-shot 任务迁移**（Fold Towel 训练 → Fold Shirt，仅 1 条机器人演示 + 每物体 100 条对齐人类轨迹）。
- **没有动作标签的人类视频**（[Ego4D](../datasets/ego4d.md)、[GR00T N1](../models/gr00t-n1.md)、[LAPA](../models/lapa.md)）：用 VQ-VAE latent action（帧对 `(x_t, x_{t+H})` 抽离散潜变量）或逆动力学模型（IDM）生成伪动作。GR00T N1 的 2,517 h 人类第一人称数据（含 Ego4D 2,144.7 h）就是这样进入训练的；LAPA 让无标注视频辅助预训练，但 latent action 可能混入相机运动，语义与真实动作存在 gap。

### 同构还是异构？

| 维度 | 同构大规模（AgiBot、ABC、DROID） | 异构多样性（OXE、HPT、EgoScale 人类数据） |
|---|---|---|
| 数据规模 | AgiBot 100 万条 / 2,976.4 h；ABC 13.5 万条 / 3,553 h；DROID 7.6 万条 / 350 h | OXE 100 万+ 条 / 60 数据集 / 22 本体；HPT 52 数据集；EgoScale 20,854 h 人类 |
| 动作空间 | 平台内统一，质量可控 | 需筛选、映射到统一空间或结构适配 |
| 场景/任务 | 场景数可控（AgiBot 106、DROID 564、ABC 桌面） | 场景/任务/视角更杂、长尾更明显 |
| 适合 | 单一/同构本体的通用策略、行为克隆 scaling 验证 | 跨本体基础模型、人类→机器人预训练 |

## 五、可操作的实践清单

**采之前**

- 先确定目标本体、观测接口（相机数量/位置）和动作表示（关节/末端、绝对/相对、频率），再设计采集协议；跨本体预训练则应尽早选一个可扩展的中间动作空间或本体 adapter 方案。
- 单任务策略按「多样性优先」配置：多环境、每环境不同物体、每对约 50 条，而不是在一个场景堆几百条（Data Scaling Laws）。
- 多任务/跨本体预训练则要按「金字塔」规划：真机接地、仿真/合成扩覆盖、人类视频扩先验；给每层标注真实时长与来源（GR00T N1 Table 7 口径）。

**采集中**

- 统一硬件与频率，记录时间戳、相机内外参、操作者 ID；采集 GUI 随机抽任务并制造场景扰动（DROID）。
- 保留失败、错误恢复与干预轨迹：AgiBot 的 HIL 审核、ABC 的被动 leader DAgger；不要只留成功 episode。
- 人类数据的第一人称采集在拍摄时做在线质检（Open-AoE），有条件时用带手部追踪的设备（EgoDex/Vision Pro）减少后处理误差。

**采之后**

- 先筛选再对齐：确认每个子集的动作语义与单位；按数据集逐维做稳健归一化（如 q01/q99）；过滤全零动作、SLAM 失败段、遮挡严重的段。
- 混合时按任务/场景多样性加权，并在训练中监控每个子集的动作 token 准确率或验证误差，必要时中途重配比（OpenVLA 移出 DROID）。
- 离线评估优先看 **val action error** 和任务分段分数，不要只看 val loss（ABC r=−0.89 vs −0.04）。
- 用少量真机/仿真评测验证 sim-real 相关性，再决定能否用仿真做大规模筛选（ABC 只在 3 个任务上验到 r=0.85/0.91）。

**合规**

- [OXE](../datasets/open-x-embodiment.md) 的各子数据集保留原始许可证和引用要求，商用/再分发需逐个子集核对；[Ego4D](../datasets/ego4d.md) 要签署 License Agreement 才能下载；[Open-AoE](../datasets/open-aoe.md) 是 CC BY 4.0 并带隐私条款（知情同意、禁止 re-identification）。

## 六、局限与未解问题

- **人类数据缺少物理信号**：EgoScale、EgoDex、Open-AoE、Ego4D 都没有触觉、力、精确深度和机器人本体感知；手部位姿来自设备追踪或 SLAM/姿态估计，遮挡和高速动作下误差更大。
- **retarget 与 latent action 都会引入语义 gap**：手→机器人的动作重定向是估计值；VQ-VAE latent action 可能编码相机运动和人体运动，不等于机器人动作。
- **scaling law 证据仍薄**：Data Scaling Laws 只有 6 个拟合点；EgoScale 的 R² 很高但斜率小，且人类预训练成本是 256 张 GB200 × 100K steps；跨任务、跨本体、双臂/灵巧手的 scaling 曲线还没有统一结论。
- **多数结论来自桌面/双臂/单臂夹爪**：AgiBot 虽然有人形 G1 与灵巧手，但评测仍在真机有限任务；ABC 是桌面双手；EgoScale 是固定底座双臂；移动操作、全身 loco-manipulation 的数据 scaling 还未系统研究。
- **sim-real 与评测成本**：ABC 的 sim-real 相关性只在 3 个匹配任务、12 个 checkpoint 上验证；DROID、AgiBot、ABC 都强调真机评测慢、贵、难复现，ABC 开源了 >100 小时评测日志与 rubric 是少数可复用的尝试。
- **数据质量与许可的非技术成本**：众包采集的隐私、知情同意、语言标注众包、逐子集许可证核对，都是工程落地里容易被低估的工作量。

## 相关笔记

- 数据集：[Open X-Embodiment](../datasets/open-x-embodiment.md)、[DROID](../datasets/droid.md)、[AgiBot World](../datasets/agibot-world.md)、[ABC-130K](../datasets/abc-130k.md)、[UMI](../datasets/umi.md)、[EgoDex](../datasets/egodex.md)、[Open-AoE](../datasets/open-aoe.md)、[Ego4D](../datasets/ego4d.md)、[Something-Something v2](../datasets/something-something-v2.md)、[RoboCasa](../datasets/robocasa.md)、[RoboTwin 2](../datasets/robotwin-2.md)
- 论文：[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[HPT](../papers/2024-hpt.md)、[OpenVLA](../papers/2024-openvla.md)、[RT-1](../papers/2022-rt1.md)、[DAgger](../papers/2010-dagger.md)、[Diffusion Policy](../papers/2023-diffusion-policy.md)
- 模型：[EgoScale](../models/egoscale.md)、[GR00T N1](../models/gr00t-n1.md)、[LAPA](../models/lapa.md)
- 代码与工具：[LeRobot](../code/lerobot.md)
- 其他专题：[VLA 概述](vla.md)、[VLA 的动作输出方式](action-output.md)、[WAM 概述](wam.md)、[硬件与传感器](hardware.md)（数采硬件与传感器选型）、[软件基础设施 2026 更新](infrastructure.md)

## 来源

本笔记是仓库内专题综述，所有数字与事实均转引自上述单篇笔记；各笔记标注的原始来源包括：

- DROID 论文（arXiv 2403.12945，v2）与 droid-dataset 文档；AgiBot World Colosseum（arXiv 2503.06669，v5）与 AgiBot-World README；ABC-130K（arXiv 2606.27375）与 abc.bot；UMI（arXiv 2402.10329，v3）；Open X-Embodiment（arXiv 2310.08864）；EgoDex（arXiv 2505.11709）；Open-AoE（arXiv 2607.14183）；Ego4D（arXiv 2110.07058，v3）；Data Scaling Laws（arXiv 2410.18647，v1）；HPT（arXiv 2409.20537，v1）；OpenVLA（arXiv 2406.09246）；EgoScale（arXiv 2602.16710，v1）；GR00T N1（arXiv 2503.14734）；LAPA（arXiv 2410.11758）。
- 各单篇笔记的“来源”小节与日期（2026-12-25）保留了具体版本、commit 和表格口径；引用到论文正文前请以对应单篇笔记核对。
