---
type: model
title: "LAPA: Latent Action Pretraining from Videos"
venue: "ICLR 2025"
year: 2024
url: "https://arxiv.org/abs/2410.11758"
tags: [lam, latent-action, vla, pretraining, vq-vae, human-video, actionless, lwm, microsoft]
created: 2026-12-25
updated: 2026-12-28
---

# LAPA：用 VQ-VAE 在无动作标签视频里学 latent action，再预训练 VLA

LAPA（Latent Action Pretraining for general Action models）是 Microsoft Research、KAIST、University of Washington 等团队的工作：Seonghyeon Ye、Joel Jang（共同一作，实习于 MSR）、Byeongguk Jeon、Sejune Joo、Jianwei Yang、Baolin Peng、Ajay Mandlekar、Reuben Tan、Yu-Wei Chao、Bill Yuchen Lin、Lars Liden、Kimin Lee、Jianfeng Gao、Luke Zettlemoyer、Dieter Fox、Minjoon Seo。论文标题 *Latent Action Pretraining for general Action models*，2024-10-15 放到 arXiv（2410.11758，v2 2025-05-15），发表在 **ICLR 2025**。

核心流程三步：**① VQ-VAE 学离散 latent action（帧间变化）→ ② 在无动作标签视频上预训练 VLA，让它预测 latent action（本质是 behavior cloning）→ ③ 在少量带动作标签的机器人数据上微调，把 latent action 空间映射到真实 end-effector delta 动作**。它在 Language Table、SIMPLER、真机操作上证明**不用动作标签预训练也能超过 OpenVLA（用 970k 动作轨迹预训练）**，而且预训练算力省 30–40 倍。

