---
type: model
title: "Xiaomi-Robotics-1: Scaling Vision-Language-Action Models with over 100K Hours of Real-World Trajectories"
venue: "arXiv 2026"
year: 2026
url: "https://arxiv.org/abs/2607.15330"
tags: [vla, umi, pretraining, scaling, qwen3-vl, dit, flow-matching, auto-labeling]
created: 2026-12-25
updated: 2026-12-25
---

# Xiaomi-Robotics-1（XR-1）

Xiaomi-Robotics-1（项目页简称 XR-1）是小米机器人团队 2026-07-16 发布的基础 VLA 模型（arXiv:2607.15330，v2 2026-07-22）。论文标题 *Xiaomi-Robotics-1: Scaling Vision-Language-Action Models with over 100K Hours of Real-World Trajectories*。

它的路线很明确：**先用 10 万小时以上"无本体"的 UMI 手持夹爪轨迹做预训练，学通用的动作生成能力；再用约 1 万小时跨本体真机数据做后训练，把动作对齐到机器人本体和人类指令**。论文核心结论是预训练阶段的**数据 scaling 和模型 scaling 都能稳定迁移到后训练的真实机器人 out-of-the-box 成功率**，且模型在新任务上只需少量微调数据。

- 论文：[arXiv:2607.15330](https://arxiv.org/abs/2607.15330)
- 项目页：[robotics.xiaomi.com/xiaomi-robotics-1.html](https://robotics.xiaomi.com/xiaomi-robotics-1.html)
- 代码：[XiaomiRobotics/Xiaomi-Robotics-1](https://github.com/XiaomiRobotics/Xiaomi-Robotics-1)（读时 HEAD `0dd7aef`；论文写"Code and model checkpoints will be released"）
- 前作：Xiaomi-Robotics-0（论文中提到，作为微调基线）

本笔记依据论文 HTML v2 和项目页写成，我没有运行模型或复现训练。

## 架构

### Mixture-of-Transformers（VLM + DiT）

- **VLM**：Qwen3-VL，编码当前观测 `o_t` 和语言指令 `l`。
- **DiT**：与 VLM 层数相同、隐藏维度更小（推理更快），以流匹配（flow matching）生成动作块 `a_{t:t+H}`。
- **条件注入**：DiT 以机器人本体状态 `s_t` 和 VLM 的 KV cache 为条件；流匹配时间步用 adaLN 注入。
- **流匹配训练**：时间步从 `Beta(1.5, 1)` 采，再映射到 `[0, 0.999]`，更重视噪声大的时间步；损失是预测速度场与目标速度场的 L2。
- **推理**：从高斯噪声出发，**5 步 Euler 积分**（步长 Δτ=0.2）得到干净动作块。

### VLM 上的辅助动作监督（Choice Policies）

为了加速收敛，VLM 除了编码观测/指令，还通过 Choice Policies 直接预测动作块：

- 用 MLP 把机器人状态编成 token，连同 action query token 和 score query token 追加到视觉-语言 token 序列末尾；
- 这些 token 的输出现 `K` 个候选动作块及其分数；
- 用 winner-takes-all：只对 L1 距离最小的候选计算动作回归损失，分数目标就是每个候选与真值的 L1 距离。

**关键细节**：DiT 的注意力**不包含** VLM 预测动作的那些 token 的 KV，只关注语言和视觉 token 的表示。作者观察到让 DiT 看到这些动作 token 会退化——DiT 会直接抄 VLM 的动作，而不是从视觉语言上下文里真正 grounding。

### 三个规模变体

| 模型 | 层数 | VLM 隐藏维度 | VLM 参数 | DiT 隐藏维度 | DiT 参数 | 总参数 |
|---|---:|---:|---:|---:|---:|---:|
| Xiaomi-Robotics-1-2B | 28 | 2048 | 2.1B | 1024 | 470M | 2.6B |
| Xiaomi-Robotics-1-5B | 36 | 2560 | 4.4B | 1024 | 604M | 5.1B |
| Xiaomi-Robotics-1-10B | 36 | 4096 | 8.8B | 2048 | 1.5B | 10.5B |

## 数据

### 预训练：10 万小时 UMI 轨迹

- **规模**：100,000+ 小时真实世界操作轨迹，用 UMI 手持夹爪（[UMI](../datasets/umi.md)）和第一人称相机采集。
- **场景**：1,700+ 个场景，包括住宅、商业场所、工业场地、办公室和户外空间。
- **任务**：多样化的人类日常操作，没有机器人本体。
- **自动标注管线**：
  - 把长轨迹切成固定长度片段；
  - 用强 VLM（论文写 **Qwen3.5-27B**）为每个片段生成"状态转移"描述——夹爪和交互物体的状态变化；
  - 生产者-消费者架构：CPU 线程切片段写内存文件系统，客户端线程维持数百个 caption 请求并发；
  - 整批 10 万+ 小时数据约 **两周**标完。
- 这样模型学的是"根据语言描述的目标状态去生成动作，把场景从当前状态推进到描述的状态"。

### 后训练：约 1 万小时跨本体数据

- 自研真机数据：**7,200+ 小时**，用移动操作机器人和双臂机器人采集，任务包括整理沙发、整理鞋柜、收拾厨房用品等。
- 人工标注的 UMI 数据：**1,000+ 小时**，按时间分段并标注指令 prompt（与预训练的自动状态转移描述不同）。
- 开源机器人数据集（过滤后）。
- 合计约 10,000 小时。

后训练做两件事：**本体对齐**（把 UMI 夹爪的动作生成能力迁移到真实机器人）和**指令对齐**（从"按状态转移描述生成动作"切换到"理解祈使句指令并执行"）。

## 训练目标

```text
L = L_Flow + L_Regression + 0.1 × L_NTP
```

- `L_Flow`：DiT 流匹配损失；
- `L_Regression`：VLM Choice Policy 动作回归损失；
- `L_NTP`：在高质量视觉-语言数据上的 next-token prediction，保留 VLM 的视觉语言能力；视觉语言数据与 UMI 轨迹采样比例 **1:9**。
- 吞吐优化：一个 batch 内所有视觉语言 token 打包成一个序列做一次 VLM 前向；每个样本采 4 个流匹配时间步，四个 DiT 输入也打包成一次 DiT 前向，共用对应的 VLM KV cache。

## 实验结果

### 预训练 scaling

- **数据 scaling（5B 模型）**：在约 20k 小时 UMI 数据的 12.5%、25%、50%、100% 上预训练，指标是 held-out 验证集的动作 MSE。
  - 12.5% 和 25% 数据时验证误差先降后升（过拟合）；
  - 50% 和 100% 单调下降，100% 更陡；数据越多误差越低。
- **模型 scaling**：2B / 5B / 10B 在同样 20k 小时上预训练，模型越大验证动作误差越低，但**不同模型大小的差距不如数据规模差距明显**。
  - 作者解读：十亿参数级模型容量对当前数据分布可能已经足够，**数据量是泛化的主要瓶颈**。

### 后训练：未见环境 out-of-the-box

评测任务：鞋柜收纳、包袋打包、桌面整理、沙发整理（后训练见过任务类型，但评测环境和物体实例没见过）。

- **预训练数据量的迁移**：5B 模型、相同后训练配方，总体成功率随预训练数据比例单调上升：
  - 无动作预训练（直接 Qwen3-VL 初始化）→ **26%**
  - 12.5% → **53%**
  - 100% → **75%**
  - 做接触丰富的鞋柜整理：无预训练基线 0%，100% 预训练模型 75%。
  - 数据从 50% 翻倍到 100% 仍有 +6 个百分点，作者说没有饱和迹象。
- **模型大小的迁移**：都用 20k 小时预训练出的 checkpoint 做后训练：
  - 2B → 61%，5B → 75%，10B → 79%；
  - 鞋柜整理：2B 58% → 5B 75% → 10B 92%；
  - 沙发整理：5B 80%、10B 77%，两者接近。

### 新任务高效微调（真实机器人）

四个未出现在自研机器人数据里的新任务：手机打包（双手协作）、装洗衣（长程移动操作、多步指令）、给打印机加纸（高变形纸张）、装箱（多物体语言 grounding）。每个任务 10 次试验，对比 π0.5（官方 OpenPI 微调协议）和 Xiaomi-Robotics-0。

| 任务 | XR-1 <10 h/任务 | π0.5 <10 h/任务 | XR-1 <40 h/任务 | π0.5 <40 h/任务 |
|---|---:|---:|---:|---:|
| 手机打包 | 70 | 30 | 80 | 40 |
| 打印机加纸 | 70 | 20 | 60 | 20 |
| 装洗衣 | 80 | 40 | 100 | 50 |
| 装箱 | 80 | 70 | 100 | 100 |
| **平均** | **75** | **40** | **85** | **53** |

- 低数据设置中，打印机加纸（变形物体）成功率从最佳基线的 20% 提升到 70%；装洗衣 80%（progress 96%），π0.5 在打开洗衣机这一步就容易失败。
- 平均 progress：低数据 90% vs π0.5 66%。
- 注意：这里的"<40 h"是按全部 4 个任务共 144 小时算，不是每任务 40 小时（低数据是 25% 子集共 36 小时，平均每任务 <10 h）。

### 仿真 benchmark

| Benchmark | XR-1 | 第二名 | 相对提升 |
|---|---:|---:|---:|
| RoboCasa | **74.5** | 72.6 | +2.6% |
| RoboCasa365 | **57.4** | 46.6 | +23.2% |
| VLABench | **59.1** | 53.2 | +11.1% |
| RoboDojo | **13.93** | 8.80 | +58.3% |

- 数据来自项目页表格（平均成功率 %）。
- 注意：**论文摘要写 RoboDojo "average score 20.07 vs 13.07"**，而项目页表格写 13.93 vs 8.80，两者应是不同指标/口径（score vs success rate），引用时以具体来源为准。
- 评测协议（论文）：RoboCasa 用官方 300 条合成示范、24 任务 × 100 episodes × 5 场景；RoboCasa365 用官方每任务 100 条示范，评测 50 任务（18 seen atomic、16 seen composite、16 unseen composite）；VLABench 用 In-distribution 10 任务 × 500 示范训练，加 ERVLA 式 CoT 标注，50% 概率训练 CoT 的 NTP 损失，五条赛道每任务 50 episodes；RoboDojo 用官方协议评测 42+ 任务，按五个能力维度报告。

## 局限

论文和博客没有单列的局限性章节，从方法和结果能看到：

- **预训练数据只有 UMI**。10 万小时全是手持夹爪轨迹，没有机器人本体，也没有力/触觉；模型的动作先验是单夹爪准静态操作，对灵巧手、高频动态、全身控制不一定适用。
- **后训练仍需 1 万小时跨本体数据**。7.2k 小时自研真机数据成本很高，普通团队难以复制；开源数据只占一部分。
- **自动标注依赖 VLM 质量**。预训练语言条件是 Qwen3.5-27B 生成的状态转移描述，caption 错误或歧义会直接成为动作条件噪声；状态转移描述也不是人类祈使指令，需要靠后训练转换。
- **scaling 只在有限区间验证**。数据 scaling 只做到 20k 小时、12.5% 到 100%；模型 scaling 只到 10B 和 4 个任务，曲线还在上升但没有更大规模的结论；作者也承认算力限制。
- **真实评测任务有限**。out-of-the-box 只评 4 个任务（鞋柜收纳、包袋打包、桌面整理、沙发整理），新任务微调 4 个任务，每任务 10 次真实试验，统计波动大。
- **模型和代码截至 arXiv v2 写"将发布"**；仓库已存在，但权重开放程度和复现条件需以实际发布为准。
- **推理成本**。10.5B 总参数的 VLM + DiT + 5 步流匹配，控制频率和端侧部署成本需看具体硬件；论文没有单列推理延迟。
- **与 π0.5 的微调对比**。π0.5 在 LIBERO 等通用 benchmark 上的完整能力未全部对比；这里的对比限于四个新任务、每任务 10 次试验，且 XR-1 用了自己的后训练和异步微调配方。

## 我的分析

- **这篇论文和 UMI 是一条线上的**：[UMI](../datasets/umi.md) 提出用手持夹爪低成本采集、相对轨迹跨本体部署；Xiaomi-Robotics-1 把这套思路放大到 **10 万小时**，用"无本体预训练 + 少量真机对齐"打破机器人数据瓶颈。它回答了一个此前只有小规模证据的问题：**UMI 数据规模化后是否满足 scaling law**——答案在动作 MSE 和真实 out-of-the-box 成功率上都成立，且数据量的作用大于模型规模。
- **"无本体预训练"是关键词**。预训练阶段不需要机器人、不需要真机时间，靠人类手持夹爪把环境、任务、场景多样性铺满；后训练再做 embodiment alignment 和 instruction alignment。对比 [π0.5](../models/pi05.md) 的异构数据预训练（多机器人 + 网页数据 + 高层子任务）和 [LingBot-VA](lingbot-va.md) 的 1.6 万小时混合数据，XR-1 更极端：几乎全部数据来自 UMI。
- **架构选择很务实**：Qwen3-VL + DiT 的 MoT，加 VLM 侧 Choice Policy 辅助动作监督，再排除动作 token 的 KV 防止 DiT 抄答案。这个"既让 VLM 学动作以改善表征、又不让它破坏 DiT grounding"的细节，是训练大 VLA 时值得借鉴的工程经验。
- **Scaling 结论的现实含义**：数据量比模型大小更重要；如果经费有限，优先采更多样的数据，而不是盲目把模型从 5B 堆到 10B。和"data scaling > model scaling"的常识一致，但这是第一次在 10 万小时级 UMI 数据 + 10B VLA 上系统展示，并验证预训练增益能传后训练。
- **值得警惕的地方**：10 万小时 UMI 的采集组织和两周自动标注管线是小米级别的工程投入，工业复制门槛高；评测任务较少、真实试验次数少；RoboDojo 的 20.07 / 13.93 两个口径需要在引用时核对。它的效果还需要社区拿到模型后独立复现。
- **横向对比**：RoboCasa365 57.4% 超过前 SOTA 46.6%（+23.2% 相对提升），RoboCasa 74.5% 略高于 72.6%，VLABench 59.1% 高于 53.2%；在 [Cosmos Policy](cosmos-policy.md)（LIBERO 98.5、RoboCasa 67.1 等）等模型报数协议不同的情况下，不能直接跨 benchmark 比较。

## 相关笔记

- 模型：[π0](pi0.md)、[π0.5](pi05.md)、[π0.6](pistar06.md)、[LingBot-VA](lingbot-va.md)、[Cosmos Policy](cosmos-policy.md)
- 数据采集：[UMI](../datasets/umi.md)、[AgiBot World](../datasets/agibot-world.md)、[DROID](../datasets/droid.md)
- 评测：[RoboCasa](../datasets/robocasa.md)、[RoboTwin 2.0](../datasets/robotwin-2.md)、[LIBERO-Plus](../datasets/libero-plus.md)
- 专题：[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)

## 来源

- 论文：[Xiaomi-Robotics-1: Scaling Vision-Language-Action Models with over 100K Hours of Real-World Trajectories](https://arxiv.org/abs/2607.15330)，v1 2026-07-16，v2 2026-07-22；[HTML v2](https://arxiv.org/html/2607.15330v2)
- 项目页：[robotics.xiaomi.com/xiaomi-robotics-1.html](https://robotics.xiaomi.com/xiaomi-robotics-1.html)（含数据描述、scaling 曲线、微调和仿真表格）
- 代码：[XiaomiRobotics/Xiaomi-Robotics-1](https://github.com/XiaomiRobotics/Xiaomi-Robotics-1)，HEAD `0dd7aef`
