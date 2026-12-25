---
type: model
title: "GR-1: Unleashing Large-Scale Video Generative Pre-training for Visual Robot Manipulation"
venue: "ICLR 2024"
year: 2023
url: "https://arxiv.org/abs/2312.13139"
tags: [wam, world-model, video-prediction, gpt-style, pretraining, calvin, bytedance, ego4d]
created: 2026-12-25
updated: 2026-12-25
---

# GR-1：用大规模视频生成预训练提升视觉操作

GR-1 是 ByteDance Research（Ya Jing*、Chilam Cheang、Guangzeng Chen、Jiafeng Xu、Xinghang Li、Minghuan Liu、Hang Li、Tao Kong**）的工作，2023-12-20 放到 arXiv（2312.13139，v2 2023-12-21），发表于 ICLR 2024。项目页：[gr1-manipulation.github.io](https://gr1-manipulation.github.io/)。代码：[bytedance/GR-1](https://github.com/bytedance/GR-1)。

论文的主张：**语言和视觉领域的"生成式预训练"范式，在机器人操作里同样成立**。GR-1 是一个简单的 GPT-style transformer，输入语言指令、历史观测图像和机器人状态，**端到端同时预测动作和未来图像**；先在 Ego4D 大规模人类视频上做语言条件视频预测预训练，再在机器人数据上微调。它在 CALVIN 上将平均任务成功率和零样本未见场景泛化大幅提升。

- 论文：[GR-1: Unleashing Large-Scale Video Generative Pre-training for Visual Robot Manipulation](https://arxiv.org/abs/2312.13139)
- 项目页：[gr1-manipulation.github.io](https://gr1-manipulation.github.io/)
- 代码：[bytedance/GR-1](https://github.com/bytedance/GR-1)

本笔记依据论文摘要、HTML v2 的方法/实验设置和项目页写成，我没有运行代码或复现训练。

## 解决什么问题

2023 年底的视觉操作策略（ACT、Diffusion Policy、RT-1 等）主要靠**机器人数据**训练，问题是：

- 机器人数据规模小、场景少，学到的是"这个任务该怎么做"而不是"世界怎么运转"；
- 语言条件操作在新物体/新场景上泛化差；
- 语言和视觉模型都有"大规模生成式预训练"收益，但视觉操作还没有利用起来。

GR-1 的思路：**用视频预测作为自监督预训练任务**。人类视频（Ego4D）提供丰富的物体交互和场景变化，模型通过学习"给定语言和历史，预测未来图像"，掌握物理动态和语言的语义 grounding；微调时再同时学动作预测和视频预测。

## 方法

### 模型结构

```text
语言 l ──→ 冻结 CLIP 文本编码器 ──→ 文本 token
历史图像 o_{t-h..t} ──→ 冻结 MAE ViT ──→ CLS token + patch token ──→ Perceiver Resampler（减 token 数）
机器人状态 s_{t-h..t}（末端 6D pose + 夹爪二值） ──→ 线性层
                         ↓
             线性层统一维度 + 相对时间步 embedding
                         ↓
          GPT-style causal transformer（GPT-2 式结构）
                         ↓
     [OBS] token ──→ transformer decoder（self-attention + MLP）──→ 未来图像 patch（MSE loss）
     [ACT] token ──→ 线性层 ──→ 机械臂连续动作（Smooth-L1 loss）+ 夹爪二值动作（BCE loss）
```

- **语言**：CLIP 文本编码器，**全程冻结**。
- **视觉**：MAE 预训练 ViT，**全程冻结**；输出 CLS token 作为全局表示，patch token 经过 **Perceiver Resampler** 降维。
- **机器人状态**：6D 末端位姿 + 夹爪开合，线性层编码。
- **Token 序列**：
  - 预训练（视频）：`(l, o_{t-h}, [OBS], l, o_{t-h+1}, [OBS], ..., l, o_t, [OBS])`
  - 微调（机器人）：`(l, s_{t-h}, o_{t-h}, [OBS], [ACT], l, s_{t-h+1}, ..., l, s_t, o_t, [OBS], [ACT])`
  - 每个时间步重复语言 token，防止语言信号被图像/状态淹没。
  - 所有模态加相同的可学习相对时间步 embedding。
- **注意力掩码**：GPT 式 causal attention，但 **[ACT] 和 [OBS] token 不能作为后续 token 的 attention 对象**（相当于 query token，不污染上下文）。
- **输出头**：
  - 视频预测：transformer decoder + 可学习 mask token + 位置编码，重建未来图像 patch；像素空间 MSE 损失。
  - 动作：`[ACT]` 输出经线性层预测机械臂连续动作（Smooth-L1）和夹爪状态（BCE）。
  - 微调损失 = 行为克隆损失（arm + gripper）+ 视频预测损失（联合优化）。

### 两阶段训练

**1. 视频生成预训练**

- 数据：**Ego4D**（3,500+ 小时第一人称人类-物体交互视频，带自然语言描述）。
- 每个视频截取 **3 秒**片段，共 **800,000 个 video clips / 8M frames**。
- 随机采样视频序列，让 GR-1 根据语言和历史帧预测未来帧 `o_{t+Δt}`，优化视频预测 MSE 损失。
- 冻结 CLIP 和 MAE 编码器，只训练可学习 token、resampler、causal transformer 和视频 decoder。

**2. 机器人数据微调**

- 随机采样机器人轨迹序列，端到端优化动作预测损失（BC）和视频预测损失；同样冻结 CLIP/MAE。
- 模型可以直接无缝从视频 pre-training 迁移到机器人微调，因为输入输出格式统一。

## 实验

### CALVIN benchmark

CALVIN 包含 34 个语言条件操作任务、4 个不同环境 A/B/C/D，用 Franka Panda；评测是长程多任务：连续理解 5 条指令并执行，最多 360 步/任务，成功才给下一条指令，1000 条指令链。

| 设置 | 指标 | GR-1 | 此前 SOTA / 基线 |
|---|---|---:|---:|
| ABCD→D 多任务 | 5 连任务成功率 | **73.1%** | 38.3% |
| ABCD→D 多任务 | 平均完成长度 | **4.21** | 3.06 |
| ABCD→D 多任务 | 任务成功率 | **94.9%** | 88.9% |
| ABC→D 零样本未见场景 | 5 连任务成功率 | **26.5%**（摘要口径：85.4% 任务成功率） | 16.0%（摘要口径：53.3%） |
| ABC→D 零样本未见场景 | 平均完成长度 | **3.77** | 2.44 |
| 10% 数据 ABCD→D | 任务成功率 | 仍优于基线 | — |
| 未见语言（GPT-4 生成同义指令） | — | 高成功率；语言泛化好 | — |

- 摘要写："improves the success rate from 88.9% to 94.9%"；"zero-shot unseen scene generalization improves the success rate from 53.3% to 85.4%"。
- 长程 5 连任务提升最明显：73.1% vs 38.3%（近似翻倍），平均完成长度 4.21 vs 3.06。
- **未见语言**：用 GPT-4 为 34 个任务生成同义指令，GR-1 零样本成功率仍高。作者归因于 Ego4D 预训练接触了多样语言、以及冻结了强 CLIP 文本编码器。
- **数据效率**：只用约 10% 训练数据（ABCD→D 从 22,966 条采样 2,244 条，每任务 66 条），所有方法都下降，但 GR-1 仍优于基线；涉及方块操作的多任务降幅最大。

### 真实机器人

- 平台：7-DoF Kinova Gen2 机械臂，末端 RealSense 相机 + Kinect Azure 固定视角。
- 抽屉开关任务（接触丰富的可动对象）。
- 物体搬运：3 个训练见过的物体（西兰花、茄子、甜椒），设置包括：
  - 训练场景；
  - 有干扰物（玉米、番茄、黄桃）；
  - 换背景 + 干扰物 + 新碗；
  - **Unseen Instances**：物体类别见过但实例没见过；
  - **Unseen Categories**：番茄、黄桃在训练语言中完全没见过。
- 结果（项目页）：
  - Seen Objects：GR-1 优于基线，成功率较高；
  - Unseen Instances：掉点不大，说明对未见过实例有强零样本泛化；
  - Unseen Categories：掉点较多，典型失败是把甜椒和黄桃搞混（颜色相近）；
  - 抽屉任务：优于基线；失败包括关不严、抓不到把手。

### 消融

- 变体：GR-1 无预训练、GR-1 无预训练且无视频预测（纯 BC）。
- 结果：**完整 GR-1 在所有实验中最好**；去掉预训练或视频预测后均下降，说明大规模视频预训练和视频预测目标两者都重要。
- 视频预测质量：在 CALVIN 和真实机器人数据上能重建未来帧，但遮挡物体等细节会缺失；作者认为视频预测信号是动作预测的"路标"。

## 局限

- **视频预测是像素 MSE，生成质量有限**。论文保守预测单帧/短时（`o_{t+Δt}`），没有长时视频 rollout，也没有对比专门视频生成模型；它主要是训练辅助信号，推理策略时是否生成图像取决于实现。
- **动作表示简单**。机械臂连续动作直接回归 + 夹爪 BCE；没有扩散/流匹配动作头，难以表达多峰动作分布；预测单步/短序列，长程 5 任务靠回放历史而非动作块。
- **冻结编码器**。CLIP 文本和 MAE ViT 冻结，视觉和语言特征能力受限于 2022 年的预训练模型，没有和后来的 Qwen/SigLIP 级 VLM 比。
- **预训练数据只有 Ego4D**。3,500 小时第一人称视频虽然大，但都是人类视角，没有机器人动作或物体级标注；和 [Xiaomi-Robotics-1](xiaomi-robotics-1.md)、[Cosmos 3](cosmos3.md) 的数据规模差几个量级。
- **评测任务有限**。CALVIN 4 环境 34 任务 + 真实 Kinova 的搬运和抽屉开关；真实机器人只有 2 类任务、每任务试验次数未在项目页详列，统计置信度有限；CALVIN 是 2022 年 benchmark，现已饱和。
- **模型规模和延迟未突出**。论文没在摘要/项目页强调参数量、推理速度；和后来的 [π0](pi0.md)（73 ms）、[TinyVLA](../papers/2024-tinyvla.md)（14 ms）比，GR-1 的 GPT 自回归 + 每步返回动作可能在实时性上不占优（尤其若同时解码视频 decoder）。
- **视频预训练的迁移机制未量化**。消融证明预训练有用，但没有分析学到了什么（动力学？物体永久性？语言 grounding？），也没有在更多物体/场景上做 scaling 曲线。
- **后续工作大**：作者结论说计划增加更多视频和机器人数据、扩大规模和技能；GR-1 本身是一个前研究阶段的模型，不是产品级 VLA。

## 影响和后续

- **"视频生成预训练 → 机器人微调"的先行者**：GR-1 是 2023 年底最早把大规模视频 generative pre-training 用于视觉操作的代表工作之一，比后来的 [UWM](uwm.md)（2025-04，UW/TRI）、[UVAM/UVA](uvam.md)（2025-02，Stanford）、[Cosmos Policy](cosmos-policy.md)（2026-01）、[Fast-WAM](fast-wam.md)（2026-03）、[LingBot-VA](lingbot-va.md)（2026-01）早了一年多。它用统一 GPT-style token 序列同时输出动作和未来图像，为后来的"世界-动作模型（WAM）"概念铺路。
- **和 [RT-2](../papers/2023-rt2.md) 的对照**：RT-2（2023-07）把动作离散成 text token 微调 VLA；GR-1（2023-12）用视频预测做自监督、不是用网络图文，同时预测未来帧。两者都说明"用大模型预训练知识 + 端到端动作 token/回归"是 VLA 的有效路线，但 GR-1 的预训练是从 Ego4D 人类视频学动作-结果关系，而不是 VLM 的图文知识。
- **影响后续 WAM**：GR-1 的"动作 token + 观测预测 token 放在同一个 causal transformer、用 mask 控制注意力"和 [UWM](uwm.md) 的"动作/视频独立 diffusion timesteps"、[Cosmos 3](cosmos3.md) 的"AR + diffusion 双塔"、[UVA/UVAM](uvam.md) 的"latent 共享 + 解耦解码"是同一问题谱系的不同解答。GR-1 是最早、也最简单的版本。
- **对 CALVIN 社区**：GR-1 之后的 CALVIN 排行榜上，很多方法继续把平均长度做到 4.0+；GR-1 的"视频预测辅助损失"也被后来工作借鉴。
- **局限在今天更明显**：它没有解决动作多峰（回归/BCE）、没有大规模 VLM 骨干、没有高频率连续控制，也没有像后来 VLA 那样在 LIBERO/真机上做泛化评测；它的主要价值是证明路线和提供早期 baseline。

## 我的分析

- **GR-1 的核心贡献是"用大规模人类视频做生成式预训练"**。它不需要动作标注，Ego4D 的 80 万 clip 就能提供世界动态和语言-动作关联；这比同期纯机器人数据方法（ACT、DP、RT-1）更有扩展潜力。后来的 [UWM](uwm.md) 用 DROID + 无动作视频、[UVA/UVAM](uvam.md) 用 UMI 数据集，本质上都在验证同一个假设：**未来预测信号能提升策略**。
- **"语言 token 每步重复 + 冻结 CLIP"是个有趣的工程选择**：重复防止语言被图像淹没，冻结保留语义泛化（未见语言零样本成功）；这和后来的 [MolmoAct 2](molmoact2.md)、[VLANeXt](vlanext.md) 用强 VLM 骨干、部分/全量微调形成对比。
- **GR-1 的世界模型成分是"视频预测辅助任务"，不是推理时规划**：UWM 可以做 forward dynamics 采样，GR-1 只把它当训练信号（至少论文实验如此）；更接近"auxiliary objective"而不是"test-time world model"。这和 [Cosmos Policy](cosmos-policy.md)（隐帧注入 + best-of-N 规划）、[Kairos](kairos.md)（显式想象评估）有区别。
- **CALVIN 数字有里程碑意义**：5 连任务 38.3 → 73.1、未见场景 53.3 → 85.4（摘要口径）说明视频预训练确实大幅改善了长程语言条件泛化；但也要注意 CALVIN 是仿真、环境少、2022 年 benchmark，且基线是 2023 年的方法，今天看饱和了。
- **真实机器人实验有说服力但覆盖窄**：Kinova 搬运三类物体 + 抽屉开关，Unseen Instances 掉点小、Unseen Categories 掉点大（颜色相似混淆）符合预期；没有力控/双臂/长程任务。
- **历史定位**：GR-1（2023-12）和 [RT-2](../papers/2023-rt2.md)（2023-07）、[ACT](../code/act.md)、[Diffusion Policy](../papers/2023-diffusion-policy.md) 同期，是"大模型 + 机器人"热潮里视频预训练路线的起点；[UWM](uwm.md) 2025 的实验明确把 GR-1 作为最强确定性回归基线（"GR1 consistently outputs the second best results"），可见其影响和局限（确定性回归在多任务/预训练上强，但无法像扩散模型那样表达多峰分布）。

## 相关笔记

- 模型：[UWM](uwm.md)、[UVAM / UVA](uvam.md)、[Cosmos Policy](cosmos-policy.md)、[Fast-WAM](fast-wam.md)、[LingBot-VA](lingbot-va.md)、[π0](pi0.md)、[TinyVLA](../papers/2024-tinyvla.md)
- 论文：[RT-2](../papers/2023-rt2.md)、[Diffusion Policy](../papers/2023-diffusion-policy.md)（RT-1 见 RT-2 笔记中的回顾）
- 数据：[Open X-Embodiment](../datasets/open-x-embodiment.md)、CALVIN（future 列表）
- 专题：[WAM 概述](../topics/wam.md)、[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)
- 公司：ByteDance Research（暂无单独公司笔记）

## 来源

- 论文：[GR-1: Unleashing Large-Scale Video Generative Pre-training for Visual Robot Manipulation](https://arxiv.org/abs/2312.13139)，v1 2023-12-20，v2 2023-12-21；[HTML v2](https://arxiv.org/html/2312.13139v2)；ICLR 2024
- 项目页：[gr1-manipulation.github.io](https://gr1-manipulation.github.io/)
- 代码：[bytedance/GR-1](https://github.com/bytedance/GR-1)
