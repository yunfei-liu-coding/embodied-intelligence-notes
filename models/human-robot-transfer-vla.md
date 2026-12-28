---
type: model
title: "Emergence of Human to Robot Transfer in Vision-Language-Action Models"
venue: "arXiv 2512.22414"
year: 2025
url: "https://arxiv.org/abs/2512.22414"
tags: [vla, hap, human-video, emergent, co-training, pi05, physical-intelligence, embodiment-agnostic, generalization]
created: 2026-12-25
updated: 2026-12-28
---

# Emergence of Human to Robot Transfer in VLA：把人类视频当「另一个机器人本体」一起 co-finetune

这是 Physical Intelligence 与 Georgia Tech 的工作：Simar Kareer、Karl Pertsch、James Darpinian、Judy Hoffman、Danfei Xu、Sergey Levine、Chelsea Finn、Suraj Nair，论文标题 *Emergence of Human to Robot Transfer in Vision-Language-Action Models*，2025-12-27 放到 arXiv（2512.22414 v1）；PI 在 2025-12-16 发了博客介绍。

核心发现：**不需要任何特别的人类→机器人迁移机制**——只要把人类第一人称视频当成「另一个 embodiment」和机器人数据一起 co-finetune（`π0.5 + ego` 配方：人类数据用 3D hand tracks 提供低层动作 + dense language 提供高层子任务），在 4 个只在人类数据出现的泛化场景上性能**接近翻倍**。更关键的是：**这种迁移能力是随着 VLA 预训练的多样性/规模「涌现」出来的**——预训练 robot 数据越多样，模型越能吸收人类数据；可视化显示预训练足够多样后，人-机特征自然对齐为 **embodiment-agnostic 表征**。

