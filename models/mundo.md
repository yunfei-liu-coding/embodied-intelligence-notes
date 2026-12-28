---
type: model
title: "Mundo: Towards Customizable World Models"
venue: "arXiv 2611.37932"
year: 2026
url: "https://arxiv.org/abs/2611.37932"
tags: [world-model, wam, scene-program, physics-simulation, mujoco, video-diffusion, controllable, real-to-sim]
created: 2026-12-25
updated: 2026-12-28
---

# Mundo：把几张场景照片变成可编辑、可执行、可渲染的场景程序

Mundo 是 S-Lab（南洋理工大学）、Imperial College London、University of Oxford、ACE Robotics 等团队的工作，论文标题 *Mundo: Towards Customizable World Models*，2026-11-27 放到 arXiv（2611.37932 v1）。第一作者 Yihang Luo；合作者包括 Zunnan Xu、Shangchen Zhou、Yushi Lan、Kang Liao、Xiao-Ming Wu、Xingang Pan、Chen Change Loy 等。

它提出一种**可定制世界模型**：给定一个场景的若干 context views（1–12 张，或单图/视频/几十张），用 VLM agent 恢复出可编辑、可执行的**场景程序（scene program）**——每个物体的类别、位姿、尺寸、质量/摩擦等物理属性；动力学由 **MuJoCo** 物理引擎计算；观测由一个**代理帧（proxy frames）条件化的视频扩散模型**渲染。它把「显式物理状态」和「外观细节」分开：程序负责物体交互和物理，图像负责真实感。

