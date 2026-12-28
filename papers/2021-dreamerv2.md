---
type: paper
title: "Mastering Atari with Discrete World Models (DreamerV2)"
venue: "ICLR 2021"
year: 2021
url: "https://arxiv.org/abs/2010.02193"
tags: [wam, world-model, model-based-rl, dreamer, rssm, discrete-latents, atari]
created: 2026-12-25
updated: 2026-12-28
---

# DreamerV2：离散世界模型达到 Atari 人类水平

DreamerV2 是 Danijar Hafner、Timothy Lillicrap、Mohammad Norouzi、Jimmy Ba 的工作，2020-10-05 放到 arXiv（2010.02193，v4 2022-02-12），发表在 ICLR 2021。项目页：[danijar.com/project/dreamerv2](https://danijar.com/project/dreamerv2/)。代码：[danijar/dreamerv2](https://github.com/danijar/dreamerv2)（PyTorch 复现：`jurgisp/pydreamer`、`jsikyoon/dreamer-torch`）。

论文题目 *Mastering Atari with Discrete World Models*，核心宣言：**世界模型使用离散隐表示、与策略分开训练；DreamerV2 是第一个在 55 个 Atari 任务上达到人类水平的 agent，学的行为完全来自单独训练的世界模型中的想象（imagination）**。在相同计算预算和挂钟时间下，DreamerV2 达到 2 亿帧，超过最强单 GPU agent IQN 和 Rainbow 的最终性能。

- 论文：[Mastering Atari with Discrete World Models](https://arxiv.org/abs/2010.02193)
- 项目页：[danijar.com/project/dreamerv2](https://danijar.com/project/dreamerv2/)
- 代码：[danijar/dreamerv2](https://github.com/danijar/dreamerv2)（TensorFlow）；PyTorch 复现如上

本笔记依据论文摘要、项目页和公开资料写成，我没有运行代码或复现训练。

## 解决什么问题

Dreamer（[Dreamer](2020-dreamer.md)）和 [PlaNet](2019-planet.md) 已经证明：从图像学世界模型、在 latent 空间想象学习策略，可以大幅提高样本效率。但到 Atari 这样复杂、多样、长时程的游戏上，准确建模图像动态并从中导出有效策略仍然很难：

- Atari 需要从 210×160 RGB 图像学习几十种不同游戏，视觉变化大、奖励稀疏、部分可观测；
- 之前的世界模型方法（World Models、SimPLe、Dreamer）在 Atari 上还没到人类水平：SimPLe 用视频模型 + 策略但只跑了少量游戏、样本效率有限；Dreamer 在连续控制/小游戏强，Atari 全 55 游戏不够；
- **连续 latent（Gaussian）vs 离散 latent**：PlaNet/Dreamer 用高斯隐变量，但 Atari 等离散事件/多峰动态可能更适合离散表示；
- 世界模型与策略训练不稳定：KL 项容易让后验塌缩或梯度病态。

## 方法

DreamerV2 沿用 Dreamer 框架：**世界模型（RSSM）** + **Actor-Critic 在 latent 想象中训练**，主要改动是：

### 1. 离散隐表示（Discrete Latents）

- 把 PlaNet/Dreamer 的连续高斯隐变量换成 **32 个变量、每个变量 32 个类别的 categorical latent**（论文消融也试了不同数量/类别数）；世界模型在紧凑离散 latent 空间中预测未来。
- 梯度用 **straight-through Gumbel-softmax**：前向采样离散类别，反向用连续松弛的梯度。
- 离散 latent 的好处（论文消融）：
  - 避免高斯后验在局部最优周围模糊；
  - 更好地表示离散事件和长时间尺度状态；
  - 与重建和奖励/终止预测更匹配，训练更稳定；
  - 实验表明离散隐状态比连续隐状态在 Atari 上提升明显。

### 2. 世界模型训练

RSSM 包含：
- **确定性状态 `h_t`**：GRU 循环；
- **随机离散状态 `z_t`**：32×32 categorical，从先验 `p(z_t | h_t)` 和后验 `q(z_t | h_t, o_t)` 采样；
- **解码图像**：transpose CNN 重建观测（论文用重建作为辅助训练信号）；
- **预测奖励和终止（episode 结束）**：MLP 从 latent 预测稀疏/密集奖励与 `done`。

损失：
- 图像重建（Gaussian/BCE）；
- KL divergence 先验与后验之间，用 **KL balancing**：把 KL 分开为 `α KL(q||sg(p)) + (1-α) KL(sg(q)||p)`，避免后验过度自信和先验塌缩，论文默认 `α=0.5`？实际在 v2 中用 **free bits**：KL 被限制在至少 `max(1, KL)` 的范围内，防止后验完全忽略先验；
- 奖励预测、终止预测损失。

### 3. 策略学习：想象中 Actor-Critic

- 从 replay buffer 采真实状态（`h_t, z_t`），在世界模型中用当前 actor 预测动作、想象未来若干步（停止梯度传播通过世界模型），得到 imagined reward 和值；
- 更新 actor 最大化 imagined return（REINFORCE 或 deterministic/dynamics backprop 路径：论文中连续控制可用 dynamics backprop；离散动作主要用 Reinforce + baseline 或 Lambda-return），更新 critic 拟合 lambda-return；
- 世界模型与 actor-critic 交替/独立更新；世界模型不依赖策略的梯度（防止策略 exploit 世界模型）。

### 4. 实现细节

- 16 个并行环境、动作重复 4、折扣 0.99、经验池容量 200k？等 Atari 标准设置；
- 训练帧数 200M（论文说约相当于 Atari 100k 的 200M frames 级别），用单 GPU/8 GPU 训练；
- 网络使用 layer norm、ELU 等稳定训练；重建头/奖励头/终止头共享 RSSM 表示；
- 连续控制（DeepMind Control / humanoid）使用连续动作头，可从像素学习站立和行走。

## 实验

### 1. Atari 55 游戏

- 与 Arcadia/Atari 基准上的 agent 比较：Rainbow、IQN、C51、R2D2、SimPLe、Dreamer 等。
- 结果：**DreamerV2 是第一个在全部 55 个 Atari 游戏上达到人类水平（human-normalized score）的世界模型 agent**（论文 Abstract 说 achieves human-level performance on the Atari benchmark of 55 tasks）。
- 相同计算预算和挂钟时间（reach 200M frames），超过 top single-GPU agents IQN 和 Rainbow 的最终性能。
- 注意：论文比较的是**同一计算预算/时间**，不是无限训练步数；它强调的是数据效率 + 计算效率。
- 论文还报告超参数敏感性、动作重复、并行环境数量等；以及 **discrete latent 的消融**：连续 Gaussian latent 的 DreamerV2 明显更差，说明离散表示是关键改进。

### 2. 连续控制：Humanoid 从像素站起/行走

- 在 humanoid 仿真任务（DeepMind Control 风格）中，仅从像素输入、使用世界模型想象，学习站起来和行走；
- 展示 DreamerV2 不只适用于离散动作 Atari，也适用于高维连续动作任务。

### 3. 消融

- 离散 vs 连续 latent；
- KL balancing / free bits 的影响；
- 想象 horizon 长度；
- 重建损失和奖励/终止预测的贡献；
- 与纯 model-free（如 PPO/Dreamer 无世界模型）比较，显示 latent 想象训练数据效率优势。

## 局限

- **Atari 上的"人类水平"是平均/分布，不是每个游戏都超人**：部分游戏（如 Montezuma's Revenge 等探索极难游戏）仍有挑战；论文说 55 游戏 human-level 是总体指标。
- **200M 帧仍很多**：相对真实机器人/昂贵的物理交互，200M 帧是游戏环境；和 DreamerV3 的 30M Minecraft steps 类似，都是大算力训练。
- **世界模型建模能力依赖重建像素**：Atari 210×160 图像重建任务重，部分游戏细节/小物体容易丢；世界模型误差导致 imagined policy 可能偏离真实环境。
- **动作/探索**：Atari 的 batch size/并行环境/epsilon greedy 等设置仍影响结果；不是完全无调参（DreamerV3 才做到单配置）。
- **只在游戏和仿真连续控制**：没有真实机器人实验（DayDreamer 在 2022 才把 DreamerV2 搬到真机）；没有语言/多模态/操作任务。
- **与后来 VLA/WAM 的差距**：RSSM latent 世界模型是低维状态空间、奖励驱动 RL；和视频扩散/动作扩散的 WAM（[UWM](../models/uwm.md)、[UVA](../models/uvam.md)、[Cosmos Policy](../models/cosmos-policy.md)）不是同一范式；没有动作数据模仿学习/语言条件。
- **复现**：官方 TensorFlow 2 实现和社区 PyTorch 复现可用，但 Atari 200M frames 算力/时间成本高；单任务调参仍存在（Atari 超参数）。

## 影响和后续

- **Dreamer 系列的关键一步**：PlaNet（2019，planning）→ Dreamer（2020，imagination + actor-critic）→ **DreamerV2（2021，discrete latents + Atari human-level）** → [DreamerV3](2023-dreamerv3.md)（2023，单配置 150+ 任务 + Minecraft + Nature）→ [DayDreamer](2022-daydreamer.md)（2022，真机在线学习）。
- **离散隐变量的影响**：离散 categorical latent + straight-through Gumbel-softmax 用于世界模型成为后来很多 MBRL 工作的默认选择之一，也影响了离散 token 生成模型；DreamerV3 沿用了离散 latent 思想并做了进一步稳定化。
- **KL balancing 和 free bits**：这些稳定训练技巧在后续世界模型/VAE/扩散模型中也被广泛借鉴（系数的选择、先验后验平衡）。
- **和现代 WAM 的关系**：DreamerV2 的"在 latent 空间想象"思想与 [UWM](../models/uwm.md)、[UVA/UVAM](../models/uvam.md)、[Kairos](../models/kairos.md) 的"预测未来隐含状态再选动作"有内在相似，但 DreamerV2 的隐状态来自重建像素的 RSSM、用奖励 RL 训练；现代 WAM 用视频/动作生成/扩散，模仿/预训练为主。
- **媒体/开源**：被 Google AI Blog、MarkTechPost 等报道；官方代码和分数 JSON 公开，成为 MBRL 标准 baseline。

## 我的分析

- **DreamerV2 的核心结论是"世界模型要离散化 + 稳定化"**：连续高斯 latent 在复杂视觉动态任务上不够好；32×32 categorical + straight-through 梯度 + KL balancing/free bits 使世界模型能稳定建模 Atari 动态，从而在 latent 中想象出有效策略。这是对离散表示价值的强证据。
- **"想象中做 RL"非常优雅**：世界模型学到 `p(h,z | history)`，策略直接在 latent 轨迹上试错，梯度不通过真实环境；这让数据效率高，也解释了为什么 DayDreamer 能在真机上 1 小时学会四足行走。
- **但 200M frames 和 Atari 55 任务仍是大规模训练**：DreamerV2 的数据效率是相对 model-free 的 Rainbow/IQN 而言（同计算预算 200M frames 达到/超过），并不是"几十次交互学会"；和 [DreamerV3](2023-dreamerv3.md) 的 Minecraft 30M steps 比，仍是 2021 年的水平。
- **与 [Diffuser](2022-diffuser.md) / [Diffusion Policy](2023-diffusion-policy.md) 等生成式方法对照**：DreamerV2 学低维 RSSM latent 世界模型 + RL；Diffuser 学轨迹扩散 + 测试时引导；后来 WAM 学视频/动作扩散 + 模仿/预训练。三条路都在回答"如何用预测未来改善决策"，但表示（latent vs 轨迹像素 vs 视频 latent）、训练目标（重建+奖励 vs 去噪 vs 动作似然）、应用场景不同。
- **局限的现实性**：Atari 是 2013 游戏领域，动作离散、状态低维、奖励可重复；真实机器人操作是连续、接触丰富、部分可观测、需要语言/多任务，DreamerV2 不能直接拿来控制机械臂（需要 DayDreamer 那样的真机工程和任务设计）。
- **今天读 DreamerV2 的价值**：① 世界模型训练（离散 latent、KL balancing、free bits）的技术细节；② 想象中 actor-critic 的训练；③ 为什么离散表示对动态建模有效；④ 它是 Dreamer 系列和 MBRL 的经典 baseline。

## 相关笔记

- 论文：[PlaNet](2019-planet.md)、[Dreamer](2020-dreamer.md)、[DayDreamer](2022-daydreamer.md)、[DreamerV3](2023-dreamerv3.md)
- 模型：[UWM](../models/uwm.md)、[UVAM / UVA](../models/uvam.md)、[Cosmos Policy](../models/cosmos-policy.md)、[Kairos](../models/kairos.md)
- 生成式规划：[Diffuser](2022-diffuser.md)、[Diffusion Policy](2023-diffusion-policy.md)、[UniPi](../models/unipi.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Mastering Atari with Discrete World Models](https://arxiv.org/abs/2010.02193)，v1 2020-10-05，v4 2022-02-12；[HTML v4](https://arxiv.org/html/2010.02193v4)；ICLR 2021
- 项目页：[danijar.com/project/dreamerv2](https://danijar.com/project/dreamerv2/)（含视频预测、评测视频、分数 JSON）
- 代码：[danijar/dreamerv2](https://github.com/danijar/dreamerv2)；PyTorch 复现：[jurgisp/pydreamer](https://github.com/jurgisp/pydreamer)、[jsikyoon/dreamer-torch](https://github.com/jsikyoon/dreamer-torch)
- 博客：[Google AI Blog: Mastering Atari with discrete world models](https://ai.googleblog.com/2021/02/mastering-atari-with-discrete-world.html)
