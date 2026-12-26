---
type: dataset
title: "ROBOWILD: Can Frontier Models Generalize to Robot Use in the Wild?"
venue: "XLANG Lab 技术报告/项目页 2026"
year: 2026
url: "https://robowild.xlang.ai/"
tags: [benchmark, rua, robowild, xlang, isaac-sim, long-horizon, articulated, cross-embodiment, safety]
created: 2026-12-26
updated: 2026-12-26
---

# RoboWild：在密集、功能化的“野外”场景里考通用模型的机器人使用

RoboWild 由 **香港大学 XLANG Lab**（OSWorld / OSWorld 2.0 的团队）推出：Yimo Cai、Delin Chen、Junhao Chen、Kaiqian Cui、Zicheng Gong、Zhewei Kang、Yitao Liu、Jiamin Song、Haoyuan Wu、Weiming Wu 等。论文/技术报告标题 *ROBOWILD: Can Frontier Models Generalize to Robot Use in the Wild?*，2026-11 底至 12 月初公开（新智元 2026-12-02 报道）。

它针对的是 RUA 评测的“太简单”问题：RoboDojo 等桌面基准工作空间小、交互单一、任务分布窄，前沿模型很容易拿到高分；真实环境的物体更密集、场景类型更多、物体带有可操作的部件和联动关系，长程任务还要求按顺序完成多个子目标。RoboWild 在 Isaac Sim/Isaac Lab 里搭建 **38 个完整布置场景、4,480 个物体实例、341 个任务—本体组合**，结果最强模型（Claude Fable 5.2）在 ReAct 设置下也只有 **13.28%** 整体成功率。

