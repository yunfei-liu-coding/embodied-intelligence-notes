---
type: model
title: "MolmoAct 2: Action Reasoning Models for Real-World Deployment"
venue: "arXiv 2026"
year: 2026
url: "https://arxiv.org/abs/2605.02881"
tags: [vla, action-reasoning, flow-matching, kv-cache, open-source, bimanual, dataset, tokenizer]
created: 2026-12-25
updated: 2026-12-25
---

# MolmoAct 2

MolmoAct 2 是 AllenAI（Ai2）联合华盛顿大学、斯坦福等机构在 2026-05-04 发布的工作（arXiv:2605.02881，v2 2026-05-08，31 页）。作者包括 Haoyu Fang、Jiafei Duan、Donovan Clay、Sam Wang、Shuo Liu、Weikai Huang、Xiang Fan、Jaemin Cho、Ali Farhadi、Dieter Fox、Ranjay Krishna 等（29 人）。

它是 MolmoAct（2025-08，第一个"Action Reasoning Model"）的续作，目标很直接：**做一个真正能部署、完全开源（权重、代码、训练数据、tokenizer 全开）的通用 VLA**。五个改进轴：

1. **MolmoER**：面向空间和具身推理的 VLM 骨干（在 Molmo 2 上继续训练 330 万条具身推理样本，specialize-then-rehearse）；
2. **三个新数据集**：低/中成本平台的 MolmoAct2-BimanualYAM（约 720 小时双臂遥操作，号称最大开源双臂数据集）、质量过滤的 Franka（DROID）子集、SO100/101 子集；
3. **OpenFAST**：完全开源、训练数据公开的动作 tokenizer；
4. **新架构**：通过逐层 KV-cache 条件把 flow-matching 连续动作专家嫁接到离散 token VLM 上；
5. **MolmoThink**：自适应深度推理，只对场景中发生变化的区域重新预测 depth token，保留 3D grounding 同时降低延迟。

论文称在 7 个仿真和真实 benchmark 上超过包括 π0.5 在内的强基线；MolmoER 在 13 个具身推理 benchmark 上超过 GPT-5 和 Gemini Robotics ER-1.5。

