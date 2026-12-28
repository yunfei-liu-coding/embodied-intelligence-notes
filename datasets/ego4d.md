---
type: dataset
title: "Ego4D: Around the World in 3,000 Hours of Egocentric Video"
venue: "arXiv 2110.07058 (CVPR 2022)"
year: 2021
url: "https://arxiv.org/abs/2110.07058"
tags: [dataset, egocentric, human-video, benchmark, facebook-ai, fair, episodic-memory, hands-and-objects, forecasting, narrations]
created: 2026-12-25
updated: 2026-12-28
---

# Ego4D：3,670 小时、74 地 9 国、931 位佩戴者的第一人称日常生活视频 + 五大基准

Ego4D 是 **Facebook AI Research（FAIR）与全球 13 所大学**（共 88 位研究者）的两年合作项目，论文标题 *Ego4D: Around the World in 3,000 Hours of Egocentric Video*，2021-10-13 放上 arXiv（2110.07058；v3 2022-03-11），发表于 **CVPR 2022**，第一作者 Kristen Grauman（UT Austin / FAIR）。

它是第一人称视频理解的里程碑数据集：**3,670 小时**日常生活活动视频（覆盖家庭、户外、工作场所、休闲等数百种场景），由 **931 位唯一相机佩戴者**在 **74 个全球地点、9 个国家**采集（项目页当前写 **923 participants**；论文 v3 写 **931 camera wearers**，引用时注意口径）；提供数百万标注（来自 **>25 万小时**标注员工作），含**密集文本叙述（narrations）**、自然语言查询、语音转写、手-物交互标注、3D 网格、眼动、立体/多相机、音频等，并定义 5 个基准任务（Episodic Memory、Hands and Objects、Audio-Visual Diarization、Social Interactions、Forecasting）。

