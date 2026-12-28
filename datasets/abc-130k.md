---
type: dataset
title: "ABC-130K: Scalable Behavior Cloning with Open Data, Training, and Evaluation"
venue: "arXiv 2606.27375"
year: 2026
url: "https://arxiv.org/abs/2606.27375"
tags: [dataset, bimanual, teleoperation, behavior-cloning, open-source, dit, vla, sim-to-real, dagger, amazon-far, berkeley]
created: 2026-12-25
updated: 2026-12-28
---

# ABC-130K：3,553 小时、134,806 条、195 个任务的双手遥操作数据集 + 全开源 BC 技术栈

ABC-130K 是 **UC Berkeley、MIT、Amazon FAR、XDOF、CMU** 的合作项目：Arthur Allshire、Himanshu Gaurav Singh、Ritvik Singh、Adam Rashid、Hongsuk Choi、David McAllister、Justin Yu、Yiyuan Chen、Huang Huang、Pieter Abbeel、Xi Chen、Rocky Duan、Phillip Isola、Jitendra Malik、Fred Shentu、Guanya Shi、Philipp Wu、Angjoo Kanazawa（前六位为 core contributor；工作主要在 Amazon FAR 实习期间完成；项目页标注 2026），论文标题 *Scalable Behavior Cloning with Open Data, Training, and Evaluation*，2026-06-25 放上 arXiv（2606.27375 v1，30 页）。

它不只是一个数据集，而是一整套**全开源的行为克隆（BC）技术栈 ABC**：
1. **ABC-130K 数据集**：3,553 小时、**134,806 条 episode**、**195 个任务**的双手遥操作数据（"the largest open-source teleoperation dataset to date"），官方称其中 1,552 小时子集带 subgoal 标注；
2. **ABC-Models**：开源 **ABC-DiT**（2B，DINOv3 + 大 DiT head）和 **ABC-VLA**（4.3B，Gemma 3 + 动作头）两种模型，并系统比较架构/批量/算力/离线指标；
3. **ABC-Sim**：MuJoCo + Blender 重渲染的 **400 小时**仿真遥操作数据（20 个任务），并验证 sim 与 real 评测强相关（r=0.85 / 0.91）；
4. **ABC-Eval**：**>100 小时**真机评测日志 + 固定 rubric；
5. **基础设施**：低成本硬件（两台 I2RT YAM 6-DoF 臂 + 3 个 RealSense D405）、被动 GELLO 风格 leader arm（含**被动 leader 上的 DAgger 干预**方法）、`abcdl` 高速 dataloader、推理优化（单 5090 上 DiT 27.6 Hz / VLA 57.2 Hz）。

