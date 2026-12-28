---
type: paper
title: "Data Scaling Laws in Imitation Learning for Robotic Manipulation"
venue: "ICLR 2025 (Oral)"
year: 2024
url: "https://arxiv.org/abs/2410.18647"
tags: [policy, imitation-learning, data-scaling, diffusion-policy, umi, generalization, empirical-study]
created: 2026-12-25
updated: 2026-12-28
---

# Data Scaling Laws：模仿学习中「环境/物体多样性 > 堆演示数量」

这篇是清华、上海期智研究院、上海人工智能实验室的工作：Fanqi Lin、Yingdong Hu、Pingyue Sheng、Chuan Wen、Jiacheng You、Yang Gao（Fanqi Lin 与 Yingdong Hu 为共同一作；项目页作者列为 Yingdong Hu、Pingyue Sheng、Chuan Wen、Jiacheng You、Yang Gao）。论文标题 *Data Scaling Laws in Imitation Learning for Robotic Manipulation*，2024-10-24 放到 arXiv（2410.18647，v4 2026-06-26），发表在 **ICLR 2025（Oral）**，并获 CoRL 2024 Workshop on X-Embodiment Robot Learning Best Paper Award。

它用**40,000+ 条演示、15,000+ 次真机 rollout** 做了一次大规模实证研究，回答一个非常实际的问题：**在模仿学习里，数据该怎么 scale，才能让单任务策略零样本泛化到任意同类物体和任意新环境？**

