---
type: model
title: "DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos"
venue: "arXiv 2602.06949"
year: 2026
url: "https://arxiv.org/abs/2602.06949"
tags: [world-model, wam, latent-action, human-video, egocentric, video-diffusion, distillation, real-time, nvidia]
created: 2026-12-25
updated: 2026-12-28
---

# DreamDojo：用 44k 小时第一人称人类视频预训练通用机器人世界模型

DreamDojo 是 NVIDIA 等机构的工作（第一作者 Shenyuan Gao，合作者包括 William Liang、Kaiyuan Zheng、Seonghyeon Ye、Sihyun Yu、Kaichun Mo、Jiannan Xiang、Jitendra Malik、Pieter Abbeel、Ming-Yu Liu、Yuke Zhu、Joel Jang、Linxi "Jim" Fan 等；NVIDIA、HKUST、UC Berkeley 等），论文标题 *DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos*，2026-02-06 放到 arXiv（2602.06949 v1）。

它的核心主张：**世界模型要泛化到开放世界，必须靠大规模人类视频预训练**。DreamDojo 基于 Cosmos-Predict2.5 视频扩散模型，在 **44k 小时第一人称人类视频**（DreamDojo-HV）上用**连续 latent action** 做统一代理动作预训练，再在少量目标机器人数据上后训练；最后用 Self Forcing 式蒸馏把推理加速到 **10.81 FPS 实时**（640×480，任意时长自回归），支持实时遥操作、策略评估和在线 model-based planning。

