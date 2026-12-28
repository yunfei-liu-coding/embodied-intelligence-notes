---
type: dataset
title: "The Something-Something Video Database for Learning and Evaluating Visual Common Sense (v1/v2)"
venue: "arXiv 1706.04261"
year: 2017
url: "https://arxiv.org/abs/1706.04261"
tags: [dataset, egocentric, human-video, action-recognition, physical-common-sense, crowd-sourcing, twentybn, qualcomm, benchmark]
created: 2026-12-25
updated: 2026-12-28
---

# Something-Something（v1/v2）：十几万条众包短视频，考「物理常识」的细粒度人-物交互动作数据集

Something-Something 是 **TwentyBN（Raghav Goyal、Samira Ebrahimi Kahou、Vincent Michalski、Joanna Materzyńska、Susanne Westphal、Heuna Kim、Valentin Haenel、Ingo Fruend、Peter Yianilos、Moritz Mueller-Freitag、Florian Hoppe、Christian Thurau、Ingo Bax、Roland Memisevic）** 的工作，论文标题 *The "something something" video database for learning and evaluating visual common sense*，2017-06-13 放上 arXiv（1706.04261；v2 06-15）。如今 **v2** 由 **Qualcomm AI Research** 维护（数据托管在 Qualcomm 开发者页面）。

它的核心想法：**不要只标「打篮球 / 弹钢琴」这种高层活动，而是让人按 caption-template（如 "Dropping [something] into [something]"）现场表演极细粒度的物理交互动作**，考的是模型对物理世界常识（重力、遮挡、物体属性、因果）的理解。v1 论文发布时已有 **108,499 条 2–6 秒视频、174 个模板类**；v2 扩展到 **220,847 条视频、约 1,300 名众包演员、318,572 条物体标注（30,408 个唯一物体）**，每条视频由 **5 个众包工人确认**以降低标签噪声。虽然不属于典型机器人数据集，但常被 HAP/第一人称/视频模型工作（如 [EgoScale](../models/egoscale.md)、[EgoDex](egodex.md)、[Open-AoE](open-aoe.md) 的语境）当作人类手-物交互视频与物理常识 benchmark 引用，是本仓库第一人称人类数据分类里的早期代表。

