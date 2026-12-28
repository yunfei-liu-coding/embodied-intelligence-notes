---
type: dataset
title: "WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models"
venue: "arXiv 2602.08971"
year: 2026
url: "https://arxiv.org/abs/2602.08971"
tags: [benchmark, world-model, embodied, evaluation, video-generation, robottwin, ewmscore, human-evaluation, tsinghua]
created: 2026-12-25
updated: 2026-12-28
---

# WorldArena：统一评测具身世界模型的「感知质量」与「功能效用」（16 指标 + 数据引擎/策略评估器/动作规划器 + EWMScore）

WorldArena 是 **清华大学**牵头，联合 **香港大学、普林斯顿、中科院、北京大学、新加坡国立大学** 等机构的工作：Yu Shang（一作）等 21 位作者，通讯作者 Yong Li（清华）；论文标题 *WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models*，2026-02-09 放上 arXiv（2602.08971 v1；v2 02-11），关键词标注 ICML；**CC BY 4.0**。

它针对具身世界模型评测的两个缺口——**只看视频生成画质**（忽略下游决策价值）、**覆盖面不足**（很多机器人专用世界模型从未被系统评测）——提出统一 benchmark：
1. **感知评测**：**6 个子维度、16 个数值指标**（视觉质量、运动质量、内容一致性、物理遵守、3D 精度、可控性）；
2. **功能评测**：把世界模型当作三种下游角色评测——**Data Engine（数据引擎）**、**Policy Evaluator（策略评估器）**、**Action Planner（动作规划器）**，再加**人类主观评测**（70 位标注员、3,500 条视频 pairwise win-rate）；
3. **EWMScore**：16 个指标归一化到 [0,100] 后取算术平均的单一综合指数；
4. **14 个代表性模型** 实测 → 发现显著的 **perception–functionality gap**：高视觉质量不等于强具身任务能力（EWMScore 与人类判断 r=0.825，但与数据合成 r=0.600、与动作规划 r=0.360）。

