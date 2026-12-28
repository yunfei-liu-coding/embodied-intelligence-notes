---
type: dataset
title: "EgoDex: Learning Dexterous Manipulation from Large-Scale Egocentric Video"
venue: "arXiv 2505.11709 (ICLR 2026)"
year: 2025
url: "https://arxiv.org/abs/2505.11709"
tags: [dataset, egocentric, human-video, apple, vision-pro, dexterous-manipulation, hand-pose, benchmark, imitation-learning]
created: 2026-12-25
updated: 2026-12-28
---

# EgoDex：Apple 用 Vision Pro 采集的 829 小时第一人称灵巧操作数据集与手部轨迹预测基准

EgoDex 来自 **Apple**：Ryan Hoque*、Peide Huang*、David J. Yoon、Mouli Sivapurapu、Jian Zhang（Ryan Hoque 与 Peide Huang 共同一作），论文标题 *EgoDex: Learning Dexterous Manipulation from Large-Scale Egocentric Video*，2025-05-16 放上 arXiv（2505.11709 v1；v2 2025-08-20；v3 2026-03-09），发表于 **ICLR 2026**。

它用 **Apple Vision Pro** 在采集时就同步记录 3D 手部/手指追踪（多相机 + 设备端 SLAM），产出 **829 小时、338,000 条、194 个桌面任务的 1080p 30Hz 第一人称视频 + 全身/手部 3D 关节位姿**（共 9,000 万帧、2.0 TB），并定义了 **灵巧轨迹预测（dexterous trajectory prediction）** 与 **逆动力学 / 视觉目标条件策略（inverse dynamics）** 两个基准 + best-of-K 3D 距离指标，在 14 个基线模型上系统评测 BC / DDPM / flow matching × encoder-decoder / decoder-only。