- 论文：[Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932)（[HTML v1](https://arxiv.org/html/2611.37932v1)）
- 项目页：[mundo-world-model.github.io](https://mundo-world-model.github.io/)（含大量视频 demo）
- 代码：[Luo-Yihang/Mundo](https://github.com/Luo-Yihang/Mundo)（2026-11-30 放出 inference code 和 weights；2026-12-25 查 `HEAD` 为 `cacb2cf`）
- 技术博客：[Hugging Face Blog](https://huggingface.co/blog/Luo-Yihang/mundo-world-model)

本笔记依据论文 HTML v1、项目页和 GitHub README 写成，我没有运行代码或复现实验。

## 解决什么问题

现有视频世界模型（[Genie](genie.md)、[Cosmos](cosmos.md)、[DreamDojo](dreamdojo.md) 等）能生成逼真的未来视频，但**场景状态是隐式的**：

1. 物体在哪里、质量多大、摩擦多大，都埋在网络权重里，无法直接编辑或指定；
2. 不能直接对某个物体施加力/改变重力/调整物理参数，视频模型只能模仿见过的运动；
3. 机器人要在某个具体环境中测试/训练时，视频模型难以提供精确的空间布局与物理响应。

Mundo 的答案：**不要让世界模型端到端地学一切**，而是在推理时组合专用能力：

- **感知 + 空间推理**：VLM agent 从 context views 恢复物体布局与 3D 代理；
- **物理仿真**：显式场景程序交给 MuJoCo 算运动、接触、碰撞；
- **神经渲染**：视频扩散把 proxy frames 渲染回真实外观。

## 方法

### 状态、动作、转移、观测（世界模型的形式化）

Mundo 把世界模型定义为 `(S, A, T, O)`：

- **状态 `S_t`**：proxy world——物体集合（类别、位姿、尺寸、物理属性）加上包围面（enclosing surfaces）；写成可编辑的 scene program；
- **动作 `a_t`**：施加在场景程序上的改变，例如力、初速度、脚本化运动、或全局参数（重力）的变化，可以由文本指令推导；
- **转移**：物理引擎执行场景程序，得到 `S_{1:T}`；
- **观测**：沿目标相机轨迹 `c_{1:T}` 渲染的视频 `x_{1:T}`。

### 3.1–3.2 场景程序重建（Agentic Proxy World Reconstruction）

用 VLM agent（论文默认 **GPT-6 Astra + Codex harness**）把 context views 变成 3D proxy：

1. **相机与几何**：从 capture 或 3D 模型（Pi3X 等）得到相机位姿与稠密深度；3D detector（如 Boxer）给出每个主要物体的初始 3D bounding box；
2. **Proposals**：agent 收集/修正框提案；
3. **Composition**：把多个 view 的提案合并成一个场景（同一物体跨视角去重、房间边界、类别标注）；
4. **Render-and-compare refinement**：渲染当前场景、与图像对比，做自动视觉验证与数值拟合（修正框的位置/尺寸/朝向）；agent 会反复检查「不要因为编译通过或数值检查通过就接受场景」；
5. 输出 scene program（JSON）：布局 + 每个物体的类别、合并的 proposals、以米为单位的有向框，以及交互需要的 mass、friction、restitution 等。

对应项目页的三步：「**Build the proxy world** → 3D detector + VLM agent 在 analysis-by-synthesis 循环里精化」。

### 3.3 代码驱动的物理仿真（Code-Driven Physical Simulation）

- scene program 是**可执行的**：Python API 写场景/动作，底层编译成 MuJoCo model；
- 静态物体和布局是 fixed collider；运动物体是带物理属性的 rigid body；
- 动作如 `drawer.open()`、`apple.throw(...)`、`office.timeline()`、`freeze()`（bullet time，冻结时间移动相机）等；步进得到状态轨迹 `S_{1:T}`；
- 可以改重力、摩擦、质量，做「同一场景不同材料/重力」的物理对比。

### 3.4 代理帧条件化的视频渲染（Proxy-Conditioned Video Rendering）

- 把仿真状态 `S_{1:T}` 沿相机轨迹栅格化成 **proxy frames**：每个表面用类别对应的纯色（flat category colour），无光照——只保留几何/运动/类别信息；
- 渲染器 = **MiniMax H3 Ref2VA** 视频扩散 Transformer，**rank-128 LoRA 微调**（3K iterations，56 张 NVIDIA A100，124 帧、640×480、最多 12 个 context views；训练集约 40K 对，来自 8 个真实/合成数据源）；
- 渲染时以 proxy frames 为几何条件、context views 为外观参考；**Qwen3-VL-8B** 根据 context views 和 proxy video 里的物体写文本 prompt；
- 推理：32 步去噪、无 CFG；8 张 A100 张量并行下，生成 124 帧视频约 2 分钟；
- 长视频：按 chunk 流式生成（每 chunk 124 帧，后续 +90 帧），相邻 chunk 有重叠时间窗衔接，并从 3D proxy 里选最相关的 context views 锚定局部外观。

## 能力（项目页 demo）

- **空间探索**：1–12 张 context views（或单张生成图/画作）沿指定相机路径生成新视角；更多 context 减少「脑补」；几十张 views 可渲染几十秒到几分钟的长路径；
- **物理交互**：释放、推、碰撞、投掷、改重力；不同材料/重力参数的响应；bullet time（冻结/慢放）；
- **动态仿真**：在给定场景里导航（3D proxy 提供布局/语义，A* 规划路径）、机械臂操作仿真（外部视角 + 头部/腕部相机渲染）、4D 事件新视角；
- **机器人应用**：重建一层酒店，agent 作 System 2 规划路线并用 3D proxy 定位；在重建的洗衣房里探索并模拟开门等交互，用于 Real-to-Sim 测试。

## 实验

评测数据集：

- **3D proxy 重建**：CA-1M、ADT（与 Boxer 等对比，10 个 CA-1M 场景、6 个 ADT 序列，class-agnostic scene-level 3D detection F1@IoU 0.25/0.5）；
- **相机控制视频生成**：ScanNet++、Tanks and Temples（各 10 条测试序列，20 个场景）；
- **物理交互视频生成**：遵循 PhysGen3D 协议，自建 20 个交互场景（掉落、滑动、碰撞、投掷、改重力），对比轨迹 IoU、像素误差、VLM judge 打分。

### 3D proxy 世界重建（Table 1，F1 %）

| 方法 | CA-1M F1@25 | CA-1M F1@50 | ADT F1@25 | ADT F1@50 |
|---|---:|---:|---:|---:|
| SpatialLM | 7.1 | 2.9 | 10.9 | 7.9 |
| CuTR | 32.3 | 19.1 | 27.3 | 12.6 |
| Boxer | 41.0 | 21.2 | 35.5 | 19.7 |
| **Mundo** | **51.3 ± 0.6** | **27.1 ± 0.7** | **39.3 ± 0.6** | **20.9 ± 0.8** |

- 论文口径：CA-1M 上相对最强 baseline Boxer，F1@25 提升 10.3（相对 +25%），F1@50 提升 5.9（相对 +28%）；ADT 上 35.5→39.3、19.7→20.9；三次独立运行取均值±标准差（agent 有随机性）。

### 相机控制视频生成（Table 2）

| 方法 | ScanNet++ PSNR↑ / SSIM↑ / LPIPS↓ / FID↓ | Tanks & Temples PSNR↑ / SSIM↑ / LPIPS↓ / FID↓ |
|---|---|---|
| FramePack | 9.11 / 0.426 / 0.669 / 141.9 | 10.65 / 0.234 / 0.645 / 131.5 |
| MiniMax H3 | 9.64 / 0.445 / 0.655 / 113.5 | 11.58 / 0.265 / 0.632 / 96.5 |
| Code Video Model | 9.74 / 0.425 / 0.656 / 108.4 | 11.68 / 0.267 / 0.625 / 89.1 |
| AnySplat | 11.59 / 0.480 / 0.586 / 190.4 | 11.17 / 0.266 / 0.595 / 154.5 |
| TrajectoryCrafter | 10.63 / 0.486 / 0.649 / — | — |
| …（其他 baseline 略） | | |
| **Mundo** | **15.91 / 0.622 / 0.404 / 63.3** | **15.41 / 0.384 / 0.451 / 54.0** |

- 论文明确说：两个数据集上都取得**最高的 PSNR**；其余指标我不逐项断言「全部 SOTA」（表中 LPIPS/FID 等也领先，但以原文表格为准）。

### 物理交互视频生成（Table 3）

| 方法 | 条件 | 轨迹 IoU↑ | 轨迹误差(px)↓ | VLM judge Phys.↑ / Photo.↑ / Sem.↑ |
|---|---|---:|---:|---|
| MiniMax H3 | text | 0.29 | 93.9 | 0.39 / 0.91 / 0.44 |
| Wan2.2 I2V-A14B | text | 0.21 | 107.0 | 0.49 / 0.83 / 0.56 |
| PhysGen3D | params. | 0.32 | 82.9 | 0.50 / 0.75 / 0.58 |
| Go-with-the-Flow | sim. flow | 0.51 | 34.8 | 0.66 / 0.77 / 0.75 |
| Wan2.2-Fun A14B | sim. depth | 0.78 | 19.3 | 0.66 / 0.84 / 0.75 |
| Code Video Model | sim. proxy | 0.57 | 31.0 | 0.70 / 0.90 / 0.77 |
| **Mundo** | sim. proxy | **0.83** | **12.7** | **0.75 / 0.91 / 0.81** |

- 含义：Mundo 生成的视频最忠实于仿真轨迹（轨迹 IoU 0.83、像素误差 12.7），物理真实感（0.75）、照片真实感（0.91）、语义一致性（0.81）也最高或并列最高。

### 消融（§4.4 / Table 4）

- **agentic reconstruction 每一步都有贡献**（CA-1M，F1@25 / F1@50）：Boxer 41.0/21.2 → agent 识别类别 43.6/24.3 → + composition 50.0/26.9 → + refinement **51.3/27.1**；
- **agent 模型可替换**：默认 GPT-6 Astra（51.3/27.1）；换成 Claude Opus 5.5 为 50.5/27.5（相当）；GPT-5.6 Sol 为 43.5/21.6；
- **输入几何**：用 π³ (Pi3X) 相机+深度得 49.8/23.9，用数据集提供的相机+深度得 51.3/27.1；
- **重建质量 → 渲染质量**：proxy 重建 F1 越高，渲染 PSNR 越高；把 agent 从 GPT-5.6 Sol 换成 GPT-6 Astra，CA-1M 重建后的渲染 PSNR 从 14.70 dB 提到 16.65 dB；
- 增加 context views 单调改善 3D 重建和渲染。

## 局限（论文附录 G）

- **只支持刚体**：软体/可变形物体（布料、流体）仍难精确建模；
- **物理参数靠假设**：质量、摩擦、恢复系数无法从 context views 观测，agent 只能设「合理值」；从观测运动估计它们留作 future work；
- **精细交互难**：小物体重建点云有 floaters、框对齐难；渲染器在小物体操作（如灵巧手）中容易幻觉；
- **长时程记忆有限**；
- **效率**：需要 VLM agent 多轮迭代 + 3D 检测 + MuJoCo 多步仿真 + 8×A100 视频扩散（124 帧约 2 分钟），离实时/低成本部署有距离；
- **未验证策略学习效果**：论文展示的是 real-to-sim 测试/导航/仿真能力，没有像 WAM 那样训练一个动作策略并在真机上闭环执行；
- **颜色/外观仍靠 context views**：渲染器在未观测区域要脑补，依赖 views 数量和质量。

## 我的分析

- **Mundo 是「Dyna 式显式模型」在 2026 年的强回归**：不是把所有东西塞进一个端到端视频网络，而是「**程序化世界状态 + 物理引擎 + 神经渲染**」三件套。它直接对应 [Dyna](../papers/1991-dyna.md) 的 world model + planning 思想，只是模型不再是表格，而是 VLM agent 恢复出来的可执行场景程序；转移不是学出来的，而是 MuJoCo 算出来的。这避开了学习动力学模型的误差累积，又用视频扩散补上了「Sim-to-Real 的外观 gap」。
- **与 [Cosmos 3](cosmos3.md)、[Kairos](kairos.md)、[UWM](uwm.md) 等 WAM 的分工**：那些方法学的是一个**通用**的 video/action 世界模型，追求跨场景泛化与动作决策；Mundo 学的是**给定场景的个性化（customizable）世界**，追求可控、可编辑、可验证物理。两者可能互补：Mundo 提供高保真的 real-to-sim 环境和评测场，通用 WAM 提供跨场景先验。
- **「状态是程序」是可编辑性的关键**：因为状态是场景程序（物体名、位姿、质量、摩擦、脚本动作），所以可以改重力、加物体、换材质、冻结时间——这些都是端到端视频模型做不到的。它同时带来**可解释性**（错在哪里：框错了、质量设错了、渲染幻觉）和**模块化可升级**（换更强 VLM agent 直接涨点，消融里 GPT-5.6→GPT-6 就让重建 F1 涨近 8 个点、渲染 PSNR 涨约 2 dB）。
- **关键工程难点在「agentic reconstruction」而非渲染**：proxy 重建 F1 决定了下游渲染质量。VLM agent 加 render-and-compare refinement 把 ES 场景重建从 41.0 拉到 51.3 F1，说明 2026 年的 VLM 空间推理已经能当 3D 检测/场景图工程师用；但它仍只处理刚体、小物体仍有 floaters，且依赖 Pi3X 等外部几何模型。
- **和 [Puffin-World](puffin-world.md)、[Genie](genie.md)、[DreamDojo](dreamdojo.md) 的对比**（都在本分类待写）：它们属于「端到端生成式世界模型」——直接学视频/动作动力学；Mundo 是「**分解式 + 知识驱动**」路线。Mundo 的优势是物理可控和显式编辑，短板是泛化依赖重建质量、没有从大规模视频里学运动先验（MuJoCo 只懂刚体物理，不理解语义动作）。两条路未来可能合流：用视频模型做渲染/外观 + 用程序/物理模型做状态与转移。
- **对机器人数据/评测的启发**：Mundo 的 real-to-sim 能力可以直接生成「在某个真实厨房/卧室」「不同机器人」「不同视角」的测试场景，且带物理交互状态，适合做策略的仿真测试；但论文还没有用它训练策略或报告真机成功率，所以它目前更像**世界模型基础设施**而非 WAM policy。

## 相关笔记

- 世界模型：[Genie](genie.md)、[Cosmos](cosmos.md)、[Cosmos 3](cosmos3.md)、[DreamDojo](dreamdojo.md)、[Puffin-World](puffin-world.md)
- WAM：[UWM](uwm.md)、[UVAM / UVA](uvam.md)、[Kairos](kairos.md)、[Cosmos Policy](cosmos-policy.md)、[UniPi](unipi.md)、[GR-1](gr1.md)
- 论文：[Dyna](../papers/1991-dyna.md)、[World Models](../papers/2018-world-models.md)、[PlaNet](../papers/2019-planet.md)、[Dreamer](../papers/2020-dreamer.md)、[Diffuser](../papers/2022-diffuser.md)
- 专题：[WAM 概述](../topics/WAM概述.md)、[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932)，v1 2026-11-27；[HTML v1](https://arxiv.org/html/2611.37932v1)；Table 1–4、§3–§4、附录 G
- 项目页：[mundo-world-model.github.io](https://mundo-world-model.github.io/)（能力 demo、三步流程、代码示例）
- 代码与 README：[Luo-Yihang/Mundo](https://github.com/Luo-Yihang/Mundo)（2026/11/30 放出 inference code 和 weights；`HEAD` `cacb2cf`，2026-12-25 查询）
- 技术博客：[Hugging Face Blog — How Mundo builds, runs and renders a world](https://huggingface.co/blog/Luo-Yihang/mundo-world-model)