- 论文：[ABC: Scalable Behavior Cloning with Open Data, Training, and Evaluation](https://arxiv.org/abs/2606.27375)（[HTML v1](https://arxiv.org/html/2606.27375v1)）
- 项目页：[abc.bot](https://abc.bot)
- 代码：[github.com/amazon-far/abc](https://github.com/amazon-far/abc)（2026-12-25 查询 HEAD `365761d`）
- 数据：[huggingface.co/datasets/XDOF/ABC-130k](https://huggingface.co/datasets/XDOF/ABC-130k)

本笔记依据论文 HTML v1 和项目页写成，我没有下载数据、运行代码或复现实验。

## 解决什么问题

- 现有开源机器人数据各有短板：DROID / BridgeData-V2 以单臂、简单 pick-place 为主；Open X-Embodiment 跨本体但质量/语言/动作元数据噪声大；AgiBot-World 有 3,000 小时双手数据但在 $30,000 机器人上；最接近的 MolmoAct2 720 小时 YAM 数据规模较小；ALOHA 生态硬件约 $20,000、数据量较小；
- **行为克隆的整条栈都很深**：硬件、遥操作、数据加载（数万小时视频解码是吞吐瓶颈）、训练配方、评测（真机评测贵、慢、不可复现）；
- 需要 **全栈开源**（数据+硬件+代码+仿真+评测协议），让社区能在同等条件下研究大规模 BC，并回答「该选 DiT 还是 VLA」「batch size / compute 怎么 scale」「离线指标能否预测真机」等实践问题。

## ABC-130K 数据集

- **规模**：**3,553 小时**（约 3,500h，项目页也写作 130K trajectories）、**134,806 episodes**、**195 tasks**；
- **任务分类**：按主导接触模式/控制策略分为 **7 个 primitive categories**——Pick-and-Place（1–39 hours/task 区间内分布最广）、Fine Pick-and-Place、Folding、Insertion/Ejection、Tool Use、Sorting、Tying/Untying；
- **任务时长**：从 ~7 秒（put the screwdriver in the bin）到 **469 秒**（folding t-shirt pile and stacking）；长 episode 让「naive 在线解码视频」成为吞吐瓶颈；
- **多样性**：每任务内变化物体与初始配置；3,500 条轨迹跨 130K episodes；
- **元数据**：遥操作元数据（匿名 operator ID、采集时间戳）、1,552 小时子集的 **subgoal annotations**（连续子轨迹 + 子任务描述）；
- **动作/状态**：14 维本体关节状态；策略输出 **30 步的绝对关节位置 chunk**；输入图像 224×224（letterbox padding），用 z-score 归一化；
- **机器人平台**：两台 **I2RT YAM** 低成本 6-DoF 机械臂（平行安装，桌面三面白墙围栏），3 个 **RealSense D405** 相机（顶视 + 左右腕），部分数据用 **FlexPoint 夹爪**；
- **遥操作硬件**：**被动 GELLO 风格 leader arms**——只有编码器，操作者用手推动，通过 IK 驱动 follower；同一套硬件既能采演示，也能实时发关节指令；
- **数据加载**：每条 episode 存为一个 MP4（多相机画面垂直堆叠）+ 二进制 state/action；发布分布式 dataloader **`abcdl`**；通过高频率、确定性 keyframe 位置让帧索引可解析计算，`torchcodec` 不必扫描整个文件就随机取帧。

## ABC-Models：DiT 和 VLA 的系统性对比

模型消融主要在一个 **7,000 小时的内部语料**上完成（发布数据定稿前的开发数据），然后用最终配方在公开 ABC-130K 上训练 **200K steps** 得到 ABC-DiT / ABC-VLA；全部训练用 **NVIDIA H200**；所有策略以 **30 Hz** 执行，并采用**异步 action prefix**（类似 action chunking 的平滑执行）。真机评测任务固定 3 个：*throw plastic bottles into bin*、*load plates in dishrack*、*turn mugs right-side up*，每任务 50 trials。

### ABC-DiT（2B）

- **结构**：32 层、24 heads、hidden dim 1536 的 DiT（比 DiT-XL 更大）；参数拆分「反常」——**1.93B DiT head + 85.7M DINOv3 视觉编码器**；理由是视觉编码器要 attend 3 张相机图，每参数更耗算力，加大 action head 更便宜；
- **规模扫描**：DiT S / B / L / xL 四种尺寸；**固定 step 或固定 FLOP，越大越好**：300K steps 时 DiT-xL 训练 loss 0.040 vs DiT-S 0.059；「scaling the head pays for itself in loss per EFLOP」；
- 输入：顶视 + 左右夹爪 3 张 224×224 图像 + 14D 本体关节状态。

### ABC-VLA（4.3B）

- **结构**：**Gemma 3 4.3B** 作为 VLM backbone + **45M 轻量动作头**（flow/diffusion style）；
- **Multi-draw 技巧**：把 VLM hidden states 在 batch 维度**复制 k 次**，每份配独立的 `(noise, timestep)` 采样——一次昂贵的 VLM forward 摊销多次扩散梯度信号，反向只过一次 VLM；结果**梯度方差更低、收敛更快，且扩散 action loss 以更高信噪比回传到 VLM**；
- VLA 从大 batch size 获益明显；两类架构都随训练 compute 提升性能；整体上 **DiT 更 FLOP-efficient**（Fig. 5）。

### 数据/算力 scaling 与离线指标

- **数据 scale**：1K / 3K / 10K 小时训练 ABC-DiT，验证 loss 与验证 action error（生成 vs 真值 action chunk 的 L2）都随数据量下降；单任务 finetune 性能也随预训练数据增多而改善；
- **compute scale**：batch size 扫描 ~1.5K / 4.6K / 9K effective batch，固定 FLOP 下更大 batch + 更多 step 通常更好；DiT 更 FLOP-efficient；
- **离线指标 vs 真机**：跨 16 个 checkpoint（不同架构、compute、batch），真机成功率与 **training loss r = −0.84**、与 **validation action error r = −0.89** 强相关，但与 **validation loss r = −0.04 基本无关**——这是一个很实用的结论：看 val action error 而不是 val loss。

## ABC-Sim：400 小时仿真 + sim-real 相关性

- 在 **MuJoCo** 里复刻真实机器人设置；渲染图较粗；提供 **Blender 重渲染/path tracing** 管线做高保真图像；
- **400 小时**仿真遥操作数据、**20 个任务**（论文正文列出的 10 个环境任务：throw bottles into bin、sweeping paper scraps、turning mugs right-side up、loading plates into dishrack、hanging mug on rack、setting up chess pieces 等）；
- **Sim-real 相关性**：3 个匹配任务（throw bottles、load plates、turn mugs）上，跨 12 个 checkpoint（不同架构/batch/训练时长）：**strict success Pearson r = 0.85（p=4.2e-4）**，**task progress r = 0.91（p=5.0e-5）**；
- 结论：在真机评测前，可以先在 sim 里调架构、batch、训练时长；这就是摘要里「co-training recipe that produces correlated simulation and real-world evaluation」的含义（用 sim 数据 co-train + 用 sim 当代理评测）。

## 真机能力与结果

### 预训练能力（§5.1）

- ABC-DiT / ABC-VLA 在 ABC-130K 上训练 200K steps 后，3 个评测任务的 sim 性能随训练迭代持续上升，真机 50 trials 也验证随训练提升；致辞中提到策略能完成 dexterous 任务：**box folding**、**extracting credit cards from wallets**。

### 单任务 finetune（§5.2）

- 4 个高精度灵巧任务：i) 从钱包抽信用卡（用 ABC-VLA）、ii) LEGO 分类、iii) 插笔帽、iv) 拧瓶盖（后三用 ABC-DiT）；
- 3 种初始化对比：from scratch / 公开 ABC-130K（3.5K h）预训练 / 内部 7K h 语料预训练；
- 结论：**预训练数据越多、单任务 finetune 越好**（"Across all tasks, finetuning from a checkpoint pretrained on more data yields a stronger single-task policy"）；并且 **ABC-VLA 在信用卡抽取任务上作为 base 明显优于 ABC-DiT**，说明架构×任务有交互。

