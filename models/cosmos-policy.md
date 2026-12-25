---
type: model
tags: [wam, video-model, diffusion, world-model, value-function, planning, open-source]
created: 2026-12-25
updated: 2026-12-25
---

# Cosmos Policy

Cosmos Policy 是 NVIDIA 的 Cosmos Lab 与斯坦福、哥伦比亚大学等合作的工作，2026-01-22 放到 arXiv（2601.16163v1），标题 *Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning*，发表在 ICLR 2026。作者包括 Moo Jin Kim、Yihuai Gao、Tsung-Yi Lin、Yen-Chen Lin、Yunhao Ge、Grace Lam、Percy Liang、Shuran Song、Ming-Yu Liu、Chelsea Finn、Jinwei Gu。

它的思路很直接：拿预训练的视频生成模型 Cosmos-Predict2，**不改任何结构**，只用目标平台上的机器人示范做**单阶段后训练**，就把它变成策略。动作、未来状态图像和价值都编码成视频模型隐空间里的"隐帧"，和视频帧一起做扩散去噪。同一个模型因此同时是策略、世界模型和价值函数，还能在推理时用 best-of-N 做基于模型的规划。

代码、权重和训练数据在 GitHub `NVlabs/cosmos-policy` 和 Hugging Face 集合 `nvidia/cosmos-policy` 公开。本笔记依据论文 v1 和仓库 README 写成，我没有运行过模型。

## 解决什么问题

视频模型已经能生成符合物理规律的未来画面，把这种时空先验拿来做机器人策略是 2025 年后的一条新路线（即 [WAM（世界动作模型）](../topics/wam.md) 方向）。但已有做法通常有这些麻烦：

- **多阶段后训练**：先拿视频模型做世界模型，再单独训练动作头或逆动力学模型，流程复杂。
- **新增结构**：需要加动作编码器、动作解码器、专门的 action expert，破坏原视频模型的预训练结构。
- **不是统一模型**：策略、世界模型、价值函数各训一个，互相不一致。
- **需要额外动作标注**：很多 VLA 路线依赖大规模动作数据预训练，视频模型只需要视频先验。

Cosmos Policy 的问题是：能不能只靠一次后训练，把视频模型本身变成策略，同时保留它预测未来、评估好坏的能力？

## 方法

### 基座：Cosmos-Predict2

- Cosmos-Predict2-2B-Video2World：隐空间视频扩散模型，约 20 亿参数。
- 输入一张起始图像和 T5-XXL 文本嵌入，用扩散 Transformer（DiT）预测后续帧。
- 用 Wan2.1 的时空 VAE 编码：视频 `(1+T)×H×W×3` 压成 `(1+T')×H'×W'×16`，其中 `T' = T/4`、`H' = H/8`、`W' = W/8`。
- 训练目标是 EDM 去噪分数匹配：`||D_θ(x_0 + n, σ, c) − x_0||²`。

### 隐帧注入（latent frame injection）

不改结构的关键是把机器人模态塞进已有的隐帧序列。具体做法：

- 把机器人状态、动作块、价值这些向量**归一化到 [-1, 1]，然后复制填满一个 `H'×W'×C'` 的隐空间体积**，当作一帧"图像"。
- 对额外的相机视角，直接把图像插到图像序列里。
- 以"两个固定第三人称相机 + 一个腕部相机"的平台为例，11 帧隐序列依次是：

```text
1  空白占位（VAE 时间压缩需要）
2  机器人本体状态 s
3  腕部图像
4  第一第三人称图像
5  第二第三人称图像
6  动作块 a
7  未来本体状态 s'
8  未来腕部图像
9  未来第一第三人称图像
10 未来第二第三人称图像
11 未来状态价值 V(s')
```

也就是 `(s, a, s', V(s'))` 的顺序。给某几帧加噪、其余帧保持干净作为条件，模型就在学习对应的条件分布：

| 条件 | 预测目标 | 学的函数 |
|---|---|---|
| `s` | `a, s', V(s')` | 策略 `p(a, s', V(s') | s)` |
| `s, a` | `s', V(s')` | 世界模型 `p(s', V(s') | s, a)` |
| `s, a, s'` | `V(s')` | 价值函数 `p(V(s') | s, a, s')` |

价值标签是蒙特卡罗回报 `γ^(H−t) R(s_H, a_H)`：只有回合结束有奖励（0 到 1），用折扣把终端奖励往回传。

### 联合训练

