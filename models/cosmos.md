---
type: model
title: "Cosmos World Foundation Model Platform for Physical AI"
venue: "arXiv 2501.03575"
year: 2025
url: "https://arxiv.org/abs/2501.03575"
tags: [world-model, wam, video-diffusion, autoregressive, tokenizer, nvidia, physical-ai, open-weight]
created: 2026-12-25
updated: 2026-12-28
---

# Cosmos（Predict1）：面向 Physical AI 的世界基础模型平台

Cosmos 是 NVIDIA 的世界基础模型（World Foundation Model, WFM）平台工作，论文标题 *Cosmos World Foundation Model Platform for Physical AI*，2025-01-07 放到 arXiv（2501.03575，v3 2025-07-09）。这是 Cosmos 系列的第一代（Cosmos-1.0 / Cosmos-Predict1）；后续有 Predict2/2.5（[DreamDojo](dreamdojo.md) 的底座）和 2026 年的 [Cosmos 3](cosmos3.md)（omnimodal MoT）。

论文把「世界基础模型」定位为**通用世界模型**：在互联网视频上预训练，之后可以微调成面向不同 Physical AI 场景（机器人、自动驾驶、相机可控生成）的定制世界模型。平台开放了四块：**视频数据 curation 流程、预训练 WFM、后训练示例、视频 tokenizer**；模型 open-weight、代码开源。