### 被动 leader arm 上的 DAgger（§5.3）

- 设计了一种**在被动 leader arms 上做 DAgger 干预**的方法：记录干预时刻起 leader pose 的 delta，把 delta 加到 follower 当前末端位姿上，再 IK 解算给 follower——不需要 leader 关节位置与 follower 精确一致；
- **硬长程案例：折纸箱并合上盖子**：
  - 先在 10 小时精心整理的「collapsed」单任务 box-folding 数据上 finetune ABC-DiT → **平均 progress 24%**（懂了任务但做不了精细调整）；
  - 再采 **2 轮 DAgger**（每轮 ~1–1.5h，干预率分别 30%、15%）并继续训练 → 平均 progress 跳到 **85%**；
- 同样配方让「pack a student bag」（拉开背包、装入多物体、拉上拉链）端到端自主完成。

### 评测规模与基础设施

- **>100 小时**真机评测：覆盖架构、batch、数据集、finetune 消融；每任务 50 trials、固定 rubric，评测数据/日志全部发布；
- 推理：通过 eager PyTorch → 分块 `torch.compile` → 单 `fullgraph` → CUDA graphs 逐层优化，单张 **5090** 上 **ABC-DiT 27.6 Hz / ABC-VLA 57.2 Hz**；
- 机器人代码：基于 ZMQ 的后端，PUB/SUB 去中心化节点（类似 ROS 的轻量框架），每个模块（GELLO leader、YAM follower、RealSense 等）独立按固定频率 tick。