- 论文：[Emergence of Human to Robot Transfer in Vision-Language-Action Models](https://arxiv.org/abs/2512.22414)（[HTML v1](https://arxiv.org/html/2512.22414v1)）
- 博客：[pi.website/research/human_to_robot](https://www.pi.website/research/human_to_robot)（2025-12-16）
- 代码：无公开代码（PI 内部 π0.5 模型 + 自采人类数据）

本笔记依据论文 HTML v1 和 PI 博客写成，我没有运行代码或复现实验。

## 解决什么问题

VLA 需要大量多样数据；人类视频易得、覆盖广，但用起来难：

1. **domain gap**：人 vs 机器人的外观、运动学、动作空间不同；
2. **需要手工对齐**：之前方法要 mask 人手/机器人手、用生成模型把手换成机器人手、或做人形硬件；损失通用性；
3. **小模型/小数据下人类数据无效**：要不要用人类数据、什么时候用、缺什么条件，缺少系统研究；
4. LLM 的启示：**「从多样监督中学习」可能是一种随 scale 涌现的能力**——VLA 是否也一样？

## 方法：`π0.5 + ego` 简单 co-finetuning 配方

### 人类数据采集与处理

- **采集设备**：头戴高分辨率相机 + **左右腕部相机**（三视角，时间同步）——腕部相机用于提供 end-effector 交互细节（模仿机器人腕部相机）；
- **采集方式**：按「episodic robot teleoperation」的风格采重复演示；要求操作者**把手保持在相机视野内**以改善跟踪；每个任务采几个小时（Bussing 3h、Spice 3h、Dresser 3h、Sort Eggs 5h，总体「几十小时」）；
- **动作表示**：用 **visual SLAM** 重建头戴相机的 6D 运动 `e_t ∈ R^6`（相对位姿），用 **3D hand tracking** 得到手部 3D 轨迹作为「低层 end-effector 动作」；高层用 **dense language annotations** 划分子任务；
- **与机器人训练目标完全一致**：`π0.5` 的 VLA 训练目标包括低层动作预测 + 高层子任务预测；人类数据用 3D hand tracks 预测低层、用语言标注预测高层——**像另一个机器人 embodiment 一样处理**，没有任何特殊 loss/adapter/对齐。

### Co-finetuning（π0.5 + ego）

- 在预训练好的 **π0.5** 上，将人类数据与**最相关的机器人任务数据**混合 co-finetune；
- 不加入显式 transfer 机制（无 mask、无 hand 到 robot hand 生成、无 IK 映射）；end-effector 动作空间用相对位姿 vs 人类 3D hand tracks（都以末端轨迹形式）；
- 评测：只在**人类数据展示过、机器人数据未覆盖**的设定上评估。

### 泛化 benchmark（四个轴）

| 轴 | 任务 | 机器人数据缺什么 | 人类数据补什么 |
|---|---|---|---|
| Scene 1 | Spice（整理香料架） | 未见过的新厨房 | 在新厨房的人类演示 |
| Scene 2 | Dresser（整理梳妆台） | 未见过的新卧室/场景 | 目标梳妆台场景的人类演示（珠宝入盒、发圈入收纳盒） |
| Object | Bussing（收拾餐桌） | 缺厨房工具等新物体 | 引入新物体的人类演示 |
| Task | Sort Eggs（按颜色分蛋） | 只会 pick-place，不懂「分类」语义 | 人类演示如何把不同颜色蛋分到多个纸盒 |

## 实验结果

### 1）四个泛化场景：co-training 带来大幅提升（Fig. 7）

| 任务/设置 | 只用机器人数据（π0.5） | π0.5 + ego（加人类数据） | 提升 |
|---|---:|---:|---:|
| Spice（新场景，success rate） | 32% | **71%** | +39 |
| Dresser（新场景，success rate） | 25% | **50%** | +25 |
| Bussing（新物体，task score） | 53 | **63** | +10 |
| Sort Eggs（新任务语义，sorting accuracy） | 57% | **78%** | +21（平均多放对 4 个蛋） |

- **四个场景平均约 2×**（"nearly double the score on the target tasks"；博客口径「roughly 2x improvement on tasks where robot data is limited」）；
- Sort Eggs 特别说明：机器人数据只有 pick-place 基础技能，但人类视频教会「按颜色分类」这一**语义任务**；
- 同样的配方可扩展到更多任务（toolbox 整理、水果分类等，博客展示）。

### 2）迁移能力随预训练多样性「涌现」（核心实验，§V-C）

比较 6 种不同的 π0.5 预训练初始化：

- **0%**：只有 base VLM 初始化；
- **25% / 50% / 75% / 100%**：用 increasingly diverse 的机器人数据预训练（按 `[scene-task]` 组合多样性的比例，限定在目标本体 ARX / mobile ARX）；
- **100% + X-emb**：π0.5 完整预训练混合，额外包含大量非目标机器人本体数据；

对每个初始化训练两个模型：只用机器人数据 vs 加人类数据。衡量「人类数据带来的增益」作为预训练多样性的函数：

- **0% / 25% 预训练时，VLA 无法从人类数据 co-training 获益**；
- **75% / 100% 时开始显著获益**；
- **100% + X-emb 最佳**——跨本体数据混合进一步增强人类→机器人迁移；
- **Sort Eggs 最直观**：只用机器人数据时，无论预训练多样性如何提升，robot-only 的 Sort Eggs 性能一直 plateau（它从没在机器人数据出现）；但 **Human+Robot finetuning 的性能随预训练多样性急剧上升**。

### 3）为什么会涌现？表征对齐可视化（Figure 2 右 / 附录 C）

- 把模型对 human 和 robot 图像的中间特征投影到 2D：
  - 小规模预训练 / 无预训练：**human 和 robot 特征分得很开**（未对齐）；
  - 预训练规模/多样性大：**特征重叠、对齐**——出现 **embodiment-agnostic 表征**；
- 注意：预训练只用 robot 数据，人类数据只在 finetune 出现且对不同模型不变；对齐完全来自**机器人预训练数据量/多样性的增加**；
- 结论：像 LLM 一样，**diverse VLAs become generalists that can learn from diverse embodiments**。

### 4）人类数据 vs 其他数据源（§V-D）

- **vs 目标机器人数据（upper bound）**：在 Eggs 和 Dresser 上，用**相当量的**人类数据与目标机器人数据微调，得到**相似性能**；Bussing 上还有较大差距；
- **vs 跨本体机器人数据**：Bussing 上用 **UR5 机器人数据（400 条演示，7.45 小时）** vs 人类数据，两者都比 baseline 有提升，但都没达到目标机器人数据水平——**人类数据 ≈ 非目标机器人数据**，说明人类数据可被视为「另一个 embodiment」加入混合。

### 5）高层 vs 低层迁移（§V-E）

- 对移动任务（Spice、Dresser）做 HL/LL 消融：robot-only HL+LL、robot-only HL + co-trained LL、co-trained HL + robot-only LL、co-trained HL+LL；
- **只在一个层级使用人类数据都不如两个层级都用**；只把人类数据用于 HL 时，LL 策略不能正确跟随指令（如 Spice 任务）；
- Bussing / Eggs 评测没有用高层策略，因此它们的迁移只能来自低层动作预测；
- 结论：**人类数据同时迁移高层子任务语义和低层动作控制**。

### 6）人类腕部相机重要吗？（§V-F）

- 有腕部相机的人类数据在 **Dresser、Bussing** 上有提升，在 **Spice、Eggs** 上无明显差别；
- 符合直觉：有些任务（精细操作/遮挡）更依赖腕部视角；说明给人类配腕部相机模仿机器人腕部相机是值得的，但并非所有任务都必要。

## 局限

- **需要强大的 VLA 预训练**：迁移是「涌现」的——小/中等预训练模型无法从人类数据获益；没有 π0.5 级预训练，配方不 work；
- **人类数据量小且是 episodic 采集**：只有几十小时（每任务 3–5h）、需要操作者按机器人遥操作风格重复演示、手保持在视野内；不是大规模被动第一人称视频；
- **仍需要专门的采集设备与标注**：头戴 + 双腕相机、SLAM、3D hand tracking、dense language annotation；不是任意 YouTube 视频；
- **动作表示限制**：人类用 3D hand tracks，机器人用 end-effector 相对位姿；跳过「joint/手型」层面，因此不能迁移精细手指关节（不同于 [EgoScale](egoscale.md) 的 22-DoF retarget）；
- **只评测 4 个场景/任务**：Spice、Dresser、Bussing、Sort Eggs，每个只有定性视频和少量 trial；没有大规模真机统计/跨机器人泛化定量；
- **对比人类数据 vs 目标机器人数据**：在 Bussing 上差距明显；说明在需要精细/特定动力学时人类数据不能替代机器人数据；
- **没有代码/权重/数据**：PI 内部 π0.5，无法复现；
- **RL/自我改进未验证**：只是 SFT/co-finetuning，无在线学习/世界模型；
- **没有分析「预训练到底需要多少 diversity」的门槛**：只给了 0/25/50/75/100% + X-emb 的曲线趋势，没说清「阈值」在什么规模、什么维度（scene/task/embodiment 哪个最重要）。

## 我的分析

- **这篇最重要的概念贡献是「把 human-to-robot transfer 框成 emergent capability」**：不像 [EgoScale](egoscale.md)（20,854 小时人类数据 + 高 DoF 手 retarget + scaling law），也不同于 EgoMimic/DexWild 等显式对齐工作，它问的是「**当 VLA 预训练足够多样，能不能不改任何东西就直接吸收人类视频？**」答案是能，而且通过表征可视化解释了为什么（embodiment-agnostic representation）。这和 LLM 里「in-context learning emerges with scale」的叙事完全类比（PI 博客开头就明说）。
- **和 [EgoScale](egoscale.md) 的对比**（两篇都做人类→机器人，但风格不同）：
  - EgoScale：**人类数据要 scale**（20,854h），有动作标注（SLAM+wrist+22-DoF hand retarget），输出 flow-based VLA，提出 log-linear scaling law，真机 +54%、跨本体 G1；
  - PI 工作：**人类数据只需几十小时**，公式简单（3D hand track + language），研究的是「预训练多样性对吸收人类数据的影响」——迁移随 robot pretraining diversity 涌现；
  - 两者结合说明：人类数据可用，但「何时有效」取决于 VLA base 的预训练广度和人类数据的表示对齐（EgoScale 用高 DoF 手 retarget + mid-training 解决对齐；PI 用大规模 diverse robot 预训练让模型自己产生 embodiment-agnostic features）。
- **和 [GR00T N1](gr00t-n1.md)/[DreamDojo](dreamdojo.md) 的关系**：DreamDojo 用人类视频预训练世界模型（2,517h Ego4D 等）；GR00T N1 数据金字塔里用 2,517h 人类视频（latent action/IDM 打标签）；PI 这篇直接用几十小时**带 3D hand track 的人类数据** co-finetune VLA——三种路线分别回答「人类视频用于世界模型」「人类视频用于 VLA 预训练」「人类视频用于 VLA 后训练」。PI 的结论偏向「只要 base 够强，少量高质量人类数据在后训练就能起 2× 作用」。
- **对比 [LAPA](lapa.md)/[LARA](lara.md)/[LAPO](lapo.md)**：那几篇用 latent action 解决「人类视频无动作标签」；PI 这篇直接用 3D hand tracking（有动作标签，虽然手工但要 hand 在视野内）。这是「显式动作追踪 vs 无监督 latent action」两条路线；PI 证明在强预训练下显式 3D hand track 很有效，且模型能把 human hand 和 robot gripper 的动作对齐。
- **对我个人理解 WAM 的意义**：这篇不是 WAM（无世界模型、无未来预测），但它和 [π0.5] 这类 VLA 的策略路线结合得很紧，且它的「diverse pretraining → embodiment-agnostic features」发现对 WAM 同样适用：如果 WAM 要在像素/视频空间吸收人类视频，强预训练+多本体可能也会让 human/robot 对齐；而 [EgoScale](egoscale.md) 的 scaling law 则说明这可能是一个可测量的 scaling 过程。
- **局限本质**：结论是「观察到的涌现」，不是「机制上的保证」；评测只有 4 个任务、几十小时数据、单一 π0.5 base；「涌现阈值」、最小预训练数据、最佳人类数据量都未量化；且没有 open code/data。

## 相关笔记

- HAP：[EgoScale](egoscale.md)、[EgoVLA](egovla.md)、[EgoDex](../datasets/egodex.md)
- 模型：[π0](pi0.md)、[π0.7](pi07.md)、[π*0.6](pistar06.md)、[GR00T N1](gr00t-n1.md)、[DreamDojo](dreamdojo.md)、[LAPA](lapa.md)、[LARA](lara.md)、[LAPO](lapo.md)
- 世界模型：[Cosmos](cosmos.md)、[Cosmos 3](cosmos3.md)、[Mundo](mundo.md)、[Puffin-World](puffin-world.md)
- 论文：[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[HPT](../papers/2024-hpt.md)、[RT-2](../papers/2023-rt2.md)、[DAgger](../papers/2010-dagger.md)
- 数据：[EgoDex](../datasets/egodex.md)、[Ego4D](../datasets/ego4d.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)、[DROID](../datasets/droid.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[Emergence of Human to Robot Transfer in Vision-Language-Action Models](https://arxiv.org/abs/2512.22414)，v1 2025-12-27；[HTML v1](https://arxiv.org/html/2512.22414v1)；§III–§V、Fig. 2/7/8/9/10/11/12、Appendix A–C
- 博客：[Physical Intelligence — Emergence of human to robot transfer](https://www.pi.website/research/human_to_robot)（2025-12-16）
- 数据出处：Spice 32→71%、Dresser 25→50%、Bussing 53→63、Egg 57→78%（多放对 4 个蛋）、人类数据每任务 3–5h、预训练 0/25/50/75/100% + X-emb、UR5 400 条/7.45h 对比、腕部相机消融、HL/LL 消融均摘自论文 HTML v1 与 PI 博客。
