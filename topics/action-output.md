---
type: topic
tags: [vla, action-head, discrete-token, diffusion, flow-matching, overview]
created: 2026-12-25
updated: 2026-12-25
---

# VLA 的动作输出方式：离散 token、扩散与流匹配

VLA（视觉-语言-动作模型）的输入是图像和语言，输出要落到机器人能执行的动作上。**动作输出方式**（action head / action decoder）决定三件事：动作是离散还是连续、一次输出一步还是一段、用什么目标函数训练。它直接影响推理速度、控制频率、动作精度和训练稳定性。

目前有三条主要路线：

1. **离散 token 自回归**：把每一维动作离散成 256 个格子，当作语言模型词表里的 token 来生成。代表是 RT-2、OpenVLA。
2. **扩散动作头**：用扩散模型对动作序列去噪。代表是 Diffusion Policy、Octo。
3. **流匹配动作专家**：在 VLM 旁边加一个小的动作专家，用条件流匹配回归速度场。代表是 π0、π0.5、SmolVLA、GR00T 系列。

本笔记是横向对比，依据各模型论文和仓库内的单篇笔记整理；SmolVLA 的延迟和内存来自本仓库 2026-12-25 的本机实测。

## 统一视角

用概率看，策略学的是 `p(a | o, l)`。动作输出方式可以拆成三个正交的维度：

| 维度 | 选项 | 影响 |
|---|---|---|
| 动作表示 | 离散 token / 连续向量 | 精度、能否复用语言模型、是否需要反归一化 |
| 生成方式 | 自回归 / 直接回归 / 扩散 / 流匹配 | 速度、能否表达多峰分布、训练稳定性 |
| 时间范围 | 单步 / 动作块（action chunk） | 时序一致性、推理频率、对观测滞后的敏感度 |

四条具体路线的目标函数和代表模型：

| 路线 | 输出 | 训练目标 | 代表 |
|---|---|---|---|
| 离散 token | 每个动作维度一个 token（256 格） | 交叉熵（只算动作 token） | RT-2、OpenVLA、π0-FAST |
| 直接回归 | 连续动作或动作块 | L1 / L2 / CVAE | ACT、OpenVLA-OFT |
| 扩散 | 去噪后的连续动作块 | 去噪损失（DDPM 等） | Diffusion Policy、Octo |
| 流匹配 | 速度场，积分成连续动作块 | 向量场回归 | π0、π0.5、SmolVLA、GR00T |

## 路线一：离散动作 token

### RT-2（2023）：把动作当文本

RT-2 是这条路的起点（[论文笔记](../papers/2023-rt2.md)）。它把视觉语言模型（PaLI-X、PaLM-E）和机器人数据一起微调，每个动作维度独立离散成 256 个 bin，再映射成文本 token，用标准的下一 token 预测训练。

- 优点：直接复用 VLM 的训练框架，不需要专门的连续动作头。
- 问题：推理时要逐个 token 生成，控制频率低；256 个 bin 的精度有限；想做动作块时 token 数量线性增加。

### OpenVLA（2024）：开源基线

OpenVLA 沿用 RT-2 的思路，在 Llama 2 7B 上微调，细节见 [OpenVLA 笔记](../papers/2024-openvla.md)。

- 7 维动作（平移 3 + 旋转 3 + 夹爪 1），每维一个 token，共生成 7 个 token。
- 每维按训练数据 1% / 99% 分位数归一化到 [-1, 1]，再均匀切 256 个 bin。
- 借用 Llama 词表最后 256 个低频 token 表示动作格，避免扩词表。
- 推理时一次前向只输出一步动作，没有动作块；RTX 4090 上约 6 Hz。
- 损失只在动作 token 位置上计算交叉熵。

它让“开源 VLA”有了可微调的基线，但也把离散自回归的两个短板暴露得很清楚：**频率低**（6 Hz，无法做 50 Hz 的双臂任务）和**单步输出**（缺少时序一致性）。

### π0-FAST（2025）：压缩 token 数量

FAST 动作分词器用频域变换把一段动作序列压缩成更少的 token，再让 VLM 自回归生成整段动作，细节见 [FAST 论文笔记](../papers/2025-fast.md)。OpenVLA 的 README 提到，使用离散动作时 FAST 相对逐维 256 格方案推理最高快 15 倍。这条路仍然属于自回归，只是把“每步 7 个 token”变成“整块动作更少的 token”。

