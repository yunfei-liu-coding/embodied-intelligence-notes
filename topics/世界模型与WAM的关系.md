---
type: topic
tags: [world-model, wam, vla, jepa, video-model, overview]
created: 2026-12-26
updated: 2026-12-28
---

# 世界模型与 WAM 的关系：概念、边界和选型

[WAM 概述](WAM概述.md) 已经给出 WAM（World Action Model，世界动作模型）的定义、发展脉络和模型清单。本篇不再重复模型列表，而是专门厘清一个经常被混用的问题：**世界模型、WAM、VLA、JEPA、视频生成、数据引擎/评测器之间到底是什么关系，边界在哪里，工程上怎么选。**

先说结论（本笔记的判断，不是统一标准）：

- **世界模型是上位概念**：任何学习“执行动作后世界会怎样变化”的模型都可以叫世界模型，它不一定要输出机器人动作。
- **WAM 是世界模型 ∩ 策略**：既预测未来，又把动作生成作为模型的一部分；未来预测必须进入策略，而不只是外挂模块或辅助损失。
- **视频生成模型不等于世界模型**：能生成逼真视频不代表能正确响应动作；可动作条件化的视频模型才更接近“世界模拟器”。
- **VLA 不一定是 WAM**：VLA 只要求 `p(a | o, l)`；加了未来预测损失也不自动变成 WAM，要看未来预测是否成为策略的一部分。
- **WAM 也不一定是 S2**：它常常横跨 S1/S2——慢在未来预测、快在动作执行；有些 WAM 推理时甚至不生成未来（Fast-WAM、π1 式训练目标）。

本笔记依据本仓库已有笔记和 2026-12-26 前的公开论文/综述写成；我没有运行或复现任何模型。

## 一、先统一术语：五个东西，三个维度

### 1）五个常见对象

