---
type: model
title: "Kairos: A Regret-Aware Native World-Action Model Stack for Physical AI"
venue: "arXiv 2026"
year: 2026
url: "https://arxiv.org/abs/2606.16533"
tags: [wam, world-model, regret, hybrid-linear-attention, diffusion-transformer, action-dit, technical-report]
created: 2026-12-25
updated: 2026-12-25
---

# Kairos：Regret-Aware 的原生世界-动作模型栈

Kairos 是 DAXIAO Robotics（大晓机器人）等团队 2026-06-15 发布的技术报告（arXiv:2606.16533，v3 2026-07-03），作者为 Kairos Team，包含 Fei Wang、Shan You、Qiming Zhang、Tao Huang、Dacheng Tao、Xiaogang Wang 等（香港中文大学、大晓机器人等背景）。

它的立场很鲜明：**物理世界模型不应该以生成全部未来像素为目标，而应该学习并维护"对具身控制足够的信息"**——物体状态、空间关系、接触条件、任务进度、动作后果、失败边界、部署不确定性。围绕这个"控制充分状态（control-sufficient state）"的概念，Kairos 给出了一个从数据课程、统一架构、混合线性时序注意力到部署感知系统协同设计的全栈方案，并用"regret（遗憾）"作为评价世界模型内部状态价值的理论语言。