- 论文：[arXiv:2605.02881](https://arxiv.org/abs/2605.02881)
- 博客：[allenai.org/blog/molmoact2](https://allenai.org/blog/molmoact2)
- 代码：[allenai/molmoact2](https://github.com/allenai/molmoact2)（读时 HEAD `6070080`；博客 5/28 更新提到 `allenai/molmoact` 也开放了完整代码和训练数据）
- 数据：[HuggingFace allenai/molmoact2-datasets](https://huggingface.co/collections/allenai/molmoact2-datasets)
- 集成：HuggingFace LeRobot 支持 MolmoAct 2 推理和训练

本笔记依据论文摘要、博客和部分论文页面写成，我没有运行模型或复现训练。

## 解决什么问题

VLA 离"实际部署"还差几件事：

- **前沿模型闭源**；
- **开源权重模型绑定昂贵硬件**（需要特定机器人或高价机械臂）；
- **带推理的策略延迟太高**（3D grounding 要算很多 token）；
- **微调后的成功率还不够稳定可靠**。

MolmoAct 2 想在这四点上同时推进，并且把"数据 + 代码 + 权重 + tokenizer"都完整开放，让社区能研究和扩展。

## 架构

### MolmoER 骨干

- 基础是 Molmo 2，在约 **3.3M 具身推理样本**上继续训练得到 Molmo 2-ER。
- 训练数据覆盖：图像指代（pointing）、物体检测、抽象空间推理、多图推理、图像/视频空间问答。
- 训练配方：**specialize-then-rehearse**（先专精具身推理，再用通用数据回炉防止遗忘）。
- 结果：13 个具身推理 benchmark 平均 **63.8/100**，超过 GPT-5、Gemini 2.5 Pro、Gemini Robotics ER-1.5、Qwen3-VL-8B 等。

### VLM + flow-matching 动作专家

- VLM 是离散 token 模型；动作专家是 **flow matching** 连续动作头。
- 连接方式：**per-layer KV-cache conditioning**——动作专家在每一层通过 VLM 的 KV cache 获取视觉语言上下文，而不是只用一个全局向量。
- 动作输出是一个 batch 的末端位姿序列（博客说一次 10–30 个动作）。
- 推理延迟（LIBERO 环境、1 张 H100）：
  - MolmoAct 2 base：**约 180 ms / 次动作调用**；
  - MolmoAct 2-Think：**约 790 ms**；
  - 前作 MolmoAct：约 6,700 ms。前两者相对前作分别快约 37 倍和 8.5 倍。

### MolmoThink：自适应深度推理

- 在图像 token 基础上额外预测 **depth token**，让模型显式做 3D 空间推理。
- 而不是每个 patch 都预测深度：**只在时间步之间发生变化的场景区域重新预测 depth token**，静态区域复用之前的深度。
- 好处：保留几何 grounding、大幅降低深度 token 预测的延迟；相比对所有 patch 预测的完整 depth-token 版本，速度提升约 **17%**。
- 注意：博客里 "adaptive-depth reasoning" 和 "depth tokens" 是同一机制；它用场景变化决定哪里需要重新算。

### OpenFAST Tokenizer

- Physical Intelligence 的 [FAST](../papers/2025-fast.md) tokenizer 很受欢迎，但训练数据没有公开。
- Ai2 重新实现了一个**完全开源权重 + 开源数据**的版本（MolmoAct 2-FAST Tokenizer），在来自 **5 种本体**的数百万条轨迹上训练，并公开训练配方。
- 开源后可作为通用动作 tokenizer，用于离散 token VLA 或语言模型式动作生成。

## 数据

### MolmoAct2-BimanualYAM

- 约 **720 小时**（博客正文写 700 小时，摘要写 720 小时）遥操作双臂轨迹，使用 YAM 机械臂，由 Cortex AI 协助整理。
- 任务包括：叠毛巾、扫描杂货、给手机充电、收拾餐桌等。
- 号称**当时最大的开源双臂机器人数据集**；机器人数据量是 MolmoAct 的 30 倍以上。
- 使 MolmoAct 2 **开箱即支持双臂**；前作 MolmoAct 只能通过逐任务微调获得双臂能力。

### 其他混合数据

- 过滤后的 **DROID Franka** 数据（真实单臂、场景多样）；
- **SO-100 / SO-101** 低成本开源机械臂数据；
- Open X-Embodiment 中的 Google Robot BC-Z、Fractal 数据（指令条件操作）；
- Bridge WidowX 数据；
- MolmoAct 原始训练数据（保留家庭和桌面操作技能）；
- 用开源 VLM **重新标注**机器人数据指令：唯一标签数从约 7.1 万提升到约 14.6 万，减少重复任务标签和"test-run"之类低质量标注。

## 实验结果

### 具身推理（MolmoER）

13 个 benchmark 覆盖 pointing、多图推理、自我-他人视角对应（ego-exo correspondence）、视频空间推理：平均 **63.8/100**，超过 GPT-5、Gemini 2.5 Pro、Gemini Robotics ER-1.5、Qwen3-VL-8B 等。注意这是单独的 VLM 骨干评测，不是端到端动作成功率。

### 仿真

| Benchmark | MolmoAct 2 | π0.5 | 备注 |
|---|---:|---:|---|
| MolmoBot | **20.6%** | 10.3% | Ai2 自家家庭操作 benchmark，任务故意很难，许多基线只有个位数 |
| RoboEval | **0.443** | 0.405 | 双臂操作，评分不只是 pass/fail |
| LIBERO | **97.2%**（Think 98.1%） | — | 后训练后；比 MolmoAct 提升约 10.6 / 11.5 个点 |

### 真实机器人零样本（Franka 单臂）

15 次试验/任务，对比 MolmoBot 和 π0.5：

| 任务 | MolmoAct 2 |
|---|---:|
| 苹果放盘子 | 100% |
| 移液管放托盘 | 86.7% |
| 红方块放进胶带卷中心 | 93.3% |
| 刀放进盒子 | 93.3% |
| 把多个物体放进碗（更长时程） | 62% |
| **平均** | **87.1%** |

博客说 MolmoBot 平均 48.4%，π0.5 平均 45.2%。

### 第三方评测（Cortex AI）

Cortex AI 在多个双臂任务上系统性地做多次试验，评测 5 个策略。MolmoAct 2 平均分最高 **0.51**：

| 策略 | 平均分 |
|---|---:|
| MolmoAct 2 | **0.51** |
| OpenVLA-OFT | 0.36 |
| π0.5 | 0.32 |
| Cosmos Policy | 0.16 |
| X-VLA | 0.05 |

- MolmoAct 2 在 8 个任务中的 7 个排第一：归还试管到托盘、存糖果、收工具、收玩具、收杯子、准备移液枪头、做爆米花等。

### 后训练适应

在单臂/双臂任务上后训练：摆桌、收桌、擦桌、把碗放进水槽、端托盘、叠毛巾。叠毛巾、放碗、擦桌、端托盘表现较好。

### 真实场景合作

- 与斯坦福医学院 Le Cong 实验室合作湿实验室自动化（CRISPR 基因编辑实验中的样本转移、操作台式设备），在多种通用模型微调后认为 MolmoAct 2 有潜力简化湿实验室流程。
- 内部压力测试：改写指令、移动物体、加入干扰物、替换物体，观察语义跟随能力。
- 提供参考硬件：双 YAM 臂 + 顶部 Intel RealSense D435 + 两个近景 D405 相机 + 可伸长支架 + 桌面工作区。

## 局限

博客明确列出两个主要弱点：

1. **动作块开环执行**：模型一次规划 10–30 个动作并整段执行，中途不推理；如果碰到意外（比如撞到障碍物）无法在 batch 中途调整；batch 之间独立规划、没有平滑，过渡可能看起来抖动。
2. **开箱只支持训练过的机器人平台**：SO-100、双臂 YAM、Franka 三类开箱可用；换人形机器人、灵巧手机器人等平台上必须再用该平台数据训练。它不是 one-size-fits-all。

其他从论文/方法能看到的：

- **数据成本**：720 小时双臂遥操作 + DROID 过滤 + 多数据集混合，后续维护和再发布成本高；对没有遥操作基础设施的团队，自采双臂数据仍然昂贵。
- **没有在线闭环**：虽然比前作快得多（180 ms base），但按 batch 执行仍不是连续反馈控制；和 [Diffusion Policy](../papers/2023-diffusion-policy.md) 的 receding horizon / [UMI](../datasets/umi.md) 的延迟匹配不同。
- **评测协议混合**：仿真和真机数字来自不同任务、不同试验次数（15 次/任务；Cortex 多任务多次）；和 π0.5 等对比的训练数据、微调设置不完全相同，不能简单跨表比较。
- **"开源"的实际范围**：论文和博客说全部开放，但模型规模、训练算力需求、完整复现成本仍需以 HF 发布为准；截至博客 5/28 代码、数据、LeRobot 集成已放出。
- **3D depth token 的收益和成本**：MolmoThink 用动态区域降低延迟，但需要额外 depth 监督和 token 预算；和 base 相比 790 ms vs 180 ms，是对精度/延迟的显式折中。
- **物理交互和力**：论文未展示力控、接触丰富或动态抛掷类任务；主要仍是准静态桌面和双臂操作。

## 我的分析

- **MolmoAct 2 的定位是"开源 VLA 的工程化补全"**：比 [π0.5](../models/pi05.md) 更强调开放数据/代码/权重/tokenizer，也比很多仅开源权重的模型多开放训练数据。FAST tokenizer 的开源复现（OpenFAST）填补了一个社区缺口——之前 FAST 权重可用但数据训练配方不公开。
- **架构上最有意思的是"VLM + flow-matching 动作专家 + 逐层 KV cache 桥接"**。这和 π0 的 VLM+action expert 结构相似，但 MolmoAct 2 不是从头训，而是在 Molmo 2 这个强 VLM 上直接嫁接；配合 MolmoER 的具身推理骨干，明显是为了让 VLM 侧空间推理能力向下传给动作专家。
- **MolmoThink 的自适应深度**是"按需计算"的思路：只对变化区域预测 depth token，类似视频中的 token pruning；它代表 2026 年 VLA 的一个趋势——**带 3D 推理的 VLA 太慢，要用动态计算解决**。17% 提速不算大，但方向值得注意。
- **真正关键的数字是 180 ms 推理和 87.1% 真机零样本**：前者接近实时交互（相比前作 6.7 秒），后者超过 π0.5 和自家 MolmoBot。如果能被第三方独立复现，这是开源 VLA 在真实部署上很强的一个基线。
- **数据路线和 Xiaomi-Robotics-1 不同**：XR-1 走"海量 UMI 无本体预训练 + 少量真机对齐"；MolmoAct 2 走"大规模高质量多本体真机数据 + 强 VLM 推理骨干"。两条路线最终都强调数据规模和多样性，但成本结构不同（UMI 采集便宜但缺机器人动作；真机遥操作贵但动作直接）。MolmoAct 2 的 BimanualYAM 720 小时双臂数据是一个有价值的公共资产。
- **局限的诚实度很高**：直接说"batch 开环会抖动、换平台要再训练"，这在模型博客里不常见，说明他们对部署边界比较清楚。
- **待观察**：MolmoER 的"超过 GPT-5/Gemini Robotics ER-1.5"是 VLM 推理 benchmark 分数，不等于机器人操作能力；真实机器人 87.1% 的任务较简单、每个 15 次；Cortex AI 第三方评测是商业公司做的，细节需看论文。开源后社区复现会非常关键。

## 相关笔记

- 前作 / 同系列：MolmoAct（未写笔记）
- 模型：[π0](pi0.md)、[π0.5](pi05.md)、[π0.6](pistar06.md)、[Cosmos Policy](cosmos-policy.md)、[Xiaomi-Robotics-1](xiaomi-robotics-1.md)、[SmolVLA](smolvla.md)
- 动作 tokenizer：[FAST](../papers/2025-fast.md)
- 数据：[DROID](../datasets/droid.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)、[AgiBot World](../datasets/agibot-world.md)
- 专题：[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)
- 代码：[OpenVLA-OFT](../code/openvla-oft.md)（第三方评测对比基线）

## 来源

- 论文：[MolmoAct 2（arXiv:2605.02881）](https://arxiv.org/abs/2605.02881)，v1 2026-05-04，v2 2026-05-08；[HTML v2](https://arxiv.org/html/2605.02881v2)
- 博客：[allenai.org/blog/molmoact2](https://allenai.org/blog/molmoact2)（含 5/28 代码和数据更新、评测数字、局限）
- 代码：[allenai/molmoact2](https://github.com/allenai/molmoact2)，HEAD `6070080`；[allenai/molmoact](https://github.com/allenai/molmoact)，HEAD `a5cf980`
- 数据：[allenai/molmoact2-datasets](https://huggingface.co/collections/allenai/molmoact2-datasets)
- 集成：[LeRobot MolmoAct 2 文档](https://huggingface.co/docs/lerobot/main/en/molmoact2)
