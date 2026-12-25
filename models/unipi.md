---
type: model
title: "UniPi: Learning Universal Policies via Text-Guided Video Generation"
venue: "NeurIPS 2023 Spotlight"
year: 2023
url: "https://arxiv.org/abs/2302.00111"
tags: [wam, world-model, video-generation, diffusion, inverse-dynamics, language-conditioned, universal-policy]
created: 2026-12-25
updated: 2026-12-25
---

# UniPi：把策略学成文本条件视频生成

UniPi 是 MIT、Google Brain/DeepMind、UC Berkeley、Georgia Tech、University of Alberta 的合作工作（Yilun Du*、Mengjiao Yang*、Bo Dai、Hanjun Dai、Ofir Nachum、Joshua B. Tenenbaum、Dale Schuurmans、Pieter Abbeel），2023-01-31 放到 arXiv（2302.00111，v3 2023-11-20），发表在 NeurIPS 2023（Spotlight）。项目页：[universal-policy.github.io](https://universal-policy.github.io/)。

它是"**policy as video（策略即视频）**"路线的早期代表作：把序列决策问题重新表述为**文本条件的视频生成问题**——给定当前观测和文字目标，规划器先生成一串未来视频帧（描绘它计划执行的动作和未来场景），再用一个**逆动力学模型（inverse dynamics model）**把视频帧翻译成低层动作。不同环境、不同状态/动作空间都统一在图像空间里。

- 论文：[UniPi: Learning Universal Policies via Text-Guided Video Generation](https://arxiv.org/abs/2302.00111)
- 项目页：[universal-policy.github.io](https://universal-policy.github.io/)
- 代码：论文实验大多在 Google 内部完成，**官方代码未发布**；项目页推荐使用开源复现库 [flow-diffusion/AVDC](https://github.com/flow-diffusion/AVDC) 训练 UniPi

本笔记依据论文摘要、HTML v3 的实验设置和项目页写成，我没有运行代码或复现实验。

## 问题背景

2022–2023 年，图像生成模型（Stable Diffusion、DALL-E、Imagen）展现了**组合泛化**能力：用文字描述新组合就能生成合理图像。UniPi 想把这套能力用到序列决策上：

- 传统 RL 的 MDP 抽象有三个障碍：不同环境状态/动作空间不统一、需要显式设计奖励函数、动力学模型依赖环境；
- 多任务、跨环境的通用策略很难用统一的状态表示和动作空间；
- 互联网上的海量视频（YouTube 等）包含丰富的世界知识，但传统 RL 和模仿学习无法直接利用（没有动作和奖励标注）。

UniPi 的观察：如果把**图像作为通用状态和动作接口**、文字作为任务目标，那么预测动作就变成预测未来画面，**策略学习和视频生成可以统一**，并且能利用预训练视觉语言模型和互联网视频知识。

## 方法

### UPDP：Unified Predictive Decision Process

UniPi 提出用 UPDP 替代 MDP：

- **状态**：图像观测；
- **目标**：文字指令（经 T5 编码），不需要奖励函数；
- **转移**：不是显式环境动力学，而是**视频生成模型**生成"执行动作后的未来观测序列"；
- **策略**：文本条件视频生成器 + 逆动力学控制器；规划与具体环境解耦，从而跨本体共享。

### 文本条件视频规划器

- 使用**视频扩散模型（video diffusion model）**作为规划器：输入当前观测帧 + T5 编码的语言指令，生成一串未来帧。
- 关键设计（论文消融）：
  - **frame conditioning**：视频生成以第一帧观测为条件，保证计划从当前场景出发；
  - **frame consistency**：把观测帧在时间步上重复/平铺，保证生成的各帧和当前场景一致；
  - **temporal hierarchy**：先用基础视频扩散模型生成粗粒度视频，再用时间超分辨率模型生成更细的高分辨率视频计划。
- 生成的视频序列展示机器人如何移动、抓取、把方块染色、放到满足文字关系的位置等（模拟环境）。
- 测试时可以引导采样朝向某个中间图像，从而适配新约束（比如指定移动某一个特定方块）。

### 逆动力学模型（将视频转为动作）

- 单独训练一个较小的**逆动力学模型**：给定两帧观测/图像，预测执行的动作。
- 逆动力学训练独立于规划器，可以在更小的、甚至次优的模拟器数据上训练。
- 这一步是环境相关的（不同机器人动作空间不同），但规划器是环境无关的，从而把"组合泛化"和"低层控制"分开。
- 注意：对于离散/脚本化原语的模拟任务，逆动力学可以在连续机器人关节空间预测动作。

### 从互联网视频迁移

- 用**互联网级视频预训练**（引用 [19] 的数据：1400 万 video-text 对、6000 万 image-text 对、LAION-400M 图像-文本）后再在机器人数据上微调，可以把人类视频里的物理和任务知识迁移到真实机器人视频生成计划上。
- 真实机器人数据集用 Bridge（7.2k video-text 对，按 8:2 划分 train/test；用任务 ID 作为文本）。

## 实验

### 1. 组合泛化（Combinatorial Policy Synthesis）

- 环境：机器人操作方块，先拿白色方块放进碗里染色，再放到盘子里满足文字关系（如 "put a red block right of a cyan block"）。环境里方块、碗、盘位置每次完全随机。
- 语言指令分两类：Place（place X in Y）和 Relation（place X to the left of Y 等）；70% 语言指令训练可见，30% 只在测试出现。
- 用 scripted agent 生成 **200k 条视频**训练视频模型。
- 对比基线：
  - Image + Transformer BC（图像观测 + 文本行为克隆）；
  - State + Transformer BC（底层关节状态 + 文本 BC）；
  - Image + Trajectory Transformer（回归未来动作序列）；
  - action diffusion：在图像条件下直接扩散未来关节动作（类似 Diffusion Policy）。
- 结果：UniPi 在 seen 和 novel 语言组合的 Place/Relation 任务上都泛化良好，优于直接预测动作的基线；Table 1 给出分类成功率。关键是**视频生成模型学到了组合关系**（颜色+位置+物体关系），可以直接组合成新指令。
- 消融（Table 2）：frame conditioning、frame consistency、temporal hierarchy 三者都对性能有贡献；去掉后规划质量明显下降。

### 2. 多任务/多环境迁移

- 用 10 个语言条件操作任务（来自 [28] 的套件，类别似 Language-Table）训练，在 3 个未见任务上测试；同样用 scripted 生成 200k 条视频。
- 结果（Table 3）：UniPi 能生成新任务的视频计划并执行，泛化到新任务；CLIPort 因为动作抽象成了 pick-and-place 原语、且不支持连续关节空间，不作为直接可比方法。
- 说明"图像即通用状态/动作空间"可以跨多个环境共享一个规划器，只要每个环境有自己的逆动力学模型。

### 3. 真实世界迁移

- 数据：互联网大规模预训练数据（14M video-text、60M image-text、LAION-400M）+ Bridge 7.2k 视频-文本对（80% 训练 / 20% 测试）。
- 结果：
  - **视频生成质量**：预训练后在 Bridge 上的 FID、FVD 显著优于从头训练的 UniPi，CLIP score 略好（Table 4）；
  - **任务成功代理指标**：训练一个分类器看生成视频最后一帧判断任务是否成功——从头训练 72.6%，预训练微调 **77.1%**；
  - **泛化**：互联网预训练让 UniPi 能对 Bridge 数据中不存在的**新任务指令**生成合理视频计划，且对背景变化（黑色裁剪、PS 新物体）较鲁棒；从头训练则失败；
  - 项目页说预训练对未见自然语言查询的泛化帮助很大。

## 局限

- **没有真实机器人动作执行**。真实世界部分只生成了视频计划并训练成功分类器评估**视频**（77.1%），没有像 [UVA/UVAM](uvam.md)、[UWM](uwm.md)、[Cosmos Policy](cosmos-policy.md) 那样把动作提取出来在真机上闭环执行；模拟环境里的动作执行依赖脚本化逆动力学模型。所以 UniPi 是"policy as video"的概念验证，不是可部署的机器人策略。
- **逆动力学模型是独立训练的、有误差**。视频生成再经逆动力学转动作是两级串行系统，视频生成在像素/帧间一致性细节上的错误（如物体形变、动作不连续）会导致逆动力学输出错误动作；论文没有报告真机上端到端成功率。
- **视频扩散推理慢、计算贵**。项目页和论文都承认像素级视频生成开销巨大；UVA/UWM 的动机之一就是 UniPi "生成视频太慢、动作精度不够"（[UVA](uvam.md) 论文明确说 video-based policy 速度慢）。所以它不适合实时控制。
- **组合泛化依赖 scripted 数据**。模拟实验的 200k 视频由 scripted agent 生成，覆盖的是已知动作原语和随机布局；语言组合空间虽然比训练大，但不是真实人类视频，泛化到开放世界操作未验证。
- **多环境实验只有表格式结果**。文中 Table 1–3 的具体数字没有在 HTML 摘要/正文中展开（本笔记未逐项抄录）；和 BC/TT/action diffusion 的比较是在特定模拟环境和连续关节空间，结论需结合论文图表。
- **缺少动作空间灵活性**。每个环境都要训练单独的逆动力学模型；换机器人、换动作空间要重训，不是完全"一个模型通用"。
- **官方代码未发布**。实验大多在 Google 内部做，社区只能用第三方复现（项目页推荐 AVDC）间接复现，细节可能和原论文有差异。

## 影响和后续

- **"policy as video"路线的开山之作之一**：UniPi 把图像/视频生成当作策略和规划，影响了后来很多工作：
  - **视频生成辅助策略**：[GR-1](gr1.md)（2023-12，视频预测辅助动作）、[UWM](uwm.md)（2025-04，动作+视频扩散）、[UVA/UVAM](uvam.md)（2025-02，联合 latent + 解耦双头）、[Cosmos Policy](cosmos-policy.md)（2026-01，视频世界模型隐状态注入动作+规划）、[Fast-WAM](fast-wam.md)（2026-03）、[LingBot-VA](lingbot-va.md)（2026-01）、[Cosmos 3](cosmos3.md)（2026-06，omnimodal 世界模型）。
  - **目标图像/视频作为中间规划**：UniPi 与 [3D-VLA](../papers/2024-3d-vla.md)（生成目标图像/点云再规划）思路相近；后者把 3D 引入目标生成。
- **和 [UVA/UVAM](uvam.md) 的直接对比**：UVA 论文在 LIBERO 上比较了 UniPi（生成视频再推动作），结果是 UVA 生成的视频质量更好（UniPi 偶尔模糊、物体错配/漏物体）；而 UVA 在推理时跳过视频生成从而更快。UniPi 是 UVA 要解决"慢 + 不准"的对照基线。
- **逆动力学 + 互联网视频**：UniPi 把"训练逆动力学从视频提名动作"和"互联网视频预训练"结合，和 [UMI](../datasets/umi.md) 的 SLAM 恢复动作、[Cosmos 3](cosmos3.md) 的 inverse dynamics、LAM 隐动作预训练（future 列表）是同一问题族的不同思路。
- **NeurIPS 2023 Spotlight** 说明"文本条件视频生成作为通用策略"在 2023 年很有影响力；但它更多是**概念和仿真验证**，没有真机闭环，也没有规模化数据/模型；它的位置更多是历史参照和思想源头。

## 我的分析

- **UniPi 最重要的贡献是统一接口**：用图像作通用状态/动作空间、文本作目标，让不同环境共享一个规划器；这个 abstraction 非常漂亮，解释了为什么后来 WAM 把"预测未来视频"作为辅助任务或中间表示。
- **但它没有解决"视频到动作"的执行鸿沟**：模拟里靠脚本逆动力学，真实世界只评估视频生成（成功分类器 77.1%），没有真机动作成功率。后来的 [GR-1](gr1.md)、[UWM](uwm.md)、[UVA](uvam.md)、[Cosmos Policy](cosmos-policy.md) 都用"联合学习动作/视频"或"动作块扩散/流匹配"绕开这个瓶颈，避免显式像素视频 → 动作的两级转译。
- **像素级视频生成的计算成本是硬伤**：UniPi 是 policy-as-video，推理时必须生成完整未来视频；UVA（2025）明确说 video-based policy "慢且不准"；UWM 则把视频预测当辅助损失/可选推理模式；[Cosmos 3](cosmos3.md) 用双塔统一但规模巨大。UniPi 的教训是：**世界模型用于规划，但执行控制不能依赖每步生成高保真像素**。
- **互联网预训练的价值在 UniPi 已有清楚展示**：14M video-text + 60M image-text 让 Bridge 上的 FID/FVD 和任务成功代理率都提升，且能生成 Bridge 训练集里没有的新任务计划；这和 [Xiaomi-Robotics-1](xiaomi-robotics-1.md)（UMI 10 万小时预训练）、[MolmoAct 2](molmoact2.md)（VLM 预训练）的大规模预训练逻辑一致，只是 UniPi 预训练的是视频扩散模型，不是 VLA/VLM。
- **Combinatorial generalization 是语言条件泛化的核心**：70% 语言 seen、30% unseen，UniPi 能组合"颜色/物体/几何关系"生成新计划；这比单纯模仿固定指令更接近通用策略。但用 scripted 视频和简单 BMP 环境，离真实开放世界组合泛化还很远。
- **今天读 UniPi 的定位**：理解 WAM/World Model 发展史的起点之一；读它可以看到"视频即计划、逆动力学转动作"的原始设计，以及为什么后来大家改成联合建模动作/视频并用扩散/流匹配动作头。官方代码不可用，想复现要借助 AVDC。

## 相关笔记

- 模型：[GR-1](gr1.md)、[UWM](uwm.md)、[UVAM / UVA](uvam.md)、[Cosmos Policy](cosmos-policy.md)、[Cosmos 3](cosmos3.md)、[Fast-WAM](fast-wam.md)、[LingBot-VA](lingbot-va.md)、[Kairos](kairos.md)
- 论文：[3D-VLA](../papers/2024-3d-vla.md)、[Diffusion Policy](../papers/2023-diffusion-policy.md)
- 数据：[Open X-Embodiment](../datasets/open-x-embodiment.md)、[UMI](../datasets/umi.md)、[DROID](../datasets/droid.md)
- 专题：[WAM 概述](../topics/wam.md)、[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)

## 来源

- 论文：[UniPi: Learning Universal Policies via Text-Guided Video Generation](https://arxiv.org/abs/2302.00111)，v1 2023-01-31，v3 2023-11-20；[HTML v3](https://arxiv.org/html/2302.00111v3)；NeurIPS 2023 Spotlight
- 项目页：[universal-policy.github.io](https://universal-policy.github.io/)
- 社区复现代码：[flow-diffusion/AVDC](https://github.com/flow-diffusion/AVDC)（作者在项目页推荐）