- 论文：[Cosmos World Foundation Model Platform for Physical AI](https://arxiv.org/abs/2501.03575)（[HTML v1](https://arxiv.org/html/2501.03575v3)）
- 项目页：[research.nvidia.com/labs/cosmos-lab/cosmos-predict1](https://research.nvidia.com/labs/cosmos-lab/cosmos-predict1/)
- 代码：[nvidia-cosmos/cosmos-predict1](https://github.com/nvidia-cosmos/cosmos-predict1)（2026-12-25 查 `HEAD` 为 `724daa1`）
- 相关：[Cosmos 3](cosmos3.md)（2026，omnimodal 世界模型）、[Cosmos Policy](cosmos-policy.md)（2026，视频世界模型做机器人策略）

本笔记依据论文 HTML v1（v3 版本）、项目页和公开资料写成，我没有运行代码或复现实验。

## 解决什么问题

NVIDIA 的核心论点：**Physical AI（机器人、自动驾驶）需要先在数字世界里训练**——需要「自己的数字孪生（policy model）」和「世界的数字孪生（world model）」。但通用世界模型只有在大规模、多样、动力学丰富的视频上预训练，再针对具体 setup 微调，才可能覆盖真实世界的物理与场景。

现有视频生成模型的问题：

1. 训练数据杂、冗余，缺「动力学丰富 + 高质量」的筛选；
2. 视频 tokenization 是高压缩率下的难点（时间 + 空间压缩，既要重建质量又要 token 数少）；
3. 没有统一提供「预训练 → 后训练（相机/机器人动作/自动驾驶）」的完整平台；
4. 机器人动作/相机位姿/多视角等控制信号如何注入，缺少系统实践。

## 平台组成

### 1）数据 curation 流水线（约 20M 小时 → 100M clips）

- 从约 **20M 小时**、720p–4k 的原始视频出发；
- 切分成 **约 100M 个 2–60 秒 clips**；
- 流程：shot detection（镜头切分）、transcoding（GPU H.264 硬件编解码）、多级过滤（motion 过滤、visual quality、text overlay、video type）、标注、去重、sharding；
- 用内部 VILA-13B 视频 caption 模型每 256 帧生成一段描述（平均约 97 词）；
- 视频主题分布：自然/自然现象约 20%、人/物体交互/操作 16%、空间感知与导航 16%、人体动作与活动 10%、第一人称 8%、动态相机运动 8%、合成渲染 4%、其他 7%。

### 2）Cosmos Tokenizer

- 连续 tokenizer（CV，输出连续向量，供扩散/flow 模型）与离散 tokenizer（DV，输出整数，供自回归模型）；
- 图像压缩率 8×8、16×16；视频压缩率 4×8×8、8×8×8、8×16×16（T×H×W）；
- 编码器-解码器轻量结构，Cosmos-0.1 用 AE，离散版用 FSQ 量化；
- 论文宣称重建质量比现有 tokenizer 高（DAVIS 上 PSNR +4 dB），速度快至 12×，单张 A100 80GB 可一次编码 8 秒 1080p / 10 秒 720p 视频。

### 3）预训练 WFM（两类）

**A. Diffusion-based WFM**（DiT + flow matching，连续 token）：

- 7B：`Cosmos-1.0-Diffusion-7B-Text2World` → 微调成 `...-Video2World`；
- 14B：`Cosmos-1.0-Diffusion-14B-Text2World` → `...-Video2World`；
- 配套 `Cosmos-1.0-PromptUpsampler-12B-Text2World`（文本 prompt 增强）；
- 输入：文本 prompt 和/或视频（作为条件），输出未来视频。

**B. Autoregressive-based WFM**（next-token prediction，离散 token）：

- 4B → 5B-Video2World；12B → 13B-Video2World；
- 配套 `Cosmos-1.0-Diffusion-7B-Decoder-DV8x16x16ToCV8x8x8` 把离散 token 解码成高质量连续画面；
- 推理优化：论文报告可做到 **10 FPS 实时**视频生成（10 帧 < 1 秒）；
- 局限：自回归模型会出现「物体从下方突然出现」的失败；在 100 条 Physical AI 输入的评测里，小模型（4B/5B）单帧条件失败率高（7% / 2%），大模型（12B/13B）更稳（2% / 3% → 单帧、9 帧条件 0%–3%）。

所有 WFM 用**约 10,000 张 NVIDIA H100、训练 3 个月**。

### 4）后训练（Post-training）示例

- **相机可控生成（6.1）**：用 DL3DV-10K 微调 `Cosmos-1.0-Diffusion-7B-Video2World-CameraCond`；对比 CamCo（RealEstate10K 500 样本）：Cosmos 生成 57 帧，CamCo 只能 14 帧（下采样比较）；论文口径是 Cosmos 的轨迹对齐与视频生成质量更好、CamCo 常生成不可估姿的轨迹；
- **机器人操作（6.2）**：两个任务——
  1. **instruction-based video prediction**：输入当前帧 + 文本指令（T5 embedding 通过 cross-attention 注入），输出机器人执行指令的未来视频；
  2. **action-based next-frame prediction**：输入当前帧 + 7 维末端动作 `(Δx, Δy, Δz, Δθr, Δθp, Δθy, Gripper)`（按 OpenVLA 约定），输出下一帧；动作通过加到 DiT 的 timestep embedding 上注入；在 **BridgeData V2**（约 20,000 episodes、320×256、5 FPS）上微调，对比 IRASim-Action：

| 方法（Bridge, 100 episodes） | PSNR↑ | SSIM↑ | Latent L2↓ | FVD↓ |
|---|---:|---:|---:|---:|
| IRASim-Action | 19.13 | 0.64 | 0.38 | 593 |
| Cosmos-1.0-Autoregressive-5B-Video2World-Sample-ActionCond | 19.95 | 0.80 | 0.36 | 434 |
| **Cosmos-1.0-Diffusion-7B-Video2World-Sample-ActionCond** | **21.14** | **0.82** | **0.32** | **190** |

  指令条件视频预测也在 Cosmos-1X 数据集上做了人评，两个微调模型在 4 个维度上都优于 VideoLDM-Instruction。
- **自动驾驶（6.3）**：用内部 Real Driving Scene (RDS) 数据集（约 360 万条 20 秒环视视频）做多视角驾驶世界模型；Table 24/25 中，多视角生成 FID 32.16 / FVD 210.23，明显优于 VideoLDM-MultiView（60.84 / 884.46），多视角一致性 TSE/CSE 也更好（0.68/2.11 vs 1.24/6.48）。

### 5）评估与 guardrails

- 3D consistency：用 Sampson error、相机位姿估计成功率、新视角插值一致性等衡量生成视频的 3D 合理性；
- physics alignment：用视频里动力学是否符合物理规律评估；
- guardrails：pre-guard（关键词屏蔽 + Aegis guardrail）与 post-guard（视频内容安全过滤 + 人脸模糊），还有 red team。

## 局限

- **不是机器人策略**：Cosmos 是「世界模型平台」，输出是视频；做机器人操作时需要外部 policy 提供动作，再把动作喂给 world model；论文的机器人实验也只是 next-frame prediction / instruction-conditioned video，不是闭环控制成功率；
- **动作条件维度有限**：Bridge 的动作是 7 维末端增量 + 夹爪，来自 OpenVLA 约定；高维关节/灵巧手/多本体动作未覆盖；这也是后来 [DreamDojo](dreamdojo.md) 用 latent action + 目标机器人后训练补的部分；
- **生成质量与物理正确性仍有限**：论文自己说评估 nontrivial、只覆盖 3D consistency 和 physics alignment；自回归模型有物体凭空出现的失败；扩散 7B 在机器人数据上比 AR 好（FVD 190 vs 434）；
- **训练成本巨大**：10,000 H100 × 3 个月；
- **数据是内部收集 + 公开数据混合**：100M clips 的 curation 流水线可复现性受数据许可、过滤、VLM caption 成本影响；
- **相机/动作/多视角控制依赖微调**：不同控制信号要单独 post-train；没有统一的条件接口；
- **缺少真机闭环/规划实验**：没有展示用 WFM 直接做机器人规划或在线控制的成功率；这部分是后续 [Cosmos Policy](cosmos-policy.md)（2026）等工作补的；
- **世界模型价值观/安全**：guardrails 是必要的，但也说明视频世界模型可能生成有害/危险内容；
- **后续被 Cosmos 3 统一/取代**：作为 2025 初代平台，它更像「基座 + 配方 + 工具链」的论文，而不是单一 SOTA 模型。

## 我的分析

- **Cosmos 的贡献是「平台化」而不是某个单点算法**：它把数据 curation → tokenizer → 预训练（扩散 + 自回归两族）→ 后训练（相机/机器人/驾驶）→ 评估 → guardrails 的完整链路做成了 open-weight 套件。对具身智能从业者，它的价值在于：**你可以拿 Cosmos 的预训练视频世界模型，在自己机器人数据上做动作条件后训练**——[DreamDojo](dreamdojo.md) 正是这么做的（底座是 Cosmos-Predict2.5）。
- **扩散 vs 自回归的对比很有信息量**：2025 年时扩散 WFM 质量更好（机器人 action-based FVD 190 vs AR 434），但 AR 有 LLM 权重继承和推理速度潜力；Cosmos 的 Table 10 把两条线都放出来。到 2026 年的 [Cosmos 3](cosmos3.md)，NVIDIA 转向 omnimodal Mixture-of-Transformers（Edge 2B/Nano 8B/Super 32B），这说明单靠「视频扩散 + 后训练」不够，需要统一理解/生成/动作。
- **和 [DreamDojo](dreamdojo.md) 的关系**：Cosmos（2025）是通用平台 + 少量机器人后训练示例；DreamDojo（2026）在 Cosmos-Predict2.5 基础上用 44k 小时人类视频 + latent action 做大规模预训练，再在 GR-1/G1/AgiBot/YAM 上后训练。两者是「基座 → 垂直化」的关系；DreamDojo 的 action-based next-frame 任务正是 Cosmos 6.2 的加强版。
- **和 [Mundo](mundo.md)/[Puffin-World](puffin-world.md) 的对比**：Cosmos 是**端到端像素生成**的世界模型（给动作/相机/文本 → 生成视频），物理状态隐式、不可编辑；Mundo 是显式场景程序 + MuJoCo，强调可控物理与 real-to-sim；Puffin-World 是统一多模态 + 3D 原生状态（深度/重力/相机可控）。Cosmos 强在规模与生态（open-weight、tokenizer、curation），弱在精确物理与显式控制。
- **对「WAM」这个词的定位**：Cosmos 论文标题里还没有用 World-Action Model 这个词，但它做的 action-based next-frame prediction 就是「动作条件世界模型」；2026 年的 Cosmos Policy 才把它真正接到机器人策略/规划上。所以 Cosmos（2025）可以看作 WAM 路线的一个大规模基座前身。

## 相关笔记

- 世界模型：[Cosmos 3](cosmos3.md)、[DreamDojo](dreamdojo.md)、[Mundo](mundo.md)、[Puffin-World](puffin-world.md)、[Genie](genie.md)
- WAM：[Cosmos Policy](cosmos-policy.md)、[Fast-WAM](fast-wam.md)、[Lingbot-VA](lingbot-va.md)、[UWM](uwm.md)、[UVAM / UVA](uvam.md)
- 论文：[World Models](../papers/2018-world-models.md)、[PlaNet](../papers/2019-planet.md)、[Dreamer](../papers/2020-dreamer.md)、[Diffuser](../papers/2022-diffuser.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Cosmos World Foundation Model Platform for Physical AI](https://arxiv.org/abs/2501.03575)，v1 2025-01-07，v3 2025-07-09；[HTML v3](https://arxiv.org/html/2501.03575v3)；§3–§6、Table 10/22–25
- 项目页：[research.nvidia.com/labs/cosmos-lab/cosmos-predict1](https://research.nvidia.com/labs/cosmos-lab/cosmos-predict1/)
- 代码：[nvidia-cosmos/cosmos-predict1](https://github.com/nvidia-cosmos/cosmos-predict1)（`HEAD` `724daa1`，2026-12-25 查询）
- 数据来源：20M 小时 / 100M clips、10,000 H100 × 3 个月、Token 压缩率、Bridge Table 23（PSNR/SSIM/Latent L2/FVD）、Table 24/25 均摘自论文 HTML v3。
