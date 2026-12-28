---
type: paper
title: "Inner Monologue: Embodied Reasoning through Planning with Language Models"
venue: "CoRL 2022"
year: 2022
url: "https://arxiv.org/abs/2207.05608"
tags: [rua, llm, planning, closed-loop, feedback, affordance]
created: 2026-12-25
updated: 2026-12-28
---

# Inner Monologue：把环境反馈写回 LLM 的提示里

Inner Monologue 是 Google Robotics 于 2022-07-12 发布的工作（arXiv:2207.05608，v1），发表在 CoRL 2022。作者包括 Wenlong Huang、Fei Xia、Ted Xiao、Harris Chan、Jacky Liang、Pete Florence、Andy Zeng、Igor Mordatch、Yevgen Chebotar、Pierre Sermanet、Sergey Levine、Karol Hausman、Brian Ichter 等。

它是 [SayCan](2022-saycan.md) 的直接后续：SayCan 只让 LLM 在每一步看"语言概率 × 当前可行性"，**执行失败和环境变化不会反馈回 LLM**。Inner Monologue 把各类环境反馈（成功检测、场景描述、人类反馈）以自然语言写进 prompt，让 LLM 形成"内心独白"，从而在不需要额外训练的情况下完成闭环规划和重规划。

本笔记依据论文和项目页写成，论文里的具体成功率表格没有逐项核对，我没有运行过实验。

## 解决什么问题

LLM 做机器人规划时，原本是单向信息流：人给指令 → LLM 输出技能序列 → 机器人执行，中间失败了 LLM 不知道，仍然按原计划往下走。

在长程任务里这很致命：

- "把积木按颜色放进对应的碗"需要多步组合，某一步没放进去，后续计划全乱。
- "把可乐放进最上面的抽屉"可能中途抓取失败、抽屉被挡住，LLM 需要换一种做法。
- 机器人底层的视觉/抓取模块本身会出错（遮挡、检测漏掉物体），高层不能用假设世界不变的计划。

问题不是让 LLM 重新训练，而是：**LLM 能不能只靠自然语言反馈，就完成闭环推理和重规划？**

## 方法

总体框架和 SayCan 类似（预训练技能库、LLM 给技能打分、执行技能），核心改动是把每一步之后的世界状态转成文本，追加到 LLM 的输入历史里，让 LLM 基于完整历史（动作 + 反馈 + 自己的思考）决定下一步。

### 三类反馈

1. **被动场景描述（passive scene description）**
   - 由感知系统持续提供的结构化信息，不需要 LLM 主动查询。
   - 例：目标检测得到物体列表（"red block is on the table"）；模拟环境里直接给出每个物体的位置/是否在碗里。
   - 也用于追踪"哪些子任务已完成"：每一步之后把当前状态写回提示，让 LLM 知道还差什么。

2. **主动场景描述（active scene description）**
   - LLM 自己提问，由模型（VQA）或人回答，答案是非结构化的自由文本。
   - 例：LLM 问 "What is in the top drawer?"，VQA 回答 "a coke can and a sponge"。
   - 也可以用来注入人类偏好或额外提示（比如"紫色积木太重了"）。

3. **成功检测（success detection）**
   - 二值反馈：上一步技能是否成功。
   - 在长程移动操作任务里最有用：抓失败了、放失败了，LLM 能立刻看到，然后重试或换技能。

### 提示结构

以模拟桌面为例，提示里的每一轮包含：

```text
Robot action: pick up the red block
Scene: red block is in the robot's gripper; blue block is on the table
Robot thought: The red block is picked up. I still need to put it in the red bowl.
```

- "Robot action" 是上一步实际执行的技能；
- "Scene" 是环境反馈；
- "Robot thought" 是 LLM 自己生成的思维链文本，说明当前进度和下一步意图；
- 下一步再让 LLM 续写，就能看到失败后的重试、换策略、修正子目标。

不同域可以配不同的反馈类型和提示格式：模拟桌面用被动场景描述 + 成功检测；真实桌面用物体识别 + 成功检测；真实厨房移动操作用成功检测为主。

### 和 SayCan 的关系

| | SayCan | Inner Monologue |
|---|---|---|
| 反馈来源 | 当前步价值函数（可行性） | 成功检测、场景描述、人类反馈 |
| 信息流 | 单向：LLM → 机器人 | 闭环：LLM ↔ 环境 |
| 失败处理 | LLM 不知道，按原计划继续 | 反馈写入 prompt，触发重规划 |
| 训练需求 | 技能值函数需要训练 | LLM 本身不加训练 |

## 实验

论文在三个域验证，覆盖模拟和真实、桌面和移动操作：

### 1. 模拟桌面重排

- 任务：把积木按颜色放进对应碗、堆叠所有积木等，需要组合搜索。
- 实现：被动场景描述 + 成功检测，LLM 每步生成"还剩什么没做"的 chain-of-thought 文本。
- 结果：LLM 能追踪子任务完成情况，在部分失败后重规划；论文报告闭环反馈显著提升指令完成率。

### 2. 真实桌面重排

- 任务："stack all the blocks""put bottles and fruits in different plates"等。
- 挑战：真实感知模型有遮挡，物体列表可能不全、抓取原语会失败。
- 实现：被动场景描述（物体识别）+ 成功检测；反馈里包含可见物体和被遮挡物体的状态。
- 结果：即使对底层策略做较大扰动，Inner Monologue 仍能靠反馈调整计划完成任务。

### 3. 真实厨房移动操作

