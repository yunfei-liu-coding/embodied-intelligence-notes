---
type: paper
title: "Democratizing Robot-Use Agents: A Unified Harness with Open Models"
venue: "arXiv 2026"
year: 2026
url: "https://arxiv.org/abs/2611.01560"
tags: [rua, harness, open-weight, qwen, robodojo, real-world, agentic-training, tsinghua, berkeley]
created: 2026-12-26
updated: 2026-12-28
---

# uni-robot-agent：用统一 harness 让开源模型也能做机器人使用智能体

uni-robot-agent 是 **清华大学和 UC Berkeley** 的合作工作（Jiarui Yuan、Yuxin Zuo、Xiaoyu Huang 等，通讯作者包括 Ning Ding、Pieter Abbeel、Zhiyuan Liu、Mengdi Xu、Bowen Zhou）。论文标题 *Democratizing Robot-Use Agents: A Unified Harness with Open Models*，arXiv 2611.01560（v1 2026-11-01，v2 2026-11-03）。

它要解决的是 RUA 的“闭源依赖”：GPT-6 Astra、Claude Fable 5.2 等闭源模型能零样本操作机器人，但研究者拿不到权重、无法用机器人交互数据继续训练，API 成本也限制了大规模实验。uni-robot-agent 提供一个**统一、模块化、跨仿真/真机的 harness**：工具语义和反馈格式统一，**不使用特权输入**（仿真器里的真实位姿、CAD、隐藏标注、任务分数都不给），目标是既能让开源模型立刻有竞争力，又能把交互记录统一成未来 agentic training 的数据底座。