- 论文：[The "something something" video database for learning and evaluating visual common sense](https://arxiv.org/abs/1706.04261)（PDF v2）
- 项目/数据页：[qualcomm.com/developer/software/something-something-v-2-dataset](https://www.qualcomm.com/developer/software/something-something-v-2-dataset)（v2 下载与说明）
- 代码/评测：论文时代为 TwentyBN 自建 crowd acting 平台与 baselines，Qualcomm 页面提供数据与测试集评测入口（无统一官方训练代码仓库）

本笔记依据论文 PDF v2 与 Qualcomm v2 页面写成，我没有下载数据或训练基线。

## 解决什么问题

- ImageNet 等静态图像数据集让物体分类大进步，但缺乏**物理世界常识**（重力、遮挡、物体永久性、物体属性/可供性），也没有语言与视觉的细粒度结合；
- 已有视频数据集（HMDB、UCF-101、Charades、KITTI 等）大多是**高层概念/粗粒度活动**（运动、驾驶、炒菜、人物活动），模型只需把长序列压缩成一个全局标签，不要求理解「具体怎么作用于物体」；
- 需要：**动作描述细粒度到物理交互本身**（「把某物从右往左移动」「把某物放进某物」）、语言模板化且可组合、演员现场按模板表演而不是给已有视频贴标签（避免只描述电影/YouTube 里的高层场景）。

## 数据集构建（§4）

### 众包「表演」而非「标注」

- 用 TwentyBN 自研的 **crowd acting 平台**（在众包平台上让人**按模板录视频**，类似 Charades 的思路，但更强调先定模板再让工人演）：
  - 工人从 174 个 **caption-template** 里选动作，自己选物体去演；
  - 上传时填写占位符对应的物体名词短语（比如模板 "Picking [something] up" 里填 `a shoe`），同时得到**展开后的自然语言描述**；
  - 模板带语法槽位（`[something]`），可以形成大量动作-物体组合。
- **质量控制**：
  - 自动质检（视频长度、唯一性等），通过后先自动接受；
  - 每条提交再由人工审核正确性；
  - **v2 升级**：每条视频由 **5 个不同众包演员验证**动作是否与描述匹配，**只保留 5 人全部确认的视频**；
- **防止模型靠「同一工人背景/风格」作弊**：train/val/test 按 **8:1:1** 划分，且**同一工人的视频只出现在一个 split**。

### 规模

| 项 | v1（论文 2017） | v2（Qualcomm 页面） |
|---|---:|---:|
| 视频数 | **108,499** | **220,847**（文件编号 1–220847） |
| 类比 | **174** 个 caption-template | 同为 174 类 |
| 视频时长 | 2–6 秒，平均 **4.03 秒** | — |
| 物体标注 | 23,137 个不同物体名（含大小写/stem 差异），估计实际数千种 | **318,572 条物体标注、30,408 个唯一物体** |
| 参与工人 | 平均 **127.32 工人/类**（每类有很好的人群多样性） | **1,300+ 名唯一 crowd actors** |
| 每类视频数 | 平均 ~620；最少 77（"Poking a hole into [some substance]"）；最多 986（"Holding [something]"） | — |
| 验证 | 人工审核 | **5 人全部确认** |
| 格式/体积 | — | 1 个 TGZ 分卷（每卷 ≤1GB），总 **19.4 GB**；webm（VP9），高 240px |

- 数据集/任务长尾强：Fig. 2 每类视频数分布极不均衡；Fig. 3a 时长直方图集中在 2–6 秒。

### 评测设定

- 论文时代主要做 **174 类模板分类**；benchmark 还提供子集：
  - **10 个「易」类**（如 Dropping [something]、Moving [something] from right to left、Moving [something] from left to right、Picking [something] up、Putting [something]、Poking [something]、Tearing [something]、Pouring [something]、Holding [something]、Showing [something] (almost no hand)），由 41 个容易类合并而来，共 **28,198 条**；
  - **40 个选中类**：在 10 组基础上再加 30 个常见类，共 **53,267 条**；
  - 全量 **174 类**。
- 论文明确说：全 captioning + expanded labels 的性能留待 future work；这里只讨论模板分类。

## 基线实验（§5）

设置：24 fps 抽帧，84×84 分辨率（用预训练模型时按其输入），时间低通滤波，训练时随机时间偏移增强；比较 6 种编码器：

| 模型 | 10 类 top-1 / top-2 | 40 类 top-1 / top-2 | 174 类 top-1 / top-2 / top-5 |
|---|---|---|---|
| 2D CNN + Avg（VGG-16 scratch） | 76.5 / 58.9 | 88.0 / 78.5 | — |
| Pre-2D CNN + Avg（ImageNet VGG-16） | 54.7 / 39.0 | 79.2 / 70.0 | — |
| Pre-2D CNN + LSTM（hidden 256） | 52.3 / 34.1 | 77.8 / 68.0 | — |
| 3D CNN + Stack（scratch，9 帧 clip） | 58.1 / 38.7 | 70.3 / 57.3 | — |
| Pre-3D CNN + Avg（Sports-1M 预训练，8 fps、16 帧/8 帧重叠） | 47.5 / 29.2 | 66.2 / 52.7 | 88.5 / 81.5 / 70.0 |
| 2D+3D CNN（融合） | **44.9 / 27.1** | **63.8 / 50.7** | — |

（表中为 **error rate %**，越低越好；全 174 类那行为论文先在 40 类上预训练 3D CNN 再微调全量的结果。）

结论（论文 §5.3）：

- **3D CNN 普遍优于 2D CNN，2D+3D 组合最好**；
- 类数增加任务急剧变难（10→40→174 误差大幅上升）；
- 标签本身有歧义（ambiguous），任意时刻看都可能合理，所以论文强调用 top-K error；很多微妙类对标准架构几乎不可分；
- 需要更强的时序/物理推理架构；也说明这个数据集在 2017 年就是「视频理解不能只靠外观」的试金石。

## 在具身智能 / 第一人称人类数据语境中的位置

- 它属于**第一人称/以手为中心的人类动作视频数据集**的早期阶段（2017），和 Ego4D（2021）、EgoDex（2025）、Open-AoE（2026）形成时间线：
  - Something-Something：**众包脚本表演**的短片段（2–6s）、174 个动作-物体模板、无 3D 手部/相机轨迹标注、无机器人执行；
  - Ego4D：3,670h 真实日常第一人称视频、多模态（audio/gaze/3D mesh）、5 大 benchmark、无原生手部位姿；
  - EgoDex：829h Vision Pro 桌面灵巧操作、原生 3D 手部/手臂关节（25 关节/手）+ 置信度；
  - Open-AoE：约 2,000h 手机众包、MANO + SLAM + 原子动作 + 全链路训练工具链。
- 它是「**物理常识/手-物交互理解**」的经典 benchmark，后续的「hand-object interaction」标注（如 Ego4D 的 Hands and Objects 任务里的状态变化/PNR）与它的问题意识一脉相承；但它**没有动作/手部位姿真值、也不是连续长时采集**，所以一般不直接当 HAP/VLA 的动作监督数据，而是作为视频表征预训练/动作识别/物理常识评测数据出现。
- 评测 significance：Qualcomm 页面提到社区在 v2 test set 上最高可到 **91%**（top-1 类分数）——说明经过近十年，纯 video 分类模型在这个数据集上已经很强，但它考的是「模板分类」，不是机器人策略，也不衡量手部动作精度。

## 局限

- **众包表演 ≠ 真实日常**：演员按模板「演」出来的动作，场景、物体、风格有限且常有表演痕迹；用例集中（174 类），不能代表开放世界；论文也讨论了 crowd-sourcing at scale 的挑战（批量任务、按工人选标签、质量审核成本等）；
- **无手部/相机 3D 位姿、无动作轨迹**：只给视频 + 模板/物体标签；不能直接用于模仿学习/灵巧操作（与 [EgoDex](egodex.md)、[Open-AoE](open-aoe.md) 的 MANO/SLAM/48D 动作标注不同）；
- **标签噪声与歧义**：同一个视频可对应多个合理描述、很多类边界模糊；v1 靠人工审核，v2 用 5 人共识才缓解；
- **短视频、单动作**：2–6 秒片段；没有长程任务、多阶段规划、状态转移；
- **非操作中心 / 非机器人**：没有机器人本体、没有成功/失败、触觉/力/接触；
- **历史版本口径混淆**：arXiv 1706.04261 讲的是 v1（108,499 条 / 174 类），而 v2 的规模（220,847 条 / 318,572 物体标注 / 1,300+ 演员 / 19.4GB）来自 Qualcomm 项目页；引用时需说明是 v1 还是 v2；
- **画质/格式较老**：v2 webm VP9 仅高 240px，19.4GB 整个 TGZ；相对现代 1080p 数据集视觉保真度低；
- **与当前多模态大模型/VLA 关联弱**：未包含对话、指令标注或机器人动作空间；主要剩 video understanding 价值。

## 我的分析

- **它回答的问题和 HAP/VLA 不一样**：Something-Something 的「common sense」是**视觉物理推理**（物体会不会掉、遮挡后还有没有、动作是否可逆），而不是「机器人怎么操作」。但它对具身智能有间接价值：物理常识/可供性理解是 policy 和 world model 的前置能力；很多视频预训练工作会用 SSv2 来测时序推理能力。
- **与本仓库 HAP 文献的对比**：
  - [EgoScale](../models/egoscale.md)：20,854h 带动作标注第一人称数据 + flow-based VLA + log-linear scaling law；
  - [EgoVLA](../models/egovla.md)：50 万 pairs 的 HOI4D/HOT3D/HoloAssist/TACO + MANO 统一动作空间；
  - PI [Emergence of Human to Robot Transfer in VLA](../models/human-robot-transfer-vla.md)：3D hand track 标签 + 强预训练涌现迁移；
  - Something-Something：只有视频+文本类标签，缺动作监督，所以它在 HAP 谱系里更像「**前史**」——说明人类手部视频的物理结构值得建模，但要等到 Ego4D/EgoDex/Open-AoE/EgoScale 才具备可训练 VLA 的结构化标注。
- **和 [Ego4D](ego4d.md) 的对比**：Ego4D 是长时自然捕获（9 国 931 人、真实日常、多模态）+ 5 benchmark；Something-Something 是短片段众包表演 + 模板分类。Ego4D 论文引用中包括自我中心视频理解（Ego4D 引言提到先前 egocentric 数据集）；后者规模与真实性远超；但 Something-Something 的「caption-template + 众包演」思路也影响了后续由模板/指令生成数据的做法（如某些 human video 数据集用任务模板）。
- **局限本质**：SSv2 是 2017 年的 video classification benchmark，不是机器人数据集；对今天 WAM/VLA 的直接价值有限（无动作、无机器人、短片段、低分辨率），但在理解「人类手-物交互数据要怎样标注才能超越纯分类」这一点上有历史定位。

## 相关笔记

- 第一人称数据：[EgoDex](egodex.md)、[Open-AoE](open-aoe.md)、[Ego4D](ego4d.md)
- 机器人数据：[ABC-130K](abc-130k.md)、[DROID](droid.md)、[AgiBot World](agibot-world.md)、[Open X-Embodiment](open-x-embodiment.md)、[UMI](umi.md)
- HAP：[EgoScale](../models/egoscale.md)、[Emergence of Human to Robot Transfer in VLA](../models/human-robot-transfer-vla.md)、[EgoVLA](../models/egovla.md)
- 世界模型 / 视频模型：[DreamDojo](../models/dreamdojo.md)、[Genie](../models/genie.md)、[Cosmos](../models/cosmos.md)、[Mundo](../models/mundo.md)、[Puffin-World](../models/puffin-world.md)
- 论文：[HPT](../papers/2024-hpt.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[PerAct](../papers/2022-peract.md)、[RT-1](../papers/2022-rt1.md)
- 代码：[ACT](../code/act.md)、[OpenVLA](../code/openvla.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[The "something something" video database for learning and evaluating visual common sense](https://arxiv.org/abs/1706.04261)，v1 2017-06-13 / v2 2017-06-15；PDF v2 §1–§5、Table 2/3/4
- 项目/数据页：[Qualcomm — Something-Something v2 dataset](https://www.qualcomm.com/developer/software/something-something-v-2-dataset)（220,847 视频、1,300+ actors、318,572 物体标注/30,408 唯一物体、5 人验证、19.4GB、240px webm VP9、最高 91% 分数）
- 数据出处：v1 的 108,499 / 174 / 4.03s / 23,137 物体名 / 127.32 workers per class / 77–986 per class / 8:1:1 按工人划分 / 六种模型误差表均摘自论文 PDF v2；v2 规模数字摘自 Qualcomm 页面。