- 论文：[Kairos: A Regret-Aware Native World-Action Model Stack for Physical AI](https://arxiv.org/abs/2606.16533)
- 代码：[DAXIAORobotics/kairos](https://github.com/DAXIAORobotics/kairos)（读时 HEAD `a5ad87e`）

本笔记依据论文 HTML v3 的前三章、实验章节开头和欢迎信息写成，我没有运行代码；论文长表格里的具体分数没有逐项抄录。

## 核心概念：Regret 与 Control-Sufficient State

论文首先对当前世界模型做了四条分类：

1. **生成式世界模型**：像素级视频生成（如 NVIDIA Cosmos）；
2. **表示式世界模型**：latent 预测和抽象推理（Meta JEPA 家族、DINO-world）；
3. **交互式世界模型**：持久可交互环境（World Labs Marble、DeepMind Genie 3、Dreamer 4 等）；
4. **统一理解-生成-预测的世界-动作模型**：Cosmos 3、MotuBrain、Kairos 自己。

作者认为第四类最适合 Physical AI，但也提出一个反向观点：**不要做全模拟器**。机器人抓杯子不需要预测桌面纹理的每个像素，只需要保留控制需要的信息。形式化地：

- 给定历史 `H_t`、目标 `g`、候选未来动作序列 `a_{t:t+H-1}`，定义期望物理代价 `J_H(a | H_t, g)`（失败、碰撞、不安全接触、恢复成本等）。
- 压缩状态 `Z_t = f(H_t)` 的 **representation-induced regret**：`Reg_H(f; g) = inf_{π_Z} E[J_H(π_Z(Z_t,g)|H_t,g)] − inf_{π_H} E[J_H(π_H(H_t,g)|H_t,g)]`。
- 好的世界模型应该让这个 regret 小：在相同状态/计算/延迟/内存预算下，保留能降低未来物理代价的信息。

从 regret 原则引出五条要求：

- **control-relevant information compression**：信息价值 = 每单位状态/计算/延迟/风险下能减少的 regret；
- **counterfactual closure**：不光预测"接下来会发生什么"，还要能比较"如果我现在做不同动作会怎样"；
- **interventional generalization**：机器人部署是干预分布，不能只学观察-动作相关，要学动作-结果因果；
- **multi-timescale state maintenance**：毫秒-秒（接触、打滑、碰撞）、秒-分钟（子任务、物体位置、工具使用）、分钟-小时（任务计划、环境变化、用户偏好）、小时-天（重复失败模式、个性化经验）需要不同记忆通路；
- **control information density**：数据价值不只看量，失败/恢复/接触过渡/边界案例比普通成功视频信息密度更高。

## 架构：理解 / 生成 / 预测三个接口

Kairos 把三个功能做成对**同一个共享世界-动作状态 `Z_t`** 的三个接口：

```text
观测历史 H_t + 任务目标 g
        ↓
World Understanding（VLM 模块） → 共享状态 Z_t（视觉 latent token + 语言条件特征）
        ↓                                   ↓
World Generation（Video DiT）          World Prediction（Video DiT + Action DiT + mixed attention）
 未来视觉想象，正则化 Z_t                 未来状态-动作序列、可执行动作 token
        ↓                                   ↓
Deployment-Aware 系统协同设计（runtime、量化、token streaming 等）
```

### 1. World Understanding

- 输入：异构观测-动作历史和语言指令/目标。
- 输出：共享控制充分状态 `Z_t`。当前实现用 **VLM-based Understanding 模块**（论文引用了 [59][60] 两个 VLM）提供指令 grounding 和多模态语义对齐；视觉观测用视觉 latent token 表示，指令提供语言条件特征。
- 状态不是单帧静态编码，而是通过 2.2 节的混合时序注意力维护，携带近期运动、任务进度、物体永久性、延迟物理效应等信息。
- 作者明确承认当前实现还没有完整的物理理解，VLM 模块只是"提取和条件化控制相关语义变量与物理线索的可操作接口"。

### 2. World Generation

- 用 **latent diffusion 设计**的 Diffusion Transformer（DiT），在紧凑 latent 空间对观测去噪，支持 text-to-video、image-to-video、text-image-to-video。
- 作用不是最终目的，而是**正则化和探测 Z_t**：
  - 物理/时序正则化：如果 Z_t 漏掉运动、物体永久性、空间布局、接触、支撑、任务进度、延迟效应，生成未来就会漂移、物体身份错乱、接触不一致或出现不可能转场；
  - 长时状态探测：遮挡后物体身份是否保留、多步任务里哪些物体已移动是否记得；
  - 训练时帮助模型学时空和物理先验，**部署时可以关闭视频分支**，只用 shared representation 输出未来动作 token，以减少计算开销。

### 3. World Prediction

- 用 **Video DiT** 预测未来视觉 token，用 **Action DiT** 预测未来动作 token。
- 用 **mixed attention** 耦合视频和动作流，把未来动作当作物理演化的一部分，而不是外挂在世界模型之后的策略头。
- 部署时可以只跑 action-only 推理路径，保留世界模型学到的先验但不支付全视频生成的代价。

## Hybrid Linear Temporal Attention

长期世界建模不只是加长 context；Kairos 把时序建模拆成三条并行通路：

| 通路 | 作用 | 覆盖的时间尺度 |
|---|---|---|
| **Sliding-Window Attention** | 局部动力学：短时运动连续性、接触过渡、打滑、碰撞、手眼快速修正 | 局部窗口 |
| **Dilated Sliding-Window Attention** | 中程依赖：子任务切换、物体-工具交互历史、延迟但局部的因果效应 | 扩张窗口 |
| **Gated Linear Attention (GLA)** | 全局持久因果记忆：物体永久性、任务进度、长程依赖、延迟物理效应、失败历史 | 全局，线性复杂度 |

论文声称在给定假设下分析了这种分解对缓解长时误差累积的作用（提供理论界），并说明这不是单纯加速，而是多时间尺度的结构化状态维护。

## 数据课程：Cross-Embodiment Data Curriculum

不是把开放视频、人类行为数据、机器人数据平铺混合，而是按 **intervention strength（干预强度）** 组织成递进课程：

1. **被动物理观察（open-world videos）**：环境动力学、物体运动、场景演化、物理规律；提供广泛但未 grounded 的先验。
2. **有意行为（human behavioral data）**：任务组织、目标导向交互、操作策略、结构化行为模式。
3. **具身动作 grounding（robot interaction data）**：感知-动作对齐、本体约束、执行器极限、执行错误、本体感觉、运动 affordance。

训练分阶段：

- **Stage I: Physical Pretraining**：大规模物理/视频预训练。
- **Stage II: Embodied Pretraining with Human-centric Data**：加入人类中心数据，引入有意行为和任务结构。
- **Stage III: Regret-Aware World-Action Training**：
  - **Regret Alignment Training**：把 regret 相关目标（动作后果、失败边界、恢复等）引入训练；
  - **Joint World-Action Training**：联合视频预测和动作预测。

论文还提出了数据优先级（control information density 递减）：边界区域的失败与恢复数据 > 边界成功的成功数据 > 接触丰富数据 > 普通成功轨迹 > 普通观察视频。

## 部署感知的系统协同设计

把延迟、内存、硬件兼容当作**建模时的一等约束**，而不是事后加速：

- runtime 优化、内存效率、hardware-aware kernels；
- 量化（quantization）、token streaming、timestep distillation；
- 推理效率实验显示：Kairos 的 DiT 单步推理时间随（序列长度？）**linear scaling**，长时生成具有稳定吞吐；
- 论文 Figure 3 声称 Kairos 在 embodied world-model 和 world-action benchmark 上 competitive/较强，同时具有明显的效率优势。

还提出了一个 **Proxy Rollout–Evaluation–Refinement** 推理侧循环：评估想象的 rollout、提前发现失败、过滤不安全动作、从真实反馈中改进策略——作为未来闭环自演化（self-evolution）的接口。

## 实验

论文在四类评测上评估：

| 类别 | Benchmark | 说明 |
|---|---|---|
| Embodied world-model | WorldModelBench、DreamGen Bench | 物理合理性、指令 grounding、时序一致性 |
| World-action | RoboTwin 2.0、LIBERO-Plus | 联合建模世界动力学和动作是否提升动作预测与操作 |
| 长时生成 | 长时 rollout | 测试扩展时间窗口下状态一致性 |
| 推理效率 | latency/memory/memory/吞吐 | 是否满足实际部署约束 |

论文报告 Kairos 在 WorldModelBench、DreamGen Bench、RoboTwin 2.0、LIBERO-Plus 上"competitive performance"且效率优势明显；在效率-能力权衡上表现较好；但**没有逐项列出所有 baseline 和全部数值**（本笔记没有从长表格逐项抄录）。

**重要声明**：作者反复强调这些评测只是 regret 相关能力的**代理证据（proxy evidence）**，不等于直接验证 closed-loop regret 降低；真正的闭环 regret 验证（想象 rollout 与真实 rollout 的相关性、动作前失败预测、安全过滤、恢复学习）需要未来真机实验。

## 局限

作者自己写得很清楚和最明显的地方：

- **几乎没有真实闭环机器人实验**。主要评测在仿真/视频 benchmark 上；论文明确说"demonstrating reduced Reg_H in real robot deployment remains future work"，直接闭环验证需要未来真机实验。
- **理论概念与实际实现之间有距离**。Regret 定义很完整，但真正学习/优化的是代理目标（生成、动作预测、对齐损失等），没有证明模型最小化 `Reg_H`；VLM 模块只提供语义变量接口，"控制充分"更多是设计理念而非可验证的属性。
- **很多主张仍处于概念/设计层**。五条 regret 要求（counterfactual closure、interventional generalization 等）在模型里如何具体编码、是否有对照消融，报告读起来偏"愿景 + 工程"，远超现在可验证的实证范围。
- **数据规模和模型参数量未在摘要/引言中突出**；本笔记没有提取完整训练配置、数据小时数和模型 size，无法判断它和 [Cosmos 3](cosmos3.md)（2B/8B/32B 双塔）或 [Fast-WAM](fast-wam.md)（6B）的可比性。
- **效率优势需要看硬件和批次**。报告说 DiT 单步推理时间线性扩展、有量化/timestep distillation，但具体延迟（ms）、吞吐、显存和硬件型号未在摘要中给出；相比 [TinyVLA](../papers/2024-tinyvla.md) 14 ms、[π0](pi0.md) 73 ms 是否够实时要看详细表格。
- **评测混合了多种任务/协议**。WorldModelBench/DreamGen 测视频生成质量，RoboTwin/LIBERO-Plus 测策略成功率，长时生成测一致性和效率；这四类指标之间没有统一度量，声称"superior"或"competitive"需要看论文具体表格和脚注。
- **开源范围**：github.com/DAXIAORobotics/kairos 存在，但权重、数据和完整训练代码的开放程度需要以仓库为准；技术报告本身是 100+ 页长文，复现门槛高。
- **架构复杂度高**：VLM Understanding + Video DiT + Action DiT + 三层混合时序注意力 + 部署栈，工程量大；模块之间的接口（Z_t 的维度、对齐损失、梯度是否联合训练）需要细读实现。

## 我的分析

- **这篇报告最有价值的是问题框架，而不是某个 SOTA 数字**。它把"世界模型"从"生成逼真视频"拉回到"对控制有用"：regret 定义、control-sufficient state、counterfactual closure、interventional generalization、多时间尺度记忆、数据信息密度——这些概念对思考世界模型该评测什么很有启发，和 [Cosmos 3](cosmos3.md) 的"全模态全能"、[PEAR](../papers/2026-pear.md) 的"RL 后训练 agent"、[Xiaomi-Robotics-1](xiaomi-robotics-1.md) 的"海量数据 scaling"是不同角度的补充。
- **Hybrid Linear Temporal Attention 是架构里最具体、最可借鉴的部分**：滑动窗口（局部接触/打滑）+ 膨胀滑窗（中程子任务）+ Gated Linear Attention（全局线性记忆）。这和长视频生成/长程世界模型里"局部全注意力 + 全局线性注意力"的趋势一致（如 linear attention、Mamba/SSM 混合架构），也让推理成本随序列线性增长。这个模块可以独立拿去做长时世界模型或长上下文 VLA。
- **"理解-生成-预测共享状态" vs 双塔/外挂模块**：Kairos 强调三个功能是同一状态的三个接口，而不是三个独立模型拼起来；这和 [Cosmos 3](cosmos3.md) 的双塔 MoT 有相似之处（理解/生成共享 attention），但 Kairos 更强调"视频生成只在训练时正则化，部署时可以关掉，只跑 action prediction"。这种"世界模型作为训练正则 + 推理时按需想象"的思路很实用。
- **数据课程按干预强度排序**是个好想法：开放视频（被动）→ 人类行为（意图）→ 机器人数据（动作 grounding），比简单混合比例更符合因果学习直觉。这和 [Xiaomi-Robotics-1](xiaomi-robotics-1.md) 的"无本体 UMI 预训练 → 真机对齐"、[LingBot-VA](lingbot-va.md) 的"多源异构数据"呼应，但 Kairos 还加入了人类行为数据，强调从被动观察到主动控制的递进。
- **读这篇要带批判性**：它是一份百页技术报告，概念宏大、术语密集、公式和理论分析很多，但真正的实证主要靠 benchmark 代理指标；作者自己也非常诚实地标注"real robot regret reduction is future work"。在没有真机闭环结果之前，不能把它当成"世界模型已解决机器人控制"的证据。最适合读者先看 introduction 的 regret 定义、五条要求、混合注意力设计和数据课程，再对照实验表格评估其实际证据。
- **读这篇的定位**：它更像"Physical AI 世界模型的研究议程 + 一套工程栈"，而不是一个可直接复现的 SOTA 模型；和 [Cosmos 3](cosmos3.md) 这种已发布多尺寸权重和基准、[Fast-WAM](fast-wam.md) 这种在 LIBERO/RoboTwin 上明确报数的模型相比，Kairos 的实证还不够硬。价值在于提出问题：世界模型应该优化控制相关的 regret，而不是像素保真度。

## 相关笔记

- 模型：[Cosmos 3](cosmos3.md)、[Cosmos Policy](cosmos-policy.md)、[Fast-WAM](fast-wam.md)、[LingBot-VA](lingbot-va.md)、[Xiaomi-Robotics-1](xiaomi-robotics-1.md)、[VLANeXt](vlanext.md)
- 论文：[PEAR](../papers/2026-pear.md)、[Diffusion Policy](../papers/2023-diffusion-policy.md)
- 评测：[LIBERO-Plus](../datasets/libero-plus.md)、[RoboTwin 2.0](../datasets/robotwin-2.md)、[RoboCasa](../datasets/robocasa.md)
- 专题：[WAM 概述](../topics/wam.md)、[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)
- 代码：[unitree-rl-lab](../code/unitree-rl-lab.md)（部署/运行时对照）

## 来源

- 论文：[Kairos: A Regret-Aware Native World-Action Model Stack for Physical AI](https://arxiv.org/abs/2606.16533)，v1 2026-06-15，v3 2026-07-03；[HTML v3](https://arxiv.org/html/2606.16533v3)
- 代码：[DAXIAORobotics/kairos](https://github.com/DAXIAORobotics/kairos)，HEAD `a5ad87e`