- 每步训练从 `(s, a, s', V(s'))` 四元组采样。
- 50% 的 batch 来自示范数据，训练策略（预测 `a, s', V`）。
- 另外 50% 来自 rollout 数据，再平分两半：一半训练世界模型，一半训练价值函数。
- 初始阶段 rollout 数据就是示范数据加上失败的示范（LIBERO 和 RoboCasa 里大约 10% 到 20% 的示范重放时会失败）。
- 策略学习时额外预测 `s'` 和 `V(s')`，世界模型额外预测 `V(s')`，这些辅助监督本身也提升了策略性能（消融里去掉辅助损失掉 1.5 个百分点，从零训练掉 3.9 个百分点）。
- 解码方式有两种：并行解码（快，直接出 `a, s', V`）和从左到右自回归解码（质量更高，允许策略和世界模型/价值用不同 checkpoint）。

### 从 rollout 经验改进，做基于模型的规划

只用示范数据训练的世界模型和价值函数只在成功轨迹上见过，不会预测"拿不稳滑块会掉"这种错误。作者收集策略自己的 rollout：

- 部署策略，在多种初始条件下跑，记录轨迹和成败（或者部分得分）。
- 在这批 rollout 上微调 checkpoint，其中 90% 的 batch 训练世界模型和价值函数，只有 10% 训练策略。
- **双部署（dual deployment）**：原来的 checkpoint 继续当策略，微调后的 checkpoint 当世界模型和价值函数。这样规划用的预测模型是在原策略的 on-policy 数据上训出来的。
- **best-of-N 规划**：策略采多个动作候选，规划模型预测每个候选的未来状态和价值，选预测价值最高的执行。为了降方差，每个动作让世界模型预测 3 次、每次对价值函数问 5 次，共 15 个价值；用"多数均值"——先按阈值判断多数预测成功还是失败，再在多数派内求平均。
- 规划时一次执行完整动作块，不做滚动时域，省掉额外的推理开销；并行推理用 N 张卡同时搜索。

## 训练和推理成本

仓库 README 给出的资源需求：

| 用途 | 资源 |
|---|---|
| LIBERO 推理（不用规划） | 1 张卡，约 6.8 GB 显存 |
| RoboCasa 推理（不用规划） | 1 张卡，约 8.9 GB 显存 |
| ALOHA 推理（不用规划） | 1 张卡，约 6.0 GB 显存 |
| ALOHA 推理 + best-of-N 规划 | 建议 N 张卡，每张约 10 GB 显存 |
| LIBERO 训练 | 64 张 H100 80GB，约 48 小时 |
| RoboCasa 训练 | 32 张 H100 80GB，约 48 小时 |
| 小规模 ALOHA 训练（少于 200 条示范） | 8 张 H100 80GB，约 48 小时 |

推理接口：`get_action()` 返回 `actions`（动作块）、`future_image_predictions`（预测的未来第三人称图和腕部图）、`value_prediction`（价值）。LIBERO 默认动作块 16 步、执行 16 步；RoboCasa 执行前一半；ALOHA 动作块 50 步（25 Hz 下 2 秒），整块执行。

## 评测结果

### LIBERO（6000 次试验）

| 方法 | Spatial | Object | Goal | Long | 平均 |
|---|---:|---:|---:|---:|---:|
| Diffusion Policy | 78.3 | 92.5 | 68.3 | 50.5 | 72.4 |
| π0 | 96.8 | 98.8 | 95.8 | 85.2 | 94.2 |
| π0.5 | 98.8 | 98.2 | 98.0 | 92.4 | 96.9 |
| OpenVLA-OFT | 97.6 | 98.4 | 97.9 | 94.5 | 97.1 |
| CogVLA | 98.6 | 98.8 | 96.6 | 95.4 | 97.4 |
| **Cosmos Policy** | 98.1 | 100.0 | 98.2 | 97.6 | **98.5** |

### RoboCasa（24 个厨房任务，3600 次试验）

只用每个任务 50 条人遥操作示范训练（不用 MimicGen 生成的 1000 条），平均成功率 **67.1%**。对比：GR00T-N1 49.6（300 条）、π0 62.5（300 条）、GR00T-N1.5 64.1（300 条）、Video Policy 66.0（300 条）、FLARE 66.4（300 条）。评测的物体实例都未见过，5 个场景里还有 2 个风格没在训练中出现。

### 真实 ALOHA 双臂任务

四个任务：把物体放到盘子上（80 条示范）、叠 T 恤（15 条）、把糖果收进碗（45 条）、把糖放进滑块自封袋（45 条）。在 ALOHA 上把控制频率从 50 Hz 降到 25 Hz，输入 14 个关节角和三路图像，动作块 50 步。

