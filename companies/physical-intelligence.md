---
type: company
tags: [vla, foundation-model, usa, finetune]
created: 2026-12-25
updated: 2026-12-25
---

# Physical Intelligence

公司全称 Physical Intelligence，常用简称 PI 或 π。2024 年 3 月成立于旧金山，官网 pi.website。目标是做一个能控制任何机器人、完成任何任务的通用基础模型。

## 定位和产品

公司不生产机器人硬件，只做机器人的“大脑”：视觉-语言-动作模型（VLA）。

### 模型时间线

下表的日期和标题来自公司官网的研究列表。

| 时间 | 工作 | 要点 |
|---|---|---|
| 2024-10-31 | π0 | 第一个通用策略。PaliGemma 主干加 3 亿参数的动作专家，用流匹配输出动作块 |
| 2025-01-16 | FAST | 新的动作分词方法，官方称训练速度是此前模型的 5 倍 |
| 2025-02-04 | 开源 π0 | 发布 π0 和 π0-FAST 的权重和代码 |
| 2025-02-26 | Hi Robot | 让机器人逐步思考复杂任务，并接受人的反馈 |
| 2025-04-22 | π0.5 | 能在没见过的家庭环境里整理厨房或卧室 |
| 2025-05-28 | 知识隔离 | 一种训练方法，兼顾训练速度、推理质量和泛化 |
| 2025-11-17 | π*0.6 | 用真实世界的强化学习训练，提高成功率和吞吐量 |
| 2026-02-24 | The Physical Intelligence Layer | 介绍合作伙伴的实际部署案例 |
| 2026-03-03 | MEM | 给模型加入长期和短期记忆，能执行超过 10 分钟的任务 |
| 2026-03-19 | 在线强化学习 | 从 VLA 中提取强化学习 token，用少量数据做精确操作 |
| 2026-04-16 | π0.7 | 可以用条件信息控制的通用模型，官方称泛化能力有明显提升 |
| 2026-10-13 | Pi API 测试版 | 合作方可以上传数据、微调模型，并使用云端推理 |
| 2026-12-16 | π1 | 动作原生预训练。机器人动作和图像、视频、文本一起预训练 |

### 主要模型

| 模型 | 参数量 | 是否开放 |
|---|---|---|
| π0 | 约 3.3B | 权重和代码通过 openpi 开放 |
| π0-FAST | 约 3B | 同上 |
| π0.5 | 约 3.3B | 同上 |
| π0.6 | 约 5B | 未开放 |
| π0.7 | 5B | 未开放 |
| π1 | 主干 8B（Qwen3-8B） | 未开放 |

π0.6 之后的模型只能通过公司的 API 使用。

### 提供方式

- **开源**：[openpi](../code/openpi.md) 仓库提供 π0、π0-FAST、π0.5 的基座权重和微调代码。
- **Pi API**：2026 年 10 月开放测试版，面向机器人厂商。

## 团队来源

公司有七位联合创始人，他们都是 π0 论文的作者。

| 创始人 | 此前经历 |
|---|---|
| Karol Hausman（CEO） | Google DeepMind 研究科学家，斯坦福大学兼职教授 |
| Sergey Levine | 加州大学伯克利分校教授，负责 RAIL 实验室 |
| Chelsea Finn | 斯坦福大学教授，MAML 方法的作者之一 |
| Brian Ichter | Google DeepMind 和 Google Brain 研究科学家 |
| Quan Vuong | Google DeepMind，此前在加州大学圣迭戈分校做机器人学研究 |
| Adnan Esmail | Anduril 工程负责人，此前在特斯拉工作四年 |
| Lachy Groom | Stripe 早期员工，后来做了约五年天使投资 |

Hausman、Ichter、Levine、Finn、Vuong 五人都是 RT-2 论文的作者。RT-2 是第一个被称为 VLA 的模型，所以这家公司的核心团队来自提出 VLA 这个概念的那批人。

据 Dealroom 的数据，员工人数从 2024 年底的 46 人增长到 2026 年底的约 400 人。

## 融资和客户

### 融资

| 时间 | 金额 | 估值 | 主要投资方 |
|---|---|---|---|
| 2024-03 | 7000 万美元 | 约 4 亿美元 | Thrive Capital 领投，Khosla Ventures、Lux Capital、OpenAI、红杉资本参与 |
| 2024-11 | 4 亿美元 | 24 亿美元 | Jeff Bezos、Thrive Capital、Lux Capital、OpenAI 等 |
| 2025-11 | 6 亿美元 | 56 亿美元 | CapitalG、Lux Capital 领投 |
| 2026-05 | 约 10 亿美元 | 115 亿美元 | Lux Capital 等。彭博社最初以“正在洽谈”报道，Dealroom 记为已完成 |
| 2026-12 | 15 亿美元以上 | 206 亿美元 | Avenir 和 Lux Capital 领投，Jeff Bezos、Thrive Capital、CapitalG 参与 |

2026 年 12 月这一轮来自路透社的报道，消息源是“知情人士”，公司没有发布公告。路透社称公司此前累计融资超过 20 亿美元，本轮之后累计超过 35 亿美元。

官网列出的投资机构包括 Accel、Avenir、Bond、CapitalG、Founders Fund、ICONIQ、Jeff Bezos、Khosla Ventures、Lux Capital、Paradigm、Redpoint Ventures、红杉资本和 Thrive Capital。

### 商业化进展