- 论文：[Ego4D: Around the World in 3,000 Hours of Egocentric Video](https://arxiv.org/abs/2110.07058)（[HTML](https://arxiv.org/html/2110.07058)）
- 项目页：[ego4d-data.org](https://ego4d-data.org/)
- 代码：[github.com/facebookresearch/Ego4d](https://github.com/facebookresearch/Ego4d)（2026-12-25 查询 HEAD `cd00c26`）
- 数据获取：需先审阅并签署 **Ego4D License Agreement**（ego4d-data.org / lab22.ai），签署后邮件收到 AWS 凭证下载

本笔记依据论文 HTML（v3）与项目页写成，我没有下载数据或运行基准。

## 解决什么问题

- 当时的视觉数据集（ImageNet / COCO 等互联网数据）多为第三视角、短时、被摄影师挑选的孤立瞬间；而**机器人与 AR 的输入是长时间、连续的第一人称视频流**，由与环境交互的 agent 主动观察；
- 已有 egocentric 视频数据集规模小（比 Ego4D 小 20× 以上）、地点/场景/佩戴者单一（1 个或少数城市）；
- 缺少「统一的大规模第一人称数据 + 覆盖过去（记忆）、现在（交互）、未来（预测）的系统性任务定义与标注」。

Ego4D 的两大贡献：

1. **规模与多样性**：3,670 小时、74 地点、9 国家、931 佩戴者；数百万标注；
2. **五大 benchmark**：索引过去体验、分析当前交互、预测未来活动。

## 数据集内容

### 采集策略（§3.1–3.2）

- 两年由 Facebook + 13 所大学组成的国际联盟采集（IIIT Hyderabad、东京大学、Bristol、Georgia Tech、Indiana、Minnesota、NUS、FRL、Universidad de los Andes、CMU、KAUST 等）；
- 参考美国劳工统计局时间使用调查的日常时间分配来设计场景覆盖：household、outdoor、workplace、leisure 等数百场景；
- 隐私与伦理：知情同意参与者 + 稳健的去标识（de-identification）流程，各合作方制定政策。

### 采集设备与模态（§3.3）

- 为防模型过拟合单一采集设备，使用 **7 种现成的头戴式相机**：GoPro、Vuzix Blade、Pupil Labs、ZShades、ORDRO EP6、iVue Rincon 1080、Weeview；原始分辨率发布；
- 除视频外，部分子集还有：**音频、环境 3D 网格、眼动 gaze、立体视频、多个同步第一人称视角相机、文本叙述**。

### 项目页补充信息

- 视频之外，部分数据带 3D scans、audio、gaze、stereo、多同步可穿戴相机和文字 narrations；
- 「Ego4D License」为自定义许可，访问需签署协议；
- 项目页 FAQ 明确：数据集现公开可申请；license 表单需签才能拿视频/元数据/标注。

### 密集叙述（§4 Narrations of Camera Wearer Activity）

- 对相机佩戴者活动做**密集文本叙述**：标注员分段描述「现在在做什么」的细粒度动作；
- 规模：数百万标注来自 **>250,000 小时**人工标注工作；
- 为第一人称视频-语言模型、行动预测、视频检索等提供语言监督。

### 标注类型

覆盖 temporal、spatial、semantic 标签：**密集文本叙述**、**自然语言查询**（如 "Where did I last put my keys?"）、语音转写、手-物框/交互状态、社交互动、未来动作等。

## 五个基准任务（§5）

| 任务 | 关注点 | 说明 |
|---|---|---|
| **Episodic Memory（情景记忆）** | 过去 | 用自然语言查询 + 时间窗，在视频中定位过去发生的事件时刻（query recall / grounding） |
| **Hands and Objects（手与物体）** | 现在 | 手-物操作分析：PNR（Point-of-No-Return）时序定位、物体状态变化检测（Object State Change Classification / Detection）、手与物体轨迹等；与机器人/操作最相关 |
| **Audio-Visual Diarization（音视频分离）** | 现在 | 谁在何时说话、说什么（语音转写）、说话者的视觉活动 |
| **Social Interactions（社交互动）** | 现在 | 第一人称视角下人与人互动/被关注者的检测（who interacts with whom / looking at 等） |
| **Forecasting（预测）** | 未来 | 预测后续动作、操作物体与交互（不同时间尺度） |

每个任务论文都给出：动机、任务定义、标注、评测指标、baseline 及其与既有任务的关系；并设正式 benchmark challenge（2022 年 6 月首届）。

## 在具身智能 / 人-机迁移中的用途

- **第一人称视频预训练底座**：例如 [EgoScale](../models/egoscale.md) 的 20,854 小时 in-the-wild 人类数据（野外 household/industrial/retail/educational 等，与 DreamDojo 共享 9,869 场景/6,015 任务/43,237 物体统计）以及 [DreamDojo](../models/dreamdojo.md) 的人类视频预训练（2,517h 含 Ego4D 等）都把 Ego4D 类第一人称视频作为重要来源；
- **无手部动作标注**：与 [EgoDex](egodex.md)、[Open-AoE](open-aoe.md) 不同，Ego4D **原生没有逐关节手部 3D 位姿**（Hands and Objects 只有手/物体的框、状态变化、轨迹等任务标注），所以做 HAP/VLA 动作监督需要后处理（HaMeR 等，精度受限）或只用其视觉/语义信号；
- **评估与任务定义**：Episodic Memory、Forecasting 等任务定义常被后续第一人称/记忆/预测工作引用；Hands and Objects 的 PNR / 状态变化与操作任务评测相关；
- **挑战赛与更新**：项目页有持续 Challenges（如 2024 之后多任务更新），论文数字是 2021/2022 初版口径。

## 局限

- **无原生手部位姿/动作标注**：论文摘要也承认，对灵巧操作模仿学习而言没有 hand pose；只有框/状态/轨迹、文本叙述与查询；做 policy learning 必须后处理或换数据（如 EgoDex/Open-AoE）；
- **非操作中心**：日常生活活动（社交、家务、办公、休闲）为主，不聚焦机器人可执行的桌面操作；视频多为长时间日常场景，动作标签密度低、噪声大；
- **设备与参与者偏置**：虽然覆盖 74 地点/9 国/931 人，仍由联盟伙伴所在地区主导；佩戴者 demographics 有偏差（论文 §3.5 讨论 biases）；
- **隐私/许可**：需签 Ego4D License，自定义许可；含人脸/语音/环境数据，需遵守去标识与使用条款；
- **标注成本极高**：>250,000 小时标注工作 + 两年 13 校协作，难以被小团队复现；持续维护与扩展依赖机构资源；
- **数据口不一致**：论文 v3 写 931 camera wearers，项目页当前写 923 participants；「3,000 小时」标题 vs 实际 3,670 小时；
- **模态丰富但非全部视频都有**：audio/3D mesh/gaze/stereo/multi-camera 只覆盖「部分子集」，并非 3,670 小时全量；
- **缺乏机器人执行/动作结果**：没有机器人本体、没有 success/failure 标签、没有接触力等物理信号。

## 我的分析

- **Ego4D 的历史地位**：它是第一人称视觉从「小型实验室数据」跨到「互联网级」的转折点（比此前数据大 20× 以上），定义了第一人称理解的五大任务范式；对于具身智能，它更偏 **perception/记忆/预测/社交**，而非 robot manipulation policy；
- **与 [EgoDex](egodex.md)、[Open-AoE](open-aoe.md) 的对比（本仓库 HAP 谱系）**：
  - Ego4D：3,670h 被动日常视频、931 人、多设备、**无手部位姿**、5 大 benchmark、需签 license；
  - EgoDex：829h 桌面灵巧操作、Apple Vision Pro 原生 3D 手/臂关节 + 置信度、194 任务、48D 动作基准、CC-BY-NC-ND；
  - Open-AoE：约 2,000h 手机采集、500+ 众包、400+ 机型、MANO 后处理 + SLAM + 原子动作 + 训练工具链、CC BY 4.0；
  - 三者时间线 2021→2025→2026 恰好反映「从通用第一人称理解 → 高精度手部灵巧数据 → 开放众包+全链路工具」的演进；EgoDex 论文引言直接点名 Ego4D「无原生手部位姿、不聚焦操作」作为动机。
- **与 HAP 模型配对**：
  - [EgoScale](../models/egoscale.md) 用 20,854h 有动作标注的人类数据（in-the-wild + EgoDex）给出 log-linear scaling law `L = 0.024 − 0.003 ln D`；
  - PI 的 [Emergence of Human to Robot Transfer in VLA](../models/human-robot-transfer-vla.md) 用几十小时自采 3D hand tracks 做 co-finetune、靠 diverse pretraining 涌现；
  - [EgoVLA](../models/egovla.md) 用 HOI4D/HOT3D/HoloAssist/TACO 带 pose 标注数据 + MANO；
  - Ego4D 处于「无动作标注的视觉/语义预训练」层：可提供大规模第一人称视觉先验与叙述，但要进 VLA 动作监督还需要额外处理（后处理手部估计或转成 latent action）。
- **和 WAM/世界模型的关系**：Ego4D 的视频-文本叙述与 First-Person 交互非常适合作为 **video generation / world model 的预训练视频源**（类似 DreamDojo 用的人类视频混合）；其 Forecasting benchmark 也直接对应世界模型「预测未来」的评测视角。
- **局限本质**：Ego4D 是 perception benchmark 而非 robot manipulation dataset；对机器人学习最有价值的是它推动了「第一人称大规模数据」理念，并给后续 EgoDex/Open-AoE/EgoScale 铺路；但直接用 Ego4D 训练操作策略还受限于无手部动作与任务不对齐。

## 相关笔记

- 第一人称数据：[EgoDex](egodex.md)、[Open-AoE](open-aoe.md)、[Something-Something v2](something-something-v2.md)
- 机器人数据：[ABC-130K](abc-130k.md)、[DROID](droid.md)、[AgiBot World](agibot-world.md)、[Open X-Embodiment](open-x-embodiment.md)、[UMI](umi.md)
- HAP：[EgoScale](../models/egoscale.md)、[Emergence of Human to Robot Transfer in VLA](../models/human-robot-transfer-vla.md)、[EgoVLA](../models/egovla.md)
- 模型/世界模型：[DreamDojo](../models/dreamdojo.md)、[Cosmos](../models/cosmos.md)、[LAPA](../models/lapa.md)、[LARA](../models/lara.md)、[Genie](../models/genie.md)
- 论文：[HPT](../papers/2024-hpt.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[PerAct](../papers/2022-peract.md)
- 代码：[ACT](../code/act.md)、[OpenVLA](../code/openvla.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[Ego4D: Around the World in 3,000 Hours of Egocentric Video](https://arxiv.org/abs/2110.07058)，v1 2021-10-13 / v3 2022-03-11，CVPR 2022；[HTML](https://arxiv.org/html/2110.07058)；§1–§5、Appendix A–K
- 项目页：[ego4d-data.org](https://ego4d-data.org/)（3,670 小时、923 participants、74 locations、9 countries、88 researchers、7 种头戴相机、privacy/ethics、license 申请方式、challenges）
- 代码：[github.com/facebookresearch/Ego4d](https://github.com/facebookresearch/Ego4d)（2026-12-25 HEAD `cd00c26`）
- 数据出处：3,670h、931 wearers（论文 v3）、74 locations、9 countries、13 所大学、>250,000 小时标注工作、5 大 benchmark、7 种相机、Ego4D License 均摘自论文 HTML v3 与项目页；923 participants 为项目页当前数值（与论文 v3 的 931 有口径差，已在正文注明）。
