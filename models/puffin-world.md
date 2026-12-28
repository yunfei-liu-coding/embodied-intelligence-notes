---
type: model
title: "Puffin-World: Scaling a Unified Multimodal Model with Native 3D World States"
venue: "arXiv 2609.04196"
year: 2026
url: "https://arxiv.org/abs/2609.04196"
tags: [world-model, wam, unified-multimodal, 3d-world-state, camera-control, gravity, depth, reconstruction]
created: 2026-12-25
updated: 2026-12-28
---

# Puffin-World：用「物理-几何-外观」三种原生 3D 世界状态统一理解、模拟与生成

Puffin-World 是 S-Lab（南洋理工大学）、University of Michigan、Beijing Jiaotong University、ACE Robotics 等团队的工作，论文标题 *Puffin-World: Scaling a Unified Multimodal Model with Native 3D World States*，2026-09-03 放到 arXiv（2609.04196 v1）。第一作者 Kang Liao（与 Mundo 同一 S-Lab 团队，Yihang Luo、Xiao-Ming Wu、Chen Change Loy 等也参与）。

它是一个**统一多模态世界模型**：在一个框架里同时做**物理理解（相机 roll/pitch/FoV、重力方向）**、**自由视角空间模拟（相机可控生成）**、**3D 世界生成与重建（RGB + 深度）**。核心是三种原生世界状态 **Physics（重力场与纬度）/ Geometry（深度）/ Appearance（RGB）** + 统一的 **Omni-Camera** 表示 + **physics propagation** 跨帧传播；配套数据 **Puffin-16M**（15M 视觉-语言-相机三元组 + 1M 轨迹）。