- 论文：[Latent Action Pretraining from Videos](https://arxiv.org/abs/2410.11758)（[HTML v1](https://arxiv.org/html/2410.11758v1)）
- 项目页：[latentactionpretraining.github.io](https://latentactionpretraining.github.io/)
- 代码/模型：[LatentActionPretraining/LAPA](https://github.com/LatentActionPretraining/LAPA)（2026-12-25 查 `HEAD` 为 `46aca51`）

本笔记依据论文 HTML v1 和项目页写成，我没有运行代码或复现实验。

## 解决什么问题

VLA 预训练需要**动作标签**，而机器人动作标签通常靠人类遥操作采集——数据来源有限、规模难扩展。互联网/人类视频海量但没有动作标签。问题：

1. **如何从无标注视频学「动作」？** 像素变化里既有机器人动作，也有相机运动、物体运动；
2. **如何把无监督学的 latent action 与真实机器人动作对齐？** 预训练模型不能直接执行 latent action；
3. **能否只靠人类操作视频就预训练出可用的 VLA？**

## 方法

### 1）Latent Action Quantization（VQ-VAE）

- 训练一个基于 **VQ-VAE 目标**（用 **NSVQ** 防止 codebook 坍塌）的**潜动作量化模型**，输入连续帧 `(x_t, x_{t+1})`；
- 编码器（**inverse dynamics model**）输出离散 latent action `z_t ∈ C`，其中 `z_t` 是 **`s` 个 code** 组成的序列（`|C|` 词表大小）；decoder 用当前帧 + `z_t` 重建下一帧；
- 这样 latent action 学到的就是「帧间变化的原子动作」，不需要任何动作先验（末端位姿/关节角都没用）；
- 关键设计：**latent action 是少而 discrete 的 token 序列**（如 8^4：词表 8、序列长 4；OpenVLA 动作空间是 256^7），VLM 可以直接用 next-token prediction 预测它；
- 变换 latent action 可以看作「视觉动作的 BPE tokenizer」。

### 2）Latent Pretraining（latent VLA）

- 用一个 **VLM 主干：Large World Model（LWM-Chat-1M, 7B）**（选它因为 LWM 本身预训练目标包含「生成下一帧」，对视频里的高层动作有隐式理解，且训练效率高）；
- 任务是 behavior cloning：输入观测 + 任务语言描述 → 自回归预测 latent action token；
- **vision encoder 冻结，只解冻 language model 全部参数**；动作头（预测 latent action 的 linear head）默认随机初始化；
- 预训练数据可以完全**无动作标签**：机器人轨迹（只看视频）、人类操作视频等。

### 3）Action Finetuning（latent → 真实动作）

- 预训练后的 LAPA 不能直接执行（latent action 不是真实 delta 动作）；
- 在**少量**带 ground-truth 动作（delta end-effector）的轨迹上微调：**重新初始化动作头**，把连续动作每维离散化（动作 token 化），预测真实动作；
- 论文发现重新初始化 action head 比直接复用 latent head 更好（7B 规模下）。

## 实验

评测共 9 个任务类别、2 类环境（仿真 + 真机）：Language Table（仿真 + 真实）、SIMPLER、真机桌面操作。基线：**Scratch**（只在下游数据微调 backbone VLM）、**UniPi**（视频扩散 + IDM）、**VPT**（同 backbone 但无 latent action）、**ActionVLA**（同 LWM backbone，但预训练用真实动作标签）、**OpenVLA**（Prismatic backbone，970k Open-X 动作标签）。

### 1）Language Table（Table 2，平均成功率 %）

| 数据设置 | 方法 | In-domain (1k) Seen / Unseen | Cross-task (7k) Seen / Unseen | Cross-env (1k) Seen / Unseen |
|---|---|---|---|---|
| 预训练 181k sim 轨迹 | Scratch | 15.6 / 15.2 | 27.2 / 22.4 | 15.6 / 15.2 |
| | UniPi | 22.0 / 13.2 | 20.8 / 16.0 | 13.6 / 12.0 |
| | VPT | 44.0 / 32.8 | 72.0 / 60.8 | 18.0 / 18.4 |
| | **LAPA** | **62.0 / 49.6** | **73.2 / 54.8** | **33.6 / 29.6** |
| | ActionVLA（有动作标签） | 77.0 / 58.8 | 77.0 / 58.8 | 64.8 / 54.0 |

- **In-domain（181k 预训练 → 1k 微调，只用 0.5% 动作标签）**：LAPA 62.0/49.6，远超 Scratch（15.6/15.2）、VPT（44.0/32.8）、UniPi（22.0/13.2），缩小了与 ActionVLA（77.0/58.8）的差距；
- **Cross-task**（在单任务 7k 上微调，评测全部 5 类任务）：LAPA 73.2/54.8，显著优于 Scratch；接近 ActionVLA；
- **Cross-env**（预训练 440k 真机轨迹 → 1k 仿真微调，real2sim）：LAPA 33.6/29.6，比 Scratch 翻倍，但仍低于 ActionVLA（64.8/54.0）——跨环境 gap 最大；
- UniPi 的扩散 planner 在长时程任务上常生成错误计划；VPT（同 backbone 无 latent action）证明「latent action」本身是提升来源。

### 2）SIMPLER（Bridgev2 60k 预训练，100 条微调，4 任务）

- LAPA 显著优于 Scratch、UniPi、VPT；**缩小了与 ActionVLA（用 60k 动作标签轨迹预训练）的差距**；
- UniPi 在 SIMPLER 上显著最差：扩散生成 plan 虽准，但 IDM 在只有 100 条动作标签时预测 7-DoF 连续动作很差；
- 在**只用人类视频 Something-Something v2（220k）预训练**的设置下，LAPA 在 SIMPLER 上超过 Scratch/UniPi/VPT，且**超过用 Bridgev2 预训练的模型**——说明 latent action 可以从人类操作视频迁移。

### 3）真机桌面操作（Table 16，单臂总成功率 %）

54 次 rollouts/模型，覆盖未见物体组合、未见物体、未见指令；真机 Franka 微调 450 条（3 任务、多指令）：

| 方法 | 总成功率 | 严格成功率 |
|---|---:|---:|
| OpenVLA（Open-X 预训练） | 43.87% | 27.78% |
| **LAPA（Open-X 预训练）** | **50.09%** | **35.19%** |
| OpenVLA（Bridge 预训练） | 30.76% | 12.96% |
| ActionVLA（Bridge 预训练） | 36.83% | 22.22% |
| LAPA（Bridge 预训练） | 32.61% | 16.67% |
| Scratch | 21.22% | 7.41% |
| LAPA（Something-v2 预训练） | 34.02% | 20.37% |

- **LAPA（Open-X）50.09% 超过 OpenVLA（Open-X）43.87%**，严格成功率 35.19% vs 27.78%——**不用动作标签预训练，反而真机更好**；
- 在 Bridgev2 跨本体设置（WidowX 预训练 → Franka 微调）下，LAPA 优于 Scratch、接近/超过 ActionVLA（36.83）但略低于——跨本体时用真实动作预训练的 ActionVLA 仍有一点优势；
- **只用人类视频（Something-v2）预训练** LAPA 也达到 34.02%，超过 OpenVLA（Bridge）和 Scratch，说明人类视频预训练有正迁移；
- 双臂（bimanual）任务：LAPA（Open-X）成功率 30.21% vs OpenVLA 26.04%。

### 4）预训练效率（§4.7）

- **LAPA（Open-X）**：8 张 H100 × 34 小时 = **272 H100-hours**，batch 128；
- **OpenVLA**：约 **21,500 A100-hours**，batch 2048；
- 算力效率约 **30–40×**，但真机效果还更好；
- 原因：(1) LWM backbone 自身预训练目标含下一帧生成，对视频里高层动作有隐式理解；(2) latent action 空间（8^4）远小于 OpenVLA 的 256^7，感知→动作映射更简单。

### 5）Scaling 与 latent action 分析（§5）

- **Model scaling**：LAPA 随模型参数增大（论文扫了多个规模）下游成功率提升；
- **Data scaling**：随 Bridgev2 数据比例增加（25%/50%/100%）提升；
- **Latent action 序列长度 / 词表大小**：都存在**甜点**——增大到一定程度后 plateau 或下降；最优值与数据集的「动作维度复杂度」有关（如 Language Table 上增加词表比增加序列长度更有效）；
- **Latent action 语义**：在 Language Table（vocab=8, seq=1）中可视化解码发现，每个 latent action 对应可解释的移动（如 latent action 0 = 向左前方一点）；在 2D 动作空间里 latent action 聚类良好，说明它确实对应连续动作空间。

## 局限

- **Latent action 与真实动作有 gap**：latent action 是无监督的帧间变化，可能包含相机运动/物体运动而非纯机器人动作；论文自己观察到 LAPA 捕获「environment-centric actions」（物体、相机移动），在操作上需要 finetune 映射；
- **微调仍需动作标签**：虽然量少（1k/100/450），但下游任务仍需带动作标签的轨迹和重新初始化 action head；
- **Cross-env 仍有差距**：real2sim 设置 LAPA 33.6/29.6 远低于 ActionVLA 64.8/54.0；跨环境 gap 大；
- **跨本体时不如动作标签**：Bridgev2 → Franka 上 ActionVLA 36.83 vs LAPA 32.61（虽然 LAPA 来自不同取舍/初始化）；ActionVLA 用真动作仍有优势；
- **只做了桌面操作**：Language Table/SIMPLER/桌面 Franka 都是准静态 pick-place 类；没有移动、双臂复杂/灵巧手（双臂只有小规模 bimanual 真机）；
- **依赖 LWM backbone**：7B LWM-Chat-1M 特定，不具普适性；latent action 模型是一个单独训练的 VQ-VAE（额外的第一阶段）；
- **动作空间离散化**：微调时每维动作离散成 bin，精度受 bin 数限制；
- **视频预训练数据仍有限**：人类视频只用 Something-Something v2（220k）；没有用 YouTube 级大规模（如 COIN、Ego4D 等）；
- **没有真机闭环 long-horizon**：评测是三任务短程桌面操作，54 次 rollout；无多阶段任务/失败恢复/在线学习。

## 我的分析

- **LAPA 的关键洞察：动作标签可以「猜」出来——用帧间变化的 VQ-VAE latent 代理**。这与 [Genie](../models/genie.md) 的 latent action 思想一脉相承（Genie 用 8 个离散 code，LAPA 用序列 `8^4`、VQ-VAE + NSVQ），但 LAPA 把它用来**预训练 VLA**（而不是生成式游戏世界）。它和 [DreamDojo](../models/dreamdojo.md)（连续 latent action + 44k 人类视频 + Cosmos-Predict2.5 视频扩散）是同一思想的「离散 VLA 预训练」与「连续视频世界模型」两条路线。
- **为什么 LAPA 只用 272 H100-hours 就能超过 OpenVLA 21,500 A100-hours？** 一是 LWM backbone 的 next-frame 目标让模型对动作有隐式建模；二是 latent action 空间小（8^4 vs 256^7）使行为克隆更容易；三是 coarse-grained latent action 本身是 representation not high-frequency controls。这说明「动作 token 化」的方式对预训练效率影响巨大——不是简单的「动作 token 越精细越好」；对预训练而言，**粗粒度的语义动作空间**更容易学。但下游微调时又需要更细的动作，这里有 trade-off。
- **和 [OpenVLA](../code/openvla.md)/[OpenVLA-OFT](../code/openvla-oft.md) 的对比**：OpenVLA 用 Prismatic VLM + 970k Open-X 真动作标签；LAPA（Open-X）用 970k 视频 latent action（无动作标签）却在真机上 50.09% vs 43.87% 更高。注意：**「无动作标签」并不等于「数据更容易得」**——Open-X 本身是从带动作标签的数据集来的，LAPA 只是预训练时把标签丢掉；它证明「不用动作标签也能预训练」，但对完全无动作标签的人类视频（Something-v2）只到 34.02%，仍有 gap。所以「web-scale 视频」的潜力还需要更大规模验证。
- **和 [Genie](../models/genie.md)、[UWM](../models/uwm.md)、[UVAM / UVA](../models/uvam.md) 的关系**：这些都属于 latent action / 世界模型预训练；LAPA 是从「动作量化→VLA 预训练→小数据微调」的 VLA 角度；UWM/UVAM 是视频/动作双目标的持续学习/生成式框架；Genie 是交互环境生成。它们都试图回答「无动作标签视频如何转化为机器人能力」这一核心问题。
- **局限本质**：LAPA 的 latent action 是从视频里学「帧间变化」的代理，因此跨环境/跨本体时 latent action 的语义会漂移（相机运动 vs 机器人动作），这限制了 real2sim/cross-env；而且它不是 WAM——不做未来生成/规划，只做「下一 latent action token 预测」。要变成 WAM 式世界模型，需要加上未来视频/状态预测与闭环 plan；这正是 [DreamDojo](../models/dreamdojo.md)/[UWM](../models/uwm.md) 等做的。

## 相关笔记

- LAM：[Genie](genie.md)、[DreamDojo](dreamdojo.md)、[GR00T N1](gr00t-n1.md)
- VLA：[OpenVLA 代码笔记](../code/openvla.md)、[OpenVLA-OFT 代码笔记](../code/openvla-oft.md)、[π0](pi0.md)、[π0.7](pi07.md)、[π*0.6](pistar06.md)
- WAM/世界模型：[UWM](uwm.md)、[UVAM / UVA](uvam.md)、[UniPi](unipi.md)、[Cosmos](cosmos.md)、[Cosmos 3](cosmos3.md)
- 论文：[RT-2](../papers/2023-rt2.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[HPT](../papers/2024-hpt.md)、[Dagger](../papers/2010-dagger.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Latent Action Pretraining from Videos](https://arxiv.org/abs/2410.11758)，v1 2024-10-15，v2 2025-05-15；[HTML v1](https://arxiv.org/html/2410.11758v1)；ICLR 2025；§3–§5、Table 1/2/16/17
- 项目页：[latentactionpretraining.github.io](https://latentactionpretraining.github.io/)
- 代码：[LatentActionPretraining/LAPA](https://github.com/LatentActionPretraining/LAPA)（`HEAD` `46aca51`，2026-12-25 查询）
- 数据出处：LWM-Chat-1M 7B、8^4 vs 256^7、181k/440k/60k/220k/970k 数据量、Table 2/16/17、272 H100-h vs 21,500 A100-h 均摘自论文 HTML v1。
