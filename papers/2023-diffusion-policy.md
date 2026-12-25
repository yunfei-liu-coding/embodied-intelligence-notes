---
type: paper
title: "Diffusion Policy: Visuomotor Policy Learning via Action Diffusion"
venue: "RSS 2023 / IJRR 2024"
year: 2023
url: "https://arxiv.org/abs/2303.04137"
tags: [imitation-learning, diffusion, action-chunking, receding-horizon]
created: 2026-12-25
updated: 2026-12-25
---

# Diffusion Policy：用扩散模型生成动作序列

Diffusion Policy 是哥伦比亚大学 Shuran Song 组和 Toyota Research Institute 合作的工作，第一版 2023-03-07 放到 arXiv（2303.04137），发表在 RSS 2023。作者是 Cheng Chi、Siyuan Feng、Yilun Du、Zhenjia Xu、Eric Cousineau、Benjamin Burchfiel、Russ Tedrake、Shuran Song。arXiv v5（2024-03-14）是期刊扩展版。

它把机器人策略建模成条件去噪扩散过程：输入观测，输出一段带噪动作的去噪方向，从高斯噪声迭代生成一段动作序列。核心贡献有三块：扩散动作头、动作序列加滚动时域控制（receding horizon）、时间序列扩散 Transformer。

本笔记依据 arXiv v5 和 [ACT 代码笔记](../code/act.md) 里 act-plus-plus 的实现写成。我没有运行过论文的官方代码。

## 解决什么问题

行为克隆最直接的写法是监督回归：`观测 → 动作`。论文指出机器人动作预测有三个特点，让这种单步回归很吃力：

- **多模态**。同一个场景下，人可以往左绕也可以往右绕，两条示范都合理。均方误差回归会输出两条路径的平均，落在两条路径中间，可能直接撞上障碍。同理还有"先推方块 A 再推 B"还是"先 B 再 A"的长时多模态。
- **高精度和时序相关**。接触丰富的任务要求动作在时间上平滑、连续，单步预测容易抖动。
- **空闲动作**。遥操作示范里经常出现停顿（位置不变或速度接近零），单步策略容易过拟合到"停住不动"。

扩散模型天然能表达多模态分布，对高维输出也稳定；论文要解决的是怎么把它变成可靠的实时控制策略。

## 方法

### 条件去噪扩散

策略建模为 `p(A_t | O_t)`：`O_t` 是观测特征（图像序列加本体状态），`A_t` 是未来一段动作序列，长度为预测时域 `T_p`。

- 训练：给真实动作序列加噪，网络预测噪声 `ε_θ(O_t, A_t^k, k)`，损失是均方误差。观测不作为去噪对象，只作为条件，作者说这样推理更快，也能端到端训练视觉编码器。
- 推理：从高斯噪声出发，经 `K` 步去噪得到动作序列。用 DDIM 把训练步数和推理步数分开：训练 100 步，推理 10 步。论文在真实实验中用 DDIM 10 步推理，RTX 3080 上约 0.1 秒一次。
- 噪声调度：比较后用了 iDDPM 的平方余弦调度（Square Cosine Schedule）。

### 两种网络结构

动作序列是网络的主要输出，视觉编码器单独处理。

**CNN 版本**：一维时序卷积网络，改自 Diffuser。观测特征和去噪步数 `k` 通过 FiLM 做特征级线性调制，注入每个卷积层。作者的经验是绝大多数任务开箱即用、调参少；但时序卷积偏好低频信号，动作变化快或速度控制任务表现差。

**Transformer 版本**：类似 minGPT 的时序扩散 Transformer。带噪动作作为解码器输入 token，去噪步数 `k` 的正弦嵌入拼在第一个位置；观测特征由共享 MLP 编码后作为解码器的交叉注意力条件，每个动作 token 各自输出预测噪声。状态观测下多数最优结果来自 Transformer，但它对超参数更敏感。

论文的建议：新任务先用 CNN 版本；效果不好且任务复杂或动作变化快时，再换 Transformer。

### 视觉编码器

- ResNet-18，**不从预训练权重初始化**，和扩散策略一起端到端训练。
- 把全局平均池化换成空间 softmax 池化，保留空间信息。
- 把 BatchNorm 换成 GroupNorm。原因是训练扩散模型常用 EMA，BatchNorm 和 EMA 一起用不稳定。
- 每个相机一个独立编码器，每帧单独编码后拼接。

消融（robomimic Square 任务，CNN 策略）的结论：

| 编码器 | 从零训练 | 冻结预训练 | 微调预训练 |
|---|---:|---:|---:|
| ResNet-18（ImageNet-21k） | 94% | 58% | 92% |
| ResNet-34（ImageNet-21k） | 92% | 40% | 94% |
| ViT-B/16（CLIP） | 22% | 70% | 98% |

冻结预训练特征效果差，说明扩散策略需要的视觉表征和常见预训练目标不完全一致；用小学习率微调预训练编码器整体最好，CLIP ViT-B/16 只训 50 个 epoch 就达到 98%。

### 动作序列和滚动时域

策略一次预测 `T_p` 步动作，但只执行前 `T_a` 步，然后重新观测、重新推理，形成闭环。

- 实现默认值：观测 2 帧，预测 16 步，执行 8 步。
- 消融发现执行步数 `T_a = 8` 在多数任务上最好：太短反应快但动作不一致，太长平滑但反应慢。
- 预测动作序列还能容忍延迟：论文在仿真里加到 4 步延迟，性能仍接近峰值；位置控制比速度控制更抗延迟。

### 位置控制优于速度控制

