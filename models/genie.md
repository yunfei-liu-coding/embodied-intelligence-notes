---
type: model
title: "Genie: Generative Interactive Environments"
venue: "ICML 2024"
year: 2024
url: "https://arxiv.org/abs/2402.15391"
tags: [world-model, wam, latent-action, video-tokenizer, autoregressive, deepmind, platformer, foundation-model]
created: 2026-12-25
updated: 2026-12-28
---

# Genie：从无标注互联网视频学「可玩的生成式交互环境」

Genie 是 Google DeepMind 的工作（Jake Bruce、Michael Dennis、Ashley Edwards、Jack Parker-Holder 等共同一作；包括 Yuge Shi、Edward Hughes、Nicolas Heess、Scott Reed、Jeff Clune、Nando de Freitas、Satinder Singh、Tim Rocktäschel 等），论文标题 *Genie: Generative Interactive Environments*，2024-02-23 放到 arXiv（2402.15391 v1），发表在 ICML 2024（并获 ICML 2024 Best Paper Award）。

它的主张：**第一个完全无监督、从无标注互联网视频训练出来的生成式交互环境（generative interactive environment）**。模型 11B 参数，由三部分组成：**spatiotemporal video tokenizer + autoregressive dynamics model + latent action model**；用户可以用文本、合成图、照片甚至手绘草图 prompt 出一个可逐帧操作（frame-by-frame）的虚拟世界，而训练时**没有任何真实动作标签**。它也是 latent action 路线（后来 [DreamDojo](dreamdojo.md) 的连续 latent action 前身）的代表作。