- 论文：[Puffin-World: Scaling a Unified Multimodal Model with Native 3D World States](https://arxiv.org/abs/2609.04196)（[HTML v1](https://arxiv.org/html/2609.04196v1)）
- 项目页：[kangliao929.github.io/projects/puffin-world](https://kangliao929.github.io/projects/puffin-world/)
- 代码与模型/数据：[KangLiao929/Puffin · Puffin-World](https://github.com/KangLiao929/Puffin/tree/main/Puffin-World)（2026-12-25 查 `HEAD` 为 `c6d9ae5`；Hugging Face 上有 Puffin-World model 与 Puffin-16M dataset）

本笔记依据论文 HTML v1、项目页和 GitHub README 写成，我没有运行代码或复现实验。

## 解决什么问题

做 3D 世界模型 / 空间智能时，现有方法有几处割裂：

1. **任务割裂**：理解相机/物理参数、相机可控生成、3D 重建/生成通常各用一套模型，需要外部离线模块（如用独立模型估深度或相机）；
2. **相机表示缺物理锚点**：Plücker 等**相对**相机表示能控制视角，但没有绝对重力/朝向参照，复杂旋转（roll/pitch/yaw）时画面会「歪」或失去重力一致性；
3. **数据缺绝对相机与多样运动**：现有 3D 数据集相机旋转多样性有限、很少提供绝对朝向；
4. **外观与几何分离**：先合成 RGB 再用外部模型重建深度，误差会累积。

Puffin-World 的答案：**一个统一模型 + 物理/几何/外观三种原生状态 + Omni-Camera（重力锚定绝对朝向 + 相对射线场）+ 物理传播**，并用 16M 级数据 scaling。

## 方法

### 三种原生 3D 世界状态

- **Physics**：gravity field + latitude map（重力方向/纬度），提供绝对物理参照；也从图像中「理解」camera-to-world 的 roll、pitch、FoV 等；
- **Geometry**：dense depth（场景深度）；
- **Appearance**：RGB 观测。

三者联合建模：感知（理解物理/几何）、传播（跨未来帧保持物理一致）、生成（新视角 RGB + 深度）、重建（原生 3D 输出）。论文强调 physics-level cues 很难直接从单张图观测，因此需要在统一框架里让物理信号引导未来视角的几何一致与真实感。

### Omni-Camera 表示

一种**稠密相机条件信号**，同时包含：

- **gravity-anchored absolute field**：相对真实世界的绝对朝向/重力锚定（roll、pitch、FoV、相机高度等）；
- **relative ray field**：类 Plücker 的相对射线几何（相机之间的相对运动）。

两者拼在一起，既支持单视角 text-to-image 空间模拟，也支持跨视角 image-to-3D 生成，还能处理复杂大旋转轨迹。

### Physics Propagation（物理传播）

- 从感知到的参考视角得到绝对空间知识（gravity/朝向/高度）；
- 把这些绝对信息**传播到未来帧的相对控制信号**上，使生成的多帧保持同一重力参照系；
- 消融显示它主要改善复杂旋转下的物理一致性与相机控制精度（见下）。

### 统一架构：理解 + 生成 + 重建

- 架构基于「几何感知视觉编码器 + LLM + 扩散生成器」：
  - **Puffin-World-Base**：C-RADIOv3-H（vision encoder）+ Qwen2.5-7B-Instruct（LLM）+ SD3.5-Medium-2.5B（diffusion backbone）；
  - **Puffin-World-Pro**：C-RADIOv4-H + Qwen2.5-1.5B-Instruct + SD3.5-Large-8.1B（更强生成保真）；
- **模态统一**：同一个 backbone 既感知又生成——视觉编码器 + LLM 做自回归理解输出；同一 LLM hidden states 经 learnable queries + 轻量 connector 变成扩散生成器的条件；
- **任务统一**：靠输入组合（text、target cameras、reference views、role mask `m`）决定任务是理解 / 相机可控生成 / 3D 生成 / 重建；
- **外观+几何联合生成**：深度用与 RGB 同一个 flow-matching 目标、同一个 latent 表示（几何分支加 depth-modality embedding），单次去噪同时产出多个目标视角的 appearance latent 与 geometry latent；深度 latent 作为额外 token block 共享 Omni-Camera 条件和视角索引。

### 四阶段训练（Table 1）

- **Stage I**：只训 MLP projector 对齐 vision encoder 与 LLM（预测场景描述 + 相机参数；生成侧训练 learnable queries/connector），vision encoder、LLM、diffusion 冻结；
- **Stage II**：解冻除 VAE 外的全部模块，用同一批数据和目标端到端微调；
- **Stage III**：在收敛的单视角模型上做 post-training（vision encoder/LLM 冻结，训练 connector、diffusion backbone、condition fusion 模块），支持跨视角生成；
- **Stage IV**：激活 geometry branch，RGB + depth 联合建模（同样的 trainable 模块 + depth-modality embedding），共享 flow-matching 目标加权组合。

### Puffin-16M 数据集

- **Puffin-Cam-15M**：15M 视觉-语言-相机三元组，多分辨率/多纵横比；用 Qwen3-VL-8B/32B 等 MLLM 标注详细场景语义、空间关系、相机参数与物理推理；
- **Puffin-Traj-1M**：1M 条轨迹，100M 帧，含大量有挑战的旋转相机运动（roll/pitch/yaw）；
- 另外对 28 个公开数据集（DL3DV、RealEstate10K、ScanNet 等）重新标注相机参数/深度，并标注 5 档相机高度（水下、低机位、平视、高机位、航拍）。

## 实验

### 1）Camera-to-World 理解（Table 3）

在 Stanford2D3D、MegaDepth、TartanAir、LaMAR 四个公开数据集上评估 roll / pitch / FoV 估计（median error 和 AUC@1°/5°/10°）：

- 论文口径：Puffin-World 在**所有 median error 指标**上优于对比方法，并在**大部分 AUC 指标**上最佳；
- 相比前作 Puffin 有明显提升（scaling 模型与数据的收益）；AnyCalib 只做内参估计，仅作参考。

（我没有逐项抄录 Table 3 全部数字。）

### 2）相机可控生成（Table 5）

| 方法 | RealEstate10K PSNR↑ / SSIM↑ / LPIPS↓ | Puffin-Traj-Bench PSNR↑ / SSIM↑ / LPIPS↓ |
|---|---|---|
| MotionCtrl | 13.38 / 0.482 / 0.507 | 12.53 / 0.438 / 0.604 |
| CameraCtrl | 16.93 / 0.589 / 0.352 | 14.28 / 0.512 / 0.532 |
| ViewCrafter | 16.04 / 0.569 / 0.331 | 14.52 / 0.525 / 0.510 |
| SEVA | 14.84 / 0.529 / 0.421 | 17.94 / 0.614 / 0.307 |
| MVGenMaster † | 17.11 / 0.591 / 0.348 | 13.64 / 0.496 / 0.589 |
| **Puffin-World** | **17.22 / 0.595 / 0.318** | **18.00 / 0.613 / 0.288** |

- RealEstate10K（50 条 held-out clips）：PSNR/SSIM/LPIPS 三项都最好；
- Puffin-Traj-Bench（100 clips，大旋转、内参变化）：PSNR 和 LPIPS 最好，SSIM 与 SEVA 接近（0.613 vs 0.614）；
- 在 Puffin-Traj-Bench 上用同一理解分支从生成帧反估相机参数：Puffin-World 的 Roll 中位误差 0.80°（AUC@1/5/10° = 0.57/0.79/0.88），Pitch 1.10°（0.45/0.72/0.83），FoV 2.96°；对比 MotionCtrl Roll 误差 3.20°、CameraCtrl 11.79°、ViewCrafter 1.92°、MVGenMaster 9.24°。

### 3）3D 世界建模（§5.4 / Fig. 6）

- 支持 **image-to-3D 生成、text-to-3D 生成**（先由文本+初始相机参数生成参考视角，再按目标轨迹生成后续视角）、**灵活旋转控制、复合运动控制**（平移轨迹 + 采样旋转轨迹）、**原生 3D 世界状态**、**3D 重建**；
- 外观与深度由同一次生成过程联合产出，不需要外部 depth 模块。

### 4）消融：Physics Propagation（Table 6）

在纯旋转轨迹（roll / pitch / yaw）上对比 Baseline 与 +PP（平均）：

| | PSNR↑ | SSIM↑ | LPIPS↓ | Roll 误差↓ | Pitch 误差↓ |
|---|---:|---:|---:|---:|---:|
| Baseline | 19.87 | 0.62 | 0.23 | 1.94 | 5.14 |
| **+ Physics Propagation** | **20.54** | **0.67** | **0.21** | **1.76** | **4.75** |

- 纯旋转最能暴露绝对重力参照不一致的问题；PP 在图像保真和相机控制上都稳定提升。

### 5）闭环应用（§5.6）

- **mimic world exploration**：从同一初始视角出发，按指定相机轨迹「复现」一次探索，生成式地扩展 3D 世界；
- **self-calibrated world exploration**：模型推理自己当前的物理状态（如重力是否对齐），预测纠正性相机动作，并想象纠正后的观测，逐步消除重力错位；
- 论文说这种「感知 → 推理 → 行动 → 想象」的循环**类似 World-Action Models（WAMs）**，且无需额外感知/标定/生成模块。

## 局限

- **没有显式物理引擎/可编辑对象状态**：Puffin-World 的 physics state 是重力场/纬度这种「感知级」物理线索，不是 [Mundo](mundo.md) 那种带质量/摩擦的物体级场景程序；不能像 MuJoCo 一样保证接触/碰撞物理正确；
- **仍是生成式模拟**：长时程、复杂物体交互、接触力学、遮挡推理仍可能漂移/幻觉；评测以视角生成与相机参数为主，不是机器人操作成功率；
- **没有动作策略接口**：不是 VLA/WAM policy，输出是 RGB/深度/相机参数；虽然有 self-calibrated exploration 这种类 WAM 闭环，但没有动作空间、没有真机控制实验；
- **相机绝对参数依赖标注**：Omni-Camera 依赖绝对相机/重力标注（roll/pitch/FoV/高度），数据集构建成本高，且不同数据集标注质量影响训练；
- **规模成本**：Puffin-16M（15M 三元组 + 1M 轨迹/100M 帧）和 8.1B Pro 变体训练代价大；
- **物理理解是「相机物理」而非「操纵物理」**：重力/朝向估计不等于理解摩擦、质量、碰撞、关节；对具身操作来说还不够；
- **深度监督依赖**：Stage IV 需要深度；很多互联网视频没有可靠深度，虽然用了 re-annotated 数据/伪标签，质量受限。

## 我的分析

- **Puffin-World 是「空间智能 / 3D 基础模型」视角的世界模型**，和 [Mundo](mundo.md) 是一个团队连续工作的两条互补路线：Mundo 做**显式场景程序 + MuJoCo + 神经渲染**（可编辑、物理可控、面向 real-to-sim）；Puffin-World 做**端到端统一生成**（理解相机/重力 + 生成新视角 RGB/深度）。同一团队的两篇放在一起看，很清楚：一条强调**可执行物理**，一条强调**大规模数据 scaling + 原生 3D 状态**。
- **Omni-Camera + Physics Propagation 是它最核心的技术点**：和普通相机控制（Plücker）相比，它给相机条件加了「重力锚点」，所以在大 roll/pitch/yaw 下还能保持地平线正确、画面不翻。消融里纯旋转下 PSNR +0.67、SSIM +0.05、pitch 误差 5.14→4.75，虽然幅度不算巨大，但方向对，而且是「无外部分离模块」直接做出来的。
- **「native states」的提法值得关注**：physics/geometry/appearance 三种状态共享一个 backbone 和 flow-matching 目标，depth 作为额外 token block 和 RGB 同时生成，避免「先 RGB 再重建」的二阶段误差。这比 [UniPi](unipi.md) 的纯 RGB 视频更进一步：观测不只是像素，还有深度和物理场。但和 [UWM](uwm.md) 的 latent action + 视频双目标、[Kairos](kairos.md) 的 control-sufficient state 相比，它没有动作/控制维度，所以还停留在「世界模拟器」，不是「动作模型」。
- **self-calibrated exploration 的定位**：论文自己说它像 WAM（感知物理状态 → 预测纠正动作 → 想象观测），这是有价值的信号：**生成式世界模型 + 自我状态推理可以形成闭环**。但这里的「action」是纠正相机姿态的相机动作，不是机器人关节/夹爪动作；要变成操作 WAM，还需要动作条件、动作预测头和真机数据。
- **与 [Mundo](mundo.md) 的对比表**：

| | Mundo | Puffin-World |
|---|---|---|
| 世界状态 | 显式场景程序（物体位姿/质量/摩擦） | 隐式生成 + 原生状态（RGB/深度/重力场） |
| 动力学 | MuJoCo 物理引擎 | 学习到的生成式动力学 |
| 可编辑性 | 高（改程序、改重力/质量） | 低（主要改相机轨迹/文本） |
| 外观/泛化 | 依赖 context views + 视频扩散 LoRA | 15M 三元组 + 1M 轨迹 scaling，外观泛化更强 |
| 物理正确性 | 刚体接触/碰撞由仿真保证 | 只感知重力/朝向，不保证接触 |
| 机器人动作 | 有仿真导航/操作 demo，无策略学习 | 无动作空间、无真机操控 |

- **对具身智能的启发**：空间智能不等于操作智能。Puffin-World 把「相机物理 + 3D 生成 + 重建」统一得很漂亮，但机器人需要的是动作条件和接触物理。如果把它当作 WAM 的**视觉/几何先验或世界模型底座**（比如给 WAM 提供深度/3D 状态监督），可能比直接做 policy 更有价值；或者与 Mundo 式物理程序结合，补上物理正确性。

## 相关笔记

- 世界模型：[Mundo](mundo.md)、[Genie](genie.md)、[Cosmos](cosmos.md)、[Cosmos 3](cosmos3.md)、[DreamDojo](dreamdojo.md)
- WAM：[UniPi](unipi.md)、[UWM](uwm.md)、[UVAM / UVA](uvam.md)、[Kairos](kairos.md)、[GR-1](gr1.md)
- 论文：[World Models](../papers/2018-world-models.md)、[PlaNet](../papers/2019-planet.md)、[Diffuser](../papers/2022-diffuser.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Puffin-World: Scaling a Unified Multimodal Model with Native 3D World States](https://arxiv.org/abs/2609.04196)，v1 2026-09-03；[HTML v1](https://arxiv.org/html/2609.04196v1)；Table 1/3/5/6、§3–§5、§5.6
- 项目页：[kangliao929.github.io/projects/puffin-world](https://kangliao929.github.io/projects/puffin-world/)
- 代码与 README：[KangLiao929/Puffin · Puffin-World](https://github.com/KangLiao929/Puffin/tree/main/Puffin-World)（`HEAD` `c6d9ae5`，2026-12-25 查询）
- 模型与数据：[Hugging Face · KangLiao/Puffin-World](https://huggingface.co/KangLiao/Puffin-World)