- 论文：[Data Scaling Laws in Imitation Learning for Robotic Manipulation](https://arxiv.org/abs/2410.18647)（[HTML v1](https://arxiv.org/html/2410.18647v1)）
- 项目页：[data-scaling-laws.github.io](https://data-scaling-laws.github.io/)
- 代码：[Fanqi-Lin/Data-Scaling-Laws](https://github.com/Fanqi-Lin/Data-Scaling-Laws)

本笔记依据论文 HTML v1（v1 版本）和项目页写成，我没有运行代码或复现实验。

## 解决什么问题

NLP/CV 有 scaling law：数据越多、模型越大、算力越大，性能可预测地提升。机器人模仿学习是否也有类似规律？具体：

1. 策略泛化到**新物体**、**新环境**、**新环境+新物体**时，性能随训练物体数 / 环境数 / 演示数如何变化？
2. 在有限预算下，应该多收**环境**、多换**物体**，还是多收**重复演示**？
3. 能否用一套高效采集策略，训练出「**单任务策略，零样本部署到任意新环境/新物体**」？

## 方法

**数据采集**：用 **UMI 手持夹爪**（见 [datasets/umi.md](../datasets/umi.md)）在大量真实环境和物体上采集人类演示。变量定义：`M` 个环境、`N` 个物体、每个环境下每个物体采 `K` 条演示（`M × N × K`）。约 90% 的采集演示经过 SLAM 过滤后有效。

**任务**：主实验用 **Pour Water**、**Mouse Arrangement**，验证策略用 **Fold Towels**、**Unplug Charger**（4 个真实操作任务）。

**策略**：**Diffusion Policy**（CNN U-Net 噪声预测 + DDIM 推理 + 动作 chunk 重叠平均），视觉编码器用 **DINOv2 预训练 ViT-L/14 全量微调**。附录 C 有训练细节。

**评测**：只在**未见过的环境或物体**上测；用人工评分（把任务分成 2–3 个阶段，按标准给分，归一化到 0–1）作为主指标，同时记录成功率；每个设置严格多次 rollout（全程 15,000+ 次真机）。

## 主要发现

### 1）数据/环境/物体泛化遵循近似幂律

- 策略对**新物体**、**新环境**、**新环境+物体**的泛化性能，分别随着**训练物体数 `N`**、**训练环境数 `M`**、**训练环境-物体对 `M×N`** 近似呈**幂律（power law）**`Y = β · X^α`；
- 4.2 节在 log-log 坐标下线性拟合验证：6 个数据点（2^m, m=0..5）即可看到明显幂律趋势；论文也承认只有 6 个点，拟合三参数 `βX^α + Y∞` 统计上不充分；
- 附录 G.1 报告：MSE 与归一化分数在环境-物体对上是强相关（Pearson r = −0.98、Spearman ρ = −1.00），但单看物体泛化时 MSE 与真实性能相关性弱（r = −0.73），说明**MSE 不能完全替代真机评测**。

### 2）多样性远比演示数量重要（"Diversity is all you need"）

- 增加**环境数 / 物体数**比增加每个环境/物体的演示数有效得多；
- 固定 `M=16, N=64` 的 6,400+ 条演示设置，把演示总数从 64 变到 6,400：**两任务都在约 800 条演示时饱和**，再加几乎无收益；
- 在环境-物体对设置里（`M=N`）：8、16、32 对时性能分别在 **400、800、1600 条演示**处饱和；
- 结论建议：类似难度的任务，每个环境-物体对采 **50 条演示（K=50）** 就够；更难/更灵巧的任务可能需要更多（留作 future work）。

### 3）高效数据采集策略

由幂律 + 饱和点推出推荐配置：**尽可能多的环境，每个环境一个独特物体，50 条演示**。

- 例如 **32 个环境（32 个不同物体）× 50 条 = 1600 条演示**，就能训练出泛化到任意新环境 + 新物体的策略（论文报告约 **90% 成功率**）；
- 论文还给出外推预测：要达到归一化分数 0.99，可能需要约 1,191 个训练环境-物体对（留作 future work 验证）。

### 4）验证：4 个人一个下午 = 两个任务约 90% 成功率

把上述策略用到两个新任务 Fold Towels / Unplug Charger：4 名采集者**一个下午**采完（每个任务 32 个环境-物体对、每对 50 条演示），在 **8 个未见环境（每环境 2 个未见物体、每环境 5 次试验）** 评测：

| 任务 | 归一化分数 | 成功率 |
|---|---:|---:|
| Pour Water | 0.922 ± 0.075 | 85.0 ± 19.4% |
| Mouse Arrangement | 0.933 ± 0.088 | 92.5 ± 9.7% |
| Fold Towels | 0.95 ± 0.062 | 87.5 ± 17.1% |
| Unplug Charger | 0.887 ± 0.14 | 90.0 ± 14.1% |

- 论文还在**野外环境**（火锅店、咖啡馆、电梯、喷泉等）部署测试，泛化「出乎意料地好」（项目页视频；论文正文没有给具体数字）。

### 5）模型侧（§6）：视觉编码器比动作 U-Net 更值得 scale

在 Pour Water、32 个环境-物体对、50% 演示训练集上：

1. **预训练 + 全量微调都必要**：从头训 ViT-L/14 或冻结 DINOv2 特征，分数接近 0；LoRA（rank=8）不如全量微调；
2. **视觉编码器越大越好**：ViT-Small → ViT-Large，泛化稳步提升；
3. **动作扩散 U-Net 变大没用**：从 small 到 large（最大特征维度 512→2048），分数没有相应提升，最大 U-Net 甚至略降；作者猜测小 U-Net 容量已够，或者动作扩散还缺可 scale 的架构/算法。

## 局限

- **单任务策略**：每个任务单独训一个策略（Pour Water 一个、Mouse Arrangement 一个），不是多任务/语言条件 VLA；没有验证跨任务迁移；
- **任务数少**：4 个任务（2 个主实验 + 2 个验证），任务类型以桌面操作为主；
- **环境/物体定义依赖人工**：每个环境只放一个独特物体，与杂乱多物体的真实场景不同；随机化物体/环境分布如何影响幂律未充分展开；
- **幂律拟合点数少**：6 个数据点，幂律指数和饱和点的置信区间有限；
- **评测成本高**：依赖人工打分和上万次真机 rollout；MSE 代理与真实性能的相关性不稳定（物体泛化 r=−0.73）；
- **数据来自 UMI 手持夹爪**：本体是单臂夹爪 + 手持采集，双臂/灵巧手/移动操作未验证；约 90% 有效数据也意味着采集/过滤成本；
- **模型规模只测了 Diffusion Policy**：动作 U-Net scale 无收益的结论可能只适用于该架构，不代表 VLA/Transformer 动作头；
- **不是「数据越多越好」的完整 scaling law**：只考虑模仿学习、单任务、固定模型；没有把数据量和模型量、算力联合拟合。

## 我的分析

- **这是具身智能里少有的「干净、可操作」的实证结论**：核心信息可以一句话概括——**先铺环境/物体的多样性，每个环境-物体对 50 条演示，比在一个环境里收几千条更有用**。这对数据采集预算分配有直接指导意义（[DROID](../datasets/droid.md)、[AgiBot World](../datasets/agibot-world.md) 这类大规模多环境数据集的方向也被这篇的结论支持）。
- **和 [Diffusion Policy](2023-diffusion-policy.md) 的关系**：它用的是 DP 作为策略 backbone，但贡献不是算法而是**数据 scaling 的规律**；和 π0/π0.7 等 VLA 的关系是「单任务 scaling vs 跨任务预训练」两条路线——这篇告诉你**单任务靠数据多样性也能零样本泛化到任意物体/环境**，但代价是要覆盖足够多环境和物体。
- **"90% 来自一个下午"很有传播力，但要看清前提**：任务简单（倒水、放鼠标、折毛巾、拔充电器）、每任务 32 环境 × 50 演示 = 1600 条、单任务一个策略、评测 8 个环境 × 2 物体 × 5 次。它说明**在限定任务类型下**泛化没有想象中难，但不是「通用机器人一个下午搞定」。
- **模型侧的发现值得注意**：视觉编码器（DINOv2 ViT）需要预训练 + 全量微调且越大越好；动作扩散 U-Net 加大无用。这暗示性能瓶颈更多在**视觉/感知泛化**而不是动作生成容量——与后来 VLA 用大 VLM 做感知、小 action head 的趋势一致；但注意这篇只有 DP，换成 VLA/flow-matching 大模型结论可能不同。
- **和 UMI 的关系**：这篇是 UMI 手持夹爪的「杀手级应用」之一：用便宜手持设备在多个环境快速采集，而不是用昂贵机器人遥操作。这也回应了「机器人数据从哪来」的问题：**人手持夹爪在多样环境里采**，再 SLAM 过滤。
- **局限性对今天的启发**：单任务 -> 多任务/语言条件（VLA）是一个维度；环境简单（每环境一个物体）-> 杂乱场景是另一个维度；幂律在小样本上的拟合可信度低。后续如果要问「VLA 的数据 scaling law」，这篇的结论（多样性 > 重复）大概率仍成立，但需要重新在预训练/多任务范式下验证。

## 相关笔记

- 论文：[Diffusion Policy](2023-diffusion-policy.md)
- 模型/代码：[π0](../models/pi0.md)、[π0.7](../models/pi07.md)、[OpenVLA 代码笔记](../code/openvla.md)、[Octo 代码笔记](../code/octo.md)、[ACT 代码笔记](../code/act.md)、[RDT 代码笔记](../code/rdt.md)
- 数据/硬件：[UMI](../datasets/umi.md)、[DROID](../datasets/droid.md)、[AgiBot World](../datasets/agibot-world.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[Data Scaling Laws in Imitation Learning for Robotic Manipulation](https://arxiv.org/abs/2410.18647)，v1 2024-10-24，v4 2026-06-26；[HTML v1](https://arxiv.org/html/2410.18647v1)；ICLR 2025 (Oral)
- 项目页：[data-scaling-laws.github.io](https://data-scaling-laws.github.io/)（幂律、32 环境 × 50 演示、野外部署视频）
- 代码：[Fanqi-Lin/Data-Scaling-Laws](https://github.com/Fanqi-Lin/Data-Scaling-Laws)
- 数据来源：40,000+ 演示 / 15,000+ rollout、32 物体 × 120 演示 / 3,840 条（Pour Water 3,765、Mouse 3,820）、饱和点 400/800/1600、32×50 → 约 90%、Table 1（分数/成功率）、§6 模型侧结论均摘自论文 HTML v1 / 项目页。