- 论文：[Genie: Generative Interactive Environments](https://arxiv.org/abs/2402.15391)（[HTML v1](https://arxiv.org/html/2402.15391v1)）
- 项目页：[sites.google.com/view/genie-2024](https://sites.google.com/view/genie-2024/)
- 相关：[DreamDojo](dreamdojo.md)（2026，连续 latent action + 机器人世界模型）、[Cosmos](cosmos.md)、[Mundo](mundo.md)、[Puffin-World](puffin-world.md)

本笔记依据论文 HTML v1 和公开资料写成，我没有运行代码或复现实验（论文也未开源模型/代码）。

## 解决什么问题

世界模型 / 视频生成模型大多需要**动作标签**或**领域特定数据**才能被控制；而互联网视频只有像素，没有动作。Genie 想回答：

> 能否只看海量无标注视频，就学出一个**可交互、可逐帧控制**的世界模型，并且**动作空间是从视频里无监督学出来的**？

如果可行，就能把任意视频变成「可玩的环境」，并用学到的 latent action 让 agent 从无动作视频里模仿行为（behavioral cloning）。

## 方法

三个组件都用 **ST-transformer**（spatiotemporal transformer：每个 block 含 spatial layer + temporal layer + FFN；空间层在单帧 `H×W` token 内做 attention，时间层跨帧做 attention），以控制视频 token 的二次方显存开销。

### 1）Video Tokenizer（200M）

- 把视频帧压缩成**离散 token** `z`；
- 参数 200M，patch size 4，codebook embedding 32 维、**1024 个 code**；
- 序列长度 16 帧、10 FPS、160×90 分辨率；
- 作用：降维 + 让 dynamics model 在 token 空间做自回归预测。

### 2）Latent Action Model（LAM，300M）

- 结构：ST-transformer，patch size 16，VQ-VAE 目标，codebook embedding 32 维、**8 个 latent action code**（`|A| = 8`）；
- 训练：编码器看历史帧，预测帧间 latent action `ã_t`；decoder 只看历史 + `ã_t` 去重建下一帧——逼迫 `ã_t` 编码「过去到未来最关键的变化」；
- **推理时 LAM 的 decoder 丢掉，只保留 VQ codebook**；用户直接选 `a_t ∈ [0, 8)`，模型根据当前帧 + latent action 预测下一帧；
- 关键：VQ codebook 把动作限制在很小的离散集合里，既便于人类玩，也强制「可控性」（每个 action 都对应可预测的变化）；
- 推理是**逐帧自回归**：给一张 prompt 图 → tokenize → 用户选 latent action → dynamics model 预测下一帧 tokens → tokenizer 解码回图像。

### 3）Dynamics Model（10.1B）

- 自回归预测下一帧 token；条件为当前历史视频 + latent action；
- 48 层、36 头、d_model 5120、k/q size 128，约 `6.6 × 10^22` FLOPs；batch 512、125k steps、**256 TPUv5p**、942B tokens；总模型 10.7B（论文标题里常称 **11B**）；
- 推理时每帧做 25 步 MaskGIT 采样（temperature 2）。

### 数据集

- **Platformers**：公开互联网 2D 平台游戏视频，按关键词过滤得 55M 个 16 秒 clips（10 FPS、160×90），最终 **6.8M clips = 30,000 小时**（约 30k h）；
- 另在 **Robotics** 数据（RT-1 约 130k 机器人演示 + 仿真 + 209k 真实机器人 episodes）上训练 2.5B 模型，**不用任何动作标签**，验证方法对不同领域的通用性。

## 实验

**指标**：

- 视频保真度 **FVD**（Frechet Video Distance）；
- 可控性 **`ΔtPSNR`**（t=4）：比较「用从真实视频推断的 latent action 条件生成」与「用随机采样的 latent action 条件生成」之间的差异，越大说明 latent action 对生成影响越强、可控性越好。

**Scaling（§3.1）**：

- 模型规模从 40M 到 2.7B 扫，模型大小和 batch 增大都提升性能；最终训 10.1B dynamics + 200M tokenizer + 300M LAM（合计 10.7B/11B）；
- 论文强调「性能随算力优雅扩展」。

**定性能力（§3.2）**：

- 可以文本生成图、照片、草图作为 prompt，生成可玩的 2D 平台游戏世界；
- 学到了类似 **parallax（视差）**、物体交互、角色物理等涌现能力。

**用 LAM 训练 agent（§3.3）**：

- 在 **Procgen CoinRun** 上做行为克隆：先用 Genie 的 LAM 从无动作视频中推断 latent actions，再模仿；
- 对比 oracle BC（能看真实专家动作，上界）与 random（下界）：**LAM-based policy 只用 200 条专家样本适配，就达到与 oracle 相同的分数**，尽管几乎肯定没见过 CoinRun —— 说明 latent action 是可迁移、有语义的动作表示；
- **Robotics** 上训的 2.5B 模型 FVD 82.7，能学到机械臂的控制以及物体交互/形变，不需要 text 或 action label。

**Ablation（§3.4）**：

- 比较 LAM 输入用**原始像素** vs 用 **tokenized 图像**（token-input model）：原始像素更好；
- 比较 latent action 数量（如 8 个是否足够）等。

## 局限（论文结论自述）

- **自回归模型的通病**：会 hallucinate 不现实的未来；
- **记忆只有 16 帧**：长时程一致性差，环境难以长期稳定；
- **只有约 1 FPS**：交互帧率太低，需要未来加速；
- **任务域窄**：主要实验在 2D 平台游戏（Platformers）；Robotics 只是 2.5B 实验，没有真机闭环控制；
- **没有 reward / 语言指令接口**：用图像 prompt + latent action，不是语言条件策略；
- **没有规划/策略学习**：只展示 BC 和玩；不是在环境中做 RL/planning 的 world model；
- **算力与数据要求高**：10.7B 模型、256 TPUv5p、30k 小时视频；
- **动作空间是离散 codebook**（8 个 code）：对机器人这种高维连续控制不够（这也是 [DreamDojo](dreamdojo.md) 转向连续 latent action 的原因）。

## 我的分析

- **Genie 的核心创新是「无动作标签也能学动作」**：用 VQ latent action + 限制码本大小，把「动作」变成一个小的离散集合，既让 dynamics model 学「这个潜在动作会导致世界怎么变」，又让人类可以直接按键玩。这个「latent action bottleneck」思路直接影响了后来的 LAM 路线：[DreamDojo](dreamdojo.md) 的连续 latent action、以及 future 列表里的 LAPA/LARA/LAPO 等。
- **和 DreamDojo 的对比**：
  - Genie（2024）：离散 latent action（8 codes）、2D 平台游戏 30k h、自回归 token、11B、约 1 FPS、16 帧记忆、没有机器人真机控制；
  - DreamDojo（2026）：连续 latent action（32 维）、44k h 第一人称人类视频（真实世界操作）+ 真机后训练、视频扩散（Cosmos-Predict2.5 底座）、蒸馏到 10.81 FPS、可做实时遥操作/策略评估/规划。
  - 两者是同一思想的「概念验证 → 真机规模化」演进：动作从离散小码本 → 连续潜向量，数据从游戏视频 → 真实操作视频，输出从离散 token → 高保真视频扩散。
- **和 [Mundo](mundo.md)/[Puffin-World](puffin-world.md) 的对比**：Genie 是端到端生成式世界模型（学 latent dynamics + 像素）；Mundo 是显式场景程序 + MuJoCo；Puffin-World 是显式 3D 状态（深度/重力）+ 统一生成。Genie 的「world state 完全隐式」意味着无法编辑、物理不可控；但它的优势是**从原始视频里自动学动作空间**，不需要人造物理建模。
- **和 [World Models](../papers/2018-world-models.md)/[PlaNet](../papers/2019-planet.md)/[Dreamer](../papers/2020-dreamer.md) 的关系**：Genie 是 Dyna 范式在「互联网视频 + Transformer」时代的复现：学一个可采样的世界模型，在其中交互/训练策略。DeepMind 自己也在 Genie 论文里引用了 Dyna/Sutton 传统；区别是 Genie 的动作是学出来的 latent action、环境是生成视频、没有奖励建模。
- **Genie 的局限也预示了 2025–2026 的方向**：1 FPS、16 帧记忆、只玩平台游戏、不能真机控制。后来的 [Cosmos](cosmos.md) 做大规模视频、[DreamDojo](dreamdojo.md) 做真实人类视频 + 连续 latent action + 蒸馏实时、[Mundo](mundo.md) 做显式物理，都是在补 Genie 的不同短板。
- **对 LAM（latent action model）的意义**：Genie 证明 latent action 不是「训练技巧」而是**可迁移的动作表示**（200 条样本就达到 oracle BC）；这对具身智能很重要，因为互联网人类视频没有机器人动作，latent action 可能是把 YouTube 视频变成机器人训练数据的桥。

## 相关笔记

- 世界模型：[DreamDojo](dreamdojo.md)、[Cosmos](cosmos.md)、[Cosmos 3](cosmos3.md)、[Mundo](mundo.md)、[Puffin-World](puffin-world.md)
- WAM：[UWM](uwm.md)、[UVAM / UVA](uvam.md)、[Kairos](kairos.md)、[Cosmos Policy](cosmos-policy.md)、[Fast-WAM](fast-wam.md)、[Lingbot-VA](lingbot-va.md)、[UniPi](unipi.md)、[GR-1](gr1.md)
- 论文：[Dyna](../papers/1991-dyna.md)、[World Models](../papers/2018-world-models.md)、[PlaNet](../papers/2019-planet.md)、[Dreamer](../papers/2020-dreamer.md)、[Diffuser](../papers/2022-diffuser.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Genie: Generative Interactive Environments](https://arxiv.org/abs/2402.15391)，v1 2024-02-23；[HTML v1](https://arxiv.org/html/2402.15391v1)；§2–§3、§5、Table 1/12
- 项目页：[sites.google.com/view/genie-2024](https://sites.google.com/view/genie-2024/)
- 数据来源：10.7B（正文）/11B（摘要）、tokenizer 200M / LAM 300M / dynamics 10.1B、8 个 latent actions、30k 小时 Platformers、CoinRun 200 样本 BC、Robotics 2.5B FVD 82.7、约 1 FPS、16 帧记忆等均摘自论文 HTML v1。