- 论文：[WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models](https://arxiv.org/abs/2602.08971)（[HTML v1](https://arxiv.org/html/2602.08971v1)）
- 项目页/榜单：[world-arena.ai](https://world-arena.ai/)（另有 [worldarena.github.io](https://worldarena.github.io/)）
- 代码：[github.com/worldarena/WorldArena](https://github.com/worldarena/WorldArena)（2026-12-25 查询 HEAD `0f67594`）
- License：论文 CC BY 4.0

本笔记依据论文 HTML v1 和项目页写成，我没有运行评测或复现实验。

## 解决什么问题

- 具身世界模型（action-conditioned prediction）被视为具身智能基石，但评测碎片化：
  - 现有评测主要看 **perceptual fidelity**（视频生成质量），忽略模型在**下游决策**中的功能价值；
  - 世界模型作为「合成数据引擎」「策略评估环境代理」「动作规划大脑」的角色几乎没被系统评测；
  - 现有 benchmark 多数评通用文生视频模型（Wan、Veo 等），机器人专用世界模型（Genie Envisioner、GigaWorld、TesserAct、WOW、RoboMaster、CtrlWorld 等）缺少系统评测。
- WorldArena 宣称是**同时覆盖**视频质量（6 维）+ 具身任务（数据引擎/策略评估/动作规划）+ 人类评测的 unified benchmark（项目页 Table 1 与 WorldModelBench、WorldSimBench、WorldScore、4DWorldBench、EWMBench、WorldEval、World-in-World、WoW-World-Eval 对比，仅 WorldArena 全部 ✓）。

## 评测体系

### 1）感知评测：6 个子维度、16 个指标（§3.1）

| 子维度 | 指标 |
|---|---|
| **Visual Quality** 视觉质量 | Image Quality、Aesthetic Quality（LAION aesthetic 类）、**JEPA Similarity**（V-JEPA 特征分布 MMD，二阶多项式核，越高越接近真值视频） |
| **Motion Quality** 运动质量 | Dynamic Degree（RAFT 光流、top 5% 活跃像素，测关键区域运动强度）、Flow Score（平均光流幅值）、Motion Smoothness |
| **Content Consistency** 内容一致性 | Subject Consistency（DINO 特征首帧/当前/前帧余弦相似）、Background Consistency、Photometric Consistency |
| **Physics Adherence** 物理遵守 | Interaction Quality、Trajectory Accuracy（预测中间帧与真实帧比较，用运动幅度加权避免静态背景高估） |
| **3D Accuracy** 3D 精度 | Depth Accuracy、Perspectivity |
| **Controllability** 可控性 | Instruction Following、Semantic Alignment、Action Following |

- **EWMScore（§3.4）**：对 16 个指标按经验边界做线性归一化 → 映射到 [0,100] → **算术平均**；
- 它是自动、客观的综合指标，用于评估世界模型整体生成质量（不含功能任务分）。

### 2）具身任务功能评测（§3.2）

| 角色 | 做法 |
|---|---|
| **Data Engine（数据引擎）** | 第一阶段：在 **RoboTwin 2.0** 数据上 fine-tune 世界模型，条件为首帧 + 外部指令生成合成视频；第二阶段：冻结世界模型，接 **逆动力学模型（IDM）**（follow VPP 的 diffusion policy head，用世界模型中间特征引导动作去噪）提取动作 → 得到 video-action 对；然后用 **10%、20%、30%、50%、100%** 比例的合成数据训练 **π0.5** 策略，测**策略性能增益**（世界模型给下游策略带来多大提升） |
| **Policy Evaluator（策略评估器）** | 在 RoboTwin 2.0 上训练一系列不同能力的 **π0.5** 策略；让它们与**动作可控世界模型**交互 rollout（生成观测视频，直到比对应真值视频**多出 20% 帧**）；用 **VLM** 判断任务是否成功；比较「世界模型给出的成功率」与「RoboTwin 仿真器给出的成功率」的**相关性**——高相关说明世界模型能当环境代理，低相关说明动力学转移建模不匹配 |
| **Action Planner（动作规划器）** | 世界模型 + IDM 闭环：世界模型输入文本指令 + 初始帧 → IDM 输出未来动作序列 → 在 **RoboTwin 仿真器**里执行 → 测**任务成功率**（闭环动作执行能力） |

### 3）人类评测（§3.3）

- 招募 **70 位标注员**，共评测 **3,500 条视频**；
- 同一 prompt 下两个模型生成视频的 **pairwise 对比**，得到 **win-rate**；同时评 overall quality、instruction following、physical adherence 等维度。

## 实验设置（§4.1）

- **数据集/仿真器**：**RoboTwin 2.0**——**50 个任务场景、2,500 条视频**；世界模型视频质量评测用 **2,000 条训练 / 500 条测试**；
- **被测 14 个模型**（三类）：
  - **通用视频世界模型**：CogVideoX、Wan 2.2、Wan 2.6、Veo 3.1；
  - **文本条件具身世界模型**：Genie Envisioner、GigaWorld、TesserAct、Cosmos-Predict 2.5 (text)、WOW、RoboMaster、Vidar；
  - **动作条件具身世界模型**：IRASim、Cosmos-Predict 2.5 (action)、CtrlWorld；
- 为公平比较，所有有训练代码的模型都在 RoboTwin 2.0 上 post-train。

## 主要结果（§4.2–4.3）

### 1）视觉质量（Tables 2/3）

- **具身世界模型在结构/交互类指标更强**，通用视频模型在感知画质更强；
- 具身模型中 **CtrlWorld、TesserAct** 在 subject consistency、background stability、trajectory accuracy 上高——更贴合操作动力学；
- **WoW** action-following 强；**RoboMaster、Vidar** 在 motion smoothness 与 content consistency 上均衡；
- 开源视频模型 **CogVideoX** 视觉质量/内容一致性好，但物理遵守与运动质量弱；
- 闭源商用模型 **Veo 3.1、Wan 2.6** 视觉/美学分最高，但具身特有指标改进有限。

### 2）人类评测（§4.2.3）

- 商用/大规模通用视频模型（**Veo 3.1、Wan 2.6**）在 overall quality、instruction following、physical adherence 上得分最高——感知真实感与语义对齐强；
- 具身模型中，**动作条件方法（CtrlWorld）** 的物理遵守和胜率明显好于纯文本条件方法——说明**显式动作建模**对生成物理合理的交互很关键；
- 早期文本条件具身模型（Genie Envisioner）所有维度得分明显更低——长时一致性与指令遵循仍有持续差距。

### 3）跨维度分析（§4.3，核心发现）

EWMScore 与各维度的 Pearson 相关：

| 对比 | Pearson r |
|---|---:|
| EWMScore vs **人类主观判断** | **0.825** |
| EWMScore vs **Data Engine（合成数据增益）** | 0.600 |
| EWMScore vs **Action Planning（闭环规划）** | **0.360** |

- EWMScore 能很好对齐人类感知判断，但与数据合成只有中等相关、与动作规划只有弱相关；
- 结论：**感知真实是好的必要条件，但不会按比例转化为下游具身能力**；当前高视觉保真合成数据对复杂具身推理/决策信号仍不足——这就是摘要的 **perception–functionality gap**；
- 场外注：项目页的 Table 1 比较把 WorldArena 列为同时覆盖 video quality（6 项）+ embodied tasks（3 项）+ human eval 的唯一 benchmark。

## 局限

- **功能评测高度依赖 RoboTwin 2.0 仿真**：50 任务、2,500 视频，数据引擎/策略评估/动作规划都在这一仿真生态里完成，**没有真机验证**；结论能否推广到真机/其他平台未知；
- **只评操作场景**（robotic manipulation），未覆盖导航、自动驾驶、locomotion 等其他具身世界模型应用；
- **EWMScore 只覆盖 16 个感知指标**（算术平均），不包含功能分——论文自己展示 EWMScore 与行动规划相关性仅 0.360，说明它不是「具身能力总分」，只是「感知总分 + 与人类偏好对齐」；
- **14 个模型**（且 Cosmos-Predict 2.5 分 text/action 两个版本计数），覆盖范围仍有限；很多开源具身世界模型没有 post-train 或无法复现；
- **人类评测规模**：70 标注员 / 3,500 视频 pairwise；标注员背景、一致性、置信区间未在笔记中深入（论文有给统计但不详）；
- **VLM 判定成功**：Policy Evaluator 用 VLM 判断 rollout 是否成功，VLM 自身偏差会影响策略评估器相关性结论；
- **Action Planner 弱相关**可能说明当前世界模型不能很好当「规划大脑」；论文也未给出「如何提升到高相关」的解法（只列 future work 扩展更多模型）；
- **RoboTwin 2.0 训练/测试划分**：世界模型在 2,000 视频上 fine-tune，仿真环境/任务单一；跨 benchmark 可比性依赖大家用同一套 RoboTwin 子集；
- **没有给各模型的详细 EWMScore 数值表在本笔记**（论文 Fig. 1 / Table 2-~ 有，需查原文）。

## 我的分析

- **WorldArena 是「具身世界模型评测」方向的代表**：它把「世界模型好不好」从「看起来像不像」推进到「能不能当数据引擎、能不能当评测代理、能不能做闭环规划」——这与 [RoboLab](robolab.md)（评测策略泛化）、[RoboArena](roboarena.md)（真机分布式盲评）正好构成评测三角：**策略评测（RoboLab/RoboArena） vs 世界模型评测（WorldArena）**。
- **核心洞见 perception–functionality gap** 与我仓库里 WAM 模型的观察呼应：
  - 很多世界模型（[DreamDojo](../models/dreamdojo.md)、[Cosmos](../models/cosmos.md)、[Mundo](../models/mundo.md)、[Puffin-World](../models/puffin-world.md)、[Genie](../models/genie.md)）在视频质量/物理指标上卷得很凶，但真正作为**策略评估器/规划器**时性能并未同步——WorldArena 第一次用 14 个模型的大规模数据量化了这一点；
  - 与 [ABC-130K](abc-130k.md) 的 sim-real 相关性 r=0.85/0.91、[RoboLab](robolab.md) 的 real vs sim 对比（π0.5 一致、π0 不一致）是同一主题：**「代理指标」与「真实能力」之间的相关性不是理所当然的**；
- **Action Planner 弱相关（r=0.360）** 对 WAM 路线是个警示：光用视频预测当「规划大脑」目前还很弱；这也解释了为什么 2025–2026 年 WAM（World Action Models）方向会朝向「联合学习世界与动作」而不是先造完美视频世界模型再用 IDM/规划器；
- **与 [Genie](../models/genie.md) 的关系**：Genie 用 30k 小时平台er 数据学 8 个 latent actions + 可交互环境，是世界模型的早期代表；WorldArena 测的是 2026 年的多款模型（含 Cosmos-Predict 2.5、Genie Envisioner 等）；本仓库对 [Genie](../models/genie.md) 的模型笔记可与之对照。
- **局限本质**：WorldArena 是「视频质量评测的扩展 + 功能三件套 + 人类打分」的 composite benchmark，依赖 RoboTwin 2.0 这一单一仿真基座；它证明了 gap 存在但没给解法；EWMScore 完全由 16 项感知指标构成、功能分不进入 EWMScore，因此榜单排名仍可能被高画质模型主导——这是该 benchmark 自身最大的张力，也与它想批评的「只看画质」存在一定矛盾。
- **实用建议**：读世界模型论文时，除了看视频 FVD/PSNR，应该关注它在 **数据引擎增益 / 策略评估相关性 / 闭环成功率** 这三类功能指标上的表现；如果论文没有这些，参考 WorldArena 的 gap 结论，谨慎推断其具身价值。

## 相关笔记

- 评测基准与仿真环境：[RoboLab](robolab.md)、[RoboArena](roboarena.md)、[RoboTwin 2.0](robotwin-2.md)、[LIBERO](libero.md)、[LIBERO-Plus](libero-plus.md)、[RoboCasa](robocasa.md)、[SIMPLER](../code/simpler-env.md)、[CALVIN](calvin.md)、[RLBench](rlbench.md)
- 世界模型：[Genie](../models/genie.md)、[Cosmos](../models/cosmos.md)、[Cosmos 3](../models/cosmos3.md)、[Cosmos-Policy](../models/cosmos-policy.md)、[DreamDojo](../models/dreamdojo.md)、[Mundo](../models/mundo.md)、[Puffin-World](../models/puffin-world.md)、[Latent Action World Models](../models/latent-action-worlds.md)、[UWM](../models/uwm.md)
- 数据集：[RoboTwin 2.0](robotwin-2.md)、[ABC-130K](abc-130k.md)、[Agibot World](agibot-world.md)、[LIBERO-Plus](libero-plus.md)
- 模型：[π0.5](../models/pi05.md)、[π0](../models/pi0.md)、[GR00T N1](../models/gr00t-n1.md)、[EgoScale](../models/egoscale.md)
- 论文：[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[DP3](../papers/2024-dp3.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models](https://arxiv.org/abs/2602.08971)，v1 2026-02-09 / v2 02-11；[HTML v1](https://arxiv.org/html/2602.08971v1)；§1–§4、Table 1–3、Fig. 1/3/5、Appendix A–C
- 项目页：[worldarena.github.io](https://worldarena.github.io/) / 榜单 [world-arena.ai](https://world-arena.ai/)（16 指标 6 维度、三种功能任务说明、与 8 个现有 benchmark 对比表、EWMScore 定义）
- 代码：[github.com/worldarena/WorldArena](https://github.com/worldarena/WorldArena)（2026-12-25 HEAD `0f67594`）
- 数据出处：16 指标/6 维度、14 模型名单、RoboTwin 2.0 50 任务 2,500 视频（2000/500）、10/20/30/50/100% π0.5 数据比例、20% 帧 rollout、70 标注员/3,500 视频、r=0.825/0.600/0.360、模型表现描述均摘自论文 HTML v1 与项目页。
