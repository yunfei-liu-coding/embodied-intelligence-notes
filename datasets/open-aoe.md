---
type: dataset
title: "Open-AoE: An Open Egocentric Manipulation Dataset and Toolchain for Embodied Learning"
venue: "arXiv 2607.14183"
year: 2026
url: "https://arxiv.org/abs/2607.14183"
tags: [dataset, egocentric, human-video, smartphone, mano, human-to-robot, retargeting, world-action-model, world-model, toolchain, ant-group]
created: 2026-12-25
updated: 2026-12-28
---

# Open-AoE：蚂蚁集团 2,000 小时智能手机采集的第一人称操作数据集 + 数据到模型全链路工具链

Open-AoE 由 **蚂蚁集团（Ant Group）及 Ant Digital Technologies Phecda Lab 的 AoE Team** 发布（作者以 "AoE Team, Ant Group" 署名；arXiv 提交者 Bowen Yang 等），论文标题 *Open-AoE: An Open Egocentric Manipulation Dataset and Toolchain for Embodied Learning*，2026-07-15 放上 arXiv（2607.14183 v1；v2 07-18）。

它的定位是「**社区导向、从手机拍到模型训练的全链路开源基础设施**」，第一次发布包括：
1. **约 2,000 小时**真实第一人称（egocentric）人类操作视频，**500+ 贡献者**用 **400+ 款智能手机**在自然环境中采集，覆盖 **400+ 场景、8,000+ 任务**；
2. **结构化信号**：视频 + 英文文本标注 + **MANO 手部位姿** + **相机轨迹** + **时间定位的原子动作（atomic actions）**；
3. **数据处理管线**：边缘端在线检测 → 离线质检与场景标注 → 手部/相机轨迹重建 + 原子动作标注 → 三道质量门 + 人工复审；
4. **下游工具链**（三个独立模块）：**AoE-Visualization**（可视化审查）、**AoE-Reconstruct-Retarget**（4D 手-物重建、跨本体重定向、机器人化视频）、**AoE-Training-Ready**（VLA / WAM / World Model 的模型专属适配器与训练配方）。