### OpenVLA-OFT（2025）：换掉输出头

OpenVLA-OFT（Optimized Fine-Tuning）保留 7B 的 OpenVLA 主干，但把动作头整个换掉：

- 去掉离散 token，改成连续动作的 **L1 回归头**。
- 增加**动作块**输出和**并行解码**，一次前向得到整段动作。
- 官方数据：动作生成速度比原始 OpenVLA 快 25–50 倍，动作生成本身快 26 倍、延迟低 3 倍；LIBERO 四个任务套件平均 97.1%；加 FiLM 后可在双臂 ALOHA 上按语言指令控制。

这说明离散 token 不是 VLM 主干的必然选择，换上连续回归头和动作块就能显著提速。

### 小结

| 优点 | 缺点 | 适合 |
|---|---|---|
| 复用 VLM 词表和训练框架；实现简单；开源基线多 | 自回归逐维生成，频率低；精度受 256 格限制；单步输出或 token 膨胀 | 研究基线、低频控制、教学和理解 VLM 微调 |

## 路线二：扩散动作头

扩散动作头的做法是把动作序列 `a` 看作要生成的样本：从高斯噪声出发，在观测条件下做多步去噪，得到一段连续动作。

**Diffusion Policy（2023，[论文笔记](../papers/2023-diffusion-policy.md)）** 是这条路的代表。它把机器人动作预测写成条件扩散过程，一次生成一段动作序列，再用滚动时域（receding horizon）的方式只执行前几步再重新预测。它在多峰动作分布和高维动作上表现好，缺点是每步决策要跑多次去噪，推理成本和动作块长度、去噪步数相关。OpenVLA 论文在对比时给的配置是 15 Hz 下预测 16 步、执行前 8 步（5 Hz 下为 8 步、执行 3 步）。

**Octo（2023-12）** 是开源的多本体通用策略，基于 Transformer，动作头是扩散头，用 Open X-Embodiment 约 80 万条轨迹训练，有 27M 和 93M 两个规模，支持微调到新机器人。它不是从 VLM 起步的，语言理解弱于 VLA，但在 OpenVLA 之前是最好的开源通用策略，也是扩散动作头的代表。详细数据见 [VLA 概述](vla.md)。

和流匹配的关系：两者都是迭代式连续生成。扩散模型通常学去噪过程（DDPM / DDIM），流匹配学的是从噪声到数据的向量场，通常用少量 Euler 步就能解码（π0 和 SmolVLA 都用 10 步）。两者没有严格的高下，实际差距更多来自步数、条件融合方式和训练配方，而不是“扩散一定差”或“流匹配一定好”。

| 优点 | 缺点 | 适合 |
|---|---|---|
| 连续动作；能表达多峰分布；动作块和滚动时域已经成熟 | 多步去噪，推理成本高；动作头需要单独设计，和 VLM 结合不如流匹配动作专家紧 | 从零训练的模仿学习、多峰任务、非 VLM 的通用策略 |

## 路线三：流匹配动作专家

流匹配动作专家的结构一般是“VLM 主干 + 一个参数量较小的动作专家”。VLM 处理图像、语言（有的还包括状态），动作专家读取 VLM 的特征，对带噪动作块做条件流匹配，回归速度场。

**π0（2024-10）** 是这条路的代表：PaliGemma 视觉语言模型加约 3 亿参数的动作专家，用流匹配生成连续动作块，控制频率 50 Hz，参数量约 33 亿，通过 openpi 开源。它的动作专家有 18 层，和语言骨干在同一序列里做注意力但各用各的权重，时间步通过 adaRMS 调制归一化层。

**π0.5（2025-04）** 在 π0 基础上加入高层子任务预测，低层仍用流匹配生成动作块，状态离散化后写进文本；详见 [π0.5 笔记](../models/pi05.md)。

**SmolVLA（2025-06）** 把这条路线缩小到 4.5 亿参数：冻结 SmolVLM-2（只取前 16 层）作为 VLM，训练约 1 亿参数的动作专家，流匹配输出 50 步动作块，推理 10 步去噪；详见 [SmolVLA 笔记](../models/smolvla.md)。本机实测（Apple M4 Pro，MPS）单次 50 步动作块推理约 0.196 秒，MPS 驱动内存约 1.27 GB。在 LIBERO 上，流匹配的动作专家（80.25%）优于同样设置下的 L1 回归（75.25%）。