## 局限

- **平台与场景受限**：双 YAM 6-DoF 平行臂 + 三面白墙围栏（论文说围栏减少背景多样性、降低评测方差）；数据/评测都在桌面双手任务，无移动操作/人形；
- **数据质量/一致性**：多个遥操作员采集、不同夹爪（部分使用 FlexPoint）；论文为 box folding 专门采「collapsed data」说明不同操作者风格差异会伤害拟合；subgoal 标注只覆盖 1,552 / 3,553 小时；
- **模型消融与最终训练有口径差**：架构/batch 消融在 **7,000 小时内部语料**上做（公开版 3.5K 小时），用公开版训练的最终模型只做了 3 个任务的评测，部分结论（如 DiT 更 FLOP-efficient）可能依赖内部数据分布；
- **没有语言条件/指令跟随实验**：虽然 ABC-VLA 用 Gemma 3，但主要评测不强调语言遵循/开放词表泛化；
- **无 RL / 世界模型 / 历史条件**：论文在 Requests for Research 中明确列为未解问题（history conditioning、BC scaling laws、RL finetuning）；
- **仿真保真度**：ABC-Sim 用 MuJoCo 重建，渲染低清，Blender 重渲染提供更高保真但需要额外管线；20 个 sim 任务与 195 个真实任务只是部分重叠；sim-real 相关性只在 3 个匹配任务、12 个 checkpoint 上验证；
- **持续运行/失败模式**：仿真/真机评测均为固定 trial 的 rubric 打分，未涉及长时 autonomy、恢复/中断；
- **数据许可/存储**：3,553 小时多视角 MP4 体量很大，需要 `abcdl` 和流式读取；实际下载/训练对算力（H200）与存储要求高。

## 我的分析

- **ABC 是 2026 年「开源全栈」的代表**：它把 [DROID](droid.md)（单臂 Franka、7.6 万条/350 小时、86 任务）、[AgiBot World](agibot-world.md)（3000h、$30k 机器人）、MolmoAct2（720h YAM）之间的空白补上——**3,553 小时 × 195 任务 × 低成本 YAM 硬件 × 全开源数据+模型+仿真+评测**。与 [Open X-Embodiment](open-x-embodiment.md) 相比，它强调**单一平台（YAM）上的高质量、一致动作空间**，而不是跨本体多样性；这更像「机器人界的 ImageNet 级单一基准数据集」路线。
- **对 BC 实践的具体启示**：
  - **离线看 val action error 不看 val loss**（r=-0.89 vs r=-0.04）——这条对做策略训练的人非常有价值，解释了很多「val loss 降了但真机没变好」的现象；
  - **DiT head 放大比 vision encoder 放大更划算**（1.93B head vs 85.7M DINOv3），对大 vision encoder 每帧 attend 多相机很贵的场景有直接指导；
  - **VLA 的 multi-draw 技巧**（重复 hidden state k 次配不同 noise/timestep）是一种几乎免费的 flow/diffusion 训练加速；
  - **被动 leader DAgger**（delta+IK）把 [DAgger](../papers/2010-dagger.md) 干预采集门槛降到 GELLO 级硬件，box folding 24%→85% 是非常直观的「SFT 不够、需要 on-policy 干预」证据；与 [EgoScale](../models/egoscale.md) 的 retarget 路线、[Open-AoE](open-aoe.md) 等人类数据路线互补。
