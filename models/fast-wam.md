---
type: model
tags: [wam, video-model, flow-matching, efficient-inference, open-source]
created: 2026-12-25
updated: 2026-12-28
---

# Fast-WAM

Fast-WAM 是清华大学 IIIS 与 Galaxea AI 合作的工作，第一版 2026-03-17 放到 arXiv（2603.16666v1，v2 2026-03-23），作者是 Tianyuan Yuan、Zibin Dong、Yicheng Liu、Hang Zhao。论文标题 *Fast-WAM: Do World Action Models Need Test-time Future Imagination?*

它问了一个很具体的问题：世界动作模型（WAM）的性能提升，到底来自**训练时的视频建模目标**，还是来自**推理时显式想象未来画面**？Fast-WAM 的做法是训练时保留视频协同训练（video co-training），推理时完全不生成未来视频，只用视频骨干对当前观测做一次前向，直接出动作。结论是：

- 推理时不想象未来，性能仍与"先想象再执行"的 WAM 变体接近；
- 去掉训练时的视频协同训练，性能掉得更多；
- 不依赖具身预训练，在 LIBERO 97.6%、RoboTwin 2.0 91.8%，真实叠毛巾任务 190 ms 延迟，比现有 imagine-then-execute WAM 快 4 倍以上。

代码、权重和数据开源（MIT 许可）。本笔记依据论文 v2、项目页和仓库 README（commit `7faa711`）写成，我没有运行过模型。

## 解决什么问题

WAM 的主流用法是"先想象再执行"（imagine-then-execute）：

1. 用视频扩散模型迭代去噪，生成一段未来画面；
2. 再根据未来画面预测动作（逆动力学），或者视频和动作在同一个扩散过程里一起生成。

这样做有两个隐含假设：模型能力强是因为推理时看到了未来；视频生成和动作预测必须在同一个生成过程里。代价也明显：每次出动作都要做多步视频去噪，推理慢，难实时闭环。

在此之前的 [Cosmos Policy](cosmos-policy.md) 也属于联合去噪路线（动作、未来图像、价值一起生成）。Fast-WAM 把"训练时的视频监督"和"推理时的视频生成"拆开，用一组控制变量实验分别测量两者的贡献。

## 方法

### 架构

Fast-WAM 是共享注意力的混合 Transformer（Mixture-of-Transformer，MoT）：

| 部分 | 内容 |
|---|---|
| 视频骨干 | Wan2.2-5B 的 DiT，复用其 T5 文本编码器和视频 VAE |
| 动作专家 | 与视频分支同架构的 DiT，隐藏维度降到 1024，约 10 亿参数 |
| 总参数 | 约 60 亿 |
| 动作块 | H = 32 步 |
| 视频隐帧 | 未来帧按时间下采样 4 倍，一个动作块对应 9 帧 |
| 图像输入 | 多相机图像在进 VAE 前拼成一张图 |

**三组 token 和注意力掩码**：

- 当前观测第一帧的干净隐 token：视觉锚点，不注意力到其他任何 token。
- 未来帧的带噪隐 token：只在训练时存在，视频分支内部双向注意，可以看第一帧。
- 动作 token：动作分支内部双向注意，可以看第一帧，但**不能看未来视频 token**。

论文认为这个掩码很关键：它防止未来信息泄漏进动作分支，让动作预测只能依赖当前观测和视频骨干的表示。所有 token 都通过交叉注意力看语言嵌入。

### 训练目标

动作和未来视频隐变量都用同一个流匹配损失：

```text
y_t = (1 − t) y + t ε
L_FM(y) = E || f_θ(y_t, t, o, l) − (ε − y) ||²
L = L_act(a_{1:H}) + λ · L_vid(z_{1:T})
```

- `y = a` 时是动作损失 `L_act`。
- `y = z` 时是视频协同训练损失 `L_vid`。
- 噪声采样时间 `t` 用 Wan2.2 的 logit-normal 分布。
- 推理时动作和解码都用 10 步去噪，CFG 系数 1.0。
- 优化器 AdamW，学习率 1e-4，权重衰减 0.01，余弦退火，mixed precision，梯度裁剪 1.0。

### 推理

Fast-WAM 推理时**删掉整个未来视频分支**：

- 只保留第一帧的干净隐 token；
- 视频骨干对它前向一次，得到带世界先验的 latent 表示；
- 动作专家用这份表示做动作去噪，直接输出动作块。

没有未来视频去噪、没有 VAE 解码未来帧，所以延迟从 IDM 变体的 810 ms 降到 190 ms（RTX 5090D V2 32GB）。

### 控制变量变体

为了拆开两个因素，作者在同一套代码下实现了三个变体：

