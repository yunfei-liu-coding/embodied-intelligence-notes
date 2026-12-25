---
type: model
title: "VLANeXt: Recipes for Building Strong VLA Models"
venue: "ICML 2026"
year: 2026
url: "https://arxiv.org/abs/2602.18532"
tags: [vla, design-study, recipe, libero, libero-plus, flow-matching, world-action-model, latent-action]
created: 2026-12-25
updated: 2026-12-25
---

# VLANeXt（VLANeXt Family）

VLANeXt 是南洋理工大学 S-Lab（Xiao-Ming Wu、Kang Liao、Chen Change Loy 等）联合中山大学、上海交大、商汤、ACE Robotics 的工作，2026-02-20 首次放到 arXiv（2602.18532，v2 2026-05-20 为 ICML 2026 核心论文，v6 2026-10-07 扩展为 Family 论文）。项目页：[dravenalg.github.io/projects/VLANeXt](https://dravenalg.github.io/projects/VLANeXt/)。

它是一篇**系统性 VLA 设计空间研究**：从 RT-2 风格的简单基线出发，在统一训练和评测协议下做 500+ 个核心设计实验，归纳出 **12 条关键 findings**，蒸馏出一个简单有效的配方 **VLANeXt**；之后再把配方扩展到四个新兴方向（模型 scaling、latent-action 预训练、latent predictive representation learning、world action modeling），形成六个变体的 **VLANeXt Family**。

- 核心论文：[VLANeXt: Recipes for Building Strong VLA Models](https://arxiv.org/abs/2602.18532)（ICML 2026）
- 扩展论文：[VLANeXt Family: A Systematic Study of VLA Models from Core Recipes to Emerging Paradigms](https://arxiv.org/abs/2602.18532)（v6）
- 项目页：[dravenalg.github.io/projects/VLANeXt](https://dravenalg.github.io/projects/VLANeXt/)
- 代码：[DravenALG/VLANeXt](https://github.com/DravenALG/VLANeXt)（读时 HEAD `c5d9b9a`，一个 codebase 六个变体，用配置切换）

本笔记依据论文摘要、项目页方法和结果表格写成，我没有运行代码或复现实验。

## 解决什么问题

VLA 领域 2026 年的一大问题是**碎片化**：各组的训练协议、backbone、数据、评测设置都不一致，很难判断哪些设计真的重要，哪些只是刷榜技巧。VLANeXt 想回答：

1. 在统一的训练/评测框架下，VLA 的哪些设计选择真正提升成功率？
2. 把这些选择组合起来能有多强？
3. 这些配方在模型放大、latent action 预训练、JEPA 式表示学习、世界动作模型等新范式下是否仍然成立？

## 核心架构

```text
多视角图像 + 语言指令 + 本体状态
        ↓
   Qwen3-VL-2B 多模态骨干（VLM）
        ↓ 可学习的 meta queries（soft layer-wise 连接）
   独立 policy module（DiT 式动作模块）
        ↓ flow matching + 频域正则
   动作块（action chunk）
```

- **VLM 骨干**：Qwen3-VL 系列（Base 用 2B）。
- **独立 policy module**：层数较深、与 VLM 用 soft layer-wise connection（软层级连接）通信。项目页说 "Learnable meta queries softly connect it to a dedicated policy module"。
- **动作建模**：flow matching 生成连续动作块；附加**频域损失（frequency-domain loss）**正则化动作轨迹（来自时间序列预测视角）。
- **Multi-view**：第三人称视角 + 腕部视角。
- **Proprioception**：本体状态输入 VLM（而不是只给 policy module）。
- **不使用历史图像**：项目页明确说简单加过去的图像在这个设置下没有提升。

## 核心研究：从 RT-2 基线到 VLANeXt（LIBERO Spatial 套件）

项目页 Table I 用 Spatial 套件做逐个消融（LIBERO / LIBERO-plus 平均）：

| 设计块 | 选择 | LIBERO | LIBERO-plus |
|---|---|---:|---:|
| RT-2 风格基线 | — | 19.8 | <5.0 |
| 策略模块 | 独立 Head | 30.2 | 16.6 |
| | 大 policy module | 64.4 | 34.0 |
| 动作块长度 | chunk 1 | 64.4 | 34.0 |
| | chunk 4 | 75.4 | 40.0 |
| | chunk 8 | 74.6 | 43.4 |
| 动作学习目标 | bin 分类 | 74.6 | 43.4 |
| | VQ-VAE 分类 | 58.8 | 36.5 |
| | 回归 | 85.4 | 48.4 |
| | DDIM | 80.0 | 48.3 |
| | Flow Matching | 80.0 | 45.0 |
| Backbone | PaliGemma | 69.8 | 18.9 |
| | LLaMA3.2 + SigLip | 80.0 | 45.0 |
| | Qwen3-VL-2B | 90.0 | 53.7 |
| | Qwen3-VL-4B | 95.8 | 64.8 |
| VLM-policy 连接 | Loose | 90.0 | 53.7 |
| | Tight | 90.0 | 55.4 |
| | Soft | 91.8 | 56.2 |
| 时间历史 | 当前帧 | 91.8 | 56.2 |
| | 历史帧 | 85.0 | 50.2 |
| 相机视角 | 第三人称 | 91.8 | 56.2 |
| | 第三人称 + 腕部 | 97.6 | 80.5 |
| 本体状态 | 无 | 97.6 | 80.5 |
| | 给 VLM | 98.0 | 87.7 |
| | 给 Policy | 96.2 | 83.4 |
| | 给两者 | 97.6 | 84.8 |
| 本体投影器 | Linear | 98.0 | 87.7 |
| | Transformer | 96.4 | 88.8 |
| | Transformer + MAE | 97.0 | 78.9 |
| 世界建模辅助 | 无 | 98.0 | 87.7 |
| | 有 | 98.0 | 90.3 |
| 频域损失 | 无 | 98.0 | 87.7 |
| | 有 | 99.0 | 93.1 |

（注意：这些是逐块、沿探索轨迹做的消融，块与块之间不是同一累积模型；表格来自项目页，细节在论文里。）

可以提炼出的大方向：

- **专用且够深的动作通路比"从头到尾一个 bin 分类头"强得多**（19.8 → 64.4）。
- **动作块（chunk）**比单步动作降误差/提鲁棒性明显，4 到 8 步合适。
- **强 VLM 骨干**（Qwen3-VL-4B 95.8 vs PaliGemma 69.8）和**多视角输入**（第三人称 + 腕部让 LIBERO-plus 从 56.2 到 80.5）是两个大贡献。
- **本体状态应当输入 VLM**，而不是只给 policy；投影器用 Linear 或 Transformer 差别不大。
- **频域正则**在 LIBERO-plus 上收益明显（93.1 vs 87.7），几乎零开销。
- **动作空间学习目标**上，回归/DDIM/Flow 都明显好于分类；Flow 与 DDIM 在 LIBERO 持平，细项看论文。
- **不需要历史图像**；作者认为简单堆历史帧无益，反而加计算。

## 核心结果

### LIBERO（四套件平均）

| 模型 | Spatial | Object | Goal | Long | 平均 |
|---|---:|---:|---:|---:|---:|
| Diffusion Policy | 78.3 | 92.5 | 68.3 | 50.5 | 72.4 |
| Octo | 78.9 | 85.7 | 84.6 | 51.5 | 75.1 |
| OpenVLA | 84.7 | 88.4 | 79.2 | 53.7 | 76.5 |
| π0 | 90.0 | 86.0 | 95.0 | 73.0 | 86.0 |
| SmolVLA | 93.0 | 94.0 | 91.0 | 77.0 | 88.8 |
| UniVLA | 96.5 | 96.8 | 95.6 | 92.0 | 95.2 |
| π0.5 | 98.8 | 98.2 | 98.0 | 92.4 | 96.9 |
| OpenVLA-OFT | 97.6 | 98.4 | 97.9 | 94.5 | 97.1 |
| **VLANeXt（Base）** | **99.0** | **99.2** | 96.6 | 94.8 | **97.4** |

- Base 平均 97.4%：在 Spatial/Object 最好，Goal/Long 略低于 π0.5/OpenVLA-OFT；总体最高。
- 注意 LIBERO 已经接近饱和，1–2 个点的差距需要谨慎；后续主要看 LIBERO-plus。

### LIBERO-plus（鲁棒性，训练只在 LIBERO）

| 模型 | 平均成功率 |
|---|---:|
| OpenVLA | 15.6 |
| WorldVLA | 25.0 |
| NORA | 39.0 |
| UniVLA | 42.9 |
| π0 | 53.6 |
| π0-Fast | 61.6 |
| OpenVLA-OFT | 69.6 |
| **VLANeXt（Base）** | **83.9** |

- VLANeXt 83.9%，比 OpenVLA-OFT 高 14.3 个点，不做任何针对扰动的训练。
- 分扰动看：Camera 90.4、Robot 65.7、Language 81.8、Light 95.9、Background 82.5、Noise 94.1、Layout 80.8；最弱的是 Robot（机器人本体/初始状态扰动，65.7%）和 Language（81.8%）。
- 这和 [LIBERO-Plus](../datasets/libero-plus.md) 笔记里"多数 VLA 在扰动下大幅掉点"的结论形成对照：多视角 + 本体条件 + 频域损失显著改善了分布外鲁棒性。

### 真实机器人

Franka 单臂 + Aloha 双臂，每个任务 20 次试验，**每个任务 50 条训练示范（先 DROID 预训练）**：

| 模型 | 单臂清桌 | 单臂开抽屉 | 双臂清桌 | 双臂举升 |
|---|---:|---:|---:|---:|
| OpenVLA-OFT | 7/20 | 7/20 | 5/20 | 9/20 |
| π0 | 10/20 | 8/20 | 10/20 | 13/20 |
| **VLANeXt** | **14/20** | **11/20** | **11/20** | **15/20** |

- 每项都优于 π0 和 OpenVLA-OFT，但试验次数只有 20 次/任务、任务数 4 个，统计置信度有限。

## VLANeXt Family：配方在新范式下的扩展

项目页说扩展研究检查配方在"模型容量先验、动作先验、语义先验、世界动力学先验"四方向是否仍有效；六个变体共享同一实现、训练入口和评测管线。

| 模型 | 骨干 | 方向 | LIBERO 四套件平均 |
|---|---|---|---:|
| VLANeXt-S | Qwen3.5-0.8B | 模型 scaling（小） | 96.7 |
| VLANeXt（Base） | Qwen3-VL-2B | 核心配方（ICML 2026） | 97.4 |
| VLANeXt-L | Qwen3-VL-4B | 模型 scaling（大） | 98.4 |
| VLANeXt-LAM | Qwen3-VL-2B | 隐动作预训练 | 97.6 |
| VLANeXt-JEPA | Qwen3-VL-2B | 隐预测表示学习 | 97.7 |
| VLANeXt-WAM | Wan2.2-TI2V-5B | 世界动作模型 | 98.2 |

### 各方向的发现

- **模型 scaling**（Table IX）：backbone 从 Qwen3.5-0.8B 到 Qwen3-VL-4B 整体上升（96.7 → 98.3/98.4），但不是单调的：Qwen3.5-4B 97.4 低于 2B 98.3；Qwen3-VL-8B 97.7 低于 4B 98.4。同一配方能跨规模用，但"更大一定更好"并不绝对。
- **Latent-action 预训练（LAM）**：用当前帧和未来帧学隐动作（VQ-VAE），再微调；Table VI 里 VICReg 96.9、VAE 96.8、VQ-VAE 97.6，vs 同样训练步数的纯动作基线 97.0（不过无预训练 10k 步 Baseline 是 97.4）。作者结论：**latent-action 约束本身有价值，单纯延长训练不能解释增益**；但增益在 LIBERO 这个饱和 benchmark 上只有零点几到 2 点。
- **JEPA 式表示学习**：同时预测未来的 DINOv3 特征和动作（Table VII）；预测**当前动作时域末端**的观测得 97.7%，预测 episode 末帧 96.6%，Emu3.5 tokenizer + DiT 目标 96.4%。结论：**预测目标要和动作 horizon 对齐**。
- **World action modeling（WAM）**：把 VLM 换成预训练 Wan2.2-TI2V-5B 视频生成骨干，联合学视频和动作（Table VIII）；只用动作的 Wan 基线 95.6%，联合视频 + 动作的 **Fast 连接 98.2%**，Joint 连接 97.6%。fast connection 把预测先验传给动作，但动作注意力不直接看向未来视频 token。
- **配方的每个成分在新范式里仍有贡献**（Table V）：去掉 chunking、多视角、flow matching、本体状态、频域损失都会掉，不同变体掉的幅度不同（比如 LAM 去掉多视角掉 11.8 点、去掉 chunk 掉 9.8 点；WAM 去掉多视角掉 8.3 点）。

## 局限

- **核心 benchmark 是 LIBERO / LIBERO-plus**。LIBERO 已经饱和（Base 97.4、L 98.4，S 也 96.7），在饱和区间上比较难以说明模型在更难任务上的绝对能力；LIBERO-plus 提供了鲁棒性视角，但仍是一个仿真套件。
- **真实实验规模小**。4 个任务、每个 20 次试验、50 条示范（DROID 预训练后），不足以确认相对 π0/OpenVLA-OFT 的优势统计显著或能泛化到更多场景。
- **统一协议 vs 外部数字**。论文比较的 π0/π0.5 等数字来自各论文原始报告或作者自己重训（项目页说 comparisons are those reported in the paper）；不同模型训练数据、步数、评估细节不同，横向排名要谨慎。
- **扩展论文主要是"配方能否迁移"**。Family 变体在 LIBERO 上的提升幅度很小（96.7–98.4 区间），不少结论（LAM/JEPA/WAM 增益）可能是 benchmark 饱和后的噪声级差异，需要更难的任务验证。
- **模型规模仍然小**。VLANeXt-L 用 4B VLM + policy module；论文没有大规模 scaling 到几十 B 或更大数据，scaling 结论限于 0.8B–8B 骨干和 LIBERO 数据。
- **没有单列推理延迟和训练成本**。VLM + DiT + 多视角 + 5 步/多步 flow matching 的实际控制频率未在项目页量化（和 MolmoAct2 的 180 ms、Xiaomi-Robotics-1 的 10.5B 可比性未知）。
- **频域损失依赖动作轨迹格式**。频率域正则需要对动作块做变换，对动作空间表示（绝对/相对、关节/末端）较敏感；不同机器人或动作频率下是否同样有效还需看论文消融。
- **WAM/JEPA/LAM 变体没有真机验证**。这些变体的评估都在 LIBERO 上；把 Wan2.2-5B 这种视频生成骨干用于真实高频率操作的控制延迟和稳定性未验证。

## 我的分析

- **这篇论文最大价值是"消融研究的可读性"**。VLANeXt 把从 RT-2 基线到强 VLA 的每个设计选择用同一套训练/评测协议摊开，让"什么重要"变得可比较：专用深 policy module、chunking、强 VLM、多视角、本体条件进 VLM、flow matching、频域正则。这种系统化研究对工程复现非常有用，比单独报一个高分更有长期价值。
- **结论和 [SmolVLA](smolvla.md)/[π0](../models/pi0.md) 等一脉相承但更"工程化"**：它没有提出全新的范式，而是把 2024–2026 年 VLA 的常见设计逐一验证，给出一个"简单 yet effective"的配方，说明强 VLA 不一定需要新范式堆叠。
- **"本体进 VLM + 多视角 + 频域损失"对 LIBERO-plus 的增益很显著**（83.9 vs OpenVLA-OFT 69.6、π0 53.6）。这和 [LIBERO-Plus](../datasets/libero-plus.md) 笔记里"相机/机器人扰动最致命、多数模型掉到 <30%"的结论直接呼应；多视角让 wrist view 补上相机和机器人扰动下的遮挡/偏移，本体进 VLM 让模型感知到自身状态变化。这一点对真实部署鲁棒性有直接启发。
- **Family 部分揭示"benchmark 饱和"问题**：在 LIBERO 97–98 区间，LAM/JEPA/WAM 的增益只有 ~0.3–0.8 个点，个别变体还掉。作者诚实地给出"latent-action 约束有价值"（97.6 vs 97.0 matched duration），但这类结论只有在更难 benchmark（如 RoboCasa、VLABench、真机长期任务）上才能检验。不能把 Family 的排名当成新范式优劣的定论。
- **和 [Xiaomi-Robotics-1](xiaomi-robotics-1.md)/[MolmoAct 2](molmoact2.md) 的定位差异**：那两篇在拼数据规模和工程开放；VLANeXt 是学术界的"设计空间解剖 + 小模型验证"，不依赖 10 万小时数据或重型 infra，适合作为理解 VLA 架构选择的参考和复现起点（代码开源、一个 codebase 六配置）。
- **值得借鉴的细节**：用 meta queries 做 VLM-policy 的 soft connection；predict horizon-final DINOv3 特征而不是 episode-final；WAM 的 fast connection 让动作不为未来视频 token 支付注意力；本体用 Linear/Transformer 投影即可。这些小点都可以直接搬。
- **疑问/待检**：Table I 的逐块消融不是完整累积模型（比如回归 85.4 在 LIBERO 比 Flow 80.0 高，但最后 Base 用 Flow 还是 97.4？），要看论文正文确认每一步是在哪个配置上做消融；跨论文比较数字（π0.5 96.9 等）来自不同设置，需要审慎。

## 相关笔记

- 专题：[VLA 概述](../topics/vla.md)、[World Action Models 概述](../topics/wam.md)、[动作输出方式](../topics/action-output.md)
- 模型：[π0](pi0.md)、[π0.5](pi05.md)、[OpenVLA](../code/openvla.md)、[OpenVLA-OFT](../code/openvla-oft.md)、[SmolVLA](smolvla.md)、[MolmoAct 2](molmoact2.md)、[Xiaomi-Robotics-1](xiaomi-robotics-1.md)、[Fast-WAM](fast-wam.md)、[LingBot-VA](lingbot-va.md)
- 评测：[LIBERO](../datasets/libero.md)、[LIBERO-Plus](../datasets/libero-plus.md)
- 论文：[RT-2](../papers/2023-rt2.md)、[Diffusion Policy](../papers/2023-diffusion-policy.md)、[FAST](../papers/2025-fast.md)

## 来源

- 核心论文：[VLANeXt: Recipes for Building Strong VLA Models](https://arxiv.org/abs/2602.18532)，v1 2026-02-20，v2 2026-05-20；ICML 2026
- 扩展论文：[VLANeXt Family: A Systematic Study of VLA Models from Core Recipes to Emerging Paradigms](https://arxiv.org/abs/2602.18532)，v6 2026-10-07
- 项目页：[dravenalg.github.io/projects/VLANeXt](https://dravenalg.github.io/projects/VLANeXt/)（含 Table I–IX、代码配置链接、真实实验视频）
- 代码：[DravenALG/VLANeXt](https://github.com/DravenALG/VLANeXt)，HEAD `c5d9b9a`