- 论文：[Open-AoE: An Open Egocentric Manipulation Dataset and Toolchain for Embodied Learning](https://arxiv.org/abs/2607.14183)（[HTML v1](https://arxiv.org/html/2607.14183v1)）
- 代码与工具链：[github.com/ant-research/Open-AoE](https://github.com/ant-research/Open-AoE)（2026-12-25 查询 HEAD `41c59e3`）
- 数据：[Hugging Face — inclusionAI/OpenAoE-2000h](https://huggingface.co/datasets/inclusionAI/OpenAoE-2000h) · [ModelScope — inclusionAI/OpenAoE-2000h](https://www.modelscope.cn/datasets/inclusionAI/OpenAoE-2000h)
- 采集 App：应用商店搜索「**具身智能数采助手**」
- License：论文标注 CC BY 4.0；仓库含 `LEGAL.md`（知情同意、隐私擦除、禁止 re-identification）

本笔记依据论文 HTML v1 和 GitHub README 写成，我没有下载数据或运行工具链。

## 解决什么问题

现有第一人称人类数据资源难以同时满足三点：**低成本连续采集**、**操作级结构化标注**、**可直接复用的机器人学习工具**：

- 动捕/AR 设备采集（如 EgoDex 用 Apple Vision Pro）成本高、场景有限；
- 被动第一人称视频（Ego4D、EPIC 等）容易大规模获取，但通常**缺少手部动作、相机轨迹、动作边界**等机器人训练需要的物理结构；
- 已有处理 pipeline 各自为战（OpenEgo、EgoScale、EgoMimic、DexWild 等），没有形成统一的「贡献数据 → 使用数据」基础设施；
- 论文指出区别：**发布视频 ≠ 发布可直接训练的数据**。

Open-AoE 的贡献（原文三点）：

1. 释放约 2,000 小时真实第一人称操作数据（消费级手机采集，覆盖多样参与者/设备/日常场景）；
2. 开源端到端数据处理管线（云端 → 结构化样本，含质量筛查、隐私擦除、时序分割、语义标注、相机轨迹估计、手部重建、原子动作标注、多级质检）；
3. 开源下游工具链（可视化、跨本体重定向、模型专属转换、VLA/WAM/World Model 训练配方）。

## 数据集内容

### 采集与规模

- **约 2,000 小时**第一人称操作视频（v1 发布）；
- **500+ 贡献者**、**400+ 智能手机市场型号**（README 也写 400+ device types）、**400+ 场景**、**8,000+ 任务**；
- 采集方式：手机端 App「具身智能数采助手」（AoE consumer-smartphone collection framework），**边缘端在线检测**在拍摄时就检查手是否可见、佩戴条件、光照、运动质量、设备健康度；
- 项目页/论文 Fig. 1 强调：**低成本、连续、自然场景**——用消费级智能手机替代专门的动捕/VR 设备。

### 每个 segment 的结构化产物（README）

| 信号 | 主要文件 | 用途 |
|---|---|---|
| 原始 / 去畸变 RGB | `raw_video.mp4`, `raw_video_undistorted.mp4` | 视觉观测、视频建模、overlay |
| 相机元数据 | `video_info.json`, `undistorted_video_info.json` | 内参、畸变、设备信息、分辨率、帧率 |
| 相机运动 | `camera_traj.npz` + `hands.npz` 中的 transform | 度量尺度 6-DoF 轨迹、世界/相机坐标系变换 |
| 手部重建 | `hands.npz` | 逐帧左右手 MANO pose、shape、root transform、validity mask |
| 原子动作 | `ego_action_annotation.json` | 时间对齐的 atomic actions：hand、verb、object、**中英双语描述** |

- 手部重建与相机轨迹：用 **SLAM + 手部姿态估计**（论文 §3.4 Reconstruction & Annotation）；数据为 **metric-scale** 6-DoF 相机轨迹；
- **原子动作**：时序分割出的短动作段，含手（左/右/双手）、动词、操作物体与双语描述；
- **有效掩码**：MANO 重建有 validity 字段，用于过滤缺失/遮挡帧；
- **数据分布分析**（§3.6）：在随机采样的 **100 小时**子集上统计——品牌/机型分布、水平 FOV 分布、采集情境、匿名贡献者覆盖、原子动作动词/物体/任务语言词云；强调跨机型、跨场景、跨贡献者的「高维视觉多样性」。

### 数据分布与质量分析（§5）

- **视觉多样性**：用 CLIP 特征空间的 codebook 覆盖熵 / 有效占据数 `N_eff`、kNN Domain Mixing 等指标，量化高维视觉多样性（相对其他数据集）；
- **语义广度与时序完整性**：任务/动作语义覆盖；原子动作边界；
- **图像-标注一致性**：同一评估器下跨数据集的 image-annotation support 审计（论文强调这是 cross-dataset audit 而非严格标注精度 benchmark）；
- **训练窗口保留率（§5.4）**：按历史 2s、未来 2s、步长 2s 构造训练窗口，计算每小时产出窗口数与相对无边界上限（1,800 windows/hour）的 retention `η_window`；并统计原生手部信号等多模态监督可用性。

## 数据处理管线

从手机上传到结构化样本，四个阶段：

1. **边缘端在线检测/控制**：拍摄时检查手部可见、佩戴、光照、运动质量、设备健康；
2. **离线质检 + 场景标注**（§3.3）：图像检测、视频切片、帧率固定、大模型检测；过滤无效/敏感内容，生成场景/任务元数据；
3. **重建与标注**（§3.4）：3D 手部重建（MANO）、相机轨迹估计（SLAM）、原子动作分割与标注；
4. **质量检查与交付**（§3.5）：完整性、正确性、时序一致性三道门 + 人工复核，产出匿名化训练语料（隐私擦除）。

## 下游工具链（README + 论文 §4）

### AoE-Visualization

- 每条 segment 渲染一个同步审查视频 `AoE_output_vis.mp4`：ego 视频 + 重建手部 + 腕部轨迹 + 原子动作 + 世界坐标系运动 + 时间线；
- 用途：下游训练前暴露 reprojection error、缺手区间、SLAM 漂移、语义边界错位；
- 需要 MANO 模型文件（`MANO_RIGHT.pkl`/`MANO_LEFT.pkl`，需在 MANO 官网注册下载，仓库不内置）。

### AoE-Reconstruct-Retarget

把第一人称观测转成三类互补产物：**4D 手-物资产**（重建提供物体/接触参考）、**机器人可执行轨迹**（retargeting）、**机器人化视频 robotized video**（把运动放回真实视觉场景）。

- **Phantom**：Unitree G1 + Dex3 / Inspire——臂 IK、灵巧手 retargeting、MuJoCo 可视化、机器人 overlay；
- **Retarget Galbot**：Galbot / Galaxea 双臂平台——palm-to-TCP IK、夹爪映射、egoview 合成、LeRobot/Rerun 导出；
- **AoE Retarget Lab**：EgoInfinity/G1、Do-as-I-Do/Sharpa、SPIDER/XHand 等外部方法适配器、6-DoF 重建路线与 12 格对比矩阵。

### AoE-Training-Ready

同一份同步信号按模型动作语义投影成多种动作表示（论文 Table 2），README 列出支持的训练配方（每个配方自包含、记录上游 repo 与 verified commit，不 vendoring 权重）：

| 目标 | 包含配方 |
|---|---|
| **VLA policies** | ACT、Diffusion Policy、π0.5、SmolVLA、GR00T N1.7、H-RDT、VITRA（LeRobot recipes 等） |
| **World / video-action models** | DreamZero、LingBot-VA、Ctrl-World、iVideoGPT |
| **Latent-action / world models** | GenieRedux、LAOM、AdaWorld、DreamDojo |

- 动作表示举例（Table 2）：
  - **110D dense MANO**：`[valid(1) + wrist xyz(3) + wrist aa(3) + velocity(3) + MANO(45)] × 2` —— 当前相机系，米/弧度/米每秒/二值有效位；用于密集手部状态与 next-state 目标、LeRobot 与 WAM 适配器；
  - **48D wrist–fingertip**：`[wrist xyz(3) + rot6D(6) + 5 fingertips xyz(15)] × 2` —— SLAM 世界系，用于跨本体控制等；
- 论文强调转换是「**动作语义适配**，不是简单文件格式转换」；"两个 20D 接口不可互换"；
- 还提供 AiWork 桌面 AI 工作台集成："Human-to-Robot Data Conversion Expert" 与 "Embodied Model Training Expert"。

## 局限

- 论文标题虽是「Dataset and Toolchain」，但主要贡献是**数据与基础设施**；**没有给出在 Open-AoE 上大规模训练后真机部署的完整 SOTA 结果或 scaling law**（不同于 [EgoScale](../models/egoscale.md)、[ABC-130K](abc-130k.md)）；
- **智能手机采集的固有问题**：手持/头戴式手机视角不稳定，相机自运动（论文 Table 2 注：相机系下的 wrist velocity 同时含手运动和相机 ego-motion）；手机 FOV、畸变、曝光差异大（需去畸变、FOV 分布统计）；
- **噪声与标注误差**：MANO 手部重建 + SLAM 相机轨迹来自估计管线，非动捕真值；有 validity mask 和人工复核但无法消除误差；论文自己的 cross-dataset audit 也声明不是严格标注精度 benchmark；
- **任务定义与统计口径**：8,000+ 任务由贡献者上传/切片/标注而来，任务定义是社区众包式（Table 1 也提醒各数据集 task counts 定义不同不可直接比较）；
- **手-物接触/力/物体 3D 未原生提供**：需要 AoE-Reconstruct-Retarget 进一步重建；工具链子项目部分依赖外部第三方仓库/模型/机器人资产；
- **数据许可与隐私**：CC BY 4.0 + LEGAL.md 隐私条款；众包采集涉及知情同意、隐私擦除、禁止 re-identification；贡献者覆盖和地域分布可能有偏（论文 Fig. 3 只给匿名覆盖）；
- **以 100 小时子集报告分布统计**：Fig. 3 的多样性分布基于随机 100 小时采样（非全量统计）；
- **贡献者成本/审核**：人工复审 + 三质量门，通过率/总采集量-发布量未在笔记中引用（论文若有请以原文为准）；
- **语言标注以英文为主**（另含中英双语原子动作描述）；跨语言泛化未验证。

## 我的分析

- **Open-AoE 的差异化是「手机采集 + 工具链全开放」**：与 [EgoDex](egodex.md)（Apple Vision Pro 精确手部追踪）相比，Open-AoE 精度低一些但规模 2,000h × 500+ 人 × 400+ 机型、成本极低、场景更野生；与 [Ego4D](ego4d.md)（被动视频、有 4,000h 但缺手部/动作标注）、[Something-Something v2](something-something-v2.md) 相比，Open-AoE 原生提供 MANO/相机轨迹/原子动作/validity mask；与 [EgoScale](../models/egoscale.md)（20,854h、主要是 in-the-wild + EgoDex、专服务于 VLA pre-training 与 scaling law）相比，Open-AoE 更强调**社区贡献与工具链复用**而非单一模型。
- **对 HAP/VLA 生态的意义**：它把「第一人称人类数据」做成了 **huggingface + ModelScope 数据集 + GitHub 工具链 + 手机 App** 的完整开放生态，并且 **AoE-Training-Ready 同时覆盖 VLA（π0.5、GR00T N1.7、SmolVLA、H-RDT、ACT、DP、VITRA）、视频/世界动作模型（DreamZero、LingBot-VA、Ctrl-World、iVideoGPT）、latent-action/世界模型（GenieRedux、LAOM、AdaWorld、DreamDojo）**——这与本仓库关注的 RUA/VLA/WAM/LAM/World Model 全部谱系直接对接，是本库少有的「被多模型训练配方同时消费」的数据集。
- **与 [EgoVLA](../models/egovla.md)/[EgoScale](../models/egoscale.md) 的动作空间比较**：
  - Open-AoE 原生动作：**110D dense MANO + 48D wrist–fingertip**（Table 2），与 EgoVLA 的「wrist pose + MANO 15 维 PCA」、EgoScale 的「relative wrist motion + retargeted 22-DoF hand」同属「显式人体动作」路线，但维度更高、保留完整 MANO 45 维；
  - 工具链提供 retarget 到 Unitree G1 + Dex3/Inspire、Galbot / Galaxea 等——直接对应 EgoScale 的「人→22-DoF 灵巧手」与 EgoVLA 的「人→H1 + Inspire」。
- **和 [GR00T N1](../models/gr00t-n1.md)/[ABC-130K](abc-130k.md) 的关系**：GR00T 用人类视频 + latent action 打标；Open-AoE 则把人类动作标注（MANO/SLAM/atomic action）做扎实并开放；ABC 是纯机器人遥操作开源，Open-AoE 是纯人类第一人称开源——两者都是 2026 年「全链路开源基础设施」趋势的代表，一个偏真机数据+BC 模型，一个偏人类数据+工具链。
- **潜在风险/局限本质**：手机众包数据的标注精度、隐私合规、贡献者分布偏置；以及虽然工具链覆盖模型广，但**每个模型在 Open-AoE 上的效果/可复现性主要由各自主仓决定**，Open-AoE 本论文更多是 dataset/analysis paper；真正要验证质量还得看社区后续在这些 recipe 上的训练结果。

## 相关笔记

- 第一人称数据：[EgoDex](egodex.md)、[Ego4D](ego4d.md)、[Something-Something v2](something-something-v2.md)
- 机器人数据：[ABC-130K](abc-130k.md)、[DROID](droid.md)、[AgiBot World](agibot-world.md)、[Open X-Embodiment](open-x-embodiment.md)、[UMI](umi.md)
- HAP：[EgoScale](../models/egoscale.md)、[Emergence of Human to Robot Transfer in VLA](../models/human-robot-transfer-vla.md)、[EgoVLA](../models/egovla.md)
- 模型：[GR00T N1](../models/gr00t-n1.md)、[π0.5](../models/pi05.md)、[DreamDojo](../models/dreamdojo.md)、[DreamZero](../models/dreamzero.md)、[LingBot-VA](../models/lingbot-va.md)、[Genie](../models/genie.md)、[LAPO](../models/lapo.md)、[LARA](../models/lara.md)、[SmolVLA](../models/smolvla.md)
- 代码：[ACT](../code/act.md)、[OpenVLA](../code/openvla.md)、[GR00T](../code/isaac-groot.md)、[simpler-env](../code/simpler-env.md)
- 论文：[HPT](../papers/2024-hpt.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[ACT 论文 / PerAct](../papers/2022-peract.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[Open-AoE: An Open Egocentric Manipulation Dataset and Toolchain for Embodied Learning](https://arxiv.org/abs/2607.14183)，v1 2026-07-15 / v2 07-18；[HTML v1](https://arxiv.org/html/2607.14183v1)；§1–§5、Table 1/2、Fig. 1–9、Appendix（隐私与伦理声明）
- 代码与 README：[github.com/ant-research/Open-AoE](https://github.com/ant-research/Open-AoE)（2026-12-25 查询 HEAD `41c59e3`）：每 segment 文件结构、AoE-Visualization / AoE-Reconstruct-Retarget（Phantom、Retarget Galbot、AoE Retarget Lab）/ AoE-Training-Ready 配方表、AiWork 集成、LEGAL.md/LICENSE
- 数据：[Hugging Face — inclusionAI/OpenAoE-2000h](https://huggingface.co/datasets/inclusionAI/OpenAoE-2000h)、[ModelScope — inclusionAI/OpenAoE-2000h](https://www.modelscope.cn/datasets/inclusionAI/OpenAoE-2000h)
- 数据出处：2,000h / 500+ 贡献者 / 400+ 手机型号 / 400+ 场景 / 8,000+ 任务；110D MANO 与 48D wrist–fingertip 动作布局；100h 采样分布；2s/2s/2s 窗口与 1,800 windows/h 上限；各项均摘自论文 HTML v1 与 README。
