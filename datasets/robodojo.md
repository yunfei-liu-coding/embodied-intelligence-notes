---
type: dataset
title: "RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies"
venue: "arXiv 2607.04434"
year: 2026
url: "https://arxiv.org/abs/2607.04434"
tags: [benchmark, manipulation, sim-and-real, robodojo, xpolicylab, rua, isaac-sim, mmlab]
created: 2026-12-26
updated: 2026-12-26
---

# RoboDojo：统一仿真与真机的双臂操作评测基准

RoboDojo 由 **香港大学多媒体实验室（MMLab）牵头**，联合 UC Berkeley、清华大学、北京大学等近 20 所机构（44 位作者，Tianxing Chen、Yue Chen 等，通讯作者包括 Ping Luo、Masayoshi Tomizuka 等）。论文标题 *RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies*，arXiv 2607.04434（v1 2026-07-05，v3 2026-07-08），官网 [robodojo-benchmark.com](https://robodojo-benchmark.com/)。

它同时覆盖**仿真（42 任务）**和**真机（18 任务）**，从五个能力维度评测通用操作策略，并提供统一策略接入层 **XPolicyLab**、可复现真机平台 **RoboDojo-RealEval** 和公开排行榜。2026 年下半年它也成为 **RUA（机器人使用智能体）** 的重要测试场：GPT-6 Astra 直接控制基线 28.97 分、Claude Fable 5.2 64.9 分、[uni-robot-agent](../papers/2026-uni-robot-agent.md) 51.90 分等数字都出自这里或其 RUA 评测设置。

本笔记依据论文摘要、官网、第三方解读和 XPolicyLab 文档写成；**我没有运行评测或复现实验。**

## 概况

| 项目 | 内容 |
|---|---|
| 规模 | **42 个仿真任务 + 18 个真机任务**；仿真任务分五维：Generalization 12、Memory 6、Long-Horizon 8、Precision 8、Open（开放语义）8；真机 18 个任务，每本体 6 个 |
| 机器人本体 | 仿真：ARX X5 双臂平台（两臂基座间距 0.6 m）；真机：ARX X5、Piper、Piper X 三种协作双臂 |
| 采集方式 | 评测基准，不是训练数据；仿真在 NVIDIA Isaac Sim / Isaac Lab 上运行（复用 MagicSim 场景/资产生成，支持“异构并行仿真”）；真机通过 RoboDojo-RealEval 标准化硬件、场景复位、协议和部署接口，支持远程云访问 |
| 动作/任务 | 仿真任务由 YAML 定义（资产、布局、随机化范围、成功条件），确定性种子采样；覆盖约 24 项操作技能（抓、推、叠、插入、折叠、用工具等）；随机化场景最多 25 个干扰物，论文对比 RoboTwin 2.0 最多 10 个 |
| 评测指标 | **Score（0–100，带部分进展分）** 和 **Success Rate** 两套指标 |
| 许可证 | RoboDojo 代码 MIT；XPolicyLab Apache 2.0（据第三方 AI Wiki，未逐项核对仓库 LICENSE） |
| 网站/代码 | [robodojo-benchmark.com](https://robodojo-benchmark.com/)；代码与 XPolicyLab 见论文/官网链接 |

### 五个仿真能力维度

| 维度 | 任务数 | 测什么 |
|---|---|---|
| Generalization | 12 | 未见背景、光照、干扰物（最多 25 个）和目标物；每个 seed 跑 25 个标准场景 + 25 个随机场景 |
| Memory | 6 | 利用之前看到的信息做非马尔可夫决策（如传送带上按顺序匹配抓取、模仿排序） |
| Long-Horizon | 8 | 多步依赖子目标，有时需要双臂交接（如物体分类） |
| Precision | 8 | 严格空间容差和接触丰富控制（如插管、插钥匙） |
| Open | 8 | 未见的任务规格/开放词汇指令；技能在训练中见过但组合或对象是新的 |

### XPolicyLab 与 RoboDojo-RealEval

- **XPolicyLab**：策略与评测环境之间的共享层，目标是把“N 个策略 × M 个环境”的 O(N×M) 接入降到 O(N+M)。每个策略放在 `policy/<POLICY>/`，统一 serving、观测/动作契约、数据转换和评测接线；论文发布时接入 30 个策略（2026-09 官方文档称已集成 46 个，覆盖 VLA、WAM、模仿学习、记忆增强等家族）。它同时服务 RoboDojo、RoboTwin 等基准，官方称 RoboDojo/RoboTwin 榜单由 XPolicyLab 提交驱动。
- **RoboDojo-RealEval**：标准化真机环境（统一硬件、工作区、光照、场景自动重置、评估协议和部署接口），支持远程云访问，第三方解读称 180 次物理 trial 约 3.4 小时完成。

## 评测协议

### 策略主榜（VLA / WAM / IL 等）

- 论文初始结果：**最好的策略平均仿真成功率仅 8.80%、真机 12.8%**；人类专家/遥操作在相同规则下分别为 76.03% 和 100%；开放语义任务成功率只有 1.67%。
- 结果按五个维度分别报告，指出“没有模型能在所有维度占优”：例如 Spatial Forcing 泛化强、X-VLA 精细操作强、Hy-Embodied-0.5-VLA 在长程/记忆上最好（论文/媒体口径）。
- 场景随机化显著降分：Hy-Embodied-0.5-VLA 在随机化下降 92.9%（第三方报道转述）。
- 榜单是动态的：第三方汇总站 2026-08-24 的 RoboDojo-Sim 表里，DM0.5（Dexmal）以 24.90 分 / 19.3% SR 排第一；2026-10 的第三方记录称已有 66 个仿真条目和 13 个真机条目。**不同快照的排名和数字会变，引用时注明日期。**

### RUA（机器人使用智能体）评测

2026 年下半年 RoboDojo 加入了由通用大模型直接控制机器人的评测线（不同于 VLA 策略主榜）：

| 设置 | RoboDojo 分数 | 备注 |
|---|---|---|
| GPT-6 Astra + RoboProbe（官方公开） | 28.97 | RUA 早期基线；论文曾评 GPT-6 Astra 在 RoboDojo 上约 29 分 |
| Qwen3.8-Flash-Next + RoboProbe | 1.90 | 同一模型换 harness 的对照 |
| Qwen3.8-Flash-Next + [uni-robot-agent](../papers/2026-uni-robot-agent.md) | **31.39**（SR 25.00%） | 零样本、无特权输入 |
| GPT-6 Astra + [uni-robot-agent](../papers/2026-uni-robot-agent.md) | **51.90**（SR 42.86%） | 同 harness |
| DeepSeek-V4.1-Flash + uni-robot-agent | 27.11（SR 21.39%） | 零样本 |
| Claude Fable 5.2（Anthropic 自评） | **64.9** | 2026-11-10 发布；厂商系统卡/发布表口径，harness 和评测子集需核对；Claude Opus 5.5 39.4、GPT-6 Astra 29.8、Fable 5.1 27.6 |
| [Fast-RUA](../papers/2026-fast-rua.md) / PEAR / PyRUA-Lean 等 | 各自论文自报 | 例如 PyRUA-Lean 称 RoboDojo SR 51.62%、Score 58.20；各家的 harness、任务子集和预算不同 |

**重要提醒**：

- **RUA 分数和 VLA 策略主榜不是同一张榜，不能直接对比**。RUA 以智能体方式多轮调用工具，推理预算、调用次数、是否用深度、是否给技能库都不一样；媒体转述中有把 Fable 5.2 的 64.9% 和 VLA 主榜成功率混在一起的情况，需要区分。
- RoboDojo 的 score 带部分进展分，不等同于成功率（例如 31.39 分对应 25.00% 成功率，51.90 分对应 42.86% 成功率）。比较时同时看 score 和 SR，以及任务子集。
- 不同评测方使用的 harness 不同（RoboProbe、uni-robot-agent、Claude Code 等），同一模型的分数差异极大（Qwen 在 RoboProbe 1.90 vs uni-robot-agent 31.39），因此“模型能力”和“harness 能力”必须分开报告。

## 已知问题

- **任务集中在桌面/双臂操作**：主要是一张桌面和少量物体的抓取、放置、插入、折叠等；RoboWild、新智元等指出它缺少移动、导航、密集场景、复杂功能部件和真实家居环境，模型在 RoboDojo 的高分不一定迁移到“野外”（参见 [RoboWild](robowild.md)：同一个 Fable 5.2 在 RoboDojo Sim 报 64.9%，在 RoboWild 只有 13% 左右）。
- **仿真和真机的难度/分布差异**：真机只有 18 个任务、三种双臂平台，样本和场景覆盖有限；论文最佳策略真机 12.8% 也远低于人类 100%。
- **榜单协议和快照变化**：条目数、RUA 赛道、评测 harness 都在更新；第三方榜单与厂商自评数字可能来自不同子集/设置，不能脱离日期和 harness 横比。
- **分数口径不统一**：论文主榜报告带部分进展的 score，媒体和 RUA 论文常报 success rate；同一个表的 score 和 SR 可能差很多。
- **真机复现门槛**：虽然 RoboDojo-RealEval 提供云访问，但物理硬件/场景复位/协议仍需按官方流程执行，本地读者通常只能先用仿真。
- **RUA 特有问题**：模型每步调用、长程任务、失败恢复、视觉历史、是否看得到任务分数等都会影响成绩；不同论文的 “zero-shot” 含义不完全一致（是否带深度、是否提供技能库）。

## 怎么使用

1. **先看官网/论文**：[robodojo-benchmark.com](https://robodojo-benchmark.com/)、[arxiv.org/abs/2607.04434](https://arxiv.org/abs/2607.04434)；官网/论文给出代码、数据导出、XPolicyLab 和提交指南。
2. **接入策略**：通过 XPolicyLab 的 `policy/<POLICY>/` 适配（依赖隔离、serving、观测/动作契约、LeRobot 格式转换、评测接线）；按官网 “Add Your Own Policy” 和 RoboDojo 官方提交指南提交到排行榜。
3. **仿真评测**：按 XPolicyLab 的 RoboDojo 配置启动 Isaac Sim / Isaac Lab 环境；任务由 YAML 和 seed 控制，注意标准/随机化两套设置分开报。
4. **真机评测**：走 RoboDojo-RealEval 的官方协议和远程云访问；不要在本地自行改硬件/复位流程后声称可比。
5. **做 RUA 评测**：如果测的是 VLM/RUA 而非 VLA 策略，要明确 harness、是否 RGB-only/深度、是否特权输入、推理预算和工具集；参考 [uni-robot-agent](../papers/2026-uni-robot-agent.md)、[Fast-RUA](../papers/2026-fast-rua.md)、OpenRUA 的设置，尽量同时报 score 和成功率。
6. **做 SFT/RL**：RoboDojo 本身是评测基准，不是训练集；但它的任务/环境被 Fast-RUA 等用作示范采集和评测环境（Fast-RUA 的 SFT 数据中 RoboDojo 有 11,803 个决策轮次；其 General Pickup 任务作为分布内评测）。

> 本页没有实际下载或运行 RoboDojo/XPolicyLab；使用方法以官网和仓库为准。

## 相关笔记

- RUA 论文：[OpenRUA](../papers/2026-openrua.md)、[uni-robot-agent](../papers/2026-uni-robot-agent.md)、[Fast-RUA](../papers/2026-fast-rua.md)、[PEAR](../papers/2026-pear.md)、[X-Harness](../papers/2026-x-harness.md)
- 专题：[RUA 概述](../topics/rua.md)、[VLA 概述](../topics/vla.md)、[评测](../topics/eval.md)、[数据](../topics/data.md)
- 其他基准：[RoboWild](robowild.md)、[WorldArena](worldarena.md)、[LIBERO](libero.md)、[LIBERO-Plus](libero-plus.md)、[RoboTwin 2.0](robotwin-2.md)、[RoboCasa](robocasa.md)、[RoboArena](roboarena.md)、[RoboLab](robolab.md)
- 代码/基础设施：[Isaac Lab](../code/isaac-lab.md)、[LeRobot](../code/lerobot.md)（XPolicyLab 支持官方 LeRobot 转换）
- 模型：[π0.5](../models/pi05.md)、[GR00T N1.7](../models/groot-n17.md)、[Fast-WAM](../models/fast-wam.md)、[DreamZero](../models/dreamzero.md)

## 来源

- 论文：[RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies](https://arxiv.org/abs/2607.04434)，arXiv:2607.04434，v1 2026-07-05，v3 2026-07-08
- 官网：[robodojo-benchmark.com](https://robodojo-benchmark.com/)；XPolicyLab 文档：[robodojo-benchmark.com/doc/usage/xpolicylab/](https://robodojo-benchmark.com/doc/usage/xpolicylab/)
- 第三方整理（仅供线索）：
  - [AI Wiki: RoboDojo](https://aiwiki.ai/wiki/robodojo)（2026-12-05；任务数、维度、本体、许可证等汇总）
  - [RoboDojo Sim leaderboard（LLMLearner）](https://llmlearner.com/rankings/robodojo-sim)（2026-11-10；Fable 5.2 64.9 / Opus 5.5 39.4 / GPT-6 Astra 29.8 / Fable 5.1 27.6）
  - [RoboDojo-Sim leaderboard（vlaleaderboard.com）](https://vlaleaderboard.com/benchmark/robodojo-sim)（2026-08-24 快照；VLA/WAM 策略主榜）
  - [Embodied Global News Desk](https://embodiedglobal.com/en/article/robodojo-benchmark-robot-manipulation-12-percent)（2026-07-20；8.80% / 12.8% / 1.67%）
  - [Aissential 摘要](https://aissential.tech/articles/77e4a84f-13f6-4352-91fb-0f6c72abc87a)（Isaac Sim 77.4 interactions/s、180 physical trials / 3.4h）
- 论文中的 RUA/模型数字：[uni-robot-agent](https://arxiv.org/abs/2611.01560v2)、[Fast-RUA](https://arxiv.org/abs/2612.06021v3)、[PyRUA-Lean 项目页](https://dagroup-pku.github.io/PyRUA-Lean/)、[36氪：Anthropic、英伟达同日上新](https://36kr.com/p/4064082428662921)（2026-11-11）