| 概念 | 一句话定义 | 是否预测未来 | 是否直接输出动作 | 典型代表 |
|---|---|---|---|---|
| **世界模型**（World Model） | 学习环境动力学 `p(o' \| o, a)` 或其在潜空间的表示 | 是 | 不一定 | DreamDojo、Cosmos、DreamerV3、TD-MPC2、DINO-WM、V-JEPA 2、Genie |
| **WAM**（World Action Model） | 联合预测未来观测和动作 `p(o', a \| o, l)`，并作为策略 | 是 | 是 | [DreamZero](../models/dreamzero.md)、[GR00T 2](../models/groot2.md)、[Cosmos Policy](../models/cosmos-policy.md)、[LingBot-VA](../models/lingbot-va.md)、[Fast-WAM](../models/fast-wam.md) |
| **VLA**（Vision-Language-Action） | 根据观测和语言直接输出动作 `p(a \| o, l)` | 通常不显式预测 | 是 | [π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[OpenVLA](../papers/2024-openvla.md)、[SmolVLA](../models/smolvla.md)、[GR00T N1](../models/gr00t-n1.md) |
| **JEPA**（Joint-Embedding Predictive Architecture） | 在特征/表示空间做预测，不生成像素 | 是（潜空间） | 不一定（可接规划器或动作头） | V-JEPA 2、DINO-WM、LeWM、INTACT；带动作头的 LeWAM、JEPA Dots |
| **视频生成 / 世界模拟器** | 以视频扩散/自回归生成未来画面，可带文本或动作条件 | 是（像素/视频） | 不一定 | Sora 类视频模型、Wan、Veo、Cosmos-Predict、Genie、DreamDojo |

> 说明：WAM 和 VLA 的定义引用综述 arXiv:2605.12090 及 [WAM 概述](WAM概述.md)；VLA 的“不显式预测未来”指部署时通常不生成未来视频，不代表训练时不能用未来预测作为辅助目标。JEPA 是预测架构/训练目标，本身不等于 WAM；是否算 WAM 要看它是否把潜空间未来预测与动作生成联合成策略，见下文对 LeWAM、JEPA Dots 的讨论。

### 2）三个判断维度

把上面的对象拆成三个问题，关系会清楚很多：

| 维度 | 问题 | 取值 |
|---|---|---|
| ① 预测未来 | 模型是否学习“动作 → 未来状态变化”？ | 是 / 否 / 仅在训练时 |
| ② 输出动作 | 模型是否直接产生可执行动作？ | 是 / 否（接规划器、IDM 或外部策略） |
| ③ 未来是否进入策略 | 预测的未来是否影响/构成策略决策？ | 是 / 仅作辅助训练 / 仅作外部数据或评测 |

按这三个维度，各概念落点：

| 对象 | ① 预测未来 | ② 输出动作 | ③ 未来进入策略 | 结论 |
|---|---|---|---|---|
| 视频生成模型 | 是（通常无动作条件） | 否 | 否 | 不一定是世界模型，更不是 WAM |
| 动作条件视频世界模型 | 是 | 否 | 外部使用 | 世界模型/模拟器，不是策略 |
| JEPA（纯世界模型） | 是（潜空间） | 通常否 | 外部规划器使用 | 潜空间世界模型/规划基础，不是 WAM（如 DINO-WM、LeWM） |
| JEPA 式 WAM | 是（潜空间） | 是（动作头/流匹配） | 规划模式使用未来；直接模式未来预测塑造共享表示 | 边界案例/JEPA 式 WAM（LeWAM、JEPA Dots） |
| VLA | 否/仅训练 | 是 | 否 | 策略，不是 WAM |
| WAM（DreamZero 等） | 是 | 是 | 是 | WAM |
| Fast-WAM / π1 式训练 | 仅训练时预测 | 是 | 否（推理时不用未来） | 边界案例：训练有世界建模目标，推理更像带世界先验的 VLA |
| 世界模型数据引擎/评测器 | 是 | 否 | 否 | 世界模型的一种用途，不是 WAM |

## 二、关系图

```text
                       ┌──────────────────────────────┐
                       │  世界模型 (预测未来状态/观测)  │
                       └──────────────┬───────────────┘
                                      │
          ┌───────────────────────────┼───────────────────────────┐
          ▼                           ▼                           ▼
  视频世界模型/模拟器            潜空间世界模型                  WAM (世界动作模型)
  Cosmos / Genie /              JEPA / DINO-WM /              DreamZero / GR00T 2 /
  DreamDojo                     DreamerV3 / TD-MPC2           Cosmos Policy / LingBot-VA
          │                           │                           │
          │ 不直接输出动作            │ 可接规划器/RL 策略        │ 联合输出动作 + 未来
          │ 可做数据引擎/评测器       │ 可做 model-based planning │ 未来预测是策略的一部分
          ▼                           ▼                           ▼
  数据引擎 / 仿真 / 评测器      规划器 / RL 策略              S1 策略或 S1/S2 混合

  另一条线：VLA (观测+语言 → 动作)，通常不显式预测未来；
            可以加未来预测辅助损失（FLARE/FRAPPE/π1），但是否算 WAM 取决于未来是否进入策略。
```

关系可以概括为三句话：

1. **WAM ⊂ 世界模型**（从建模目标看，它预测未来）；但**世界模型 ≢ WAM**（大部分世界模型不输出动作）。
2. **WAM 和 VLA 是“策略”的两个分支**：VLA 是“感知-语言→动作”，WAM 是“感知-语言→（未来, 动作）”。两者都可以部署成 S1 策略。
3. **JEPA 和视频生成是世界模型的两种“未来表示”**：JEPA 在潜空间预测，视频生成在像素/视频空间预测；它们都可以被用作规划、数据生成或评测，不必然成为 WAM。但 2026 年的 LeWAM、JEPA Dots 等把 JEPA 潜空间预测与动作头/流匹配策略联合训练，形成了 JEPA 式世界动作模型，因此“JEPA 不是 WAM”只对纯 JEPA 世界模型成立。

## 三、边界判定：一个工作是不是 WAM

结合综述的判定标准和 Fast-WAM/DreamFree 等新工作，可以按顺序问五个问题：

1. **它是否直接输出机器人动作？** 不输出（如 DreamDojo、WorldArena、DINO-WM）就不是 WAM，除非外面套一个策略且未来预测仍属于同一模型；自带动作头、同时联合训练潜空间未来预测的 JEPA 变体（LeWAM、JEPA Dots）进入边界案例讨论。
2. **它是否预测未来状态/观测？** 只在动作上做行为克隆、没有未来预测的 VLA 不是 WAM。
3. **未来预测是在策略内部，还是外挂/辅助？** 综述的硬标准：**未来状态的预测必须是策略的一部分，而不只是外挂的辅助模块或外部模拟器**。
4. **训练和推理时未来怎么用？** 
   - 推理时显式生成/使用未来（DreamZero、LingBot-VA、Cosmos Policy）→ 典型 WAM；
   - 推理时不生成未来、只在训练时视频协同训练（Fast-WAM、π1 的生成专家）→ 边界案例，见下节讨论；
   - 未来由外部模型生成后作为条件（如 π0.7 用轻量世界模型生成子目标图像）→ 更接近“VLA + 外部世界模型”，不是 WAM。
5. **是否联合优化/共享表示？** 在同一个模型里联合训练视频与动作的 WAM（DreamZero、Cosmos Policy、LingBot-VA）更符合“WAM”原意；级联式（先生成视频再 IDM 提取动作）按综述也算 WAM 的级联分支，但未来和动作不是同一网络，工程上通常说“级联式 WAM/视频规划”。

### 边界案例讨论

**Fast-WAM：训练有视频、推理不想象，算不算 WAM？**

- Fast-WAM 论文问的是“WAM 的收益来自训练时的视频建模目标，还是推理时的未来想象”。它的控制变量实验发现：去掉推理时的未来生成，性能接近；去掉训练时的视频协同训练，掉分更多。
- 按上面的判定：它的训练目标是视频 + 动作联合流匹配（满足①仅训练、②是、③否），推理时动作分支不能看未来视频 token（防止信息泄漏）。所以它**不是经典意义上“推理时预测未来”的 WAM**，更像“带视频世界先验的策略”。但多数 WAM 综述和社区仍把它放在 WAM 家族里，因为它回答的是 WAM 的核心设计问题。
- 工程上不必纠结标签：**如果目标是低延迟控制，Fast-WAM 类的“训练期世界建模 + 推理期直接出动作”更实用**；如果目标是可解释的未来推演或基于未来的规划，才需要推理时显式生成。

**DreamFree**：把对未来的知识蒸馏进模型表示，执行时不再生成未来视频。它与 Fast-WAM 一样说明“推理时是否必须想象未来”仍是开放问题。

**π1 和 π0.7**：

- [π1](../models/pi1.md) 的生成专家训练时同时预测动作和未来视频隐表示，注意力单向（动作看不到未来视频），推理时不生成视频。它和 Fast-WAM 的“训练期世界建模”相近，但官方定位是动作原生 VLA，不是 WAM。
- [π0.7](../models/pi07.md) 用轻量世界模型（BAGEL 初始化）生成子目标图像，作为 VLA 的额外上下文；未来预测在 VLA 之外，按综述定义不算 WAM，属于“VLA + 辅助世界模型/子目标生成”。

**DreamerV3 / TD-MPC2**：

- 它们有显式的潜空间世界模型，并在想象中训练 actor（Dreamer）或用 MPC 规划（TD-MPC2）；动作策略和世界模型通常是分开的模块（或 actor 共享表示但推理时不由世界模型直接生成动作）。
- 它们一般不被叫作 WAM，但在 [System 0/1/2](System-0-1-2三层架构.md) 语境里，世界模型+规划器可以承担 S2 的一部分。WAM 与它们的关系是：**WAM 把“预测未来”和“输出动作”收紧到同一个生成过程/模型里**。

**LeWAM / JEPA Dots：JEPA 式 WAM 的边界**

- JEPA 是训练目标和架构，不是模型角色。纯 JEPA 世界模型（V-JEPA 2、DINO-WM、LeWM，以及 INTACT 的预测器部分）只学潜空间动态，动作由外部搜索或规划器得到；但这不意味着 JEPA 永远不能输出动作。
- **LeWAM**（2026-10，两篇同名工作）：① UCSD 版（[arXiv:2610.12818](https://arxiv.org/abs/2610.12818)）把下一潜状态预测、动作流匹配和 SIGReg 联合在一个模型里，共享编码器 + Mixture-of-Transformers；同一个模型既能直接执行策略，也能用学到的潜动态评估候选动作做规划。10 个模拟任务平均 93.5% vs LeWM 50.9%，接触丰富任务 28.6%→89.7%，长程任务 10.9%→46.2%，规划快 32.3 倍。② NVIDIA 版（[arXiv:2610.12407](https://arxiv.org/abs/2610.12407)）在无解码器 JEPA 潜空间上训练双向 Transformer，同时做前向、反向、逆动力学和策略预测，并把 MPC 搜索放到流匹配策略的噪声空间，在“想象的状态”里评估候选，避免直接在原始动作空间搜索时利用动力学误差。
- **JEPA Dots**（2026-11，[arXiv:2611.24062](https://arxiv.org/abs/2611.24062)；Dots 2 为 [arXiv:2612.36972](https://arxiv.org/abs/2612.36972)）：双潜空间把动力学表征与语言条件的任务表征分开，动作由流匹配策略生成，世界预测分支用掩码注意力屏蔽语言影响；39.1M 参数在 LIBERO 40 个已训练任务上总体 84.9%。据媒体报道，其推理时直接生成动作，世界预测分支不参与动作规划，更接近“训练期联合世界建模 + 推理期直接出动作”的边界案例。
- 判定：LeWAM 被作者定位为端到端世界动作模型，在规划模式下未来潜预测直接用于动作选择；JEPA Dots 属于世界-动作联合建模，但推理时是否用世界预测取决于用法。二者都不能用“JEPA 不直接输出动作”来概括；按三维度判定，它们属于 **JEPA 式 WAM 或边界案例**。纯 JEPA 世界模型（不带动作头、由外部规划器使用）仍然不是 WAM。
- 工程建议：如果只要表征或规划器，V-JEPA 2/DINO-WM/LeWM/INTACT 这类分离式模块边界更清楚；如果想让一个模型同时提供世界模型和快速策略，可看 LeWAM/JEPA Dots，但要注意它们的数据、动作标注和任务覆盖仍有限，且 LeWAM 有两篇同名工作，引用时需区分 arXiv 编号。

**DreamDojo / Cosmos / Genie**：

- 它们是世界模型/世界模拟器，常被用作数据引擎、策略评测器或遥操作环境；不直接输出机器人策略（DreamDojo 用 latent action 适配不同本体，可做策略评估和在线规划研究）。
- 把这类模型当“WAM”是常见误称；它们和 WAM 的关系是“基础/上游”：WAM 常从视频骨干（如 Wan、Cosmos-Predict）初始化，世界模型也能给 WAM 生成训练数据或做评测。

## 四、代表工作与角色对照

| 工作 | 类型 | 未来预测的形式 | 推理时想象未来？ | 直接输出动作？ | 更接近的角色 |
|---|---|---|---|---|---|
| [DreamZero](../models/dreamzero.md) | 联合式 WAM（分块自回归 + 流匹配） | 未来视频隐表示 + 动作块 | 是（视频隐表示，不生成完整像素） | 是 | S1/S2 混合 WAM |
| [GR00T 2](../models/groot2.md) | WAM（基于 DreamZero 路线） | 未来视频表示 + 动作 | 是 | 是 | S1/S2 混合 WAM |
| [Cosmos Policy](../models/cosmos-policy.md) | 联合式 WAM（隐帧注入） | 未来图像/状态隐帧 + 动作 + 价值 | 是（可同时生成未来帧和价值） | 是 | S1 策略 + 基于模型的规划 |
| [LingBot-VA](../models/lingbot-va.md) | 联合式 WAM（自回归、双向因果解耦） | 未来视频隐 token + 动作 | 是（3 步视频去噪到部分干净） | 是 | S1 策略 |
| [Fast-WAM](../models/fast-wam.md) | 训练期视频协同 | 未来视频隐 token（仅训练） | 否 | 是 | 带世界先验的 S1 策略 |
| [π1](../models/pi1.md) | 动作原生 VLA | 未来视频隐表示（仅训练） | 否 | 是 | S1 VLA（边界案例） |
| [π0.7](../models/pi07.md) | VLA + 外部世界模型 | 子目标图像（外部生成，4 秒/子任务变化刷新） | 辅助模型生成 | 是 | S2 辅助 + S1 VLA |
| [DreamDojo](../models/dreamdojo.md) | 机器人世界模型 | 未来视频（动作/潜动作条件） | 是 | 否 | 数据引擎/策略评测器/遥操作 |
| [WorldArena](../datasets/worldarena.md) | 评测基准 | — | — | 否 | 世界模型评测器 |
| [Cosmos](../models/cosmos.md) / [Cosmos 3](../models/cosmos3.md) | 世界基础模型 | 视频/物理世界生成 | 是 | 否 | 世界模拟器/数据与评测基础 |
| [Genie](../models/genie.md) | 交互式世界模型 | 可交互视频 | 是 | 否 | 世界模拟器/环境 |
| [DreamerV3](../papers/2023-dreamerv3.md) / [DayDreamer](../papers/2022-daydreamer.md) | 潜空间世界模型 + actor | 潜状态/奖励/价值 | 想象中 rollout | actor 单独输出 | RL 世界模型/策略 |
| [JEPA 概述](JEPA概述.md)（V-JEPA 2、DINO-WM、LeWM、INTACT） | 潜空间世界模型 | 特征表示 | 潜空间 rollout | 规划器/搜索或动作头 | 世界模型/规划器（纯 JEPA） |
| [LeWAM](https://arxiv.org/abs/2610.12818) / [JEPA Dots](https://arxiv.org/abs/2611.24062) | JEPA 式世界动作模型 | 潜空间未来表示 + 动作（流匹配） | 规划模式是（潜空间）；直接模式否 | 是 | S1 策略 / S1-S2 边界案例 |
| [UniPi](../models/unipi.md) / [GR-1](../models/gr1.md) / [UWM](../models/uwm.md) | 早期视频-动作模型 | 视频/联合扩散 | 是 | 视方法 | WAM 前身或早期形态 |

## 五、和 System 0/1/2 的关系

| 层级 | 世界模型/WAM 可能的位置 | 说明 |
|---|---|---|
| System 2（慢，秒级） | 世界模型做长程规划、子目标生成、反事实推演；WAM 的“未来想象”部分也偏 S2 时间尺度 | π0.7 用世界模型生成子目标图像；Dreamer/MPC 用世界模型规划；WAM 的推理周期通常是百毫秒到秒级，难以进入 1 kHz 回路 |
| System 1（中，10–200 Hz） | WAM 作为策略输出动作块；Fast-WAM/DreamFree 式“不生成未来”的版本更适合 S1 频率 | DreamZero 部署时用异步推理和真实画面替换来闭环；GR00T 2 作为 VLA/WAM 策略 |
| System 0（快，100–1000 Hz） | 一般不是世界模型/WAM 的落点；世界模型最多用于离线训练或模型预测控制，不在部署回路里显式生成视频 | S0 需要确定性、低延迟的平衡/接触/反射；Helix 02 S0 是 10M 1 kHz 控制器，不是生成式世界模型 |

三点补充：

- **WAM 常横跨 S1 和 S2**：未来预测（视频/潜变量）慢，动作生成相对快；DreamZero 用“预测和执行异步 + 用真实画面替换生成画面”把两者解耦。因此“WAM 是 S2”或“WAM 是 S1”都只说对了一半。
- **世界模型作为数据引擎/评测器时，不属于任何一层控制回路**：它离线给 S1/S2 造数据或打分；WorldArena 的“感知-功能差距”提示：视频画质好不代表策略强（EWMScore 与人类判断 r=0.825，但与数据合成 r=0.600、与动作规划 r=0.360）。
- **WAM 与 S0 的衔接仍需普通全身控制器**：人形/移动操作里，WAM 输出的是动作块/运动 token，最终要由 PD/MPC/SONIC 类控制器执行；见 [人形机器人](人形机器人.md) 和 [System 0/1/2](System-0-1-2三层架构.md)。

## 六、工程取舍

### 1）是否必须显式生成未来

| 路线 | 代表 | 优点 | 代价 |
|---|---|---|---|
| 推理时显式想象未来 | DreamZero、LingBot-VA、Cosmos Policy | 可解释、可做基于未来的规划/价值评估；未来预测是训练和在位决策的一部分 | 推理慢、延迟高；需要异步执行、缓存或蒸馏 |
| 推理时不生成未来，仅训练时协同 | Fast-WAM、π1（训练期视频目标） | 延迟低（Fast-WAM 报 190 ms）；保留视频骨干的世界先验 | 部署时无法显式检查“想象”；是否保留 WAM 收益取决于训练配方 |
| 外部世界模型生成子目标 | π0.7（子目标图像） | 复用现成世界模型、可替换；子目标提供高层视觉引导 | 链路长、异步刷新、世界模型误差外部传播 |
| 纯 VLA（无未来预测） | π0.5、GR00T N1.7、SmolVLA | 结构简单、数据直接、部署成熟 | 对未见物理情境泛化依赖数据；缺少显式未来推演 |

**判断**：如果任务是低延迟闭环、没有基于未来的规划需求，**“训练期世界建模 + 推理期直接出动作”可能是更实用的折中**；如果任务是长程、需要子目标/价值/反事实评估，显式未来或外部世界模型更有价值。这个结论来自 Fast-WAM/DreamFree 的 2026 年实验和各家的工程取舍，不是定论。

### 2）未来用什么表示

| 表示 | 代表 | 优点 | 问题 |
|---|---|---|---|
| 像素/视频 | 视频生成模型、DreamDojo、Genie | 直观、可复用海量视频预训练、可作数据/仿真 | 算力大；画面合理不等于物理可行；评测容易偏向视觉质量 |
| 潜空间 token/表示 | JEPA、DINO-WM、LeWM、WAM 的视频隐表示 | 计算小、易接动作/规划；避免还原无关像素 | 可解释性差；“潜空间距离 ≠ 任务距离”（SCALE/TEMPO 的问题） |
| 几何/点云/3D | TesserAct、JEPA4R、WorldArena 的 3D 指标 | 空间精度高，适合操作/导航 | 数据获取和标注更难；生成式 3D 世界模型还不成熟 |
| 价值/状态隐帧 | Cosmos Policy（未来状态 + 价值） | 直接服务决策和 best-of-N 规划 | 需要价值标注/训练；不是通用视频模拟器 |

### 3）联合式 vs 级联式

- **级联式**（先生成未来视频，再 IDM/光流/几何提取动作）：可复用强视频模型、模块可替换；但误差级联、延迟高、动作常不满足动力学。
- **联合式**（同一模型/同一生成过程预测未来和动作）：耦合紧、动作和未来一致；训练数据和算力门槛高，且通常仍需要视频骨干预训练。
- 综述把 WAM 分成级联（显式/隐式）和联合（自回归/扩散）；工程上还要再加一条：**是否需要推理时显式生成未来**（Fast-WAM/DreamFree 的分支）。

### 4）数据与评测

- **WAM 的数据优势**是能利用无动作标注的大规模视频（人类第一视角、网络视频）；但纯视频没有动作标签，需要动作标注数据、latent action 或人类→机器人对齐（见 [DreamDojo](../models/dreamdojo.md)、[DreamZero](../models/dreamzero.md)、[人形机器人](人形机器人.md) 的 HumanVerse）。
- **评测要分层**：视觉保真度（PSNR/SSIM/LPIPS/FVD）+ 物理常识 + 动作合理性/任务成功 + 下游功能（数据引擎、策略评估器、动作规划器）。[WorldArena](../datasets/worldarena.md) 的结论是：高视觉质量与强具身功能之间存在显著 gap，不能只看生成视频好不好看。
- **比较不同 WAM 时要核对**：基座模型/参数量、是否用机器人视频预训练、是否用目标机器人数据、推理时是否想象未来、动作空间/动作块长度、评测任务和 trial 数。

### 5）选型清单

| 你的目标 | 优先看 | 不建议 |
|---|---|---|
| 做一个低延迟机器人策略 | Fast-WAM/DreamFree 类训练配方、VLA 或 WAM + 异步推理 | 一上来就做 14B 视频扩散的推理时想象 |
| 做长程任务/子目标生成 | WAM + 子目标/世界模型（π0.7 类思路）、Dreamer/MPC 类规划 | 只有端到端 VLA 且无高层规划 |
| 做数据引擎/合成数据 | DreamDojo、Cosmos、Genie 类世界模型 + IDM 提动作 | 把 WAM 当纯数据生成器（它不是为此优化的） |
| 做策略评测/世界模型评测 | WorldArena 及各功能维度；仿真+真机 | 只看视觉指标或单看成功率 |
| 做 JEPA/潜空间研究 | V-JEPA 2、DINO-WM、LeWM、INTACT；需要动作头时看 LeWAM、JEPA Dots | 把不带动作头的纯 JEPA 世界模型当成 WAM，或反过来以为 JEPA 一定不能输出动作 |
| 做 RL 控制 | DreamerV3/TD-MPC2 类潜空间世界模型 + actor/MPC | 直接用大视频 WAM 做 1 kHz 控制 |

## 七、常见误区

- **“WAM = 世界模型”**：WAM 是世界模型的分支；DreamDojo、WorldArena 和多数 JEPA 世界模型是世界模型相关，但不是 WAM。带动作头并与潜空间未来预测联合训练的 JEPA 式模型（LeWAM、JEPA Dots）属于边界案例，要单独判断。
- **“能生成视频就是世界模型”**：没有动作条件化、不能响应机器人动作的视频模型只是视频生成器；动作条件视频模型更接近世界模拟器，但仍不自动是 WAM。
- **“VLA 加未来预测损失就是 WAM”**：如果未来预测只是辅助目标、不进入策略，按综述定义不算 WAM；它属于“带世界建模辅助目标的 VLA”。
- **“WAM 推理时必须生成视频”**：Fast-WAM、DreamFree、π1 说明训练期世界建模和推理期想象可以拆开；是否必须想象未来是开放问题。
- **“WAM 是 S2”或“WAM 是 S1”**：WAM 常横跨 S1/S2；部署时通常还要异步、缓存或蒸馏；S0 仍然是独立的全身控制器。
- **“视频画质高 = 策略强”**：WorldArena 的感知-功能差距（EWMScore 与动作规划相关性仅 r=0.360）说明并非如此。
- **“JEPA 是 WAM 的一种”或“JEPA 一定不是 WAM”**：两种说法都把架构和角色混在一起。JEPA 本身是在表示空间预测的架构/训练目标；纯 JEPA 世界模型（V-JEPA 2、DINO-WM、LeWM 等）通常不直接输出动作，不是 WAM，可以作为 WAM 或 VLA 的表示和规划基础。但 JEPA 式世界动作模型（LeWAM、JEPA Dots）把潜空间未来预测与动作头/流匹配策略联合训练，可按三维度归入 JEPA 式 WAM 或边界案例。
- **“级联式 WAM 一定比联合式差”**：级联式可复用成熟视频模型、模块可替换；联合式更紧耦合但训练/算力成本高。孰优取决于任务、延迟和可用视频先验。

## 相关笔记

- 专题：[WAM 概述](WAM概述.md)、[JEPA 概述](JEPA概述.md)、[VLA 概述](VLA概述.md)、[System 0/1/2](System-0-1-2三层架构.md)、[人形机器人](人形机器人.md)、[评测](评测.md)、[仿真到现实](仿真到现实.md)
- 模型：[DreamZero](../models/dreamzero.md)、[GR00T 2](../models/groot2.md)、[Cosmos Policy](../models/cosmos-policy.md)、[Fast-WAM](../models/fast-wam.md)、[LingBot-VA](../models/lingbot-va.md)、[DreamDojo](../models/dreamdojo.md)、[Cosmos](../models/cosmos.md)、[Cosmos 3](../models/cosmos3.md)、[Genie](../models/genie.md)、[π1](../models/pi1.md)、[π0.7](../models/pi07.md)
- 基准：[WorldArena](../datasets/worldarena.md)
- 论文：[DreamerV3](../papers/2023-dreamerv3.md)、[DayDreamer](../papers/2022-daydreamer.md)
- 代码：[DreamZero 代码笔记](../code/dreamzero.md)；[Isaac-GR00T](../code/isaac-groot.md)、[LeRobot](../code/lerobot.md)

## 来源

- WAM 综述：*World Action Models: The Next Frontier in Embodied AI*，[arXiv:2605.12090](https://arxiv.org/abs/2605.12090)，2026-05
- 第二篇 WAM 综述：*World-Action Models for Robot Learning and Control: A Survey*，[arXiv:2609.16074](https://arxiv.org/abs/2609.16074)，2026-09
- NVIDIA：[什么是世界动作模型（WAM）](https://www.nvidia.cn/glossary/world-action-model/)；[Beyond VLAs](https://developer.nvidia.com/blog/beyond-vlas-how-world-action-models-reshape-robot-manipulation)，2026-08-04
- DreamZero 论文：[World Action Models are Zero-shot Policies](https://arxiv.org/abs/2602.15922)，arXiv:2602.15922
- Fast-WAM 论文：[Fast-WAM: Do World Action Models Need Test-time Future Imagination?](https://arxiv.org/abs/2603.16666)，v2 2026-03-23
- LingBot-VA 论文：[Causal World Modeling for Robot Control](https://arxiv.org/abs/2601.21998)，v2 2026-03-22
- Cosmos Policy 论文：[Fine-Tuning Video Models for Visuomotor Control and Planning](https://arxiv.org/abs/2601.16163)，v1 2026-01-22
- DreamDojo 论文：[DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos](https://arxiv.org/abs/2602.06949)，v1 2026-02-06
- WorldArena 论文：[WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models](https://arxiv.org/abs/2602.08971)，v1 2026-02-09
- π1 技术报告：*π1: Action-Native Pre-Training for Long-Horizon Reasoning and Dexterous Control*，2026-12-16（本仓库笔记 [π1](../models/pi1.md)）
- JEPA 相关：V-JEPA 2（2025-06）、DINO-WM、LeWM、INTACT 等，见 [JEPA 概述](JEPA概述.md) 及其实验来源；JEPA 式世界动作模型：[LeWAM (UCSD)](https://arxiv.org/abs/2610.12818)、[LeWAM (NVIDIA)](https://arxiv.org/abs/2610.12407)、[JEPA Dots](https://arxiv.org/abs/2611.24062)、[JEPA Dots 2](https://arxiv.org/abs/2612.36972)
- 本仓库相关笔记：[WAM 概述](WAM概述.md)、[System 0/1/2](System-0-1-2三层架构.md)、[DreamZero](../models/dreamzero.md)、[Fast-WAM](../models/fast-wam.md)、[LingBot-VA](../models/lingbot-va.md)、[Cosmos Policy](../models/cosmos-policy.md)、[DreamDojo](../models/dreamdojo.md)、[WorldArena](../datasets/worldarena.md)
