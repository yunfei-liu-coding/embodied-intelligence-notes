---
type: paper
title: "Code as Policies: Language Model Programs for Embodied Control"
venue: "ICRA 2023"
year: 2022
url: "https://arxiv.org/abs/2209.07753"
tags: [rua, llm, code-generation, hierarchical-codegen, few-shot]
created: 2026-12-25
updated: 2026-12-28
---

# Code as Policies（CaP）

Code as Policies 是 Google 在 2022-09-16 发布的工作（arXiv:2209.07753，v4 2023-05-25），发表在 ICRA 2023。作者包括 Jacky Liang、Wenlong Huang、Fei Xia、Peng Xu、Karol Hausman、Brian Ichter 等。

核心想法：**让写代码的大语言模型直接生成机器人策略程序**。给定几条"语言指令 → Python 策略代码"的 few-shot 示例，LLM 把新指令重组成对感知输出、控制原语和第三方库（NumPy、Shapely）的调用。它把 [RUA（机器人智能体）](../topics/RUA概述.md) 从"用 LLM 做规划"推进到"用 LLM 写可执行控制代码"。

本笔记依据论文 v4 和项目页写成，我没有运行过代码。

## 解决什么问题

用 LLM 做机器人的早期工作（如 [SayCan](2022-saycan.md)）把 LLM 当**离散技能选择器**：先定义一组固定技能（"拿苹果""去桌子"），LLM 只输出技能名序列。这带来三个限制：

- **无法表达连续反馈和计算**。阻抗控制里的参数、几何位置计算、根据检测结果调整动作，都写不进技能名列表。
- **新技能要人工扩展**。每加一种操作，要定义一个新技能并写描述，LLM 报错时也没法自己修。
- **模糊量词无法落地**。"放得离边缘远一点""以更快的速度移动"这类指令，LLM 知道大概意思，但技能列表里没有对应参数。

论文的观察是：Codex 这类代码模型能理解函数名、类型和注释，把"API 调用"当普通代码写。如果把感知、控制原语、数学库包装成 Python 函数，LLM 就能自己组合出空间推理、循环、条件分支和数值参数。

## 方法

### 提示结构

```text
# 示例 1（作为注释的指令）
# 对应的 Python 策略代码
...
# 新指令
# 让模型续写
```

- 输入：环境对象列表（物体名）、可用函数签名和 docstring、几条示例（语言指令 + 策略代码）。
- 输出：Python 代码，运行时用 `exec` 执行。
- 生成的代码可以调用：
  - 感知接口：`get_obj_names()`、`get_obj_pos()`、`get_obj_positions_np()`、`parse_obj_name()`、`parse_question()`、`parse_position()`、`parse_shape_pts()`。
  - 控制原语：`put_first_on_second()`、`draw()`、`say()`，以及底层阻抗/速度控制接口。
  - 通用库：NumPy、Shapely（几何计算）、循环、`if`、自定义辅助函数。

### 分层代码生成（hierarchical code-gen）

复杂指令需要先在代码里定义辅助函数再调用。比如"把方块排成水平一列"：

```python
# put the blocks in a horizontal line near the top.
block_names = parse_obj_name('the blocks', f'objects = {get_obj_names()}')
line_pts = parse_position(f'a horizontal line near the top with {len(block_names)} points')
for block_name, pt in zip(block_names, line_pts):
    put_first_on_second(block_name, pt)
```

其中 `parse_position` 本身又是一个 LLM 程序：它把"顶部附近的一条水平线，4 个点"翻译成坐标插值代码。论文把这种"让 LLM 递归定义未定义函数"的做法叫分层代码生成：

1. 第一层生成高层策略代码。
2. 遇到未定义的函数调用（例如 `parse_arbitrary_obj_name`、`parse_position`），把函数名、参数和上下文再发给 LLM，让它生成函数体。
3. 递归执行，直到所有函数都有定义。

论文报告这个技巧不仅让 CaP 能表达更复杂的策略，还把 LLM 在 HumanEval 上的成绩提高到 **39.8%**（当时 Codex 的强基线之上）。

### 空间几何与行为常识

- **空间几何推理**：把 LLM 生成的"相对位置"交给 Shapely/NumPy 算，避免纯语言猜测。例如"红方块放在最右边碗的左边 10 cm"会生成 `get_obj_positions_np` + `np.argmax(points[:, 0])` 找最右碗，再 `blue_bowl_pos + [-0.1, 0]`。
- **行为常识**：模糊副词在上下文里落成数值。例如"移动得更快一点"根据当前速度给出目标速度，"离边缘远一点"给出具体偏移距离。
- **几何图元生成**：白板绘制示例里生成 `make_hexagon(radius=0.05, center=...)` 这类多边形插值函数，直接给轨迹点。