| 变体 | 训练 | 推理 | 对应哪类 WAM |
|---|---|---|---|
| Fast-WAM | 动作 + 视频协同训练 | 只看第一帧，直接出动作 | 本文方法 |
| Fast-WAM-Joint | 动作 + 视频一起流匹配，视频和动作 token 可以互相注意 | 视频和动作一起去噪 | DreamZero、UWM、Motus 这类联合式 |
| Fast-WAM-IDM | 动作 + 视频协同训练；对真实未来视频 token 加噪的概率 p=0.5 | 先生成未来视频，再以它为条件预测动作 | LingBot-VA 这类"视频→动作"式 |
| Fast-WAM w.o. video co-train | 只训动作，去掉 `L_vid` | 同 Fast-WAM | 直接检验视频建模目标本身 |

这三个变体的差别只在训练目标或推理方式，骨干、分词、优化器、数据尽量一致，所以比较的是可控的。

## 训练和运行

- 模拟：LIBERO 每个套件 500 条示范、10 个任务，训练 20k 步；RoboTwin 2.0 用 2500 条干净场景 + 25000 条强随机化示范、50 多个任务，训练 30k 步。
- 真实：Galaxea R1 Lite 平台，采集 60 小时遥操作叠毛巾示范，训练 30k 步。
- 训练用 DeepSpeed ZeRO-1，`scripts/train_zero1.sh 8 ...`；仓库后续更新增加了约 10% 的训练加速（编译去噪核心 + 批量 VAE 编码 + CUDA Graph）。
- 数据格式支持 LeRobot 2.1 和 3.0；Hugging Face 上有 `yuanty/fastwam` 权重和 `yuanty/LIBERO-fastwam` 数据集。
- 依赖环境：Python 3.10、PyTorch 2.7.1+cu128；首次使用前要运行 `scripts/preprocess_action_dit_backbone.py` 从 Wan2.2 DiT 插值生成动作专家初始化，以及可选地预计算 T5 文本嵌入。
- 仓库附带可选 IDM checkpoint（`libero_optional_idm_2cam224.pt`）：同一个模型可以在 `idm`（先想象再执行）和 `first_frame`（跳过想象）两种推理模式间切换；README 报告两种模式在 LIBERO 上平均成功率 98.55% 和 97.75%。

## 评测结果

### LIBERO（40 个任务，2000 次试验）

| 方法 | 具身预训练 | Spatial | Object | Goal | Long | 平均 |
|---|---|---:|---:|---:|---:|---:|
| OpenVLA | 是 | 84.7 | 88.4 | 79.2 | 53.7 | 76.5 |
| π0 | 是 | 96.8 | 98.8 | 95.8 | 85.2 | 94.1 |
| π0.5 | 是 | 98.8 | 98.2 | 98.0 | 92.4 | 96.9 |
| LingBot-VA | 是 | 98.5 | 99.6 | 97.2 | 98.5 | 98.5 |
| Motus | 是 | 96.8 | 99.8 | 96.6 | 97.6 | 97.7 |
| **Fast-WAM** | 否 | 98.2 | 100.0 | 97.0 | 95.2 | **97.6** |
| Fast-WAM-Joint | 否 | 99.6 | 99.4 | 98.2 | 96.8 | 98.5 |
| Fast-WAM-IDM | 否 | 98.8 | 97.8 | 97.8 | 97.6 | 98.0 |
| Fast-WAM 去掉视频协同训练 | 否 | 89.2 | 99.2 | 95.4 | 90.0 | 93.5 |

### RoboTwin 2.0（超过 50 个双臂任务，每个任务 100 次试验，干净和随机化两种场景）

| 方法 | 具身预训练 | Clean | Rand. | 平均 |
|---|---|---:|---:|---:|
| π0 | 是 | 65.92 | 58.40 | 62.2 |
| π0.5 | 是 | 82.74 | 76.76 | 79.8 |
| Motus | 是 | 88.66 | 87.02 | 87.8 |
| Motus from WAN2.2 | 否 | 77.56 | 77.00 | 77.3 |
| LingBot-VA | 是 | 92.90 | 91.50 | 92.2 |
| LingBot-VA from WAN2.2 | 否 | 80.60 | — | 80.6 |
| **Fast-WAM** | 否 | 91.88 | 91.78 | **91.8** |
| Fast-WAM-Joint | 否 | 90.84 | 90.32 | 90.6 |
| Fast-WAM-IDM | 否 | 91.16 | 91.34 | 91.3 |
| Fast-WAM 去掉视频协同训练 | 否 | 82.76 | 84.80 | 83.8 |

结论：在两个基准上，Fast-WAM 和两个"想象未来"的变体都在 1 到 2 个百分点内；去掉视频协同训练则掉 4 到 8 个百分点。换句话说，训练目标比推理结构重要。

