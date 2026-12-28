---
type: paper
title: "Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents"
venue: "arXiv 2026"
year: 2026
url: "https://arxiv.org/abs/2611.34778"
tags: [rua, vla, agentic-robotics, harness, vlm, policy-code, benchmark, large-scale]
created: 2026-12-25
updated: 2026-12-28
---

# X-Harness：机器人 Agent 的"策略框架"设计大研究

X-Harness 来自 Google 与 Emory、USC、UF、UChicago、UCSB、OSU、UAB、BU 的合作（Yuxiang Lai 等 14 位作者，通讯作者 Zheda Mai、Ruixi Fan），论文标题 *Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents*，2026-11-25 放到 arXiv（2611.34778，v2 2026-12-07）。

它研究的是"**agentic robotics（机器人智能体）**"的中间层：VLM 负责理解场景和推理，通过策略代码（policy code）和工具调用底层的 VLA/WAM 策略。论文的核心结论是：**同一套 VLM + VLA 模型，换一个 harness（框架）设计，成功率能相差几十分；有效的 harness 必须同时适配 VLM 和 VLA 的能力**。作者做了 470,000+ 次仿真 rollout、覆盖 8 个 benchmark、6 个 VLM、15 个 VLA/WAM checkpoint，提出参考配方 X-Harness。