- 论文：[DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos](https://arxiv.org/abs/2602.06949)（[HTML v1](https://arxiv.org/html/2602.06949v1)）
- 项目页：[dreamdojo-world.github.io](https://dreamdojo-world.github.io)
- 代码：[NVIDIA/DreamDojo](https://github.com/NVIDIA/DreamDojo)（2026-12-25 查 `HEAD` 为 `02f119b`）
- 另见：[UMI](../datasets/umi.md)（第一人称/手持数据采集）、[WAM 概述](../topics/WAM概述.md)

本笔记依据论文 HTML v1 和项目页写成，我没有运行代码或复现实验。

## 解决什么问题

机器人世界模型的两个瓶颈：

1. **数据覆盖不足**：机器人真机数据只有几千小时、场景/物体/技能有限；要模拟 dexterous、contact-rich 的开放世界任务，需要互联网级视频；
2. **动作标签稀缺**：人类视频没有机器人动作标签；不同机器人 action 空间又不同，无法用统一动作条件在人类视频上预训练。

## 方法

### 1）DreamDojo-HV 数据集（44k 小时）

- 总计 **44,711 小时**（约 44k h）第一人称人类视频；其中 DreamDojo-HV 43,827 小时；
- 含 **>9,869 个场景、6,015 个任务、43,237 个物体**；
- 数据源：三份第一人称人类数据混合（in-lab 55h、EgoDex 829h、DreamDojo-HV 43,827h；补充 Ego4D 等）；
- 论文口径（Table 1）：相比此前最大世界模型数据集，时长 **15×**、技能 **96×**、场景 **2,000×**；1,135k 个任务片段；
- 用 GPT 生成全局语言标注来估计技能/场景多样性。

### 2）模型架构（基于 Cosmos-Predict2.5）

- 基础：**Cosmos-Predict2.5** 潜空间视频扩散 DiT（WAN2.2 tokenizer，时间压缩比 4；flow matching 训练；text + timestep 条件注入每个 DiT block）；
- 两个尺寸：**DreamDojo-2B** 与 **DreamDojo-14B**（据论文，14B 物理正确性与动作跟随更强）；
- **动作条件的两项关键改动**：
  1. **Relative action（相对动作）**：不用绝对关节姿态，改成以每个 latent frame 起点（每 4 个 timestep）为基准的相对动作，压缩动作空间、降低建模难度；
  2. **Chunked action injection（动作分块注入）**：因为 WAN2.2 tokenizer 时间压缩比是 4，1 个 latent frame 对应 4 个像素帧，所以把连续 4 个动作 `a^{t:t+4}` 拼成一块，注入对应 latent frame；显式对齐动作与 latent 的时间因果，减少 causality confusion；
- **Temporal consistency loss**（λ=0.1）：约束相邻 latent 帧的预测速度差与真实速度差一致，提升长时程稳定性。

### 3）连续 latent action 作为统一代理动作

- 受 Gao et al. 2025 的连续 latent action 启发，训练一个**潜动作模型**：700M 参数 spatiotemporal Transformer，24 个 encoder block 提取帧间 latent action + 24 个 decoder block 做前向动力学预测；latent action 维度 **32**；
- 训练 400k steps、batch 256，数据 = 三份人类视频 + 自采机器人数据（Unitree G1、Fourier GR-1、AgiBot、YAM）；随机时间下采样 {1,2,3,4}，320×240；
- **信息瓶颈**设计让 latent action 解耦出语义动作；跨数据集按相似 latent action 分组 retrieve 后，可以看到不同本体做同类动作（Fig. 3）；
- 好处：人类视频没有动作标签也能提供「动作 → 未来」的训练信号；连续 latent 空间比离散 token 更利于跨本体迁移和后续适配到机器人动作空间。

### 4）预训练与后训练

- **预训练**：2B/14B 两个版本各训练 140k steps，effective batch 1024，**256 张 NVIDIA H100**；视频裁成 13 帧序列，文本条件固定为空；
- **Post-training**：在目标机器人数据（Fourier GR-1、Unitree G1、AgiBot、YAM）上全参数微调；目标机器人视频约 10 Hz 采样，clip 长 13，第一帧作条件帧，12 步相对动作；重新初始化 action MLP 第一层以匹配目标动作空间；默认 128 H100、50k steps、batch 512。

### 5）蒸馏：实时自回归

- 目标：让模型能**流式自回归**实时运行，用于 live teleoperation 和在线 planning；
- 基于 **Self Forcing** 范式：teacher（DreamDojo-2B，双向 attention，固定 horizon，约 50 步去噪）→ student（同权重，因果 attention，滑动窗口 12 帧）；
- 两阶段蒸馏（warmup 生成 10k ODE 轨迹、训练 10k iterations 等）；
- 结果：student 在 GR-1 Long Eval（600 帧/1 分钟）上接近 teacher，**单张 H100 上 10.81 FPS**（teacher 2.72 FPS，约 4×），且能自回归任意时长、保留长程一致性（Table 6）。

## 实验与结论

**评测集**（以 Fourier GR-1 为主要目标本体）：

- **In-lab Eval**（室内新物体/新动词，54 小时级自采）；
- **EgoDex Eval**（Apple Vision Pro 录的灵巧操作，829 小时中抽取）；
- **DreamDojo-HV Eval**（人类视频中同类物体/交互的复现）；
- **Counterfactual Eval**（反事实动作，如拍玩具、伸手但没碰到）；
- **EgoDex-novel Eval / DreamDojo-HV-novel Eval**：用 Gemini 2.5 Flash Image（Nano Banana）改背景后的 OOD 评测各 25 条。

**指标**：PSNR / SSIM / LPIPS（未蒸馏模型生成 100 条 49 帧视频），加上人偏好评测（12 名志愿者，50 个样本，物理正确性 / 动作跟随，Table 4）。

### 动作条件消融（Table 2，EgoDex Eval）

| 条件方式 | PSNR↑ | SSIM↑ | LPIPS↓ |
|---|---:|---:|---:|
| 不预训练（直接 post-train） | 19.952 | 0.787 | 0.219 |
| action-free 预训练（被动预测未来视频） | 19.924 | 0.783 | 0.222 |
| **latent action**（本文） | 20.344 | 0.790 | 0.214 |
| MANO 手部姿态（理想采集，需额外设备） | 20.474 | 0.795 | 0.211 |

- 结论：latent action 在模拟质量上接近理想 MANO 条件，且**最可扩展**（不需要动作捕捉设备）；action-free 预训练帮助有限，说明「带动作条件的预训练」对交互/因果理解更关键。

### 数据混合消融（Table 3）

- 加入更多人类数据集，OOD 场景和反事实动作上的表现**单调提升**（例如 DreamDojo-14B 在部分指标到 21.413 PSNR / 0.788 SSIM）；说明 scaling 人类视频持续有效。

### OOD 泛化（人偏好评测，Table 4；EgoDex-novel + DreamDojo-HV-novel）

| 模型对 | 物理正确性 | 动作跟随 |
|---|---:|---:|
| Cosmos-Predict2.5 vs DreamDojo-2B | 62.50% vs 73.50% | 63.45% vs 72.55% |
| Cosmos-Predict2.5 vs DreamDojo-14B | 62.50% vs 72.50% | 63.45% vs 65.53% |

- DreamDojo-2B 在物理正确性和动作跟随上都明显优于没做人类视频预训练的 Cosmos-Predict2.5；14B 又优于 2B。

### 架构/损失消融（Table 5，GR-1 Val / Counterfactual Eval）

| 改动 | GR-1 Val PSNR | Counterfactual PSNR |
|---|---:|---:|
| 基础 | 16.199 | 19.448 |
| + relative action | 16.522 | 19.482 |
| + chunked injection | 17.626 | 20.783 |
| + temporal consistency | **17.630** | **20.980** |

- 相对动作、动作分块注入、时序一致性损失都有效，其中 chunked injection 提升最大（+1.1 PSNR on GR-1 Val）。

### 蒸馏后泛化（Table 7）

- 用「有预训练 vs 无预训练」两个 teacher 蒸馏出的 student，在 In-lab / EgoDex / DreamDojo-HV / Counterfactual 四个评测上，有预训练的 student 全面更好（如 In-lab 20.733 vs 20.304、EgoDex 19.313 vs 19.119），说明**人类视频预训练的泛化收益能被蒸馏保留**。

### 下游应用（§4.7）

1. **策略评估（Policy evaluation）**：用 AgiBot 水果装袋任务（20 个场景，梨/芒果/香蕉/杨桃，5 个水果=100% 成功）训练单视角 state-free GR00T N1.5 变体，用不同 checkpoint 真机 rollout；同一初始帧用 post-trained DreamDojo-2B 模拟整个约 80 秒流程，人评一致标准打分。结果：DreamDojo 模拟成功率与真实成功率 **Pearson r = 0.995**，排名一致性 **MMRV = 0.003**——世界模型可作为可靠的策略评估模拟器。
2. **在线 model-based planning**：10 个 AgiBot 水果装袋场景，集成 5 个 policy checkpoint 产生多样动作提案，送给蒸馏版 DreamDojo 预测未来视频轨迹并选优（test-time 改进）；论文给了成功率提升定性/图示结果。
3. **实时遥操作（Live teleoperation）**：DreamDojo-2B 蒸馏版部署在单张 **RTX 5090**，接 **PICO VR 控制器**采集 G1 上半身动作，实时生成虚拟 G1 的观测。

## 局限

- **不是 policy，只是世界模型**：需要外部策略/遥操作提供动作；自身不做决策（planning 用的是外部 policy ensemble + 世界模型选优）；
- **后训练仍需目标机器人数据**：虽然量可以小，但 GR-1/G1/AgiBot/YAM 的动作空间适配仍需真机数据；
- **像素级输出成本高**：实时版 640×480、10.81 FPS 仍需一张 H100/5090 级 GPU；训练 2B/14B 用 256 H100 预训练 + 128 H100 后训练，复现门槛高；
- **评测以 PSNR/SSIM/LPIPS + 人偏好为主**：这些指标衡量视觉相似度/人偏好，不直接等于机器人控制精度；物理正确性只是人评 73% 左右，仍会出错；
- **long-horizon 一致性**：teacher 1 分钟 rollout 的 PSNR 14.086 / LPIPS 0.412 本身不高，蒸馏后 13.146 / 0.485 有退化（Table 6），长时程误差累积仍在；
- **人类视频与机器人本体 gap**：预训练靠 latent action 弥合，但 MANO 理想条件仍略高于 latent action；跨越巨大本体差异（如灵巧手 vs 夹爪）时 latent action 是否语义对齐未完全验证；
- **依赖 Cosmos-Predict2.5 / WAN2.2 tokenizer**：继承视频生成模型的偏见和计算成本；文本条件在预训练中被置空，语言可控性弱；
- **反事实/接触物理**：counterfactual 评测显示这仍是难点（虽然比 baseline 好）。

## 我的分析

- **DreamDojo 的最强点是把「互联网规模人类视频」真正变成了世界模型的动作条件数据**：以前人类视频只能做表征学习/预训练 VLA；DreamDojo 用**连续 latent action** 把它变成「(frame, latent action) → future frames」的监督，而且验证了 latent action 条件接近 MANO 真值条件（20.344 vs 20.474 PSNR），这比 action-free 预训练（19.924）强。这直接回答了「没有动作标签怎么学动力学」的问题。
- **和 [Cosmos](cosmos.md) / [Cosmos 3](cosmos3.md) 的关系**：DreamDojo 建在 Cosmos-Predict2.5 之上，但它不是 NVIDIA 主线的通用 World Foundation Model，而是「**以人类视频预训练 + 目标本体后训练**」的机器人世界模型；Cosmos 3 是 omnimodal 通用模型（含动作/逆动力学）。DreamDojo 可以看作 Cosmos 谱系里偏「human-video scaling + robot post-train + real-time」的分支。
- **和 [Mundo](mundo.md)、[Puffin-World](puffin-world.md) 的对比**：
  - Mundo/Puffin-World 处理**场景级 3D 世界**（几何/物理状态、相机可控），不学机器人动作策略；
  - DreamDojo 处理**动作条件下的未来视频**（给定机器人动作预测未来观测），目标是机器人世界模型 + 策略评估/规划；
  - 三者可以互补：Mundo 提供可执行物理场景，DreamDojo 提供动作条件视频渲染/预测，Puffin 提供 3D/视觉先验。
- **实时蒸馏（10.81 FPS）是工程上的关键一步**：世界模型要进入闭环（遥操作、planning），慢的扩散模型无法用。DreamDojo 用 Self Forcing + 因果 attention 把双向 50 步 teacher 变成 4 步自回归 student，并用 Table 6/7 证明速度与质量的权衡是可接受的。这是 2026 年 WAM（[Fast-WAM](fast-wam.md)、[Cosmos Policy](cosmos-policy.md)）共同追求的方向。
- **策略评估 r=0.995 很亮眼，但要谨慎解读**：它是在单一的 AgiBot 水果装袋任务 + GR00T N1.5 系列 checkpoint 上测的（20 场景），说明「同任务、同初始帧、不同 checkpoint」的相对排名可以模拟；不代表跨任务/跨本体的普遍策略评估能力。不过 MMRV=0.003 说明排序一致性很好，对「用世界模型做评测」是强证据。
- **局限的本质**：DreamDojo 仍然是**像素空间生成式世界模型**，它的输出是视频而非状态；对长时程误差、物理接触、文本/语言条件仍弱。真正闭环做 policy 时，要么用它的预测做 planning（如 §4.7），要么把它的特征/先验蒸馏进策略（类似 WAM / VLA 路线）。

## 相关笔记

- 世界模型：[Mundo](mundo.md)、[Puffin-World](puffin-world.md)、[Cosmos](cosmos.md)、[Cosmos 3](cosmos3.md)、[Genie](genie.md)
- WAM：[Cosmos Policy](cosmos-policy.md)、[Fast-WAM](fast-wam.md)、[Lingbot-VA](lingbot-va.md)、[UWM](uwm.md)、[UVAM / UVA](uvam.md)、[Kairos](kairos.md)
- 论文/模型：[GR-1](gr1.md)、[World Models](../papers/2018-world-models.md)、[PlaNet](../papers/2019-planet.md)、[Dreamer](../papers/2020-dreamer.md)、[Dyna](../papers/1991-dyna.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos](https://arxiv.org/abs/2602.06949)，v1 2026-02-06；[HTML v1](https://arxiv.org/html/2602.06949v1)；Table 1–7、§3–§4、§4.7
- 项目页：[dreamdojo-world.github.io](https://dreamdojo-world.github.io)（Highlights、方法概述、应用 demo）
- 代码：[NVIDIA/DreamDojo](https://github.com/NVIDIA/DreamDojo)（`HEAD` `02f119b`，2026-12-25 查询）
- 数据来源：44,711 小时、9,869 场景、6,015 任务、43,237 物体、10.81 FPS、Pearson r=0.995 / MMRV=0.003 等均摘自论文 HTML v1 与项目页。
