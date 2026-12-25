---
type: paper
title: "Do As I Can, Not As I Say: Grounding Language in Robotic Affordances"
venue: "CoRL 2022"
year: 2022
url: "https://arxiv.org/abs/2204.01691"
tags: [rua, llm, planning, affordance, value-function, saycan]
created: 2026-12-25
updated: 2026-12-25
---

# SayCan：用机器人可行性给 LLM 规划落地

SayCan（Do As I Can, Not As I Say）是 Google Robotics 与 Everyday Robots 合作的工作，2022-04-04 放到 arXiv（2204.01691，v2 2022-08-16 加入 PaLM 版本结果），发表在 CoRL 2022。作者按姓氏字母排序，包括 Michael Ahn、Anthony Brohan、Noah Brown、Yevgen Chebotar、Chelsea Finn、Karol Hausman、Brian Ichter、Sergey Levine、Fei Xia、Ted Xiao、Andy Zeng 等。

它第一次系统给出 **LLM + 预训练技能 + 可行性打分** 的分层机器人智能体配方：LLM 负责"下一步该做什么才有用"（Say），学到的价值函数负责"现在能不能做到"（Can），两者相乘选出下一步技能。后续大量 LLM 驱动机器人工作和 RUA 路线都从它出发，见 [RUA 概述](../topics/rua.md)。

本笔记依据论文 v2 和项目页写成，我没有运行过真实机器人版本。

## 解决什么问题

给机器人下达高层、长时指令（"我把可乐洒了，帮我弄一下"），直接把这句话交给 LLM 让它拆步骤，会遇到两个问题：

- **不可行**。LLM 可能说"用吸尘器吸"，但机器人没有吸尘器技能；或者说"拿起海绵"，但房间里根本找不到海绵。
- **没有上下文**。LLM 不知道机器人现在的位置、能看到哪些物体、哪些技能已经学会，规划结果和具身能力脱节。

论文的比喻很形象：LLM 有世界知识但"没有身体"，机器人是 LLM 的"手和眼睛"。要让二者配合，需要一层 grounding（接地），把语言概率和物理可行性连接起来。

## 方法

### 技能库与技能描述

机器人预先学会一组技能（primitive skills），在 Google Everyday Robots 的移动操作机器人上早期版本有 11 个技能，例如：

- `find <object>`：走到并能看到指定物体；
- `pick <object>`：抓起物体；
- `bring <object> to <location>`：把物体送到某处；
- `place <object> in/on <location>`：放置；
- `open/close <drawer>`、`go to <location>`、`done` 等；PaLM 版本加入抽屉相关技能，扩展到约 11 类。

每个技能有自然语言描述，作为 prompt 里的候选动作。

### 语言部分：技能有用性打分

把任务和高层指令拼成提示，让 LLM 依次给每个候选技能打分：

```text
任务：我把可乐洒在桌子上了，能帮我清理吗？
已选技能：[]（还没做任何事）
候选：find a sponge / pick up a sponge / bring a coke can to you / ...
```

取 LLM 对"下一个技能"输出概率（在候选列表上的归一化分布），记为 `p(LLM) = P(skill | instruction)`，衡量"这个技能对完成任务有多大用"。

LLM 不需要直接拆出完整计划，只需要在每一步给所有候选技能排个序；执行一个技能后，把选中的技能追加到对话历史，再问下一步，直到选中 `done`。

### 机器人部分：可行性打分

每个技能对应一个学到的**价值函数（affordance function）**：输入当前观测（图像、机器人状态），输出"在这个状态下执行该技能能成功的概率"，记为 `p(affordance)`。

- 对"找/走"类技能，价值函数判断机器人当前是否已经满足或接近满足条件；
- 对"抓/放"类技能，用示范数据学到的成功预测器；
- 用离线演示数据训练即可，不需要对每个任务重新标注。

### 组合：乘积选择

```text
s* = argmax_s  p(s | instruction, history) × p(success | state, s)
```

- 语言概率让选择"有用"；可行性概率让选择"能做"。
- 论文可视化里蓝条是 LLM 概率，红条是 affordance 概率，绿条是乘积：有时 LLM 最想选"拿海绵"，但可行性很低，最终改选"找海绵"（先走过去看看），这正是 grounding 起作用的例子。
- 环境不满足可行性时，可行性项可以覆盖 LLM 的先验；反之 LLM 可以在多个可行技能里挑最相关的。

### 迭代执行

1. 收到高层指令。
2. 计算所有候选技能的语言概率和可行性。
3. 选乘积最大的技能执行。
4. 把技能加入历史，重复 2 到 3，直到 `done` 或达到步数上限。
5. 论文的对话格式还让模型输出"我打算这样做：1. ... 2. ..."的自然语言计划，便于人理解。

## 实验和结论

### 主实验

在真实办公室厨房和模拟办公室厨房两个场景，**101 个自然语言任务**，用移动操作机器人评测。指标有两个：

- 规划成功率（plan success rate）：选出的技能序列是否合理且能完成任务。
- 执行成功率（execution success rate）：机器人实际把任务做完的比例。

| 系统 | 规划成功率 | 执行成功率 |
|---|---:|---:|
| FLAN-SayCan（2022-04 初版） | 70% | 61% |
| PaLM-SayCan（2022-08 更新） | **84%** | **74%** |

论文强调与 FLAN 版本相比错误减少约一半，并称这是第一次看到"底层语言模型变强直接带来机器人整体性能提升"。

### 消融和现象

