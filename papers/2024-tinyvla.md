---
type: paper
title: "TinyVLA: Towards Fast, Data-Efficient Vision-Language-Action Models for Robotic Manipulation"
venue: "RA-L 2025"
year: 2024
url: "https://arxiv.org/abs/2409.12514"
tags: [vla, tiny, efficient, diffusion-policy, lora, pythia, data-efficient]
created: 2026-12-25
updated: 2026-12-25
---

# TinyVLA：小而快的 VLA

TinyVLA 是美的集团 AI Lab、华东师范大学、上海大学、雪城大学、北京人形机器人创新中心（Junjie Wen*、Yichen Zhu* 等，* 共同一作）的工作，2024-09-19 首次放到 arXiv（2409.12514，v5 2025-05-13），被 IEEE RA-L 2025 接收。项目页：[tiny-vla.github.io](https://tiny-vla.github.io/)。代码：[liyaxuanliyaxuan/TinyVLA](https://github.com/liyaxuanliyaxuan/TinyVLA)。

它关注 2024 年 VLA 的两个实际痛点：**推理慢**（OpenVLA 7B 单次动作约 292 ms，自回归解码动作 token）、**训练数据贵**（需要大规模机器人数据预训练）。TinyVLA 的答案是：

1. 用**小而快**的多模态模型做策略 backbone（Pythia 70M–1.4B + LLaVA 视觉语言对齐）；
2. **不预训练机器人数据**，直接多任务微调，LoRA 只训 5% 参数；
3. **用 Diffusion Policy 做动作解码头**替代自回归离散 token，既精确又避开自回归解码开销。

结果：TinyVLA-H（1.3B）在真实 Franka 5 任务平均 94.0%，高于 OpenVLA（68.3%）；参数少 5.5 倍，速度快约 20 倍（14 ms vs 292 ms，A6000 单卡）。

本笔记依据论文 HTML v5 和项目页写成，我没有运行代码或复现训练。

## 背景

- 2024 年 VLA 主流做法（如 [OpenVLA](../code/openvla.md)、[RT-2](../papers/2023-rt2.md)）把动作离散化为 token，用 7B 级 VLM 自回归预测，推理慢、需要大量机器人数据预训练（OpenVLA 用了 970K 轨迹）。
- 直接用连续性/高维动作做离散 tokenization 训练困难，容易塌缩到单一状态。
- 小 VLM（<3B）虽然快，但直接用它们做策略、怎么接连续动作头、能不能保持语言理解，还没有系统研究。

## 方法

### 1. 小型 VLM backbone

- VLM 参数范围 **70M 到 1.4B**；语言模型用 **Pythia** 系列（70M / 160M / 410M / 1B / 1.4B 级别）。
- 按 **LLaVA** 的流程在 LLaVA 视觉语言数据上训练 VLM（视觉编码器 + 投影对齐 + 语言模型）。
- 机器人微调时保留 VLM 所有模块（视觉 backbone 和视觉-语言对齐模块）。

### 2. 参数高效微调（LoRA）

- 在注意力 Q、K、V 权重上插入 LoRA，冻结其余 Transformer 权重；可训练参数只占整个 Transformer 的 **5.0%**。
- 用 LoRA 的目的是**保留预训练语言能力**，同时允许适应机器人数据。
- 训练完成后把 LoRA 重参数化合并回标准权重，提高推理速度，不增加推理开销。

### 3. Diffusion Policy 动作解码头

- 用 DDPM 式 Diffusion Policy（[Diffusion Policy](../papers/2023-diffusion-policy.md)）替代离散 token 自回归。
- 数据流：
  1. VLM backbone 编码多视角图像和语言指令得到多模态特征；
  2. 自适应池化 + LayerNorm 把变长序列压成固定、紧凑的特征；
  3. 与机器人本体状态向量拼接；
  4. 经过 3 层 MLP 生成条件 embedding；
  5. 标准 Diffusion Policy 训练/采样，输出连续动作块。
- VLM 部分用 LoRA 微调，DP 头全参训练；整体端到端训练。

### 三个规模

| 模型 | 总参数 | 可训练参数 |
|---|---:|---:|
| TinyVLA-S | 422M | 101M |
| TinyVLA-B | 740M | 138M |
| TinyVLA-H | 1.3B | 143M |

（注：这几个总参数与 Pythia 不同尺寸的 VLM 对应；名字 S/B/H 是论文的叫法。）

## 实验

### 仿真（MetaWorld）

- 多任务设置，每条任务 50 条示范，3 个随机种子 × 5 次迭代。
- TinyVLA 比 Diffusion Policy 平均高约 **21.5 个点**；在 MetaWorld Hard 场景上性能约为 DP 的 **6 倍**。
- 注意：这里的 DP 基线按 RT-1/YAY 做法用 FiLM 注入语言；TinyVLA 用强预训练 VLM 带来的语义和世界知识。

### 真实 Franka 单臂（5 任务）

每任务 20 次试验，3 个 checkpoint 取均值±标准差；多任务训练，每任务 50 条示范左右：

| 模型 | 轨迹预训练 | 总参数 | PlaceTennis | FlipMug | StackCubes | CloseDrawer | OpenBox | 平均 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Diffusion Policy | 无 | 111M | 16.7 | 30.0 | 3.3 | 73.3 | 53.3 | 35.3 |
| Multimodal Diffusion | 无 | 230M | 23.3 | 13.3 | 6.7 | 36.7 | 10.0 | 18.0 |
| OpenVLA | 970K | 7.2B | 83.3 | 51.7 | 40.0 | 85.0 | 81.7 | 68.3 |
| TinyVLA-S | 无 | 422M | 8.3 | 6.7 | 6.7 | 60.0 | 35.0 | 23.3 |
| TinyVLA-B | 无 | 740M | 76.7 | 76.7 | 71.7 | 81.7 | 80.0 | 77.4 |
| **TinyVLA-H** | 无 | 1.3B | **90.0** | **98.3** | **98.3** | **96.7** | **86.7** | **94.0** |

- TinyVLA-H 平均比 OpenVLA 高 **25.7 个点**（94.0 vs 68.3），且没用任何机器人轨迹预训练；但 OpenVLA 基线用了 970K 轨迹预训练 + 195M 可训练参数，对比协议不同（TinyVLA 是直接 50 demo 多任务微调）。
- 从 TinyVLA-S 到 H 性能大幅上升（23.3 → 77.4 → 94.0），作者认为遵循 scaling law；但 S（422M）显著低于同量级 B，可能受特定模型尺寸/训练稳定性影响。

### 真实双臂 UR5（3 任务）

10 次试验/任务：

| 模型 | PlaceBread | StackCubes | PlaceTennisBag |
|---|---:|---:|---:|
| Diffusion Policy | 40.3 | 31.3 | 43.0 |
| OpenVLA | 0.0 | 0.0 | 0.0 |
| TinyVLA-H | 76.7 | 36.7 | 30.0 |

- TinyVLA-H 在 PlaceBread 大幅领先，但 StackCubes（36.7 vs 31.3）略好、PlaceTennisBag（30.0 vs 43.0）不如 DP。
- OpenVLA 在双臂设置下全 0，说明其多视角处理/跨本体迁移在双臂微调上不成功（或者作者对 OpenVLA 的双臂适配较简单）。

### 速度

A6000 单 GPU 单次动作预测：

| 模型 | 参数量 | 延迟 |
|---|---:|---:|
| OpenVLA-7B（Prismatic-7B） | 7B | 292 ms |
| 同架构换成 TinyVLA 的 1B VLM（OpenVLA-1B） | 1B | 140 ms |
| TinyVLA-1B（扩散头，LoRA 已合并） | 1B | **14 ms** |

- 仅把 VLM 从 7B 换到 1B，速度提升约 2 倍（292 → 140 ms）；再换成扩散解码头去掉自回归动作 token 生成，降到 14 ms，比 OpenVLA-7B 快约 **20 倍**。
- 作者结论：速度来自"小 VLM + 扩散动作头"两者的共同作用；参数量接近 1B 时，OpenVLA-1B 仍比 TinyVLA-1B 慢 10 倍。

### 动作头消融（TinyVLA-H）

| 动作头 | PlaceTennis | FlipMug | StackCubes | CloseDrawer | OpenBox |
|---|---:|---:|---:|---:|---:|
| MLP | 0 | 0 | 0 | 0 | 0 |
| ACT | 13.3 | 8.3 | 8.3 | 13.3 | 23.3 |
| **Diffusion** | **90.0** | **98.3** | **98.3** | **96.7** | **86.7** |

- 直接把 VLM 特征接 MLP 回归动作完全失败（0%）；ACT 也低；扩散头是成功关键。
- 这个消融很重要：说明"小 VLM + 线性/MLP 头"不够，必须用能建模多峰动作分布的生成式头。

### 泛化

- **指令泛化**： 
  - 没见过的颜色（"Upright the tipped-over green mug"）成功；
  - 两个都见过的物体，"Pick the pink cube"成功且不只会复读训练轨迹；
  - 完全没见过的玩具车，可以根据语言识别并放进盒子（部分试验需要人类辅助）。
- **物体/外观泛化**：倒杯子、关抽屉、开盒盖等任务在未见物体/新外观上表现不错。
- **背景泛化**：换桌垫颜色（深蓝、黄、灰、木质）仍能执行。
- **双臂干扰物**：bread→plate、stack cubes、unzipping bag + tennis ball 等任务在有干扰物时仍完成。
- **视角/环境泛化**：左/右相机 ±15°、±30° 视角偏移；新环境 3 个任务、8 种视角变化。
- 作者认为：不预训练 QA 对（不像 RT-2），VLM 预训练里的世界知识仍带来组合泛化，只是规模有限。

## 局限

- **评测任务简单、规模小**。真实 Franka 5 个桌面任务（放网球、翻杯、叠积木、关抽屉、开盒），双臂 3 个任务，每任务 10–20 次试验；都是准静态桌面抓放，没有长程、接触丰富、动态或移动操作任务。
- **数据效率对比不完全公平**。TinyVLA 用 50 demo/任务多任务微调，OpenVLA 基线的轨迹预训练数据量、微调方式、参数规模都不同（970K 轨迹 + 7.2B vs 无预训练 + 1.3B）；"数据效率胜过 OpenVLA"更准确的表述是"用一倍以内的小数据和更小模型在简单任务上够用"，而不是同等条件下胜过预训练 VLA。
- **可训练参数不少**。虽然 LoRA 占 transformer 参数 5%，但 DP 头全参训练，总可训练参数 143M（TinyVLA-H）接近 DP 基线 111M；显存/训练成本并非"免费"。
- **基座 VLM 能力有限**。Pythia 是 70M–1.4B 的小模型，训练数据是 LLaVA 数据集（2023 年规模）；在需要复杂语言推理、长指令、多物体关系的任务上肯定不如 7B+ VLM。
- **泛化有"人类辅助"成分**。项目页明确写"place it into the box with human help"（把未见玩具车放进盒子需要人类帮助），说明泛化演示部分有干预，不能全算自主成功。
- **动作头依赖扩散采样**。DP 头通常需要多步去噪和 action chunk；14 ms 延迟是特定实现（LoRA 合并、A6000）下的单次预测，没给 chunk 长度、DDIM 步数、不同硬件的延迟；也没有真机连续控制频率测量。
- **双臂表现一般**。TinyVLA-H 在 3 个双臂任务中 2 个不如 DP，3 个任务平均约 47.8% vs DP 38.2%，仍偏低。
- **后续被更强 VLA 超越**。2025–2026 年 π0/π0.5、SmolVLA、OpenVLA-OFT、VLANeXt 等在 LIBERO 和真机上都有更高成功率；TinyVLA 的价值主要是"小模型+扩散头+LoRA 可行"的早期证明和低延迟基线。

## 我的分析

- **TinyVLA 是"VLA 民主化"的重要一步**：在 OpenVLA 7B 需要 A100/多卡训练、推理 292 ms 的时代，它证明 1.3B 参数、LoRA 微调、单卡 A6000 就能做到 14 ms 推理和 94% 真机成功率（在简单桌面任务上）。对没有大算力的高校和小团队，这是 2024 年最实用的 VLA 配方之一。
- **最有信息量的是动作头消融**：MLP 0%、ACT ~12%、DP 90%+。它说明 VLA 的性能瓶颈不只是"VLM 认不认得出物体"，还在于**动作分布多峰**——同一指令同一起始帧有多种合理轨迹，确定性回归会平均坏掉；扩散头能表达多模态动作分布。这和 [Diffusion Policy](../papers/2023-diffusion-policy.md) 的核心论点一致。
- **"小 VLM + 扩散头"是 [SmolVLA](../models/smolvla.md)、[π0](../models/pi0.md) 动作专家的前身思路**：π0 用 3B VLM + flow matching action expert；SmolVLA 用 450M VLM + flow matching。TinyVLA 在 2024 年 9 月就用 Pythia + DDPM 头验证了这条路线。
- **但预训练的价值仍被低估**。TinyVLA 的优势建立在简单任务和较少任务多样性上；到 LIBERO 多套件、开放世界泛化、双臂复杂操作上，大规模数据预训练的 VLA（π0.5、Xiaomi-Robotics-1）明显更强。它的"无需预训练"更像是在低数据/低任务复杂度下的性价比选择。
- **和 OpenVLA 的关系**：TinyVLA 的对比基线是 OpenVLA 原始版；后来 OpenVLA-OFT 用更高效的并行解码 + 动作块 + L1 回归也把速度提到接近，但 TinyVLA 的扩散头 + 小模型路线仍然更轻。看到 OpenVLA-OFT 在 [LIBERO-Plus](../datasets/libero-plus.md) 的鲁棒性表现（79.6%）明显比 TinyVLA 这类小模型强。
- **工程细节值得借鉴**：自适应池化 + LayerNorm 把变长 VLM 特征压成固定维度；LoRA 合并回权重以消除推理开销；DP 头全参；VLM 部分 5% 参数训。这些都是低成本微调 VLA 的实用技巧。
- **局限也真实**：真实双臂任务泛化一般、泛化演示有人的帮助、任务都是短时桌面操作。把它当"小算力起步的 baseline"合适，不能当成通用机器人基础模型。

## 相关笔记

- 专题：[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)
- 论文：[Diffusion Policy](2023-diffusion-policy.md)、[RT-2](2023-rt2.md)
- 模型：[π0](../models/pi0.md)、[SmolVLA](../models/smolvla.md)、[π0.6](../models/pistar06.md)
- 代码：[OpenVLA](../code/openvla.md)、[OpenVLA-OFT](../code/openvla-oft.md)、[ACT](../code/act.md)
- 评测：[LIBERO](../datasets/libero.md)、[LIBERO-Plus](../datasets/libero-plus.md)

## 来源

- 论文：[TinyVLA: Towards Fast, Data-Efficient Vision-Language-Action Models for Robotic Manipulation](https://arxiv.org/abs/2409.12514)，v1 2024-09-19，v5 2025-05-13；[HTML v5](https://arxiv.org/html/2409.12514v5)；IEEE RA-L 2025
- 项目页：[tiny-vla.github.io](https://tiny-vla.github.io/)
- 代码：[liyaxuanliyaxuan/TinyVLA](https://github.com/liyaxuanliyaxuan/TinyVLA)