- **收入**：据 Dealroom 转引彭博社 2026 年 10 月的报道，公司当时没有收入。
- **Pi API**：2026 年 10 月开放测试版。
- **实际部署的合作伙伴**（据 AI Wiki 和 Dealroom 整理）：
  - Weave：家用机器人公司，在旧金山的一家洗衣店部署了叠衣服的机器人。
  - Rodeo Robotics：车辆维修机器人。
  - 华特迪士尼幻想工程：在 2026 年迪士尼加速器项目中，测试了机器人在后台的工作。
- **中国的合作方**：据国内媒体报道，2025 年 4 月与 [智元机器人](agibot.md)达成技术合作，另与星尘智能有模型层面的合作。
- **硬件厂商的适配**：Trossen 在 2025 年 12 月宣布，其机械臂已集成到 openpi。

### 竞争对手

- 同类基础模型公司：Skild AI、Generalist AI。
- 自己研发模型的人形机器人公司：Figure AI。
- 大厂：Google DeepMind（Gemini Robotics）、NVIDIA（GR00T 系列）。

## 技术路线

- **数据怎么来**：公司自己采集机器人数据。π0 用了 1 万小时以上的机器人数据，涉及 68 个任务。机器人平台包括 UR5e、Franka、Trossen（ALOHA）、ARX 的单臂和双臂配置，以及带移动底座的版本。预训练数据的归一化统计量覆盖九种机器人配置，见 [openpi](../code/openpi.md) 笔记。π1 还加入了互联网数据和第一人称人类视频。
- **硬件是否自研**：不自研。公司用多家厂商的机器人采集数据，模型通过跨本体训练适配不同的机器人。π1 的演示中包括训练时没见过的 FANUC 机械臂。
- **模型和基座**：π0 到 π0.7 以 PaliGemma（Gemma 2B）为视觉语言主干，动作专家 3 亿参数，用流匹配生成动作块。π1 改用纯语言模型 Qwen3-8B 作为起点，视觉编码器从零训练。π1 把动作、图像、视频、文本放在一起预训练，公司称之为“动作原生”。详见 [π0.5](../models/pi05.md) 和 [π1](../models/pi1.md)。
- **训练方法的演进**：
  1. 2025 年上半年：改进动作分词（FAST）、改进训练方式（知识隔离）。
  2. 2025 年底：引入真实世界的强化学习（π0.6）。
  3. 2026 年上半年：加入记忆（MEM）、提高控制精度（在线强化学习）、让模型可被条件信息控制（π0.7）。
  4. 2026 年底：改变预训练方式（π1）。
- **开源仓库和工程博客**：[openpi](../code/openpi.md)（JAX 和 PyTorch 两套实现、WebSocket 推理服务、轻量客户端）。公司官网有一个持续更新的研究博客，每项工作都配有说明文章。

## 我的判断

以下是依据公开资料做出的个人判断，不是公司的说法。

- **团队和方向高度一致**。核心团队来自 RT-2 的作者，公司两年多只做一件事：一个通用的操作策略模型。模型从 π0 到 π1 的结构变化不大，改进主要来自数据、训练方法和训练目标。
- **开源的是旧模型**。开放权重的只有 π0、π0-FAST、π0.5。公司从 π0.6 开始把新模型放在 API 后面，商业化重心从研究转向产品。
- **估值和收入之间差距很大**。公司估值一年内从 56 亿美元涨到 206 亿美元，同期没有公开的收入。投资方赌的是通用机器人模型的需求，而不是当前的营收。
- **长任务的数字来自公司自测**。π1 的“任务时长从 39 秒提高到 6 分 53 秒”是公司自己定义的指标和评估。公司也说明，家庭和工业场景的演示模型是用了任务相关的数据微调过的。
- **值得持续关注的点**：
  1. 是否出现有名字的付费客户。
  2. Pi API 的实际使用情况。
  3. 通用大模型进入机器人控制领域后，专用 VLA 的优势能否保持。

## 相关笔记

- 模型：[π0.5](../models/pi05.md)、[π1](../models/pi1.md)
- 代码：[openpi](../code/openpi.md)
- 方向概述：[VLA 概述](../topics/vla.md)
- 公司：[智元机器人](agibot.md)（合作方）、[英伟达](nvidia.md)（竞争者）

## 来源

- 公司官网：[pi.website](https://www.pi.website/)，研究列表和投资方名单（2026-12-25 查看）
- 路透社报道，由 Economic Times 转载：[Physical Intelligence launches new model after raising $1.5 billion in new round](https://economictimes.indiatimes.com/tech/artificial-intelligence/physical-intelligence-launches-new-model-after-raising-1-5-billion-in-new-round/articleshow/136809369.cms)，2026-12-17
- Dealroom：[Physical Intelligence 公司页](https://dealroom.co/companies/physical-intelligence/)（融资轮次、估值、员工人数、合作伙伴）
- AI Wiki：[Physical Intelligence](https://aiwiki.ai/wiki/physical_intelligence)（创始团队背景、部署合作伙伴）
- 新浪财经：[智元机器人与 Physical Intelligence 达成合作](https://finance.sina.com.cn/stock/hkstock/hkzmt/2025-04-02/doc-inerutkm3381511.shtml)，2025-04-02
- Trossen Robotics：[Trossen AI Arms Are Now Integrated Into OpenPI for VLA Models](https://www.trossenrobotics.com/post/unlocking-new-possibilities-trossen-ai-arms-now-integrated-into-openpi-for-advanced-vla-models)，2025-12-03
- 智东西（36氪转载）：[π1 发布](https://m.36kr.com/p/4115690678503172)，2026-12-17
- Unite.AI：[Physical Intelligence、評価額206億ドルで15億ドル超を調達](https://www.unite.ai/ja/physical-intelligence-raises-more-than-1-5b-at-20-6b-valuation/)，2026-12-16（π1 的训练细节和评估口径）