### 真实叠毛巾任务和延迟

在 Galaxea R1 Lite 上叠毛巾，报告成功率、平均完成时间和推理延迟：

- Fast-WAM 系列有视频协同训练的变体，在不做具身预训练的情况下都明显好于不预训练的 π0.5。
- 论文说带预训练的 π0.5 整体仍然最强，成功率最高、时间最短。
- Fast-WAM-IDM 成功率在 Fast-WAM 家族里最高，Fast-WAM 的完成时间更好。
- 去掉视频协同训练的版本成功率只剩 10%，且完成时间最长。
- 延迟：Fast-WAM 190 ms，Fast-WAM-IDM 810 ms；论文称比现有 imagine-then-execute WAM 快 4 倍以上。

## 局限

论文的局限和从实验中能看到的边界：

- **只测了 6 亿参数的规模**。结论是否在更大参数、更长视频时域、更复杂任务下成立，作者留作未来工作。
- **真实任务只有叠毛巾一项**。一个 60 小时数据的布料折叠任务，样本单一；其他操作类型的结论要谨慎外推。
- **没有具身预训练**。作者把"不做具身预训练也能强"当成优点，但在数据更少的新任务上，和 π0.5 这类预训练 VLA 的差距仍存在（真实任务里 π0.5 仍是最好）。
- **联合训练的视频损失增加训练成本**。推理省了，训练时仍要采样未来视频隐变量，并要为视频模型 / VAE 准备图像序列。
- **推理仍需 10 步动作去噪**。190 ms 只够 5 Hz 左右的控制频率，高频灵巧任务可能还需要动作块、蒸馏或更少步数。
- **动作时域固定**。实验里动作块 H=32、未来 9 帧，没有做时域长度的消融。

## 我的分析

- **这是对 WAM 的一次"消融式提问"**。之前很多工作把"预测未来"当成 WAM 的定义特征，Fast-WAM 说明推理时不预测未来也能保住性能，WAM 的收益更像是**视频预训练提供的表征先验**。这个结论会影响后面 WAM 的设计取向：未必都要把视频生成部署到线上。
- **和 [Cosmos Policy](cosmos-policy.md) 对比**：Cosmos Policy 用未来画面和价值的预测做 best-of-N 规划，把世界模型放在推理链里；Fast-WAM 把世界建模只放在训练目标里，推理走直接策略。前者更慢但能搜索，后者更快。两种思路都建立在"视频先验有用"，只是用途不同。
- **掩码设计值得借鉴**：动作 token 能看当前帧、不能看未来带噪帧，保证世界建模不泄漏答案；第一帧 token 不作输出，只当共享锚点。这是 MoT 架构里把"辅助任务"和"主任务"隔开的标准做法。
- **"训练时多一个损失，推理时零额外成本"** 是很划算的性价比方案。对资源有限的团队，如果想利用视频模型的先验又不想承担视频生成的延迟，这个设计值得优先考虑。
- **可复现性不错**：代码 MIT 开源，权重和数据在 Hugging Face，训练脚本只有单机 8 卡入口；但基座是 5B 视频模型、总参数 6B，个人在 32GB 单卡上能推理但不一定能训练。

## 相关笔记

- 论文：[Fast-WAM](https://arxiv.org/abs/2603.16666)，2026-03-17
- 项目页：[Fast-WAM](https://yuantianyuan01.github.io/FastWAM/)
- 代码：[yuantianyuan01/FastWAM](https://github.com/yuantianyuan01/FastWAM)；权重：[yuanty/fastwam](https://huggingface.co/yuanty/fastwam)
- 模型：[Cosmos Policy](cosmos-policy.md)、[DreamZero](dreamzero.md)、[GR00T 2](groot2.md)
- 专题：[WAM 概述](../topics/WAM概述.md)
- 数据集：[LIBERO](../datasets/libero.md)

## 来源

- 论文：[Fast-WAM: Do World Action Models Need Test-time Future Imagination?](https://arxiv.org/abs/2603.16666)，v1 2026-03-17，v2 2026-03-23；[HTML v2](https://arxiv.org/html/2603.16666v2)
- 项目页：[yuantianyuan01.github.io/FastWAM](https://yuantianyuan01.github.io/FastWAM/)
- 仓库：[yuantianyuan01/FastWAM](https://github.com/yuantianyuan01/FastWAM)，commit `7faa711`，MIT 许可
- 权重与数据：[yuanty/fastwam](https://huggingface.co/yuanty/fastwam)、[yuanty/LIBERO-fastwam](https://huggingface.co/datasets/yuanty/LIBERO-fastwam)
