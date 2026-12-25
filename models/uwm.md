---
type: model
title: "Unified World Models: Coupling Video and Action Diffusion for Pretraining on Large Robotic Datasets"
venue: "RSS 2025"
year: 2025
url: "https://arxiv.org/abs/2504.02792"
tags: [wam, world-model, diffusion-transformer, video-diffusion, action-diffusion, pretraining, droid, libero]
created: 2026-12-25
updated: 2026-12-25
---

# UWM（Unified World Models）

UWM 是华盛顿大学（Paul G. Allen School）与 Toyota Research Institute 的合作工作（Chuning Zhu、Raymond Yu、Siyuan Feng、Benjamin Burchfiel、Paarth Shah、Abhishek Gupta），2025-04-03 放到 arXiv（2504.02792，v3 2025-05-23），发表在 RSS 2025，并获得 ICML 2025 Workshop on Building Physically Plausible World Models 的 Best Paper Award。

核心思想很简洁：**在一个统一的多模态扩散 Transformer 里，同时放动作扩散和视频（未来观测）扩散，但两种模态用各自独立的扩散时间步**。通过控制这两个时间步，同一个模型可以切换成：

- **策略（policy）**：当前观测 → 动作；
- **前向动力学（forward dynamics）**：当前观测 + 动作 → 下一观测；
- **逆向动力学（inverse dynamics）**：当前观测 + 未来观测 → 动作；
- **视频生成（video prediction）**：当前观测 → 未来视频。

这使得 UWM 可以同时用机器人轨迹 `(o, a, o')` 和**无动作标注的视频** `(o, o')` 做预训练——无动作视频只需把动作时间步设为最大噪声 `T`，模型就靠视觉信息学动力学和表示。