### 平台和任务

论文在多个平台验证：

- 模拟桌面方块操作（颜色方块、碗、水平线排列、相对位置）。
- 真实桌面机械臂操作（积木、碗、水果计数、问答）。
- 白板绘图（在真实环境中用机械臂画多边形）。
- 移动操作机器人（Google 的 Everyday Robots 平台）上的长程任务和几何推理。
- 用 LLM 作为反馈循环中的判断模块：看图像检测结果决定下一步，不依赖人类重写代码。

## 局限

论文自己提到和从方法能看到的：

- **依赖底层感知和控制原语**。CaP 只负责"组织 skill"，如果 `get_obj_pos`、抓取、运动规划出错，代码再对也执行不了；它不学感知，也不学控制。
- **LLM 生成的代码可能错**。语法、API 用法、逻辑错误都需要运行时检查或人工兜底；论文没有做自动修复循环。
- **提示和示例是人工写的**。不同任务需要不同 few-shot 示例和工具文档，换机器人或换 API 要改提示。
- **只适用于可写成程序的策略**。连续闭环控制、接触丰富操作、需要从数据学习的策略，用 LLM 直接写代码效果有限。
- **语言理解上限是基座模型**。复杂指代、歧义消解、长程任务规划仍受 LLM 能力限制。
- **不安全**。`exec` 执行模型生成的代码，真实机器人上需要沙箱或人工确认；论文的实验环境相对可控，没讨论安全边界。
- **不可从数据中改进**。生成的策略是程序，不是参数化模型；同样的错误每次都会出现，不能像 VLA 那样通过更多的数据来提升。

## 影响和后续

- **开了"LLM 写策略代码"这条线的先河**。后续的 [ProgPrompt](2022-progprompt.md)、[VoxPoser](2023-voxposer.md)、[ReKep](2024-rekep.md) 都在这条线上：把问题写成代码、用空间/几何函数表示约束。
- **ReAct 式循环**：CaP 的"写代码 → 执行 → 看反馈 → 改代码"和后来的 ReAct、Inner Monologue 互为补充，见 [Inner Monologue](2022-innermonologue.md)。
- **和 VLA 的关系**：CaP 可以被看成 VLA 的"另一种动作头"——VLA 输出 token，CaP 输出 Python；后者有更强的泛化和可解释性，但无法学习低层感知控制，也没有规模化的数据改进途径。

## 我的分析

- **值得记住的是"用代码当动作空间"的好处**：代码能表达循环、判断、变量、几何运算，而技能序列和动作 token 都不能；这让 LLM 的推理能力不只用来"选下一步"，还能算数值、控精度。
- **分层代码生成是最大的工程技巧**。只让 LLM 写一层代码，它写不了复杂几何；让它递归写出 `parse_position` 这类子函数，能力就上一个台阶。后来 [VoxPoser](2023-voxposer.md) 的 code interfacing 也用了同样的分层思路。
- **本质上是"白盒的组合泛化"**：LLM 组合已有的感知和控制原语解决新指令，泛化能力来自 LLM 的代码生成。缺点是泛化只到"原语组合"这一层——原语不会的原语就做不了；如果一个任务需要新的抓取技能，CaP 没法从数据里学。
- **对今天做机器人的启示**：在当前 VLA 之上加一层"LLM 写代码/调用 VLA"的混合系统仍然很常见。CaP 的接口设计（把感知输出成结构化对象列表、把空间关系做成函数）今天照样适用。
- **复现成本低**：Google Research 仓库里的 `code_as_policies` 目录有模拟环境和提示词，适合读源码和玩一玩，但真机部分依赖 Google 内部的感知/控制栈，外部只能复现模拟演示。

## 相关笔记

- 专题：[RUA 概述](../topics/RUA概述.md)、[VLA 概述](../topics/VLA概述.md)
- 论文：[SayCan](2022-saycan.md)、[ProgPrompt](2022-progprompt.md)、[VoxPoser](2023-voxposer.md)、[ReKep](2024-rekep.md)、[Inner Monologue](2022-innermonologue.md)
- 模型：[RT-2](2023-rt2.md)、[π0](../models/pi0.md)（端到端 VLA 对照）

## 来源

- 论文：[Code as Policies: Language Model Programs for Embodied Control](https://arxiv.org/abs/2209.07753)，2022-09-16，ICRA 2023；[HTML v4](https://arxiv.org/html/2209.07753v4)
- 项目页：[code-as-policies.github.io](https://code-as-policies.github.io/)
- 代码：[google-research/google-research/tree/master/code_as_policies](https://github.com/google-research/google-research/tree/master/code_as_policies)