- 项目主页：[robowild.xlang.ai](https://robowild.xlang.ai/)
- 论文 PDF：[RoboWild.pdf](https://huggingface.co/datasets/xlangai/RoboWild/blob/main/RoboWild.pdf)
- 代码：[github.com/xlang-ai/RoboWild](https://github.com/xlang-ai/RoboWild)
- 场景/资产：[huggingface.co/datasets/xlangai/RoboWild](https://huggingface.co/datasets/xlangai/RoboWild)（OpenUSD 场景、物体、机器人模型、材质；第三方称 Apache-2.0、体积约 9.69 GB / 18.5 GB 两说，未核实）

本笔记依据项目页摘要、官方论文摘要/实验总结（HyperAI 整理）和媒体报道写成；**我没有下载资产或运行评测。部分百分比来自二手报道并已标注。**

## 概况

| 项目 | 内容 |
|---|---|
| 规模 | **341 个任务**，来自 239 个唯一任务设置；127 个短设置 + 112 个长设置（按操作难度调整后的子目标数划分）；**38 个**布置完整的场景，覆盖 **23 类**房间/工作区；**4,480 个**物体实例；平均密度 **3.60 个/平方米**；60 多种交互行为 |
| 机器人本体 | **4 种**：Dexmate Vega-1（全部 239 个设置）、Mobile ALOHA、Franka Mobile、Unitree G1 人形（各 34 个共享设置）；每个“设置×本体”算一个任务，239 + 34×3 = 341；共享设置下场景、指令、目标不变，仅调整初始机器人位姿 |
| 场景/物体 | 家庭、厨房、洗衣房、儿童活动室、维修车间、实验室、商店等；物体包括刚体、关节体（门、抽屉、旋钮、台钳、空气炸锅）、可变形体、颗粒/液体；把手、按钮、抽屉、旋转部件建模为可操作部件；物理无法覆盖的功能用脚本化行为（关节运动、接触、相对位姿、时间驱动）实现 |
| 仿真平台 | **Isaac Sim** 搭建、**Isaac Lab** 验证；资产为 OpenUSD；运动规划使用 cuRobo（ReAct harness 的 `move_robot` 工具） |
| 采集方式 | 评测基准，**不是训练语料**；任务规格为“自然语言指令 + 初始场景配置 + 完成条件”；任务经过清晰度审查、初始配置稳定性测试，并由人类遥操作或带运动规划的 agent 完整成功执行以验证可行性 |
| 许可证 | 据第三方称 Hugging Face 数据集 Apache-2.0；代码和资产的具体许可请以 GitHub/HF 仓库为准 |

### 任务示例

把信/邮件叠进抽屉、把雨伞挂到指定挂钩、把眼镜折好放到盘子上、打开上锁的门、把牛排放进空气炸锅并关抽屉、把温度旋到 180°C、先展开工具箱的联动层架再取工具、把鸡蛋放进蛋盒、在便利店密集货架/冷柜中找指定商品等。

### 能力需求分布（官方统计）

| 需求 | 占设置比例 |
|---|---|
| 视觉消歧（相似物体中认准目标） | 58.6% |
| 视觉推理 | 14.6% |
| OCR / 读取文字 | 13.4% |
| 关节体或材料交互 | 53.6% |
| 精细操作 | 48.5% |
| 导航（穿行/移动底盘） | 28.5% |
| 双臂协同 | 21.3% |
| 物理工具使用 | 12.6% |
| 同时需要 ≥2 类技能（共 8 类） | 61.9% |
| 多个里程碑 / 顺序依赖 | 85.4% / 65.7% |

## 评测协议

### 可执行评测器

- 每个任务由**可执行评测器**打分：读取物体位姿、关节位置、接触、几何区域、粒子占据以及功能物件的脚本状态；可检查最终状态，也可结合执行历史检查动作顺序、次数、时长或不变量。
- 评测器由编码智能体根据公开任务规格生成，再由独立验证器对照“人类标注的成功/失败/边界样例”检查；依赖事件历史的评测器还要在实时执行中验证。
- 指标：**加权任务成功率**（weighted task success，整体成功率），主榜使用 ReAct 循环、每个模型取最高 thinking 设置。

### 两种 harness（可配置）

| Harness | 工作方式 |
|---|---|
| **ReAct 循环** | 每轮给模型任务指令、机器人使用说明、RGB 相机画面（头部 + 双腕等多视角，媒体口径为三路）、机器人状态和工具 schema；每轮最多一个工具调用（如 `move_robot` 通过 cuRobo 规划并执行，或 `done` 结束）；动作执行时仿真推进，模型推理时仿真暂停 |
| **Coding agent harness** | 模型在沙箱工作区里运行：有任务说明、文档和带机器人 SDK 的 Python 环境；运动规划和执行作为分开的操作暴露，模型可以检查轨迹、计算关节目标、在下次移动前改代码；脚本里每次机器人调用都计入任务预算 |

### 主要结果（ReAct，每模型最高 thinking）

| 排名 | 模型 | 整体加权成功率 |
|---|---|---|
| 1 | Claude Fable 5.2 | **13.28%** |
| 2 | GPT-6 Astra | 11.61% |
| 3 | Gemini 4 Carbon | 10.6% |
| 4 | Claude Opus 5.5 | 6.5% |
| 5 | GPT-6.1 Sol | 4.6% |

> **榜单是动态的**：2026-12-08 的潮新闻文章称七个受测模型里 GPT-6.2 Astra 以 18.6% 居首、Claude Fable 5.2 以 13.3% 第二（可能是新模型加入后的更新）。引用时注明日期和 harness。

其他发现：

- **token 与时间开销差异巨大**：各模型平均机器人工具调用数接近（约 124–134 次），但输出 token 相差最高约 20 倍——最省的平均约 11.1 万输出 token/任务，其他模型约 63.4 万、226 万。Fable 5.2、Opus 5.5、Carbon 的输出 token 是 6.1 Sol 和 6 Astra 的数倍。
- **没有饱和**：成功率随工具调用次数持续上升，没有在评测预算内饱和；论文报告模型不会在最初几十次调用内饱和。
- **harness 消融**（Dexmate 任务上）：Claude Code harness 相比 ReAct **成功率约翻倍**；**加深度**在两种 harness 下都带来小幅提升并降低输出 token/成本；Claude Code 输入 token 很高但缓存命中率接近 100%；“Claude Code + 深度”是四种配置中最好的。
- **失败模式**：抓取失败最常见，其次是运动/执行失败；目标/目标选择错误相对较少。第三方解读给出的细分：失败运行中抓取失败 42.6%、动作/执行错误 28.7%、功能性操作失败 16.0%、目标错误 6.9%；另称 **87% 的运行至少碰动一件无关物体**（二手，未核实）。
- **人形本体最难**：论文称 VLM 在 Unitree G1 人形本体上表现明显更差。
- **与 RoboDojo 的差距**：同一个 Claude Fable 5.2 在 RoboDojo Sim 上被报 64.9%，在 RoboWild 只有 13.3%；Claude Opus 5.5 在 RoboDojo 50%（100 次调用口径）vs RoboWild 4.81%（据 ExplainX 转述）。论文/媒体据此强调 RoboDojo 与 RoboWild 之间的难度差，但**两者任务、harness、评分都不同，不是同一张考卷**。

## 已知问题

- **绝对成功率仍很低**：最强模型 13.28%，说明长程、物理执行、工具使用、双臂协同还是瓶颈；不能把“能完成任务”当成已经解决。
- **跨本体对比不均衡**：239 个主设置全部只在 Dexmate Vega-1 上；Mobile ALOHA、Franka Mobile、Unitree G1 只有 34 个共享设置，不同本体间比较的样本差异大，人形结论也受这 34 个设置限制。
- **全是仿真**：RoboWild 的 “in the wild” 是仿真里的密集家/店/车间场景，不是真机；物理保真度、接触、传感器噪声和 sim-to-real 仍需另行验证。
- **自动评测器的有效性**：虽然评测器由编码智能体生成并经人类标注样例验证，但长程任务的完成条件、顺序约束、边界样例仍可能有争议；引用具体失败归因时要看原文。
- **harness 与 token 成本影响可比性**：ReAct 与 coding agent 的成功率可差约一倍；是否给深度、是否给任务分数/特权信息、调用预算和 thinking 设置都会改变结果。
- **前沿闭源模型为主**：只测了五个前沿模型；开源模型、经过后训练的 RUA（如 [Fast-RUA](../papers/2026-fast-rua.md)）是否在 RoboWild 上有竞争力，仍需后续测试。
- **资源门槛**：OpenUSD 场景 + Isaac Lab 依赖较重；资产大小有 9.69 GB 与 18.5 GB 两种说法；本地跑需要相应 GPU/显存和版本匹配。

## 怎么使用

1. **看项目页与论文**：[robowild.xlang.ai](https://robowild.xlang.ai/)、[RoboWild.pdf](https://huggingface.co/datasets/xlangai/RoboWild/blob/main/RoboWild.pdf)。
2. **下载场景资产**：Hugging Face `xlangai/RoboWild`；解压后目录包括 `scenes/scene01…scene38`（USD 场景、YAML 配置、行为脚本）、`objects/`、`robots/`（Dexmate Vega-1、Mobile ALOHA、Franka Mobile、Unitree G1）、`materials/`、`utils/`。
3. **在 Isaac Lab 中加载**：按仓库 README/CI 配置 Isaac Sim / Isaac Lab 环境；任务由自然语言指令、初始配置、完成条件定义，评测器读状态和事件历史。
4. **选 harness**：ReAct（一次一个工具调用，基于 cuRobo）或 coding agent（沙箱 Python + 机器人 SDK，可检查轨迹、改代码；每次机器人调用计入预算）。报告结果时注明 harness、是否深度、思考强度、调用预算和 token 消耗。
5. **报结果**：同时报整体加权成功率和子维度（抓取、双臂、工具、导航、人形等），并说明模型版本和日期；不要在未复现时直接与 RoboDojo/VLA 主榜横比。

> 本页没有实际下载或运行 RoboWild；使用方法以项目页、论文和仓库 README 为准。

## 相关笔记

- RUA 论文：[OpenRUA](../papers/2026-openrua.md)、[uni-robot-agent](../papers/2026-uni-robot-agent.md)、[Fast-RUA](../papers/2026-fast-rua.md)、[PEAR](../papers/2026-pear.md)、[X-Harness](../papers/2026-x-harness.md)
- 专题：[RUA 概述](../topics/rua.md)、[VLA 概述](../topics/vla.md)、[评测](../topics/eval.md)、[人形机器人](../topics/humanoid.md)
- 其他基准：[RoboDojo](robodojo.md)、[WorldArena](worldarena.md)、[LIBERO](libero.md)、[RoboCasa](robocasa.md)、[RoboTwin 2.0](robotwin-2.md)、[RoboArena](roboarena.md)
- 代码/仿真：[Isaac Lab](../code/isaac-lab.md)

## 来源

- 项目主页：[robowild.xlang.ai](https://robowild.xlang.ai/)
- 论文：[ROBOWILD: Can Frontier Models Generalize to Robot Use in the Wild?](https://huggingface.co/datasets/xlangai/RoboWild/blob/main/RoboWild.pdf)（PDF 托管在 Hugging Face 数据集）
- 代码：[github.com/xlang-ai/RoboWild](https://github.com/xlang-ai/RoboWild)
- 数据/资产：[huggingface.co/datasets/xlangai/RoboWild](https://huggingface.co/datasets/xlangai/RoboWild)
- 官方摘要与实验整理：[HyperAI: ROBOWILD](https://hyper.ai/en/papers/RoboWild)（中文版：[hyper.ai/cn/papers/RoboWild](https://hyper.ai/cn/papers/RoboWild)）
- 媒体解读：
  - 新智元：[前沿模型的 Robot-Use，成功率仅 13%！离真正可用还有多远？](https://hub.baai.ac.cn/view/60263)，2026-12-02
  - ExplainX：[RoboWild: Fable 5.2 Leads at 13.3% (Sim vs Wild Gap)](https://explainx.ai/blog/robowild-fable-5-2-13-percent-xlang-robot-benchmark-november-2026)，2026-11-21
  - 潮新闻/今日头条：[AI 大模型公司，为什么批量盯上机器人？](http://m.toutiao.com/group/7717104497079648819/)（2026-12-08；提到 GPT-6.2 Astra 18.6%）
  - 脉脉/二手汇总：失败模式比例、87% 碰动无关物体等（2026-11-23；仅作线索）