- **不要可行性打分（No Can）**：模型经常选当前看不到/拿不到的物体，规划成功率明显下降。
- **不要语言模型（No Say，只选可行性高的技能）**：不会按任务目标排序，在长任务上很快卡住或偏离。
- **长程任务**：论文演示了 8 步、16 步的任务，例如"我把可乐洒了，帮我扔掉并拿东西清理"、"我刚运动完，帮我拿饮料和零食"；长任务上 grounding 的累积作用更明显。
- **换更强语言模型**：PaLM 替换 FLAN 后规划和执行都提升；论文做了语言模型规模消融，越大越好。
- **新技能扩展**：加个抽屉技能只需要加技能名、对应值函数和 prompt 示例，PaLM-SayCan 就能完成"把可乐和百事补进抽屉""从抽屉拿米饼"等任务。
- **思维链**：结合 chain-of-thought 提示可以处理需要推理的指令。
- **多语言**：不做专门设计，把英文指令换成中文、法语、西班牙语，规划成功率几乎不掉。
- **局限性反馈**：论文自己说 v1 只能通过当前步的价值函数得到环境反馈；如果技能失败或环境变化，需要后续工作（如 [Inner Monologue](2022-innermonologue.md)）引入闭环反馈。

## 局限

- **技能库是固定的**。SayCan 不会创造新技能，只能重排组合已有技能；技能没覆盖的操作（比如灵巧手操作）做不了。
- **LLM 打分是单步贪心**。每一步只看下一个技能的有用性，没有做完整规划或搜索；长任务上局部最优可能导致走了弯路。
- **价值函数不准会拖垮规划**。affordance 是学出来的分类/回归器，在训练分布外（新物体、新环境）可靠性下降。
- **依赖人工定义技能描述和 prompt**。换技能库或换机器人要重新写描述、重新训练值函数。
- **反馈只有当前帧**。失败之后不会自动重试或改计划，需要人工重置或后续闭环系统。
- **不可从数据中端到端改进**。整个系统是模块拼起来的，语言模型、值函数、控制各自独立，误差逐层累积。

## 影响和后续

- **RUA 的地基**：[Code as Policies](2022-code-as-policies.md) 把 SayCan 的"技能选择"扩展为"生成 Python 策略代码"；[Inner Monologue](2022-innermonologue.md) 把单步 affordance 扩展为闭环反馈；[ReKep](2024-rekep.md)、[VoxPoser](2023-voxposer.md) 继续在 LLM 规划和空间约束上做深。
- **思想遗产**：今天 VLA 的高层-低层分层（例如 [π0.5](../models/pi05.md) 生成子任务、[π0.7](../models/pi07.md) 的高层策略）、以及给 LLM 配视觉和工具调用的 agent 设计，都能看到 SayCan 的"概率相乘、可行性 grounding"的影子。
- **开源版本**：官方在 Google Research 仓库开源了模拟桌面版的 SayCan（`google-research/saycan`），附带 101 任务数据的部分映射。

## 我的分析

- **"LLM 打分 × 可执行性打分"是一个很轻但很有效的架构**。不改 LLM、不训端到端策略，只加一层值函数，就把语言规划拉回物理现实。很多后来的系统（包括机器人 agent、VLA 的工具调用）本质上还在用这个模式。
- **Say 和 Can 的区分值得记住**：LLM 强在语义先验，机器人强在可行性评估；把两者相乘比让一方单独决策更稳。这个思路也能用到今天的 VLA：用可行性/安全模型过滤 VLA 的候选动作。
- **它的上限在"技能是刚性的"**。SayCan 只组合已有的 skills，所以泛化是任务层面的，不是技能层面的。这也是从 SayCan 走向 [RT-2](2023-rt2.md) / VLA 的动机：让模型直接从数据里学新动作，而不是人去定义技能原语。
- **可解释性好**：每一步都能看到语言概率和可行性概率，出了问题能直接定位是 LLM 选错还是值函数判断错。对比端到端 VLA，这种模块化在工程调试上仍有价值。
- **复现成本**：真实系统依赖 Google 的 Everyday Robots 和内部模型，无法直接复现；但模拟桌面版开源，101 个任务和 CoRL 2022 结果读起来很清晰，适合作为理解 RUA 分层架构的第一篇。

## 相关笔记

- 专题：[RUA 概述](../topics/rua.md)、[VLA 概述](../topics/vla.md)
- 论文：[Code as Policies](2022-code-as-policies.md)、[Inner Monologue](2022-innermonologue.md)、[ProgPrompt](2022-progprompt.md)、[VoxPoser](2023-voxposer.md)、[ReKep](2024-rekep.md)、[RT-2](2023-rt2.md)
- 模型：[π0.5](../models/pi05.md)、[π0.7](../models/pi07.md)（高层子任务策略对照）
- 公司：[Physical Intelligence](../companies/physical-intelligence.md)

## 来源

- 论文：[Do As I Can, Not As I Say: Grounding Language in Robotic Affordances](https://arxiv.org/abs/2204.01691)，v1 2022-04-04，v2 2022-08-16；[HTML v2](https://arxiv.org/html/2204.01691v2)；CoRL 2022
- 项目页：[say-can.github.io](https://say-can.github.io/)
- 开源模拟环境：[google-research/saycan](https://github.com/google-research/google-research/tree/master/saycan)
- 数据：[SayCan dataset v0](https://github.com/say-can/say-can.github.io/tree/main/data)（CC BY 4.0）