论文的消融显示，同一策略用位置控制明显好于速度控制；而 LSTM-GMM、BET 这些基线用速度控制更好。作者推测扩散策略预测整段位置序列时能利用序列一致性，速度控制则要靠积分积累误差。

## 实验和结论

论文在 4 个基准共 15 个任务上评测（v5 增加到 15 个），包括 robomimic 5 个任务的状态和图像变体、Push-T、BlockPush、Kitchen，以及真实世界的 Push-T、6DoF Pour、Peri Spread、Mug Flip。v5 还补了三个双臂真实任务：Egg Beater、Mat Unrolling、Shirt Folding。

| 结论 | 数据 |
|---|---|
| 整体提升 | 15 个任务上平均比当时最好的方法高 46.9% |
| 短时多模态 | Push-T 上学会从左或从右接触，每次 rollout 只选一条路径；LSTM-GMM 和 IBC 偏向一侧，BET 不收敛到单条 |
| 长时多模态 | BlockPush 的 `p2` 指标提升 32%，Kitchen 的 `p4` 指标提升 213% |
| 训练稳定性 | 最优超参数在各任务间大体一致；IBC 容易不稳定 |
| 真实 Push-T | 端到端训练的 Diffusion Policy 成功率 95%，LSTM-GMM 20%，IBC 0%，冻结 R3M 特征只有 15% |
| 真实任务控制频率 | 真实 Push-T 上以 10 Hz 输出动作，再线性插值到 125 Hz 执行 |

基线包括 LSTM-GMM、IBC、BET，以及 robomimic 上的 BC-RNN、BC-ConvMLP 等。评测口径是 3 个随机种子、每个种子取最后 10 个 checkpoint 平均，共 1500 次仿真试验。

## 局限

- **推理慢**。每次输出都要 10 步去噪，0.1 秒一次，难以做高控制频率；动作序列加重放缓解，但本质上是迭代采样。
- **单任务、单指令**。没有语言条件，没有预训练语义，换个任务要重新采数据训练；这点是后来 VLA 路线（RT-2、π0）要补的。
- **视觉从零训练为主**。论文消融里预训练微调最好，但主线实现仍是 ResNet-18 从零训练，特征表达受数据规模限制。
- **扩散步数和调度影响性能**。噪声调度、DDIM 步数、执行时域都要按任务调，论文给了经验值但没有通用规则。
- **只验证了中等规模示范**。每个任务 90 到 656 条示范，没有跨本体或大规模数据实验。

## 和 ACT、π0 的关系

- **和 [ACT](../code/act.md) 并列**。两者都把"一次预测动作块 + 滚动执行"作为解决高频控制的手段。ACT 用 CVAE 加动作块，训练推理都只前向一次；Diffusion Policy 用扩散，能显式建模多模态，但要多次去噪。act-plus-plus 仓库把两者放在同一个训练框架里，见 [ACT 代码笔记](../code/act.md)。
- **和 [π0](../models/pi0.md) 的关系**。π0 的动作专家用流匹配（flow matching），本质上是扩散的连续时间版本：更少的去噪步（10 步）、更简单的线性概率路径、插在预训练 VLM 上。π0 的动作块长度 50、前缀 KV 缓存，就是 Diffusion Policy 的"序列预测 + 滚动时域"在大模型上的延续。
- **动作输出方式的谱系**。离散 token、扩散、流匹配三条路线的对比见 [VLA 的动作输出方式](../topics/action-output.md)。

## 对我的启发

- **动作序列预测不只是为了高频**。论文消融说 `T_a = 8` 最好，是因为它同时带来了时序一致性和对延迟的容忍；今天模型输出 50 步动作块，设计动机是一样的。
- **GroupNorm 这个细节值得记住**。扩散训练普遍用 EMA，BatchNorm 和 EMA 不搭导致不稳定，换成 GroupNorm 就好。这在后来大量扩散策略实现里成了默认。
- **冻结预训练视觉编码器在模仿学习里不一定好**。Diffusion Policy 和 OpenVLA 的微调实验都显示，任务相关的视觉特征需要跟着策略一起调整；区别只是用全量微调还是 LoRA。
- **位置控制比速度控制稳**。扩散策略直接回归位置序列比回归速度增量更抗误差累积。选动作空间时值得先试位置。
- **它是 VLA 之前的"预训练 + 动作头"对照**。Diffusion Policy 证明了连续动作生成能做灵巧任务，但没有语义和泛化；π0 把视觉语言模型接上去之后，两条线才合流。

## 相关笔记

- 专题：[VLA 的动作输出方式](../topics/action-output.md)、[VLA 概述](../topics/vla.md)
- 代码：[ACT / act-plus-plus](../code/act.md)（同仓库的 Diffusion Policy 实现）、[LeRobot](../code/lerobot.md)（现代 PyTorch 实现）
- 模型：[π0](../models/pi0.md)（流匹配动作专家）、[SmolVLA](../models/smolvla.md)（流匹配动作头）
- 论文：[RT-2](2023-rt2.md)、[OpenVLA](2024-openvla.md)

## 来源

- 论文：[Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137)，v1 2023-03-07，v5 2024-03-14；[HTML v5](https://arxiv.org/html/2303.04137v5)
- 项目页：[diffusion-policy.cs.columbia.edu](https://diffusion-policy.cs.columbia.edu)
- 代码：[real-stanford/diffusion_policy](https://github.com/real-stanford/diffusion_policy)；同仓库分支实现见 [MarkFzp/act-plus-plus](https://github.com/MarkFzp/act-plus-plus)，读码见 [ACT / act-plus-plus](../code/act.md)
- 发表：RSS 2023；期刊扩展版 IJRR 2024