- 论文：[EgoDex: Learning Dexterous Manipulation from Large-Scale Egocentric Video](https://arxiv.org/abs/2505.11709)（[HTML v1](https://arxiv.org/html/2505.11709v1)）
- 项目页：[machinelearning.apple.com/research/egodex-learning-dexterous-manipulation](https://machinelearning.apple.com/research/egodex-learning-dexterous-manipulation)（2026-12-25 抓取时正文未返回，本笔记依据论文与代码仓库）
- 代码/数据：[github.com/apple-aiml-research/ml-egodex](https://github.com/apple-aiml-research/ml-egodex)（2026-12-25 查询 HEAD `718d9eb`；论文正文链接为 github.com/apple/ml-egodex）
- License：数据集 **CC-BY-NC-ND**（论文 §3.1 / Appendix A.4）；论文许可 arXiv 非独占

本笔记依据论文 HTML v1 与代码仓库写成，我没有下载数据或训练模型。

## 解决什么问题

- 操作模仿学习有明确的数据稀缺：NLP / 2D CV 有互联网级语料，**灵巧操作没有**；
- 第一人称人类视频是被动可扩展数据源（`passively scalable`），但：
  - 已有大规模数据集如 **Ego4D** **没有原生手部位姿标注**、不聚焦物体操作；
  - 用 HaMeR 等 3D 手预测网络后处理互联网视频，缺少多视角与相机外参时精度差；
- EgoMimic 等只采了 wrist positions，缺少手指级灵巧标注；
- EgoDex 的主张：用 Vision Pro 的**多相机 + 已知内参外参 + 设备端 SLAM**，在**采集时**就得到高精度 3D 手/手指关节位姿（bare hands、无需额外硬件），提出「**human hand 作为通用末端**」的路线。

## EgoDex 数据集

### 规模（Table 1 对比）

- **829 小时**、**338,000 条** demonstration、**194 个**桌面任务、**9,000 万帧**、**2.0 TB** 磁盘；
- 分辨率 **1920×1080 @ 30Hz**；对比：HOI4D 4k 条/54 任务/2M 帧；Ego4D (HOI 子集) 89k 条/n-a 任务/21M 帧；EgoDex 在轨迹数、任务数、帧数上都大幅领先，且同时有 **language annotation + camera extrinsics + dexterous annotation**；
- 任务覆盖日常家用物体上的多样灵巧行为，从系鞋带到叠衣服（tying shoelaces → folding laundry）；
- 动作多样性：Fig. 2 动词分布（EgoDex 大多数动词频次 >10³，而 DROID 多数 <10¹）、物体分布（GPT-4 聚类）。

### 数据采集（§3.2）

- **Apple Vision Pro（visionOS 2）**：高分辨率/高频 passthrough、宽 FOV，采集者像用自己眼睛一样观察场景；相机记录与采集者所见一致、无头戴相机式位姿偏移；**裸手、无额外装置**；
- 以 **session** 记录（约 **10–15 分钟**，含多个 episode；episode 边界由 App 暂停/恢复标记）；
- 原始视频压缩：未压缩超过 **500 TB**，压缩后约 **2.0 TB**（约 250× 压缩比）；训练时用 PyTorch **`torchcodec`** 按需解码 batch 帧。

### 模态（§3.3，全部 30 Hz）

1. **第一人称 RGB**：1920×1080 @ 30Hz；
2. **相机内参/外参**：30 Hz；
3. **上半身所有关节的 3D 位置与朝向**（含每只手 **25 个关节**）；
4. **逐关节置信度**（0–1，ARKit 预测置信度；**0 表示该关节被完全遮挡**）；
5. **自然语言标注**：采集者标注 task name、简短描述、环境信息、操作物体，再输入 **GPT-4** 合成一段详细的自然语言描述（因为原始元数据可能有噪声）。

### 任务类型（§3.4）

- **可逆任务对（reversible tasks）**：一对任务互为逆操作，一个任务的终态分布落在其逆任务的初态分布内（例如把充电器插到设备上 ↔ 拔下来）；
- （论文列出 3 类，本节只记可逆一对 + 其他类型见原文）。

### 数据划分（Appendix A.4）

- 初始 99/1 train/test 划分冻结后，又补采了额外数据：
  - **train：约 725 小时**；
  - **test：约 7 小时**；
  - **additional（补采）：约 97 小时**。

### 动作表示（§4.1）

- 每帧动作 `a_t` = **每只手腕 3D 位置(3) + 手腕 6D 朝向(6) + 每只 5 个指尖的 3D 位置(5×3)**；
- 总维度：**2 手 × (3 + 6 + 15) = 48 维**；所有位姿在**相机坐标系**表示；动作按固定 horizon 分 chunk 预测。

## EgoDex 基准与评测（§4.2–4.3）

### 两个任务

1. **Dexterous trajectory prediction**：输入当前观测 `o_{0..t}`、骨架位姿 `s_{0..t}`、语言 `l`，预测未来 hand 轨迹 chunk `a_{t:t+H}`：
   `f_θ(o_{0..t}, s_{0..t}, l) = â_{t:t+H}`；
2. **Inverse dynamics / 视觉目标条件策略**：额外输入时间窗口末尾的 **goal image `o_{t+H}`**，预测中间的手部轨迹：
   `f_θ(o_{0..t}, s_{0..t}, o_{t+H}, l) = â_{t:t+H}`；
   （直觉：目标图像是视觉 anchor，可缓解自然人类动作的严重多模态）。

### 指标：best-of-K 3D 距离

- 自然人类运动高度多模态（放水果可以放篮子不同位置、不同速度、不同路径），单条预测与单条真值比不够；
- 对测试集每个样本采样 **K 次**（K=1/5/10），取离真值最近的样本，计算**预测 3D 关键点位置与真值的欧氏距离**；
- 关键点 = **每只手腕 + 每只 5 个指尖 = 12 个点**；对 chunk 内每个 timestep 与 12 点求平均（单位：米）；
- 报告 **Avg Distance (m)**（过去各 timestep 平均）与 **Final Distance (m)**（chunk 末尾误差）。

## 实验结果（§5）

设置：X-IL 框架；**2 种 Transformer 架构（encoder-decoder / decoder-only）× 3 种策略表示（BC / DDPM 去噪扩散 / flow matching）**；加 horizon、视觉目标、数据量、模型尺寸消融，共 **14 个模型**。全部训练 **50,000 步**、batch 2048、**8×NVIDIA A100**；图像 224×224 经预训练 **ResNet** 编码，语言经冻结 **CLIP** 编码；Adam lr 1e-4；DDPM/FM 16 步采样；单次训练约 **72 小时**。

### 1）架构 × 策略表示（2 秒 horizon，Table 2）

| 模型 | Avg Dist K=1 / 5 / 10 (m) | Final Dist K=1 / 5 / 10 (m) |
|---|---|---|
| Dec + BC | 0.045 / 0.045 / 0.045 | 0.062 / 0.062 / 0.062 |
| Dec + DDPM | 0.053 / 0.044 / 0.041 | 0.071 / 0.050 / 0.044 |
| Dec + FM | 0.052 / 0.042 / 0.040 | 0.071 / 0.049 / 0.043 |
| EncDec + BC | 0.044 / 0.044 / 0.044 | 0.060 / 0.060 / 0.060 |
| EncDec + DDPM | 0.052 / 0.042 / 0.039 | 0.071 / 0.048 / 0.043 |
| EncDec + FM | 0.051 / 0.041 / **0.038** | 0.070 / 0.047 / **0.041** |

- **Encoder-decoder 一致小幅优于 decoder-only**；
- **K=5/10 时 EncDec + flow matching 最好**（比其它最多好 ~34%）；DDPM/FM 随 K 增大持续改善，BC 因确定性不变；
- **K=1 时 BC 反而比扩散/flow 好约 15%**：BC 的均值预测更好，而扩散/flow 的「最优采样」更好——典型多模态权衡。

### 2）预测 horizon（Table 3）

| horizon | Avg Dist (m) | Final Dist (m) |
|---|---:|---:|
| H=30（1 秒） | **0.031** | **0.049** |
| H=60（2 秒） | 0.045 | 0.062 |
| H=90（3 秒） | 0.053 | 0.069 |

- 从 2s 缩到 1s：avg / final 改善 **31% / 21%**；从 2s 增到 3s：变差 **18% / 11%**——未来越远越难（要预测 48 维灵巧动作）。

### 3）视觉目标条件（Table 4）

| 模型 | Avg Dist (m) | Final Dist (m) |
|---|---:|---:|
| Dec + BC | 0.045 | 0.062 |
| Dec + BC + goal image | **0.035** | **0.029** |

- 加 goal image 让 avg 降 **22%**、final 降 **53%**（终点误差几乎减半）——视觉 anchor 对缓解多模态非常有效，也给 inverse dynamics 基准提供了 baseline。

### 4）数据量与模型尺寸

- **数据量**（Fig. 5）：log-scale 数据量越大性能越好（beyond 低数据饱和区持续改善）；
- **模型尺寸**：默认 **200M** 参数 Dec+BC 与 **500M** 参数版本结果**完全相同**（0.045 / 0.062）——在 EgoDex 当前数据规模下中型模型已够用，普通消费级/单卡 GPU 可跑基准，利于社区参与；
- 视觉目标条件、horizon 等消融都固定用最简单的 Dec+BC。

## Research Use Cases（§6）

- **机器人**：
  - 若某机器人本体能在视觉外观、运动学与动力学上模仿人类手臂/手，则 EgoDex 上训练的「ego 视频 → 3D 臂/手位姿增量」策略可零样本部署；
  - 但当前机器人与人存在 prohibitive embodiment gap，论文列出 4 条桥接路线：
    1. 与少量机器人数据 **co-training**（如 PH2D）；
    2. 大规模人类数据 **pretrain + 小规模机器人数据 SFT**（类似 LLM）；
    3. 在人类数据上训练**视觉编码器**供下游数据高效模仿学习；
    4. 从人-物交互轨迹学操作先验，再用 RL / 模仿学习 fine-tune；
  - **PH2D 预印本用过 EgoDex 的 3% 子集实现了成功 human-to-robot transfer**；
- **感知**：动作识别、human-object interaction 等；
- **视频生成 / 世界模型**：丰富的 3D 标注手-物交互视频可用于动作条件视频生成、世界模型。

## 局限

- **背景/场景多样性有限**（论文 Conclusion 明确说）：桌子+家用物体，采集地点和视觉背景分布窄；
- **标注本身是模型预测**：3D 手/身体关节来自 Vision Pro 的 ARKit/SLAM 估计，不是动捕真值；**重遮挡（如叠毛巾 towel folding）或超高速度运动时标注会不完美**；
- **背景多样性不足计划用程序化背景随机化 + 更多环境采集来补**；
- **仅 194 个桌面任务、仅有手/上半身**：无下肢/全身移动，无触觉/力；动作是相机系 48 维手部关键点，不含物体 6D 位姿/接触标注；
- **非商业许可**：CC-BY-NC-ND（不可商用、禁止发布改编作品）；访问方式见论文 Appendix A.4 与仓库说明——对企业/产品化有限制；
- **基准局限**：best-of-K 距离只衡量 3D 位置误差，不衡量任务成功/接触/语义；benchmark 评测的是 human hand 轨迹，不是机器人执行（无机器人本体评测）；
- **模型规模不 scale（200M vs 500M 相同）**：可能说明当前任务/数据下 benchmark 偏简单或容量非瓶颈；也未验证 VLA/机器人策略架构（只测 X-IL 的 BC/DDPM/FM，无 VLM backbone、无 flow-based VLA）；
- **未在论文中给出大规模 human-to-robot 真机结果**（只引用 PH2D 用了 3% 子集）；
- **数据体量大**：2.0 TB，需高效解码（torchcodec）。

## 我的分析

- **EgoDex 是「高精度手部标注」路线的代表**：与 [Open-AoE](open-aoe.md)（手机众包、2,000h、MANO 后处理、成本低精度次之）形成鲜明对比：
  - EgoDex：Vision Pro 原生 3D 手/身体追踪（多相机 + SLAM）、829h、194 桌面任务、2TB、CC-BY-NC-ND；
  - Open-AoE：手机 App、2,000h、500+ 众包、400+ 机型、MANO+SLAM、CC BY 4.0、带工具链；
  - 两者都是 2025–2026 年人类第一人称灵巧数据的核心开源资产，**EgoDex 精度/标注更可靠但规模小、许可严**；Open-AoE 更开放、规模大但精度/分布偏众包。
- **EgoDex 被 [EgoScale](../models/egoscale.md) 大规模采用**：EgoScale 的 20,854h 人类数据 = in-the-wild 野外视频 + **829h EgoDex**（EgoScale 摘要/方法明确提到 EgoDex 提供 high-precision kinematic signals 来 anchor pretraining）；本仓库的 EgoScale 笔记也记录了这一点。这说明 EgoDex 是大规模 HAP 训练里的「高精度锚点数据集」。
- **EgoDex 与 [EgoVLA](../models/egovla.md) 的对比**：EgoVLA 用 HOI4D/HOT3D/HoloAssist/TACO（约 50 万图像-动作对）和 MANO 15 维 PCA + H1 仿真评测；EgoDex 原生给的是 25 关节/手 + 置信度，论文基准用 48D（wrist 3+6 + 5 fingertips×3）。EgoDex 的 48D 表示与 Open-AoE 的 48D wrist–fingertip（`wrist xyz + rot6D + 5 fingertips xyz` × 2）**恰好一致**——很可能是社区有意统一到同一 48D 接口，便于跨数据集/跨模型复用。
- **基准发现的启示**：K=1 时 BC 好于扩散/FM、K=10 时 FM 好于 BC；视觉 goal image 大幅降 final 误差——这与 [π0](../models/pi0.md)/flow-matching VLA 的「生成式策略在多模态上更好」的叙事一致，但也说明**评测口径（best-of-K）极大影响结论**；对做 imitation 的人：多模态任务应报告 best-of-K 或成功折中；goal-conditioning 很重要（如 inverse dynamics、goal-conditioned 数据标注）。
- **与 [ABC-130K](abc-130k.md)/[DROID](droid.md) 等机器人数据的关系**：ABC 是机器人双手遥操作 3,553h；EgoDex 是人类灵巧操作 829h；后者更易扩展（裸手被动采集）但需 human→robot alignment/retarget（如 EgoScale 的 mid-training、PH2D 的 co-training）；EgoDex 的 4 条桥接路线基本总结了 2025–2026 HAP 的技术地图。
- **局限本质**：EgoDex 数据质量受 ARKit 遮挡影响、场景多样性有限、许可限制商用；基准衡量轨迹误差而非任务成功；但作为「大规模带 3D 手部标注的人类灵巧数据集 + 可复现基准」它已是 2025 年后 HAP/VLA 研究的基础设施（ICLR 2026 + Apple 品牌）。

## 相关笔记

- 第一人称数据：[Open-AoE](open-aoe.md)、[Ego4D](ego4d.md)、[Something-Something v2](something-something-v2.md)
- 机器人数据：[ABC-130K](abc-130k.md)、[DROID](droid.md)、[AgiBot World](agibot-world.md)、[Open X-Embodiment](open-x-embodiment.md)、[UMI](umi.md)
- HAP：[EgoScale](../models/egoscale.md)、[Emergence of Human to Robot Transfer in VLA](../models/human-robot-transfer-vla.md)、[EgoVLA](../models/egovla.md)
- 模型：[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[GR00T N1](../models/gr00t-n1.md)、[DreamDojo](../models/dreamdojo.md)
- 论文：[HPT](../papers/2024-hpt.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[PerAct](../papers/2022-peract.md)、[RT-1](../papers/2022-rt1.md)
- 代码：[ACT](../code/act.md)、[OpenVLA](../code/openvla.md)、[GR00T](../code/isaac-groot.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[EgoDex: Learning Dexterous Manipulation from Large-Scale Egocentric Video](https://arxiv.org/abs/2505.11709)，v1 2025-05-16 / v3 2026-03-09，ICLR 2026；[HTML v1](https://arxiv.org/html/2505.11709v1)；§3–§6、Table 1–4、Fig. 2/5、Appendix A.1–A.4
- 项目页：[machinelearning.apple.com/research/egodex-learning-dexterous-manipulation](https://machinelearning.apple.com/research/egodex-learning-dexterous-manipulation)（2026-12-25 抓取正文为空）
- 代码/数据：[github.com/apple-aiml-research/ml-egodex](https://github.com/apple-aiml-research/ml-egodex)（2026-12-25 HEAD `718d9eb`）
- 数据出处：829h / 338k episodes / 194 tasks / 90M frames / 2.0TB / 725h-7h-97h 划分 / 48D 动作 / 各表 0.045、0.038、0.031、0.035 等数字 / 视觉目标 -22%/-53% / 200M=500M 均摘自论文 HTML v1。