- 论文：[Unified World Models: Coupling Video and Action Diffusion for Pretraining on Large Robotic Datasets](https://arxiv.org/abs/2504.02792)
- 项目页：[weirdlabuw.github.io/uwm](https://weirdlabuw.github.io/uwm/)
- 代码：[WEIRDLabUW/unified-world-model](https://github.com/WEIRDLabUW/unified-world-model)（读时 HEAD `33d2fdf`）

本笔记依据论文摘要、HTML v3 的方法/实验部分和项目页写成，我没有运行代码或复现训练。

## 解决什么问题

模仿学习要扩展成通用机器人基础模型，面临矛盾：

- **机器人数据稀缺且贵**：高质量专家示范有限，DROID 也就 7.6 万条轨迹；
- **视频数据海量**：YouTube、Ego4D、各种操作视频包含丰富的世界动力学和交互，但没有动作标注，传统模仿学习（行为克隆）用不了。

之前的工作要么只用动作数据（行为克隆、[Diffusion Policy](../papers/2023-diffusion-policy.md)），要么用两阶段方式（先训练视频世界模型再另接策略），要么在单一多模态模型里联合预测（如 GR1、PAD），但没有一种能自然地把"无动作视频"和"有动作机器人数据"无缝统一起来。

UWM 的观察：**如果把动作和未来观测当作两个独立的扩散模态，各自有独立时间步，那"缺失动作"就可以表示为动作扩散时间步为 `T`（纯噪声）**。这比设计特殊 mask token 或额外模块更自然。

## 方法

### 联合训练目标

对于机器人数据 `(o, a, o')`：

- 分别随机采样 `t_a, t_{o'} ~ U(0, T)`；
- 把动作 `a` 和下一观测 `o'` 分别加噪到 `a_{t_a}`、`o'_{t_{o'}}`；
- 模型以当前观测 `o`、加噪的 `a_{t_a}`、`o'_{t_{o'}}`、两个时间步为条件，预测动作噪声 `ε_a` 和观测噪声 `ε_{o'}`；
- 损失是两项 score matching 的加权和，权重 `w_a`、`w_{o'}` 控制动作预测 vs 下一观测预测的权衡。

对于无动作视频 `(o, o')`：

- 手动把动作扩散时间步设为 `T`（动作完全为噪声）；
- 不计算动作噪声损失（或让其无意义），只学下一观测的 noise prediction；
- 这迫使模型依赖视觉线索学习动态表示。

关键性质：训练时对各种噪声组合都见过，因此推理时可以任意设置 `t_a` 和 `t_{o'}`：

| 推理模式 | `t_a` | `t_{o'}` | 采样方式 |
|---|---|---|---|
| Policy | `T`（动作从噪声开始） | `T` | 条件于 `o` 生成 `a` |
| Forward dynamics | `T` | `T` | 条件于 `o` 生成 `a` 和 `o'`（或先 `a` 后 `o'`） |
| Inverse dynamics | `T` | `T` | 条件于 `o` 和 `o'` 生成 `a` |
| Video prediction | — | `T` | 条件于 `o` 生成未来 `o'` |

（具体 mode 的条件/采样细节见论文 Eq. 和图示；核心是控制时间步选择边缘/条件分布。）

### 架构

- **Diffusion Transformer**：输入序列由动作 embedding 和图像 embedding 组成。
- **当前观测编码**：每个帧、每个相机视角用 **ResNet-18** 编码成特征，拼接成 `n_c · h_o · n_embd` 向量。
- **时间步条件**：两个扩散时间步通过共享的 sinusoidal timestep encoder 编码成两个嵌入，和图像特征拼接后通过 **AdaLN** 条件化 Transformer。
- **动作**：动作块长度 `h_a`，每个时间步用浅层 MLP 编码成 action embedding。
- **图像扩散**：采用 latent diffusion 范式：224×224×3 图像由**冻结的 SDXL VAE** 编码成 28×28×4 的 latent，再用时空 patchifier（4×4×2）切 patch。
- **Register tokens**：额外加入随机初始化的 register token（最终丢弃、不计算损失），作者发现它能提升性能——因为动作和图像是不同模态，需要中间载体交换信息，而所有输出 embedding 都需要用于噪声预测，没有空余空间。
- **多视角、帧堆叠**：`o` 和 `o'` 都是 `h_o` 帧、`n_c` 个相机视角的帧堆叠观测。

## 实验

### 真实机器人（DROID 平台）

- 预训练数据：**DROID** 数据集的一个子集（[DROID](../datasets/droid.md)，Franka + Robotiq 夹爪 + 多相机，约 7.6 万条轨迹 / 350 小时真实操作数据）。
- 预训练/共训练 100K 步，然后在下游任务上微调。
- 5 个真实任务：Stack-Bowls（叠碗）、Block-Cabinet（积木放柜子）、Paper-Towel（纸巾）、Hang-Towel（挂毛巾）、Rice-Cooker（长程：把米倒进内胆、把内胆放进电饭煲）。
- 对比基线：
  - **Diffusion Policy（DP）**：从 DROID 预训练后微调；
  - **GR1**：确定性回归/联合预测的多任务模型，最强基线；
  - **PAD**：把图像和动作直接拼接进同一个 Transformer 的联合预测模型（原文 PAD 表现最低，作者归因于拼接原始像素导致特征提取压力大）。
- 结果：
  - **In-Distribution（ID）**：UWM 在 5 个任务上都是最高成功率，最高比最佳基线高 **20 个百分点**；
  - **Out-of-Distribution（OOD）**：加入未见过的视觉干扰（背景、光照、杂物）；所有模型都掉点，但 UWM 仍优于基线，鲁棒性更强；
  - **视频共训练**：UWM 加上同域的无动作视频共训练后，各任务成功率继续提升；GR1 用可学习 mask token 加视频共训练效果不稳定（Stack-Bowls、Paper-Towel、Rice-Cooker 下降，作者认为视频稀释了动作信号）；PAD 共训练有微弱正迁移但基线太低；
  - 在更大规模的分类型 OOD 评测（不同光照、背景、杂物）里，视频共训练带来显著提升。

### 仿真：LIBERO

- 用 LIBERO 的 90 个任务预训练，在 5 个留出任务上评测（Soup-Cheese、Book-Caddy、Bowl-Drawer、Mug-Mug、Moka-Moka）。
- UWM 在 LIBERO 上优于基线的表现，但作者在文中承认：**仿真里的提升幅度小于真实世界实验**，可能是当前仿真的动力学比真实世界简单。

### 前向动力学

- 给定当前观测和动作块，UWM 可以预测下一观测；通过对真实轨迹每段动作后反复查询前向动力学模型，生成连续的视频 rollout（Stack-Bowls、Block-Cabinet、Hang-Towel 的可视化）。
- 论文只做定性可视化，没有报告前向动力学预测的定量误差指标。

### 逆向动力学

- 条件在专家轨迹的当前观测和未来观测上，用 UWM 逆向动力学模式重放专家动作；
- 在相同时间限制下，**逆向动力学重放的成功率高于微调后的策略**——策略容易偏离参考轨迹但最终能恢复（所以时间更长时表现更好）；逆向动力学直接跟踪专家未来观测，更适合需要精确复现的场景。

### 数据 scaling 与消融

- **从零训练**：UWM 和 DP 在任务特定专家数据上从零训练时表现相近；
- **从预训练微调**：UWM 从预训练中获得的增益比 DP 更明显，说明 UWM 更适合作为预训练范式；
- **Register token**：加入随机初始化寄存器 token 性能更好（论文有消融）；
- **训练步数**：附录有不同微调步数的对比，UWM 收敛和上限优于基线。

## 局限

- **模型和数据规模有限**。UWM 用的 ResNet-18 + SDXL VAE + DiT 架构，预训练只用了 DROID 子集，没到互联网级别视频数据；和 [Cosmos 3](cosmos3.md)（2B/8B/32B 双塔）、[Xiaomi-Robotics-1](xiaomi-robotics-1.md)（10 万小时）比，规模和泛化证据都小得多。
- **动作空间/多本体受限**。实验在 Franka/DROID 平台单臂操作和 LIBERO 仿真，没有双臂、移动、人形、力控或灵巧手；跨本体泛化没有验证。
- **前向动力学只有定性可视化**。没有预测误差、物理一致性、长程 rollout 漂移的定量指标；世界模型部分的说服力主要靠可视化。
- **逆动力学评测范围窄**。只在重放专家轨迹上对比了微调策略，没有测从人类视频生成动作（UMI/LAM 类任务）或在无标注视频上的动作恢复精度；和 [UMI](../datasets/umi.md) 的 SLAM 恢复、[Cosmos 3](cosmos3.md) 的 inverse dynamics 还有距离。
- **视频共训练的数据类型**。用的是"同域无动作视频"，不是任意互联网视频；跨域视频（YouTube、Ego4D）是否收益未知。
- **推理速度**。策略推理需要扩散采样（latent 图像分支在部署时是否关闭？论文 policy mode 只生成动作，但架构仍保留图像扩散通道）；没有报告推理延迟、采样步数、硬件。对比 [π0](pi0.md) 73 ms、[TinyVLA](../papers/2024-tinyvla.md) 14 ms 不可知。
- **仿真提升有限**。作者明确说 LIBERO 提升比真实机器人小，可能因为模拟动力学简单；在更难 benchmark（[LIBERO-Plus](../datasets/libero-plus.md)、[RoboCasa](../datasets/robocasa.md)、[RoboTwin 2.0](../datasets/robotwin-2.md)）上没有评测。
- **采样/评估细节**：只有 5 个真实任务、每任务固定初始位置，试验次数和置信区间未在摘要/项目页给出；"最高 +20%"是相对最佳基线的某个任务还是平均需要看表格。

## 我的分析

- **UWM 的意义在于把"policy / 世界模型 / 逆动力学"统一成时间步选择**。这是对扩散模型非常优雅的利用：同一个网络，训练时随机混合噪声水平，推理时把不同模态的时间步固定就能切换任务。和 [Cosmos 3](cosmos3.md) 的双塔 MoT（明确分开 AR reasoner 和 diffusion generator）不同，UWM 是**单塔全扩散**：动作和图像都在扩散空间里，靠时间步和模态 embedding 区分；和海量数据的 WAM 如 [Fast-WAM](fast-wam.md)、[LingBot-VA](lingbot-va.md) 相比更简单、更小、更学术。
- **"无动作视频 = 动作时间步设 T"是这篇最巧的设计**。相比 GR1 的可学习 mask token，它不引入新参数，且和扩散噪声课程自然一致；实验里共训练效果也更稳。这个 trick 可以直接迁移到其他多模态扩散/世界模型上。
- **和 [UMI](../datasets/umi.md)/DROID 的数据生态**：UWM 用 DROID 预训练 + 5 个任务微调，证明"大规模多任务机器人数据预训练 + 扩散策略微调"比 DP 从零/微调更强；同时说明无动作视频能进一步提升。后来 [DROID](../datasets/droid.md) 的 co-train 结论、[VLANeXt](vlanext.md) 的"预训练有用"、[Xiaomi-Robotics-1](xiaomi-robotics-1.md) 的 scaling 都在这条线上。
- **前向/逆向动力学当前更像"附加能力演示"而不是核心贡献**：逆向动力学重放比策略好是合理的（直接看未来观测做条件），但更有价值的 inverse dynamics 用途——从人类/无动作视频恢复动作用于训练（LAM/LAPA 路线）——论文没有展开。UWM 主要贡献还是"联合扩散预训练提升策略鲁棒性"。
- **架构选择值得借鉴**：ResNet-18 编码观测、SDXL VAE 冻结 latent、AdaLN 条件化、register token 交换模态信息。特别是 register token 的动机（输出全被噪声预测占用，没有通信空间）很有意思，可以在多任务/多模态 DiT 中复用。
- **局限反映 2025 年学术界的现实**：用 DROID 子集 + 5 个任务 + LIBERO 5 任务、单塔小模型；没有真机长程复杂任务、没有双臂和移动；离 [π0.5](pi05.md)、[Xiaomi-Robotics-1](xiaomi-robotics-1.md) 级别的通用 VLA 还有差距。但作为"扩散世界模型统一策略与预测"的干净基线，它值得读源码（开源）和理解设计思路。

## 相关笔记

- 模型：[Cosmos 3](cosmos3.md)、[Cosmos Policy](cosmos-policy.md)、[Fast-WAM](fast-wam.md)、[LingBot-VA](lingbot-va.md)、[π0](pi0.md)、[π0.5](pi05.md)
- 论文：[Diffusion Policy](../papers/2023-diffusion-policy.md)、[PEAR](../papers/2026-pear.md)
- 数据：[DROID](../datasets/droid.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)、[LIBERO](../datasets/libero.md)、[LIBERO-Plus](../datasets/libero-plus.md)
- 专题：[WAM 概述](../topics/wam.md)、[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)
- 概念：[UMI 采集](../datasets/umi.md)（无动作视频/人类数据的对照思路）

## 来源

- 论文：[Unified World Models: Coupling Video and Action Diffusion for Pretraining on Large Robotic Datasets](https://arxiv.org/abs/2504.02792)，v1 2025-04-03，v3 2025-05-23；[HTML v3](https://arxiv.org/html/2504.02792v3)；RSS 2025
- 项目页：[weirdlabuw.github.io/uwm](https://weirdlabuw.github.io/uwm/)
- 代码：[WEIRDLabUW/unified-world-model](https://github.com/WEIRDLabUW/unified-world-model)，HEAD `33d2fdf`