- 任务：长程家务，如 "bring me a coke""put a coke in the top drawer" 等。
- 实现：成功检测反馈为主；论文用人工对抗性干预故意制造失败（比如把物体挪走、让抓取失败），观察 LLM 是否重规划。
- 结果：当前一步或前面步骤失败时，LLM 能重新规划并从失败中恢复，完成复杂任务。

论文结论：**闭环语言反馈在三个域都显著提高高层指令完成率**，且不需要任何额外训练；LLM 基座换成更强的模型或换不同反馈类型，Inner Monologue 框架都适用。

### 涌现能力

论文观察到的、提示里没有显式教的行为：

- **执行中改目标**：人类在任务中途改指令，LLM 能切换任务；说"finish the previous task"能切回；说"please stop"能终止。
- **目标不可行时自提替代目标**："把任意两个积木放进紫色碗"→ 拿紫色积木失败（故意设太重）→ 得到"紫色积木太重"提示后主动改成"找一个更轻的积木"并完成。
- **多语言交互**：中文指令可以直接被理解、翻译成英文目标并重规划；有时甚至能理解符号和 emoji。
- **交互式场景理解**：任务完成后问场景问题，LLM 能用过去动作和反馈做时序与具身推理。
- **对反馈顺序和错别字鲁棒**：偶尔打乱反馈顺序、人给指令有错字，仍能正确规划。

## 局限

- **反馈质量决定上限**。成功检测器、物体识别、VQA 的错误会被 LLM 当真，导致错误重规划；真实场景的感知模型不可靠时会放大问题。
- **技能库仍然固定**。和 SayCan 一样只能组合已有技能，不会创造新技能。
- **场景描述靠人工/外部模型**。哪个物体能拿、抽屉里有什么，需要专门的检测器或 VQA；论文里各域的实现是人工设计的，不是一个通用接口。
- **LLM 规划仍是文本交互**。没有几何和连续控制能力，像 [Code as Policies](2022-code-as-policies.md) 那样算精确坐标、几何约束是另一个方向的补充。
- **成本高**。每一步都要把历史、场景和思考拼成 prompt 调用 LLM，长任务上下文越来越长，延迟和费用都不低；论文没有系统分析 token 成本和推理延迟。
- **没有形式化保证**。LLM 可能忽略反馈或生成不存在的物体名；安全关键的机器人应用需要额外约束。
- **实验规模有限**。真实环境的任务数和试验次数不多，结果靠论文里的定性视频和表格支撑；没有大规模、可复现的 benchmark。

## 影响和后续

- **"LLM agent + 环境反馈"范式**：现在所说的 ReAct、tool-use agent、机器人闭环规划，Inner Monologue 是较早的具身版本之一。
- **SayCan 线的集大成**：[SayCan](2022-saycan.md) 给出语言 × 可行性 grounding；Inner Monologue 加入反馈闭环；[Code as Policies](2022-code-as-policies.md) 把技能换成生成的代码；[VoxPoser](2023-voxposer.md)、[ReKep](2024-rekep.md) 开始引入 3D 空间和几何约束。
- **与 VLA 的关系**：VLA（如 [RT-2](2023-rt2.md)、[π0.5](../models/pi05.md)、[π0.7](../models/pi07.md)）把"感知 → 动作"端到端学进模型，高层反馈闭环则常留给 VLA 之上的 planner 或用 VLA 自己生成子任务（π0.5 的 hierarchical inference、π0.7 的高层策略输出子任务/子目标图像）。Inner Monologue 证明过：**语言反馈是连接高层语义和低层执行的有效接口**，这一点在今天的分层 VLA 系统里仍然成立。

## 我的分析

- **最核心的贡献是把"闭环"做得很轻**：不改模型、不训模型，只是把反馈文本追加到 prompt。这说明 LLM 的上下文学习本身就能当一种规划器/状态机，前提是反馈被翻译成它看得懂的语言。
- **成功检测是最便宜的闭环信号**。二值成功/失败就能让 LLM 重试和换方案，比完整的场景重建便宜得多；工程上值得优先加。
- **局限在今天看更明显**：现代 VLA 直接学视觉运动策略，不需要 LLM 在文本层做每一步规划；但长程任务、多机器人协作、工具调用场景里，"VLM/LLM 做高层 + 策略做低层 + 成功检测反馈"仍是主流架构。Inner Monologue 的提示结构（动作、场景、思考三件套）可以直接借鉴。
- **值得学习的评测思路**：用人工对抗性干预故意制造失败来测试重规划，比只报平均成功率更能暴露系统在异常情况下的行为。
- **复现**：依赖 Google 内部机器人栈和技能库，没有官方开源代码；但方法本身不依赖特定实现，LLM prompt 和反馈结构在论文附录里写得比较清楚，可以在模拟环境里自行复现。

## 相关笔记

- 专题：[RUA 概述](../topics/RUA概述.md)、[VLA 概述](../topics/VLA概述.md)
- 论文：[SayCan](2022-saycan.md)、[Code as Policies](2022-code-as-policies.md)、[ProgPrompt](2022-progprompt.md)、[VoxPoser](2023-voxposer.md)、[ReKep](2024-rekep.md)、[RT-2](2023-rt2.md)
- 模型：[π0.5](../models/pi05.md)、[π0.7](../models/pi07.md)（分层 VLA 对照）

## 来源

- 论文：[Inner Monologue: Embodied Reasoning through Planning with Language Models](https://arxiv.org/abs/2207.05608)，2022-07-12；[HTML v1](https://arxiv.org/html/2207.05608v1)；CoRL 2022
- 项目页：[innermonologue.github.io](https://innermonologue.github.io/)