- **与 [GR00T N1](../models/gr00t-n1.md) / [π0](../models/pi0.md) 等 VLA 对比**：ABC-VLA 用 Gemma 3 4.3B + 45M action head，模型规模与 π0（3B）/GR00T N1（2.2B+1.3B）同级；但 ABC 聚焦**从零 BC 预训练 + 开源可复现**，不强调多本体、人类视频或 latent action；GR00T N1 的 8,375h 混合数据 vs ABC 3,553h 真机数据——两者口径不同（GR00T 混合人类/仿真/神经数据，ABC 全是遥操作真机）。
- **与 [MolmoAct2](../models/molmoact2.md) 的关系**：MolmoAct2 也基于 YAM 平台（720h），ABC 把它扩到 3,553h 并开源整套栈；可以看作同一硬件生态上不同 lab 的规模化努力。
- **与 [EgoScale](../models/egoscale.md) / [Data Scaling Laws](../papers/2024-data-scaling-laws.md) 的呼应**：ABC 也做了数据 scale（1K/3K/10K h）和 compute scale（batch/step），发现「更多预训练数据 → 更好单任务 finetune」「更多 compute → 更好真机」，但**没有给出幂律拟合**；它更像工程化 scaling 验证，而 [EgoScale](../models/egoscale.md) 给出严格 log-linear 公式。
- **局限本质**：ABC 的最大价值是「开源基础设施 + 可复现配方 + 负面结果（val loss 无用）」，但它仍围绕单一低成本平台和桌面任务；真正通用机器人 foundation model 需要的多本体/语言/世界模型/长时 autonomy，论文自己列为 future work。

## 相关笔记

- 数据集：[DROID](droid.md)、[AgiBot World](agibot-world.md)、[Open X-Embodiment](open-x-embodiment.md)、[RoboCasa](robocasa.md)、[RoboTwin 2.0](robotwin-2.md)、[LIBERO](libero.md)、[LIBERO-Plus](libero-plus.md)、[UMI](umi.md)
- 模型：[GR00T N1](../models/gr00t-n1.md)、[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[MolmoAct2](../models/molmoact2.md)、[EgoScale](../models/egoscale.md)、[Pi*0.6](../models/pistar06.md)
- 论文：[DAgger](../papers/2010-dagger.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[HPT](../papers/2024-hpt.md)、[DP3](../papers/2024-dp3.md)、[RT-1](../papers/2022-rt1.md)
- 代码：[ACT / ALOHA](../code/act.md)、[robosuite](../code/robosuite.md)、[OpenVLA](../code/openvla.md)、[Octo](../code/octo.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[Scalable Behavior Cloning with Open Data, Training, and Evaluation](https://arxiv.org/abs/2606.27375)，v1 2026-06-25；[HTML v1](https://arxiv.org/html/2606.27375v1)；§1–§5、Fig. 2–5/9/12–15、Appendix A–H
- 项目页：[abc.bot](https://abc.bot)（134,806 episodes / 195 tasks / 3,553h、ABC-DiT 2B / ABC-VLA 4.3B、400h sim / 20 scenes、>100h 真机评测、r=0.85/0.91、DAgger 24%→85%、27.6 Hz / 57.2 Hz、HEAD `365761d`）
- 代码：[github.com/amazon-far/abc](https://github.com/amazon-far/abc)；数据：[XDOF/ABC-130k](https://huggingface.co/datasets/XDOF/ABC-130k)
- 数据出处：3,553 h / 134,806 episodes / 195 tasks / 7 primitive categories / 1,552h subgoal、1.93B + 85.7M、DiT-xL 0.040 vs S 0.059、Gemma 3 4.3B + 45M、16 checkpoint 相关 r=-0.84/-0.89/-0.04、sim-real r=0.85/0.91、24%→85%、30%/15% 干预率均摘自论文 HTML v1 与项目页。