- 论文：[arXiv:2611.01560](https://arxiv.org/abs/2611.01560)（[HTML v2](https://arxiv.org/html/2611.01560v2)）
- 项目页/博客：[openrua.ai/uni-robot-agent](https://openrua.ai/uni-robot-agent)、[uni-robot-agent.com](https://uni-robot-agent.com)、[文档](https://uni-robot-agent.com/docs)
- 代码：[github.com/Open-RUA/uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent)

本笔记依据论文 HTML v2、项目页和机器之心报道写成；**我没有运行代码或复现实验。**

## 解决什么问题

| 障碍 | 具体表现 |
|---|---|
| 闭源权重 | 最强 RUA 依赖专有模型，无法用机器人交互轨迹继续训练 |
| API 成本 | 每一步都要调用大模型，实验规模一大成本迅速上升 |
| 无法做模型级优化 | 不能改权重，也难以针对机器人交互优化缓存和推理 |
| 开源模型能力不足 | 空间定位、几何计算、agent 能力弱；已有工作常用特权信息、oracle 成功反馈或任务专用技能来补，无法区分“模型不行”还是“harness 不行” |
| 环境碎片化 | 不同机器人/仿真器的观测、控制接口和反馈格式不同，跨环境经验难迁移、难训练 |

## 方法

### 五层模块化架构

| 层 | 内容 | 可替换 |
|---|---|---|
| Agent | 模型（Qwen、GPT、Claude 等）与 agent 运行时（Codex、Claude Code 等） | 是 |
| Orchestration | 上下文策略、图像窗口管理、并发与执行调度 | 是 |
| Tools | 感知、运动、技能、episode 控制四类共享工具 | 是 |
| Services | 感知后端、动作模型等 | 是 |
| Backends / Environment adapters | 机器人或仿真环境适配器（RoboDojo、LIBERO、真机） | 是 |

**统一交互接口**：同一套工具语义覆盖仿真和真机；不同本体用相同参数单位和反馈格式，环境差异封装在 adapter 里。论文强调它从设计之初就为 **agentic training** 准备——评测只是其中一部分，工具语义统一后，不同环境里记录的交互可以放在一起训练。

### 无特权输入

给模型的信息严格限制在真机也能获得的范围内：

- 本体感知（关节状态、夹爪状态等）；
- 机器人描述文件；
- 固定相机的 RGB 和标定参数（需要深度时用深度相机，但不用仿真真值）；
- 任务指令；
- 执行后的观测与执行回执（receipt）。

**不提供**：仿真器精确体素/物体位姿、CAD 模型、隐藏标注、任务执行中的分数；技能也是通用的，不为基准任务定制。

### 关键工程细节

论文列出若干让 RUA 稳定交互的设计，做编码智能体/机器人 harness 时都可借鉴：

- **观测与状态一致**：保存快照，避免模型用“旧的图 + 新的关节状态”做决策。
- **通信失败后的重复动作防护**：超时/重连时不重复执行已经发过的动作。
- **运动与夹爪协同**：把“移动到目标 + 夹爪开合”视为一个可组合动作，减少半途状态。
- **受监控的运动执行**：不是盲发一条轨迹，而是按路点/条件检查并支持停止。
- **可诊断的执行结果**：反馈同时给数值和图像，模型能看到“抓空”“没夹住”“被挡住”。
- **图像历史窗口**：只保留最近若干张图，旧图用占位符表示，配合上下文压缩，避免视觉历史无限增长。

## 实验和结论

### RoboDojo 仿真

| 模型 + harness | RoboDojo 分数（0–100） | 成功率 |
|---|---|---|
| Qwen3.8-Flash-Next + uni-robot-agent，零样本、无特权输入 | **31.39** | **25.00%** |
| Qwen3.8-Flash-Next + RoboProbe | 1.90 | — |
| GPT-6 Astra + uni-robot-agent，零样本 | **51.90** | 42.86% |
| GPT-6 Astra + RoboProbe（此前公开） | 28.97 | — |
| DeepSeek-V4.1-Flash + uni-robot-agent，零样本 | 27.11 | 21.39% |

几个观察：

- **harness 差异巨大**：同一 Qwen 模型从 RoboProbe 的 1.90 分换到 uni-robot-agent 的 31.39 分（+29.49）；作者认为这说明结构化信息和可靠工具反馈本身就足以带来有效机器人使用，不必先怪模型。
- **开源模型可以超过此前的闭源公开基线**：Qwen3.8-Flash-Next（2026-01 发布）用 38.4% 的 token 取得超过 GPT-6 Astra + RoboProbe 的分数（不同 harness，需注意口径）。
- **VLA/WAM 基线**：论文表格中对比了若干 VLA/WAM（如 LingBot-VLA、π0.5、Fast-WAM 等），但本页不逐一引用其具体分数，避免误读；总体结论是开源 RUA + 好 harness 在 RoboDojo 上已经能与专用策略竞争。
- **开源模型离闭源仍有差距**：Qwen 的 31.39 分约为 GPT-6 Astra + 同 harness（51.90）的 60%，在真机 53.50 对 80.50 也约为 66%；开源模型虽有竞争力，但离闭源强模型 + 好 harness 仍有明显距离。

### 真机 19 项任务

| 方法 | 平均总分（0–100） | 设置 |
|---|---|---|
| GPT-6 Astra + uni-robot-agent | **80.50** | 零样本 |
| Qwen3.8-Flash-Next + uni-robot-agent | **53.50** | 零样本 |
| π0.5（微调 10 小时/任务） | 47.75 | RGB only |
| Dream-1（零样本） | 43.50 | RGB only |

注意协议差异：RUA 使用 D405 深度传感器，π0.5 和 Dream-1 只用 RGB（项目页自己说明）；基线保留各自协议。所以这不是严格同条件对比，但说明开放模型 + 统一 harness 在真机上已经有竞争力。

### 哪些能力决定 RUA 表现

论文测试了不同代际、家族、尺寸的模型，并把有效机器人使用归因到四项一般能力（也是四类主要失败模式）：

| 能力/失败模式 | 具体表现 |
|---|---|
| 通用视觉理解 | 认错物体、看错大小/状态 |
| 空间定位 | 图像中的目标位置与三维世界不一致 |
| 几何计算/写代码 | 相机内外参、射线-平面求交、坐标系变换算错 |
| 具身推理 | 动作后果、抓取可行性、失败恢复判断错误 |

- 机器人使用能力**早于最新一代模型**：2026-01 的 Qwen3.8-Flash-Next 在没有特权输入时可以匹配 2026-09 的 GPT-6 Astra-RoboProbe 公开结果。
- **模型大小不如训练分布重要**：同一代里小模型可能因训练分布更适配而胜过大模型；跨家族差异也大于尺寸差异。
- 与通用模型能力基准（MMMU-Pro、ERQA、ScreenSpot-Pro、LiveCodeBench v6）存在相关性，但没有单一基准能完全解释 RUA 表现。
- 结论：未来 RUA 训练应**同时发展**这四项能力，而不是只练工具调用格式。

### 特权信息消融

| 设置 | Qwen3.8-Flash-Next | GPT-6 Astra |
|---|---|---|
| 无深度（默认 RGB + 标定） | 31.39 | 55.04 |
| 给深度 | 35.89（提升约 4.5 分） | 55.83 |
| 只用 RGB 且不给相机内参 | 9.13 | 31.29 |

- **深度不是关键**：在 RGB + 标定下，Qwen 保留无深度版本的 87.5% 分数、Astra 保留 98.6%（本页按表计算）；但**没有相机内参**时两者都大幅下降，说明标定比深度更重要。
- **技能库不是关键**：去掉预设技能后，Qwen 从 31.39 降到 30.31 分（约 96.6%），GPT-6 Astra 没有明显下降；作者据此认为通用技能并非这个 harness 起作用的主要原因。

### 成本与速度

| 指标 | Qwen3.8-Flash-Next | GPT-6 Astra |
|---|---|---|
| 单局 API 成本 | $1.09 | $21.29 |
| 达到 RoboDojo 25 分所需 token | 23.5 M | 7.4 M |
| 达到 25 分所需墙钟时间 | 95.5 分钟 | 42.6 分钟 |

- 项目页称 Qwen 成本约为 Astra 的 **6.6%**（不同计算口径下，见原文）。
- 论文还做了执行流水线（pipelining）：让独立工作重叠、共享资源排队，与串行相比操作重叠占 84.5–93.8%，episode 总耗时降低 4.8–73.7%。

## 局限

- **还没有真正做 RUA 训练**：论文提供了可训练的数据结构、交互记录和 harness，但实验主要是评测和消融，没有用统一交互数据微调模型。
- **仿真只测了 RoboDojo**：仿真结论主要来自一个基准，任务多为桌面操作；长程、移动操作、复杂接触未覆盖。
- **真机规模有限**：19 个桌面任务，每任务 trial 数有限；RUA 仍依赖深度相机和多种工具，离“开箱即用”差很远。
- **开源模型仍有差距**：Qwen 在 RoboDojo 上约为 Astra + 同 harness 分数的 60%（31.39 vs 51.90），真机约为 66%（53.50 vs 80.50）；API 闭源模型仍是最强。
- **harness 工程复杂**：五层架构、并发、状态一致性、图像窗口、执行回执都是工程投入；跨环境适配器也需要维护。
- **“无特权输入”的边界**：真机使用 D405 深度、相机标定、机器人描述；这些都是真机可得的，但和仿真里“完全不用深度”不完全等价，消融实验需结合看。

## 对我的启发

1. **harness 是 RUA 的能力乘数，也是训练基础设施**：同一 Qwen 换 harness 从 1.90 到 31.39，说明中间层的价值可能不亚于换更强的模型；而把工具语义、反馈和记录格式统一起来，是后续做 agentic training 的前提。
2. **先排除“信息/工具缺陷”，再怪模型**：无特权输入 + 标定 + 可靠工具，让失败归因更干净；深度和技能库的消融显示，很多被当作“模型短板”的问题其实是信息/接口问题。
3. **四项能力要一起练**：视觉理解、空间定位、几何编码、具身推理；这和 [X-Harness](2026-x-harness.md) 的“有效 harness 必须同时适配 VLM 和策略”是同一类结论。
4. **先测成本再谈落地**：单局 $1–$2 和 $20 的差别、token 与墙钟时间的 trade-off，决定 RUA 能否大规模做数据闭环；对研究者更重要的是本地开源模型 + 缓存。
5. **OpenRUA 与 uni-robot-agent 的路线对比**：OpenRUA 把 ROS 2 直接交给编码智能体（零抽象）；uni-robot-agent 提供统一工具/反馈层（高抽象）。两者在“抽象越少越灵活”和“抽象越多越可训练、可迁移”之间给出了不同答案。

## 相关笔记

- 方向：[RUA 概述](../topics/RUA概述.md)、[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)、[评测](../topics/评测.md)
- 同期工作：[OpenRUA](2026-openrua.md)、[Fast-RUA](2026-fast-rua.md)、[PEAR](2026-pear.md)、[X-Harness](2026-x-harness.md)
- 基准：[RoboDojo](../datasets/robodojo.md)、[RoboWild](../datasets/robowild.md)、[LIBERO](../datasets/libero.md)、[RoboCasa](../datasets/robocasa.md)
- 代码：[github.com/Open-RUA/uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent)（暂未单写代码笔记）

## 来源

- 论文：[Democratizing Robot-Use Agents: A Unified Harness with Open Models](https://arxiv.org/abs/2611.01560)，arXiv:2611.01560，v1 2026-11-01，v2 2026-11-03
- 论文 HTML：[arxiv.org/html/2611.01560v2](https://arxiv.org/html/2611.01560v2)
- 项目页：[openrua.ai/uni-robot-agent](https://openrua.ai/uni-robot-agent)；[uni-robot-agent.com](https://uni-robot-agent.com)
- 代码：[github.com/Open-RUA/uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent)
- 机器之心（36氪转载）：[具身智能进入 Agentic Robotics 时代？清华、伯克利开源统一 RUA 框架](https://eu.36kr.com/en/p/4065250996048773)，2026-11-12
- 中国指挥与控制学会：[大模型进展专栏第三十八期](http://www.c2.org.cn/h-nd-3509.html)，2026-11-24