- 不用规划的直接策略，在四个任务综合得分上最高，四个任务里三个超过 Diffusion Policy、π0、π0.5、OpenVLA-OFT+。
- 对比模型在需要高度多模态抓取和毫米级精度的两个任务上明显吃力：π0.5 抓不稳自封袋滑块；OpenVLA-OFT+ 在两个糖果中间伸手，作者猜测是 L1 回归头不适合多模态动作分布。
- 基于模型的规划（V(s') 版本）：在难初始条件下，最后两个任务平均再加 12.5 分；比直接用 Q(s, a) 做无模型规划更好，作者认为数据少时学准 Q 函数更难。

### 消融

- 去掉辅助预测损失（只学 `p(a|s)`）：LIBERO 平均掉 1.5 个百分点。
- 从零权重训练（不用视频模型先验）：掉 3.9 个百分点；在 ALOHA 叠 T 恤任务上得分 80.8，比完整模型低 18.7 分，动作还更抖。

## 局限

论文列出的局限：

- **规划很慢**：best-of-N 生成一个动作块约 5 秒，不适合动态任务。
- **规划依赖大量 rollout 数据**：要让世界模型和价值函数覆盖示范分布外的情况，需要真机 rollout；数据少了预测不准。
- **搜索只做了一层**：best-of-N 没有多步树搜索，扩展预测时域和搜索深度可能更好但成本更高。
- **算力门槛高**：训练用 8 到 64 张 H100；小规模真机微调也要 8 卡。
- **视频模型基座有固定假设**：隐帧注入依赖 VAE 的时间压缩方式（每 4 帧压成 1 帧），需要空白占位帧，换基座要重新设计序列布局。

## 我的分析

- **"不改结构"是这篇论文最大的工程价值**。动作不用专门的 action expert，而是当"一帧被复制填满的隐图像"，直接复用视频模型的扩散目标和预训练权重。这和 π0 系列"在 VLM 旁边加动作专家"是两条明显不同的技术路线。
- **策略、世界模型、价值函数三位一体**，通过"遮住哪几帧"决定当前训练哪个任务。这个设计比单独训三个模型更一致，也让推理时的 best-of-N 可以直接复用同一个权重的不同条件方式。
- **视频先验的收益有消融支持，但幅度中等**。LIBERO 上从零训练只掉 3.9 分，说明在 64 卡规模下做 LIBERO 这种任务，数据量本身就能补回很多；视频先验在真机小数据（ALOHA 15 到 80 条）上更有价值。
- **规划和执行解耦在双部署**很实用：原策略当"提议器"，微调后的模型当"评估器"，评估器用原策略的 on-policy 数据训练，避免评估器和策略一起漂移。
- **和 [π0.7](pi07.md) 的世界模型用法对照**：π0.7 用独立世界模型生成子目标图像给 VLA 当条件；Cosmos Policy 把世界模型融进策略本体，通过预测未来价值来做搜索。前者像"给提示"，后者像"在心里模拟再选"。
- **现实门槛**：想在一个新机器人平台上复现最轻量的版本，至少要 8 卡 H100 级别的微调，推理可以压到 6 到 10 GB 显存。比训练便宜，但比 π0.5 的 8 GB 推理（openpi）略高。

## 相关笔记

- 公司：[NVIDIA](../companies/nvidia.md)
- 论文：[Cosmos Policy](https://arxiv.org/abs/2601.16163)，2026-01-22
- 代码：[NVlabs/cosmos-policy](https://github.com/NVlabs/cosmos-policy)；权重和数据：[Hugging Face](https://huggingface.co/collections/nvidia/cosmos-policy)
- 模型：[DreamZero](dreamzero.md)、[GR00T 2](groot2.md)（WAM 同类工作）、[π0.7](pi07.md)（世界模型生成子目标）、[π0](pi0.md)（动作专家路线）
- 专题：[WAM 概述](../topics/wam.md)
- 数据集：[LIBERO](../datasets/libero.md)、[RoboCasa](../datasets/robocasa.md)

## 来源

- 论文：[Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning](https://arxiv.org/abs/2601.16163)，2026-01-22；[HTML v1](https://arxiv.org/html/2601.16163v1)
- 项目页：[research.nvidia.com/labs/cosmos-lab/cosmos-policy](https://research.nvidia.com/labs/cosmos-lab/cosmos-policy/)
- 代码与 README：[NVlabs/cosmos-policy](https://github.com/NVlabs/cosmos-policy)
- 模型与训练数据：[nvidia/cosmos-policy](https://huggingface.co/collections/nvidia/cosmos-policy)
