---
type: paper
title: "Language Models as Zero-Shot Planners: Extracting Actionable Knowledge for Embodied Agents"
venue: "ICML 2022"
year: 2022
url: "https://arxiv.org/abs/2201.07207"
tags: [rua, llm, planning, zero-shot, virtualhome, prompt]
created: 2026-12-25
updated: 2026-12-28
---

# Language Models as Zero-Shot Planners（LM-ZSP）

这是 RUA 线的早期奠基论文之一：*Language Models as Zero-Shot Planners: Extracting Actionable Knowledge for Embodied Agents*，作者 Wenlong Huang、Pieter Abbeel、Deepak Pathak、Igor Mordatch（UC Berkeley、CMU、Google Brain），2022-01-18 放到 arXiv（2201.07207，v2 2022-03-08），发表在 ICML 2022。项目页：[huangwl18.github.io/language-planner](https://huangwl18.github.io/language-planner)。

它最早系统地回答了一个问题：**不训练任何模型，只靠 LLM 的常识和 in-context 提示，能不能把"做早餐""清空洗碗机"这类高层任务拆成可执行的动作序列？** 答案是一半能：LLM 生成的计划在语义上很合理，但自由文本很难直接映射到环境允许的动作；论文提出"可行动作翻译"和"动态示例选择"两个不用训练的工具来提高可执行性。后来的 [SayCan](2022-saycan.md)、[Inner Monologue](2022-innermonologue.md)、[Code as Policies](2022-code-as-policies.md) 都沿着这条线继续做。

本笔记依据论文摘要和项目页写成，我没有跑过 VirtualHome 实验，具体成功率数字没有逐项核对。

## 解决什么问题

用 LLM 做具身任务规划有两个目标，经常冲突：

- **语义正确性（correctness）**：计划步骤是否合理、完整、符合常识（"打开冰箱→拿牛奶→关冰箱→倒到杯子里"）。
- **可执行性（executability）**：每一步是否能被解析成当前环境允许的动作（VirtualHome 里有固定的动作空间和前置条件）。

在之前的工作里，要么让模型从人类分步演示中学习怎么行动（需要大量标注数据），要么直接生成不受约束的自由文本计划（看起来合理，但机器人执行不了）。论文想验证：**预训练 LM 足够大、提示得当时，能不能零样本直接生成可执行计划**，如果不能完全做到，缺的是什么。

## 方法

### 零样本计划生成

- 用 GPT-3 和 Codex 作为基座（不做任何微调或任务特定训练）。
- 提示里给若干示例：形式是"高层任务 → 分步动作列表 + 环境状态变化"。
- 让模型自回归地逐步生成下一步动作，每一步的条件包括前面的动作和状态描述。
- 生成的动作是自然语言短语，比如 `open fridge`、`grab milk`、`walk to table`、`close fridge`、`pour milk into cup`。

作者发现：只要模型足够大、提示合适，生成的计划在语义上可以和人类写的计划相媲美；但直接生成的动作经常不在环境动作空间里，或者违反环境常识（比如没走到冰箱前就 `grab milk`）。

### 两个不用训练的工具

**1. 可行动作翻译（admissible action translation）**

- 对每个生成的动作步骤，先枚举环境中所有可执行的动作（含参数化动作的直接翻译）。
- 计算生成动作与每个可行动作的语义相似度（用 Sentence-RoBERTa 句向量），把生成动作翻译成最相似的可行动作。
- 关键设计：**把翻译后的动作（而不是原来的自由文本动作）追加到 prompt 作为下一步的条件**，这样后续生成的计划会建立在可行动作的基础上，而不是在自由文本上越飘越远。

**2. 动态示例选择（dynamic example selection）**

- 如果手头有一个小规模的演示/示例集合，可以用查询任务和所有示例之间的 Sentence-RoBERTa 相似度，选出最相似的一个作为 prompt 里的示例。
- 这样不需要针对每个任务手工挑示例，同时给模型提供弱监督（类似检索增强的 few-shot 提示）。

这两个工具都不需要训练，不针对特定环境定做，属于提示和翻译层面的偏置。

## 实验

### 环境

VirtualHome（模拟家庭环境，含人物/家具/物品和固定动作空间）中的人类日常活动，例如 "make breakfast""browse internet""empty dishwasher""turn off TV""organize closet""wash face""take off shoes" 等。

### 指标

- **可执行性**：生成的计划是否可以被解析、满足环境常识约束（执行器能跑通）。
- **正确性**：人类评审判断计划语义是否合理完整；论文让 10 名标注者评估。

### 结果

- **零样本 LLM 基线**：语义正确性不错（接近人类水平），但可执行性明显偏低——动作经常无法映射到合法动作或顺序违反约束。
- **加上可行动作翻译后**：可执行性大幅提升；论文报告这比纯 LLM 基线有很大改善。
- **动态示例选择**：有少量示例可用时进一步提升可执行性。
- **可执行性与正确性的权衡**：人类评估显示，提高可执行性（把动作翻译成合法动作）有时会损失语义正确性——比如把"打开抽屉"翻译成一个相似但不太对的动作。论文认为这是从语言模型抽取可执行知识的积极信号，但还不是终点。
- **模型规模**：作者观察到足够大的预训练模型是零样本计划有效的前提。

## 局限

- **自由文本到合法动作的翻译很粗糙**。Sentence-RoBERTa 相似度匹配只能做短语级近似；动作的参数、对象、顺序约束没有被真正理解，翻译后动作可能语义漂移。
- **只做 opens-loop 顺序计划**。生成的计划是静态动作列表，不接环境反馈；执行失败或状态变化后 LLM 不知道，需要后续工作（[Inner Monologue](2022-innermonologue.md)）补闭环。
- **没有可行性/affordance 检测**。LLM 不知道机器人能不能抓得起某个物体、物体是否在当前视野里（[SayCan](2022-saycan.md) 正是补这一层）。
- **只在 VirtualHome 评测**。环境动作空间有限、状态是符号化的，和真实机器人的感知、噪声、连续控制差距很大；没有真机实验。
- **依赖 prompt 和示例**。少样例下表现受提示结构影响大，长任务上上下文会越来越长。
- **没有动作执行器/技能学习**。即使动作名合法，低层怎么执行不在论文范围里。

## 影响和后续

- **RUA 的起点之一**：它证明了 LLM 中的世界知识可以用来做零样本任务分解；之后的论文都在补它缺的部分：
  - [SayCan](2022-saycan.md)（2022-04）：加机器人可行性打分（价值函数），解决"计划合理但不可行"。
  - [Inner Monologue](2022-innermonologue.md)（2022-07）：加环境反馈闭环，解决开环失败不可恢复。
  - [Code as Policies](2022-code-as-policies.md)（2022-09）：不只是输出动作名，直接让 LLM 写可执行 Python 策略，解决动作空间受限和精确参数问题。
  - [ProgPrompt](2022-progprompt.md)（2022-09）：程序化提示 + 前置条件检查，同期独立工作。
  - [VoxPoser](2023-voxposer.md)、[ReKep](2024-rekep.md)：把规划进一步落到 3D 空间值地图和关键点约束。
- **对 VLA 的意义**：VLA（如 [RT-2](2023-rt2.md) 的 chain-of-thought、[π0.5](../models/pi05.md)、[π0.7](../models/pi07.md) 的分层推理）后来把"推理/任务分解"和"动作预测"合到模型内部或分成两级。LM-ZSP 提出的问题——**语言知识如何转成环境可执行动作**——换了一种形式仍然存在。

## 我的分析

- **问题意识和评测设计比方法更有意思**。把"语义正确性"和"可执行性"分开，用人类评审和可执行率两条轴来衡量，直接暴露了 LLM 规划的核心矛盾；之后 SayCan 的两个指标（plan success / execution success）和这套思路是呼应的。
- **"把翻译后的合法动作回填到 prompt"是个聪明的小技巧**。它不用训练、不用改模型，就利用自回归特性纠正了模型的偏移；在今天写 agent 时，"把工具调用的真实结果追加进上下文"是同样的原理。
- **动态示例选择可以看作早期 RAG**。用句向量检索相似示例做 in-context prompt，今天已经是常规操作。
- **局限的根源是接口太弱**：LLM 输出自然语言，环境需要离散合法动作，中间只能靠句子相似度硬对；要让动作精准，需要把动作空间和约束结构化描述给模型（ProgPrompt 的签名、CaP 的函数 API、VoxPoser 的空间值地图都在做这件事）。
- **读这篇的价值**：它把 RUA 的问题定义、零样本设定、两个核心指标讲得很清楚，是理解后续所有 RUA 工作的背景；复现上 VirtualHome + GPT-3 需要 API，但方法不复杂，项目页有结果图。

## 相关笔记

- 专题：[RUA 概述](../topics/RUA概述.md)、[VLA 概述](../topics/VLA概述.md)
- 论文：[SayCan](2022-saycan.md)、[Inner Monologue](2022-innermonologue.md)、[Code as Policies](2022-code-as-policies.md)、[ProgPrompt](2022-progprompt.md)、[VoxPoser](2023-voxposer.md)、[ReKep](2024-rekep.md)

## 来源

- 论文：[Language Models as Zero-Shot Planners: Extracting Actionable Knowledge for Embodied Agents](https://arxiv.org/abs/2201.07207)，v1 2022-01-18，v2 2022-03-08；[HTML v2](https://arxiv.org/html/2201.07207v2)；ICML 2022
- 项目页：[huangwl18.github.io/language-planner](https://huangwl18.github.io/language-planner)