- 论文：[arXiv:2611.34778](https://arxiv.org/abs/2611.34778)
- 项目页：[google-research.github.io/x-as-policies](https://google-research.github.io/x-as-policies/)
- 代码：[google-research/x-as-policies](https://github.com/google-research/x-as-policies)（Apache 2.0，读时 HEAD `b718c9d`）
- 数据：[yuxianglai117/x-as-policies](https://huggingface.co/datasets/yuxianglai117/x-as-policies)

本笔记依据论文摘要和项目页写成，我没有运行过仓库代码，也没有复现实验。

## 解决什么问题

现在做机器人有两类模型，各有所长：

| 类型 | 强项 | 短板 |
|---|---|---|
| VLM robot-use agent | 理解多样场景、任务推理、写策略代码和调工具 | 预测 3D 夹爪位姿差，即使延长推理也很难做精细操作 |
| [VLA](../topics/VLA概述.md)（π0.5、π0 等） / [WAM](../topics/WAM概述.md) | 执行快、平滑、在训练任务上精度高 | 领域偏移下失效；需要长程记忆和推理的任务做不了 |

自然想法是"VLM 做高层、VLA/WAM 做低层"，但中间怎么连（harness）一直是拍脑袋：动作接口怎么设计、让 VLM 写自由代码还是填模板、要不要让 VLM 在测试时持续参与、失败了怎么补救——每个选择都有无数种配置。作者说仅 harness 配置就有上千种，同一组模型换配置成功率会变几十分；而测试一个配置需要成千上万次 rollout，VLM API 和 GPU 成本都很高，所以之前的工作通常只从少数可选方案里挑一个。这篇论文就是系统性回答**harness 该怎么设计**。

## 方法

### 六个可组合层

X-Harness 把 harness 拆成六个正交的层，每层可独立切换和消融（项目页的交互式配置器就是按这六层组织的）：

1. **动作接口（Action interface）**：VLM 输出什么形式的动作给 VLA/WAM。有效配方是**有状态的策略代码向 VLA 发送带 2D 标记的子目标（2D-marked sub-goals）**，而不是让 VLM 直接预测 3D 夹爪位姿。
2. **代码形式（Code form）**：自由 Python 或 5 种结构化模板（行为树 BT、协程 coroutines、规则 rules、PDDL、[ReKep](2024-rekep.md) 约束）。论文发现**自由 Python 比模板高 3.0–5.9 个百分点**（"template tax"），论文推荐的默认是自由形式。
3. **进化（Evolution）**：在训练种子上做 4–8 轮**门控**（gated）的程序进化，最多允许 2 次回归；不碰测试种子。
4. **运行时（Runtime）**：分三档：
   - **Offline**：冻结策略代码（`FROZEN.json`），16.7–25 Hz 控制，测试时 0 次 VLM 调用；
   - **Semi-online**：默认保持原生控制频率；当 9 个 watchdog 触发条件之一满足（力、打滑、停滞等）时唤醒 VLM 做多轮救援，最多 24 个 rescue turn；
   - **Full-online**：每一步都调用 VLM，0.5–10 Hz，是延迟可接受时的性能上界。
5. **感知与 3D 工具**：用 `@register_tool` 装饰纯 Python 几何函数，自动暴露给 VLM 提示；VLM 可以写代码调用这些工具获取 3D 信息，补上"VLM 自己 3D 位姿差"的短板。
6. **底层策略（Base VLA policies）**：可以是 Python 函数、HTTP `/act` 端点，或 OpenPI WebSocket 服务（例如 π0.5 服务）。

### 评测基础设施

- **自定义模拟器模板**：复制 4 个模板文件即可接入 MuJoCo、SAPIEN、Isaac 环境，并带 `SplitGuard`。
- **SplitGuard 与 FROZEN.json**：训练种子 `1000..1009` 和测试种子 `0..19` 严格分离；进化阶段拒绝测试种子；`--allow-test` 会写审计记录，冻结清单带 SHA-256。
- **ProgramHost**：静态 AST 规则检查 + 单步截止时间，把 `ProgramError` 和 `InfrastructureError` 分开，故障隔离。
- **离线验证**：HuggingFace 上 1.45M episode 可以校验 checksum，并在 CPU 上复现 Table 2 的格子。

### 论文的总体发现

从摘要和项目页看，七个受控研究的结论可以概括为：

- **harness 要同时适配 VLM 和 VLA/WAM 的能力**：以为"把所有决策交给 VLM"或"完全冻结 VLM"都各有效率和能力的取舍。
- **VLM 写的策略代码需要特定结构**：自由 Python + 调用几何/感知工具 + 2D 标记子目标比让 VLM 直接吐 3D 位姿有效。
- **VLA 需要工具和策略代码的帮助**：在长程记忆、推理、领域偏移任务上，用策略代码补充 VLA 的能力，而不是替换 VLA。
- **测试时何时让 VLM 参与有讲究**：Semi-online 的 watchdog 救援在原生频率和 VLM 推理之间折中；Full-online 是性能上界但慢。

## 实验和结果

### 规模

- **470,000+** 次仿真 rollout，**4,000+** 个测试设置，**267** 个任务，**8** 个 benchmark，**6** 个 VLM，**15** 个 VLA/WAM checkpoint。
- **55,000+** 次任务运行，**28,000+ H100 GPU 小时**，**42B+ VLM token**，**$120K+** VLM API 费用。

Benchmark：RoboMME、LIBERO-PRO、LIBERO Std、RoboTwin 2.0、RoboCasa Fixed / Mobile、RoboDojo（pi0.5 与 DM0.5）、VLABench、SimplerEnv、ManiSkill3。VLM 分为 Flash / Sonnet / Opus 三档（\+\- 见项目页表格），底层策略有 π0.5、π0、MME-VLA、DM0.5，以及 ManiSkill3 无底层策略、只用 3D 原语的设置。

### 单 VLM 离线配方（Opus）的结果

base policy 重跑 vs X-Harness 的成功率（括号内为提升）：

| Benchmark（任务数） | Base VLA | Base 重跑 | X-Harness（Opus） | 提升 |
|---|---|---:|---:|---:|
| RoboMME（16） | MME-VLA | 50.0 | **89.7** | +39.7 |
| LIBERO-PRO（40×4） | π0.5 | 58.6 | **95.4** | +36.8 |
| LIBERO Std（40） | π0.5 | 97.2 | 96.1 | −1.1 |
| RoboTwin 2.0（50） | π0.5 | 76.6 | **88.6** | +12.0 |
| RoboCasa Fixed（37） | π0.5 | 29.1 | **37.6** | +8.5 |
| RoboCasa Mobile（13） | π0.5 | 6.2 | **28.8** | +22.7 |
| RoboDojo · π0.5（42） | π0.5 | 9.6 | **28.1** | +18.5 |
| RoboDojo · DM0.5（42） | DM0.5 | 19.6 | **31.1** | +11.4 |
| VLABench（49） | π0.5 | 25.5 | **68.3** | +42.8 |
| SimplerEnv（6） | π0 | 57.5 | **82.5** | +25.0 |
| ManiSkill3（14） | 无（3D 原语） | — | **89.3** | — |

论文摘要说 X-Harness "不更新任何权重，在记忆、推理和域偏移上把 base policy 最高抬升 +42.8 个点"。

项目页还列出三 VLM 池（pool）的结果和 Semi-online 的救援增益：LIBERO-PRO 58.6 → 95.4、RoboMME 50.0 → 89.7、RoboCasa pool 65.6 → 77.3（Semi-online +11.7 pp）。

### 结果怎么读

- **提升集中在 base policy 弱的能力上**：长程记忆（RoboMME）、推理（VLABench）、域偏移（LIBERO-PRO）、移动操作（RoboCasa Mobile）提升最大，而本来就很高的 LIBERO Std 基本不变（−1.1，可以看成持平）。
- **不同 VLM 能力有差异**：同一 benchmark 上 Flash / Sonnet / Opus 三档差异很大（例如 VLABench：36.3 / 52.1 / 68.3），说明上层 VLM 的推理能力仍是瓶颈；但即使 Flash 在弱 base 上也涨很多（SimplerEnv 57.5 → 83.3）。
- **模板有代价**：结构化模板（BT/规则/PDDL 等）比自由 Python 低 3.0–5.9 个点，作者称之为 template tax；和 [ProgPrompt](../papers/2022-progprompt.md) 时代"程序化提示更好"的结论形成一个有意思的对照——VLM 代码能力变强后，自由形式反而更优。
- **Semi-online 是性价比点**：只在故障触发时调 VLM，保持原生 16.7–25 Hz 控制频率，同时拿到救援收益；Full-online 0.5–10 Hz 太慢，Offline 又不会恢复。

## 局限

论文自己承认和从设计能看到的：

- **只在仿真评测**。8 个 benchmark 都是模拟环境（虽然包括 RoboCasa、RoboTwin、VLABench 等强随机和长程任务），没有真机实验；sim-to-real 的感知噪声、延迟、接触差异没测。
- **API 成本高**。实验花掉 $120K+ 的 VLM API 费用；Semi-online 虽然省调用次数，但部署时仍需要 VLM API 或本地 VLM，延迟与成本是现实约束。
- **依赖 VLM 的代码生成质量**。VLM 写的自由 Python 策略代码可能出错、死循环或超时；虽然 ProgramHost 有 AST 规则和超时保护，但程序错误仍是失败来源（论文只给了总体结论，失败分解在正文）。
- **进化阶段需要训练种子和回滚**。4–8 轮门控进化、每轮要 rollout，测试新机器人/新任务前要准备训练种子，仍然有工程成本（虽然比训练 VLA 便宜得多）。
- **实验对象是现有模型**。6 个 VLM、15 个 VLA/WAM checkpoint 的具体选择会限制结论的泛化；未来更强 VLM 或不同架构 VLA 可能改变最优 harness。
- **底层策略需要作为服务接入**。π0.5/OpenPI WebSocket、HTTP `/act` 等接口要求有模型部署能力，没有现成 VLA 时只能走 ManiSkill3 的纯原语模式。
- **Harness 本身不是通用智能**。它在 base policy 能力边界内做组合、救援和记忆，不改变底层策略的技能上限；VLA 完全不会的任务仍然做不了。

## 我的分析

- **这篇论文把 RUA 和 VLA 的关系讲清楚了**：以前 RUA 和 VLA 被当成两条竞争路线——[SayCan](../papers/2022-saycan.md)/[Code as Policies](../papers/2022-code-as-policies.md)/[VoxPoser](../papers/2023-voxposer.md) 靠 LLM 规划，[RT-2](../papers/2023-rt2.md)/π0.5 靠端到端学习。X-Harness 的立场是：**VLM 是"大脑"，VLA 是"小脑"，中间需要一个设计良好的 harness**，而且这个 harness 可以用系统实验找到好配方。它和 [π0.5](../models/pi05.md) 的分层推理、[π0.7](../models/pi07.md) 的高层子任务策略是同一个大方向的两种实现：一个把分层放进模型，一个把分层放在外部框架。
- **"harness 设计能值几十分"是很有冲击力的结论**。同一组模型换 harness 从 25.5 到 68.3（VLABench），说明现在报 VLA 单独成功率并不能反映实际系统能力；评估 agentic robotics 时应该把 harness 当作系统的一部分一起报。
- **"自由 Python 比结构化模板好"值得注意**。ProgPrompt（2022）和 CaP（2022）时代强调把动作空间结构化；2026 年的 VLM 代码能力强了，给模板反而限制表达、还引入模板实现错误（−3 到 −5.9 点）。这提示：**接口约束要随着模型能力调整**，而不是越严格越好。
- **细粒度工程细节很多**：2D 标记子目标给 VLA 而不是 3D 夹爪位姿（避开 VLM 的 3D 弱点）；watchdog 触发式半在线（保住控制频率）；SplitGuard 防测试污染；ProgramHost 分离程序错误和基础设施错误；FROZEN.json 可审计。这些都是部署机器人 agent 时会遇到的实际问题。
- **和 [UMI](../datasets/umi.md) 等数据/硬件工作对比**：这篇不贡献数据或硬件，贡献的是"如何组织现有模型"的系统知识和开源框架；对没有能力训 VLA 的团队，用 API VLM + 现有开源 VLA 接 X-Harness 可能是一个低成本提升方案。
- **复现**：开源 Apache 2.0，`pip install` 零 GPU 可跑 CPU 测试，有 mock benchmark 和浏览器回放；完整复现需要 VLM API（或本地 vLLM/SGLang/Ollama）和 VLA 服务；HF 上数据可以离线核对表格。适合直接上手试。

## 相关笔记

- 专题：[RUA 概述](../topics/RUA概述.md)、[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)
- 论文：[Code as Policies](2022-code-as-policies.md)、[ReKep](2024-rekep.md)、[ProgPrompt](2022-progprompt.md)、[SayCan](2022-saycan.md)、[RT-2](2023-rt2.md)
- 模型：[π0.5](../models/pi05.md)、[π0](../models/pi0.md)、[π0.7](../models/pi07.md)
- 评测：[LIBERO-Plus](../datasets/libero-plus.md)、[RoboTwin 2.0](../datasets/robotwin-2.md)、[RoboCasa](../datasets/robocasa.md)
- 代码：[OpenPI](../code/openpi.md)

## 来源

- 论文：[Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents](https://arxiv.org/abs/2611.34778)，v1 2026-11-25，v2 2026-12-07；[HTML v2](https://arxiv.org/html/2611.34778v2)
- 项目页：[google-research.github.io/x-as-policies](https://google-research.github.io/x-as-policies/)（含 Table 2、六层配置器、runtime tier 说明）
- 代码：[google-research/x-as-policies](https://github.com/google-research/x-as-policies)，HEAD `b718c9d`，Apache 2.0
- 数据：[yuxianglai117/x-as-policies](https://huggingface.co/datasets/yuxianglai117/x-as-policies)（1.45M episodes）
