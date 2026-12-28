---
type: paper
title: "ProgPrompt: Generating Situated Robot Task Plans using Large Language Models"
venue: "ICRA 2023"
year: 2022
url: "https://arxiv.org/abs/2209.11302"
tags: [rua, llm, task-planning, programmatic-prompt, virtualhome]
created: 2026-12-25
updated: 2026-12-28
---

# ProgPrompt：用程序化提示让 LLM 生成可执行任务计划

ProgPrompt 是 Ishika Singh、Valts Blukis、Ankit Garg、Danfei Xu、Neelima Garg 等人的工作（来自 Utah、USC、NVIDIA、Google 等），2022-09-22 放到 arXiv（2209.11302，v1），发表在 ICRA 2023。项目页：[progprompt.github.io](https://progprompt.github.io/)。

核心主张：**把"环境中的对象"和"机器人可用的动作"写成 Python 风格的规格说明，再给 LLM 几个可执行的示例程序，让它生成可执行的任务计划函数**。它和 [Code as Policies](2022-code-as-policies.md) 是同期独立工作，区别是 ProgPrompt 侧重**离散任务规划**（动作以对象为参数），CaP 侧重**几何推理和连续控制**。

本笔记依据论文摘要、项目页 FAQ 和公开代码写成，我没有跑过实验。

## 解决什么问题

用 LLM 做机器人任务规划，已有两类做法都有明显缺点：

- **打分式（如 [SayCan](2022-saycan.md)）**：需要枚举所有候选下一步动作，让 LLM 打分；候选集大时成本高，而且候选是人工列出的。
- **自由文本生成**：LLM 直接写出"走过去、拿起、放下"，可能包含机器人没有的动作、不存在的物体、错误顺序，或者不符合场景状态（比如杯子已经在桌上还去拿）。

ProgPrompt 的观察是：LLM 在大量 Python 代码上做过预训练，对**变量、函数调用、列表、`if`、注释**很熟。如果把环境状态和可用动作表示成 Python 变量和函数签名，LLM 生成的就是有结构、可解析、可执行的程序，而不是自由文本。

## 方法

### 程序化提示（programmatic prompt）

提示由四部分组成：

```python
# 1. 导入与对象规格（带当前状态）
objects = [
  # name, initial state
  "coffeepot": "on the counter",
  "cupcake": "on the counter",
  "fridge": "closed",
  "coffee table": "...",
]

# 2. 机器人可用动作规格（函数名 + 参数 + 自然语言说明 + 前置条件）
action_list = [
  # name, signature, description, preconditions, effects
  "walk <object>",
  "grab <object>",
  "put <object> <location>",
  "open <object>",
  "close <object>",
  "switch_on <object>",
  "switch_off <object>",
  ...
]

# 3. 示例任务程序
def task_plan():
    # put salmon in the fridge
    walk("salmon")
    grab("salmon")
    walk("fridge")
    open("fridge")
    put("salmon", "fridge")
    close("fridge")
    return

# 4. 新任务指令
# bring coffeepot and cupcake to the coffee table
```

- 对象和动作都带**自然语言语义描述**，LLM 靠常识理解 `salmon` 要放冰箱、`cupcake` 放茶几。
- 动作签名告诉 LLM 每个动作需要什么参数、有哪些前置条件；「前置条件」防止它生成 `grab` 还没走到物体就执行之类的非法计划。
- 提示里还包含当前场景状态（哪些物体在哪里、抽屉/冰箱是开是关），让计划适配具体环境。

### 生成与执行

1. 启动时准备环境状态、动作列表和 few-shot 示例程序，拼成提示。
2. 给新任务指令，让 LLM 生成 `task_plan()` 的 Python 代码。
3. 解析代码，按顺序调用动作 API；真实机器人上先用简单脚本把 `walk/grab/put` 映射到桌面机械臂的抓放原语。
4. **断言检查（assertion / precondition checking）**：执行每个动作前检查当前环境状态是否满足前置条件；如果状态过期或动作失败，把最新的状态反馈写成代码断言/注释再询问 LLM 重新规划。

### 消融结论

论文做了提示结构和生成约束的消融实验，作者在项目页给出的建议包括：

- 对象和动作规格、示例程序、状态描述都有用；去掉哪一部分都会掉点。
- **前置条件检查**能显著减少非法动作和顺序错误，提升执行成功率。
- Python 风格的提示比自然语言提示更稳定；LLM 能利用 Python 语法理解参数和调用关系。
- 用 GPT-3（当时 `text-davinci-002`）和更早的 `text-davinci` 对比，更强的模型效果更好。

## 实验

### 虚拟家庭环境 VirtualHome

- 任务：12 个居家任务，如 "bring coffeepot and cupcake to the coffee table""sort fruits in the plate and bottle in the box""put salmon in the fridge""throw away apple""make toast""wash the plate""watch tv"等。
- 对比基线：自由文本规划加 GPT-2 执行器（LangPlan）、早期 LLM 规划方法等。
- 结果：论文报告 ProgPrompt 在 VirtualHome 任务上达到当时 SOTA 的成功率，高于自由文本规划基线；逐任务结果在论文表格和项目页有视频。状态检查（assertion）对 VirtualHome 成功率的贡献在消融里单独列出。

### 真实机械臂

- 在桌面机械臂上演示了抓放和简单家务任务（如把物体放到指定位置）；真实实验比虚拟实验简单，项目页 FAQ 说真实机器人部分主要是**方法可行性的演示**，深入分析主要在 VirtualHome 做。
- 物理机器人上动作 API 只包含少数抓放原语，没有传感器反馈时前置条件检查退化为基于状态的规则检查。

## 局限

论文 FAQ 和作者自己列出的：

- **需要离散化动作空间并形式化环境**。对象要有名字和状态，动作要有签名、参数和前置条件；开放世界的物体/动作不是自然就能列出来的。
- **开环生成 + 常识前置条件检查**。计划一旦生成，执行阶段只在检查失败时重规划；没有连续的闭环视觉反馈，也没考虑接触动力学。
- **只处理语义状态**。不知道物体的精确位置和姿态、抓取点、力，不做连续控制。
- **与感知和本体状态的信息交换有限**。LLM API 只能文本输入，视觉、触觉、力、温度等信息需要先转成符号状态，接口带宽很窄。
- **不处理同一物体的多个实例**。两个同名杯子无法区分（FAQ 提到后续工作可以用 `book_1`、`book_2` 编号解决）。
- **依赖 LLM 代码生成正确性**。语法错误、死循环（FAQ 说 GPT-3 时代没遇到重复动作导致的死循环）、调用不存在的动作都需要额外检查。
- **长时任务上下文有限**。状态描述、对象列表、示例程序都会占 token，环境变大时提示会变长。

## 和同期工作的关系

- **与 [Code as Policies](2022-code-as-policies.md)**：项目页 FAQ 说两者总体思路相似。区别：CaP 的动作 API 参数是机械臂位姿、速度等，还调用感知 API 获取物体位置来做几何计算；ProgPrompt 的动作 API 参数是对象和位置名字，通过前置条件检查和环境状态反馈保证可执行性。可以理解为：CaP 偏"几何 + 控制"，ProgPrompt 偏"任务 + 状态"。
- **与 [SayCan](2022-saycan.md)**：SayCan 需要枚举候选并打分，ProgPrompt 直接生成代码序列，不用枚举。
- **与 [Inner Monologue](2022-innermonologue.md)**：ProgPrompt 也是闭环的雏形——通过前置条件失败和状态更新触发重规划；但它不像 Inner Monologue 那样把成功检测、VQA 的自然语言反馈系统地写回 prompt。

## 我的分析

- **最实用的贡献是"把 API 规格和前置条件写进提示"**。今天写 LLM agent 或 VLA 工具调用时，这已经是标配：列出工具签名、参数、前置条件、示例，LLM 生成的调用才可靠。ProgPrompt 是这一做法的早期系统化版本。
- **Python 提示的优势**：LLM 在代码上预训练过，变量引用、函数调用、缩进和注释都是它熟悉的结构；论文的消融也说明程序化提示比自然语言列表更稳。代价是需要把环境符号化。
- **局限本质是"符号 grounding 的瓶颈"**：ProgPrompt 需要感知系统把世界翻译成名字和状态，这一步一出错，计划就错。后来的 VLA 直接学图像到动作，绕过符号化；但代价是失去显式的状态和可验证的前置条件。两条路至今仍是互补的：LLM 做长程任务规划 + 低层策略做连续控制。
- **写笔记时值得注意**：它的代码只有几十行，提示结构清楚，是理解"LLM 规划程序化"最便宜的一篇；VirtualHome 的评测也是可复现的。
- **今天看不够的地方**：没有多模态输入、没有连续控制、没有真实世界的规模验证。适合当作 RUA 发展史里"从自由文本到程序化提示"的一步，而不是直接拿来用的系统。

## 相关笔记

- 专题：[RUA 概述](../topics/RUA概述.md)、[VLA 概述](../topics/VLA概述.md)
- 论文：[SayCan](2022-saycan.md)、[Code as Policies](2022-code-as-policies.md)、[Inner Monologue](2022-innermonologue.md)、[VoxPoser](2023-voxposer.md)、[ReKep](2024-rekep.md)

## 来源

- 论文：[ProgPrompt: Generating Situated Robot Task Plans using Large Language Models](https://arxiv.org/abs/2209.11302)，2022-09-22；[HTML v1](https://arxiv.org/html/2209.11302v1)；ICRA 2023
- 项目页：[progprompt.github.io](https://progprompt.github.io/)（含完整提示、生成示例和代码链接）