**GR00T 系列**：NVIDIA 的 [GR00T N1.7](../models/groot-n17.md)（2026，3B，开放权重）和 [GR00T 2](../models/groot2.md)（2026-11，转向世界动作模型结构）也属于这一路线，动作头用流匹配生成连续动作块。**π1**（2026-12，闭源）保持流匹配生成动作，同时在训练时联合预测未来视频帧，见 [π1 笔记](../models/pi1.md)。

| 优点 | 缺点 | 适合 |
|---|---|---|
| 连续动作块；10 步左右的少量迭代；前缀特征可 KV 缓存；动作专家小、训练稳定 | 需要设计动作专家结构；仍有迭代步数；效果依赖动作块和刷新策略 | 当前主流通用 VLA、实时控制、跨本体模型 |

## 动作块与推理频率

单步输出和动作块是独立于动作表示的另一条设计轴，也是工程上最容易被忽略的一项。

- **单步**：每控制周期跑一次完整前向。OpenVLA 就是单步，7B 模型一次前向约 1/6 秒，所以只有约 6 Hz。
- **动作块**：一次前向输出 n 步动作，执行端按队列消费。块内是开环执行，好处是时序一致、推理频率被摊薄；代价是块内不刷新观测，环境变化时响应慢。
- **刷新策略**：可以执行完整个块再刷新，也可以执行几步就提前刷新；SmolVLA 的异步推理栈在队列剩余比例低于阈值 `g`（常用 0.7）时提前发起下一块预测，并合并重叠动作。

几个直接的数据：

| 证据 | 数值 |
|---|---|
| OpenVLA 单步自回归（7B） | RTX 4090 上约 6 Hz |
| OpenVLA-OFT（并行解码 + 动作块） | 动作生成比原始 OpenVLA 快 26 倍，整体 25–50 倍 |
| SmolVLA（50 步块，10 步去噪） | M4 Pro / MPS 单块约 0.196 秒（约 5.1 块/秒） |
| SmolVLA 动作块长度消融（LIBERO） | 10 步 84.0%、30 步 78.5%、50 步 80.3%、100 步 74.5% |
| SmolVLA 执行几步后刷新观测（LIBERO） | 1 步 80.3%、10 步 82.8%、30 步 70.8%、执行完 50 步 51.8% |
| SmolVLA 异步 vs 同步（真机） | 平均任务耗时 13.75 → 9.7 秒，固定时间抓放 9 → 19 次；排序任务成功率 70% → 50% |

结论：动作块长度要配合刷新频率一起调。块越长不代表越好，执行完整块再刷新在 LIBERO 上会掉近 30 个百分点。

## 代表模型横向对比

| 模型 | 时间 | 动作表示 | 生成方式 | 动作块 | 参数 | 开放情况 |
|---|---|---|---|---|---|---|
| ACT | 2023-04 | 连续 | CVAE + 直接回归 | 有（原论文 100 步） | 约 80M | 开源 |
| Diffusion Policy | 2023-03 | 连续 | 扩散去噪 | 有 | 依赖实现 | 开源 |
| RT-2 | 2023-07 | 离散 token（256 格） | 自回归 | 单步 | 最大 55B | 闭源 |
| Octo | 2023-12 | 连续 | 扩散头 | 有 | 27M / 93M | 开源 |
| OpenVLA | 2024-06 | 离散 token（256 格） | 自回归 | 单步 | 7B | 开源 |
| π0 | 2024-10 | 连续 | 流匹配动作专家 | 有（50 步） | 约 3.3B | openpi 开源 |
| π0-FAST | 2025-01 | 离散 token（FAST 分词） | 自回归 | 有 | 约 3B | 开源 |
| OpenVLA-OFT | 2025-02 | 连续 | L1 回归 + 并行解码 | 有 | 7B | 开源 |
| π0.5 | 2025-04 | 连续 | 流匹配动作专家 | 有（50 步） | 约 3.3B | openpi 开源 |
| SmolVLA | 2025-06 | 连续 | 流匹配动作专家（10 步） | 有（50 步） | 450M | Apache-2.0 |
| GR00T N1.7 | 2026 | 连续 | 流匹配 | 有 | 3B | 开放权重 |
| π1 | 2026-12 | 连续 | 流匹配 + 视频联合训练 | 有 | 主干 8B | 闭源 |

注：表中控制频率和延迟差异很大，选型时要回到各模型笔记或自己实测，不能只看参数和基准分数。

## 选型建议

1. **新项目默认选流匹配动作专家 + 动作块**。当前主流（π0、π0.5、SmolVLA、GR00T 系列）都收敛到这一结构；算力有限优先 SmolVLA，想要大模型效果看 π0.5（openpi）。
2. **已经有 VLM 微调代码或需要开放基线**，选 OpenVLA 时直接用 OpenVLA-OFT 配方，不要用原始离散自回归。
3. **单任务、几十到上百条示范、动作精细**，ACT 或 Diffusion Policy 仍然很强，而且训练便宜；OpenVLA 论文的微调实验里，Diffusion Policy 在窄任务的精细度上更好。
4. **只做研究或对比离散 token 路线**，用 OpenVLA / RT-2；想改动作头时，OFT 证明了换连续头和动作块的成本不高。
5. **别把动作头当成全部**。动作空间归一化、是否用第三视角、预训练数据配方、刷新策略，对成功率的影响往往大于离散还是连续。

## 常见误区

- **“离散 token 已经淘汰”**：原始 OpenVLA 确实慢，但“把动作变成 token 复用语言模型”的思路还在（FAST、π0-FAST），而且 OpenVLA-OFT 说明只要换动作头，VLM 主干仍然可用。
- **“动作块越长越好”**：长块能摊薄推理成本，但块内不刷新会掉点；SmolVLA 执行完整 50 步只有 51.8%，每 10 步刷新能到 82.8%。
- **“流匹配一定优于扩散”**：两者都是连续迭代生成，目前缺少同等条件下的系统对比；流匹配的工程优势是步骤少（约 10 步）、动作专家小、和 VLM 结合方便，不是理论上的绝对优势。
- **“LIBERO 分数高就能上真机”**：LIBERO 已经接近饱和，仿真和真机之间存在域差；真机的颗粒度、相机、控制频率都要单独验证。

## 相关笔记

- 专题：[VLA 概述](vla.md)、[WAM 概述](wam.md)
- 论文：[OpenVLA](../papers/2024-openvla.md)
- 模型：[π0.5](../models/pi05.md)、[π1](../models/pi1.md)、[SmolVLA](../models/smolvla.md)、[GR00T N1.7](../models/groot-n17.md)、[GR00T 2](../models/groot2.md)、[DreamZero](../models/dreamzero.md)
- 代码：[openpi](../code/openpi.md)、[LeRobot](../code/lerobot.md)、[ACT / act-plus-plus](../code/act.md)、[OpenVLA-OFT](../code/openvla-oft.md)、[Octo](../code/octo.md)
- 数据集：[LIBERO](../datasets/libero.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)、Meta-World（笔记待写）

## 来源

- RT-2：[RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://arxiv.org/abs/2307.15818)，2023-07
- Diffusion Policy：[Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137)，2023-03
- ACT：[Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://arxiv.org/abs/2304.13705)，2023-04
- Octo：[Octo: An Open-Source Generalist Robot Policy](https://arxiv.org/abs/2405.12213)，2024-05
- OpenVLA：[OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/abs/2406.09246)，2024-06；[本仓库笔记](../papers/2024-openvla.md)
- π0：[π0: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164)，2024-10
- FAST：[FAST: Efficient Action Tokenization for Vision-Language-Action Models](https://arxiv.org/abs/2501.09747)，2025-01
- OpenVLA-OFT：[Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success](https://arxiv.org/abs/2502.19645)，2025-02；[项目主页](https://openvla-oft.github.io/)
- π0.5：[π0.5: a Vision-Language-Action Model with Open-World Generalization](https://arxiv.org/abs/2504.16054)，2025-04；[本仓库笔记](../models/pi05.md)
- SmolVLA：[SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics](https://arxiv.org/abs/2506.01844)，2025-06；[本仓库笔记](../models/smolvla.md)
- GR00T N1：[GR00T N1: An Open Foundation Model for Generalist Humanoid Robots](https://arxiv.org/abs/2503.14734)，2025-03
- 本仓库模型笔记：[SmolVLA 本机实测](../models/smolvla.md)、[π1](../models/pi1.md)、[GR00T N1.7](../models/groot-n17.md)、[GR00T 2](../models/groot2.md)
