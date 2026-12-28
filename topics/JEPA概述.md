---
type: topic
tags: [world-model, self-supervised, overview, representation-learning]
created: 2026-12-25
updated: 2026-12-28
---

# JEPA（联合嵌入预测架构）概述

联合嵌入预测架构（Joint-Embedding Predictive Architecture，JEPA）是一种自监督学习方法和世界模型的构建方式，由 Yann LeCun 在 2022 年提出。核心做法是：把观测编码成特征表示，在表示空间里预测“下一个状态的特征”，而不是生成下一帧画面。

本笔记是方向概述，依据论文摘要、项目主页和媒体报道写成；2026-12-26 根据 V-JEPA 2.1、RoboJEPA、HWM、LeWAM、JEPA Dots 等 2026 年补充材料做了增补。所有数字均为各论文/项目页自报，我没有运行或复现。

## 定义

JEPA 由三部分组成：

- **编码器**：把观测 `o` 映射成一个低维的特征表示 `z`。
- **预测器**：根据当前的特征 `z` 和动作 `a`，预测下一个观测的特征。
- **目标编码器**：提供下一帧的特征，作为预测的目标。

训练的目标是让预测的特征和目标特征接近。

| 做法 | 预测的内容 | 问题 |
|---|---|---|
| 生成式模型 | 下一帧的每个像素 | 要花大量算力还原难以预测的细节，例如树叶的晃动、光影的变化 |
| JEPA | 下一帧的特征表示 | 可能出现表征坍缩，训练不够稳定 |

JEPA 的出发点是：智能体需要知道的是“接下来会发生什么重要的事”，而不是每个像素的样子。例如，看一场足球比赛时，重要的是球的位置和运动方向，不是观众衣服的纹理。

**表征坍缩**是指模型把所有输入都映射成相同的表示，这样预测误差恒为零，但表示失去了区分能力。这是 JEPA 训练中最核心的难题。

JEPA 不是单一模型，而是一类训练目标和架构家族：可以做图像/视频表征（I-JEPA、V-JEPA、LeJEPA），可以做动作条件的世界模型（DINO-WM、LeWM、RoboJEPA、V-JEPA 2-AC），加动作头后可以变成世界动作模型（LeWAM、JEPA Dots），加文本目标可以变成视觉语言模型（VL-JEPA）。2026 年的新工作还把潜空间的“几何”和“物理结构”本身当作研究对象，而不仅仅追求不坍缩。

## 发展脉络

### 提出与表征学习（2022–2025）

- **2022**：LeCun 在论文 *A Path Towards Autonomous Machine Intelligence* 中提出 JEPA，把它作为认知架构中世界模型的核心。
- **I-JEPA**（2023，Meta；arXiv:2301.08243）：在图像上验证，从原始像素训练，在特征空间预测被遮挡区域的目标表示。
- **V-JEPA**（2024，Meta；arXiv:2404.13501）：把方法扩展到视频，用掩码预测学习视频表征。
- **V-JEPA 2**（2025-06，Meta FAIR；arXiv:2506.09985）：在超过 100 万小时互联网视频和 100 万张图像上预训练，十亿参数级；再用不到 62 小时无标注 DROID 机器人视频后训练出 **V-JEPA 2-AC**，在两个实验室的 Franka 机械臂上零样本规划抓取和放置，不需要目标任务示教或奖励。工作本身还展示了视频问答、动作识别和动作预判。
- **LeJEPA**（2025-11，Randall Balestriero 与 Yann LeCun；arXiv:2511.08544）：给出 JEPA 的理论分析，认为各向同性高斯分布是最小化下游预测风险的合适目标分布，并提出 **SIGReg**（Sketched Isotropic Gaussian Regularization）。不需要 stop-gradient、teacher-student 或调度器，只有一个权衡超参数；在 10+ 数据集、60+ 架构上验证，ImageNet-1k 线性评估在 ViT-H/14 上约 79%。
- **VL-JEPA**（2025-12，Meta FAIR 等；arXiv:2512.10942，ICLR 2026）：视觉语言模型不逐 token 自回归生成，而是在嵌入空间预测目标文本的连续表示，再按需用轻量文本解码器读出；1.6B 参数，选择性解码可减少约 2.85 倍解码次数，平均性能超过 CLIP、SigLIP2、Perception Encoder 等（8 个视频分类 + 8 个视频检索数据集）。

### 机器人规划与规模律（2024–2026）

- **DINO-WM**（2024-11，ICML 2025；arXiv:2411.04983）：用冻结的 DINOv2 图像块特征作为表示，在离线轨迹上训练动作条件预测器，规划时用 CEM/MPC 搜索目标特征，在 6 个环境中零样本规划。因为特征是预训练且冻结的，不会坍缩；代价是规划时特征维度高、搜索慢。
- **LeWorldModel（LeWM）**（2026-03，arXiv:2603.19312）：约 1500 万参数，只用两项损失（下一嵌入预测 + SIGReg 高斯正则）就从原始像素稳定端到端训练，是第一个做到这一点的 JEPA 世界模型。论文自报在多种 2D/3D 控制任务上可竞争，规划速度最高约为基于基础模型世界模型的 48 倍；在作者设置中规划约 1 秒，DINO-WM 约 47 秒。潜空间还能探测物理量，并检测物理上不合理的状态。
- **HWM**（分层规划世界模型，2026-04，CoRL 2026；arXiv:2604.03208，Meta FAIR/NYU 等）：在共享潜空间中学习多个时间尺度的世界模型，上层长时预测的潜状态作为下层短时目标的 subgoal；学习动作编码器把动作块压缩成潜在宏动作。零样本层次 MPC 在真机 Franka 上把单层规划 0% 的 pick-and-place 提到 70%，模拟 Push-T 上 DINO-WM 从 17% 提到 61%，迷宫上 PLDM 从 44% 提到 83%，规划计算最多减少约 3 倍。
- **INTACT**（2026-07，ZJU CAD&CG、清华 AIR、InSpatio 等；arXiv:2607.26056）：不把逆向问题留给部署时的在线搜索，而是在训练时从无奖励、带动作的轨迹学习共享的“意图 → 动作”算子；每个示范动作同时配“局部物理转移意图”和“可见的未来目标意图”。直接模式下，四个视觉控制任务端到端训练 1 个 epoch 后平均成功率 **95.61%**，规划端延迟比 CEM 约低 300 倍（PushT 约 4.8 ms vs 约 1.48 s）；可选的局部验证用 384 个候选把成功率提到 96.58%（CEM 基线用 9000 个候选）。仿真训练后不做真机微调，真实按铃任务 40 次成功 24 次（60%）。
- **RoboJEPA**（2026-10，FAIR at Meta、Mila 等；arXiv:2610.10515）：在冻结的 V-JEPA 2.1-G 编码器上训练动作条件预测器，规模从 22M 扩到 **8B**（目前最大的 JEPA 预测器），训练数据跨越 12 种机器人本体。论文报告“想象力误差”（潜空间 rollout 误差）随算力服从二阶幂律，可用于外推更大模型的效果；规划成功率也随算力可预测提升，并能在真实 Franka 上仅凭一张目标图做长时程零样本规划。训练与部署代码、检查点全部开源。

### 针对具体问题的改进（2026 下半年）

2026 年下半年的工作从“如何不坍缩”进一步转向“潜空间是否真的适合规划”和“JEPA 如何直接产生动作”。

| 方向 | 代表工作 | 做法与自报结果 |
|---|---|---|
| 训练稳定性 | **SADL**（2026-11，arXiv:2611.21596） | 指出问题不在正则化器输出端，而在编码器本身：BatchNorm 投影层会去掉不同输入共有的分量，导致输出正则看似正常、编码器内部的差异却已坍缩。SADL 比较投影层“需求”的表征差异和编码器能“供给”的差异，供给不足时才直接约束编码器；不增加参数和架构。在 LeWM/INTACT 的单任务与四任务联合训练、10 个随机种子下，坍缩率从 50% 降到 0%；1 个 epoch 后编码器有效秩为基线的 3.4–6.4 倍，潜预测误差降到 1/20–1/303。 |
| 距离与几何 | **SCALE**（2026-08，arXiv:2608.16287） | 发现“任务相关状态可解码”不等于“潜距离反映任务接近程度”；训练时用特权状态对齐成对潜距离与任务状态距离，不改变架构、不增加规划时间。在 5 个任务、3 类规划器、5 档预算上，所有“任务 × 规划器”平均值都优于 LeWM。 |
| 时间距离 | **TEMPO**（2026-10，arXiv:2610.04988） | 认为目标隔几步时，潜距离衡量的是“像不像目标”而不是“还差几步”；学习冻结潜空间上的小 MLP 映射，使距离表示状态间隔步数，再混入规划代价。不需要奖励、策略或成功标签；TwoRoom 目标在 3 步外时 LeWM 从 36% 提到 99%。 |
| 物理/动力学接地 | **PSG-JEPA**（2026-08，arXiv:2608.06799）、**PhyLatent**（2026-08，arXiv:2608.05720） | PSG-JEPA 在训练时把单个潜变量对齐到机器人本体感知状态、把潜变量对对齐到多步关节角变化，不增加推理成本；PhyLatent 识别三类“非全局坍缩但动力学不可用”的失败（外观变化导致潜空间漂移、物理上不同状态混在一起、不同动作的未来没有分开），在 OGBench-Cube、TwoRooms 等任务上提高规划成功率。 |
| 稀疏表示 | **LpWM**（2026-08，arXiv:2608.22764） | 用 Rectified Generalized Gaussian 正则得到非负稀疏编码，使动作条件线性动力学更容易建模；在 PushT 上、预测器容量中等时，稀疏 LpWM 的规划成功率最高比稠密 LeWM 高 57%，且发现稀疏模式对应离散动力学模式。 |
| 单帧速度盲区 | **TI-JEPA / RateIdent**（2026-10，arXiv:2610.04585） | 指出单帧渲染的观测不含速度信息：在官方 LeWM 检查点上，PushT/Reacher/Cube/TwoRoom 的线性速度探针不高于随机，而位置探针 R² 约 0.95。TI-JEPA 将潜变量拆成姿态码和显式有限差分运动码联合预测，在 stop-at-goal 规划任务上带来显著提升。 |
| 免搜索/分层规划 | **INTACT**（见上）、**HWM**（见上）、**AdaJEPA** 等 | 把动作从“部署时搜索”前移到训练阶段（动作头/意图到动作），或在时间尺度上分层；代价是仍需处理分布外任务和长程组合。 |
| JEPA 世界动作模型 | **LeWAM**（2026-10，两篇同名工作） | ① arXiv:2610.12818（UCSD/ETH/UBC/Brown）：联合训练下一潜状态预测、动作流匹配（flow matching）和 SIGReg，支持直接执行策略和规划；10 个模拟任务平均 93.5% vs LeWM 50.9%，接触丰富任务 28.6%→89.7%，100 步长程任务 10.9%→46.2%，规划快 32.3 倍；在仿真和真机行为克隆上也有竞争力。② arXiv:2610.12407（NVIDIA；v2 2026-11）：无解码器的 JEPA 世界动作模型，用双向 Transformer 同时做前向、反向、逆动力学和策略预测，并把 MPC 搜索从动作空间移到流匹配策略的噪声空间。两篇工作让 JEPA 与 WAM 的边界变得模糊。 |
| 语言条件与 JEPA 原生 VLA | **JEPA Dots / Dots 2**（2026-11/12，arXiv:2611.24062、2612.36972） | JEPA Dots（Z Robotics/智澄 AI、清华、斯坦福）：双潜空间把“与语言无关的动力学表征”和“语言条件任务表征”分开，动作由流匹配策略生成，39.1M 参数在 LIBERO 40 个已训练任务上总体 84.9%（论文注明与 NanoVLA-S 78.7% 的评测协议不同）；指令切换时动力学预测保持不变，LIBERO-Goal 从任务 ID 基线的 67.1% 提到 88.5%。Dots 2 增加跨视角物体/目标查询，在 5 个 LIBERO 场景和 TR2 双臂真机上展示适应与重抓。 |
| 点云/4D 输入与可解释性 | **JEPA4R**（2026-11，arXiv:2611.19771） | 用单个深度相机的点云作为观测，在点云潜空间做“4D 点规划”（3D + 时间）；冻结世界模型后训练策略头。解码器可把想象滚动还原成 4D 点云，200 步内平均点误差小于 1.1 厘米，让潜空间预测可检查；只在数字孪生中训练，零样本部署到真实 RM75-B 机械臂（夹爪和灵巧手）。 |
| 跨领域与产业 | **JEPA-Anything**（2026-09，arXiv:2609.20800）、**Chengling-PWM** | JEPA-Anything 用正交预测分解（OPF）把 JEPA 扩展到视觉、生物、临床、控制、分子动力学、物理场、天气 7 个领域，10 个动力学任务均优于匹配的 JEPA 基线。Chengling-PWM 是智澄 AI 2026-05 开源的机器人原生 JEPA 物理世界模型（0.1 版，MIT）。 |

### 一场争议（2026-12）

2026-12-13，浙江大学博士生孙俊涵在社交平台称“已经彻底解决了 JEPA”，LeCun 回复关注并表示等待结果。截至 12 月中旬，没有公开与这一说法对应的新论文、代码或完整实验说明；媒体分析认为 INTACT 和 SADL 分别解决了动作生成和坍缩两个具体问题，不等于整条路线被解决。

12-23 左右，团队公开了 **INTACT-zero** 的演示：约 1800 万参数，每项任务只用 500–1000 条仿真轨迹训练，不用真机数据，RTX 5060 上推理延迟约 5 毫秒；演示包括双臂转动魔方、竖直插白板笔、排列 JEPA 字母积木、把 AirPods 放进充电盒，以及一段约 6 分 42 秒的连续多任务视频。但据媒体当时核对，GitHub 仓库主要是项目主页、素材和视频，尚没有完整可复现的训练代码、模型权重和系统的成功率/失败次数统计；独立站点 JEPA.fyi 也列出可复现代码与权重、完整机器人评测协议、多模态基准对比、坍缩与可扩展性诊断、第三方独立复现等五项待补证据。因此 INTACT-zero 目前应视为**项目页自报的演示**，而不是已被独立验证的“解决 JEPA”。

## 主要设计选择

### 防止坍缩的方法

| 方法 | 做法 | 代表 |
|---|---|---|
| 使用预训练特征 | 特征固定不变，不会坍缩 | DINO-WM、V-JEPA 2-AC |
| 结构上的不对称 | 编码器和目标编码器更新方式不同，例如其中一个用滑动平均或 stop-gradient | V-JEPA、I-JEPA |
| 分布正则项 | 约束特征的分布，例如接近各向同性高斯分布（SIGReg） | LeJEPA、LeWM、LeWAM |
| 非高斯/稀疏分布 | 用稀疏、非负或重尾分布约束特征 | LpWM |
| 物理与动力学接地 | 用本体感知、关节变化、反事实分支、外观不变性等训练时约束塑造潜空间 | PSG-JEPA、PhyLatent |
| 直接约束编码器 | 检测编码器的供给是否满足投影层需求，不足时直接抑制退化 | SADL |

注意两点：一，**不坍缩不等于潜空间适合规划**。SCALE、TEMPO、PSG-JEPA、PhyLatent、LpWM 等工作都表明，全局非坍缩之后还存在“任务信息可解码但不影响距离”“外观变化导致漂移”“不同动作未来混在一起”等问题。二，**避免坍缩的手段越来越多，但还没有统一标准**；不同论文的坍缩定义、任务和随机种子不同，数字不能直接横比。

### 规划方法

| 方法 | 做法 | 特点 |
|---|---|---|
| 搜索 | 用交叉熵方法（CEM）等生成大量候选动作，在模型里预测结果，选最接近目标的 | 不需要训练策略，但要评估成千上万个候选动作；DINO-WM、V-JEPA 2-AC、LeWM、RoboJEPA 都可用 |
| 分层搜索 | 长时程模型产生 subgoal，短时程模型对 subgoal 规划，配合潜在宏动作 | 缓解长程误差累积和搜索爆炸；HWM 在真机 pick-and-place 上 70% vs 单层 0% |
| 直接输出动作 | 训练动作头/策略，根据观测和目标直接给出动作或动作块 | 运行快，但需要额外训练和动作标注；INTACT、LeWAM、JEPA Dots、JEPA4R 走这条路线 |
| 局部验证/测试时适应 | 生成候选后做少量验证，或在 MPC 闭环里做测试时适应（如 AdaJEPA） | 在速度与成功率之间折中；INTACT 的局部验证用 384 个候选把 95.61% 提到 96.58% |

INTACT 官方称规划延迟比搜索方法降低约 300 倍；LeWAM 自称规划比 CEM 快 32.3 倍；LeWM 自称比基于基础模型的世界模型快最高 48 倍。这些倍数来自各自的设置，不能直接互比。

### 评价动作好坏的距离

搜索时需要判断“预测的结果离目标有多远”。直接用特征空间的距离，在目标离得较远时会失效。SCALE 从**状态距离**角度（潜距离对齐任务相关状态距离）、TEMPO 从**时间距离**角度（两个状态相隔多少步）改进；PSG-JEPA 和 PhyLatent 从**物理/动力学结构**角度约束潜空间；TI-JEPA 则指出单帧观测缺少速度信息，需显式建模运动分量。

### 输入是图像还是点云

大多数 JEPA 世界模型用二维图像，物体的精确位置和外观混在一起。JEPA4R 改用深度相机的点云，直接得到物体的三维位置，并用解码器把预测还原成 4D 点云；V-JEPA 2.1 则通过稠密预测损失和中间层自监督提升图像块特征的稠密空间质量。输入模态的选择会直接影响空间精度、可解释性和数据获取成本。

## 近期进展

以下数字均为各论文/项目页自报，测试条件和任务不同。

| 工作 | 自报结果 |
| --- | --- |
| V-JEPA 2 | 超过 100 万小时视频预训练；V-JEPA 2-AC 用不到 62 小时 DROID 机器人视频后训练，零样本 Franka 抓取放置；视频问答在 80 亿参数 LLM 对齐规模上报告 PerceptionTest 84.0、TempCompass 76.9 |
| V-JEPA 2.1 | 稠密特征 SOTA：NYUv2 深度（线性探针）RMSE 0.307、Ego4D 短期交互预判 7.71 mAP、EPIC-KITCHENS 高层次动作预判 40.8 Recall@5；真实机器人抓取成功率相对 V-JEPA 2-AC 提高 20% |
| LeWM | 约 15M 参数，只用两项损失端到端训练；4 个仿真任务上和 DINO-WM 表现接近；规划约 1 秒，DINO-WM 约 47 秒；潜空间可探测物理量 |
| RoboJEPA | 预测器 22M–8B，最大 8B；12 种机器人本体数据；想象力误差随算力呈二阶幂律；真机 Franka 仅凭目标图做长时程零样本规划，规划成功率随模型规模提升 |
| HWM | 真机 Franka pick-and-place 70% vs 单层规划 0%；DINO-WM Push-T 17%→61%；PLDM 迷宫 44%→83%；规划计算最多减少约 3 倍 |
| TEMPO | TwoRoom 目标距离为三步时，LeWM 从 36% 提高到 99%；11 个模拟环境；MLP 最多增加约 0.3% 的规划算术量 |
| SCALE | 5 个任务 × 3 类规划器 × 5 档预算，“任务-规划器”平均值全部优于 LeWM；只增加训练时正则项，不增加规划开销 |
| INTACT | 4 项视觉控制任务平均无搜索成功率 95.61%（1 个 epoch 端到端训练）；局部验证 96.58%；PushT 规划约 4.8 ms vs CEM 约 1.48 s；仿真训练的模型在真实按铃任务 24/40（60%） |
| SADL | 在特定设置下，10 组随机种子的坍缩比例从 50% 降到 0%；1 个 epoch 后有效秩为基线 3.4–6.4 倍；潜预测误差降到 1/20–1/303 |
| JEPA4R | 预测点云在 200 步内的平均点误差小于 1.1 厘米；OGBench Cube 四个任务优于 2D JEPA；MetaWorld 98.4%、Adroit Relocate 88.0%；只在数字孪生训练，零样本用于真实机械臂（夹爪和灵巧手） |
| JEPA Dots | 39.1M 参数，LIBERO 40 个训练任务总体 84.9%；指令切换时动力学预测不变；LIBERO-Goal 从 67.1%（任务 ID 条件基线）提到 88.5%；Dots 2 增加跨视角物体/目标查询和 TR2 真机演示 |
| LpWM | 稀疏非负表示；在 PushT 上预测器容量中等时，规划成功率最高比稠密 LeWM 高 57% |
| PSG-JEPA / PhyLatent | 训练时物理接地/动力学相关约束提升潜空间可辨识性和闭环规划成功率（OGBench-Cube、TwoRooms、Reacher、PushT 等；PhyLatent v1 报告 OGBench-Cube MPC 从 70.0% 到 78.1%，TwoRooms 从 81% 到 98%） |
| TI-JEPA | 官方 LeWM 检查点的速度探针不高于随机、位置探针 R²≈0.95；加入运动码后在 stop-at-goal 任务上显著提升（如 Pendulum 最终距离降低 55%、CartPole 降低 64%） |
| INTACT-zero | 约 18M 参数；每任务 500–1000 条仿真轨迹；无真机数据；RTX 5060 上约 5 ms；4 项真机演示 + 6 分 42 秒连续多任务视频；完整训练代码/权重和系统成功率尚未公开（截至 2026-12-24 媒体报道） |

第三方测试：InSpatio 团队在 2026-12-14 发布的技术报告测试了 INTACT，常规环境中成功率 80.7%，光照变化时 43.2%，未见过的物体 50%。同一测试中 π0.5 的成绩分别是 92% 和 88.6%。

## 主要问题

- **训练稳定性**。坍缩问题有多种缓解方法，SADL 等指出问题可能藏在编码器内部，而不是输出正则项表面，但还没有一种统一、稳定的方案；不同论文的坍缩定义也不同。
- **特征距离和任务目标的偏差**。不坍缩不等于特征空间适合规划；SCALE、TEMPO、PSG-JEPA、PhyLatent 都说明，“信息在潜空间里”与“信息在规划代价中起足够作用”是两回事。
- **单帧表示的结构性盲区**。TI-JEPA 发现单帧 JEPA 的潜变量很难保留速度信息（位置探针 R²≈0.95，速度探针接近随机）；只预测下一帧特征，未必能满足 stop-at-goal、接触、动态避障等需要速度的任务。
- **真机上的鲁棒性**。光照变化和未见过的物体会让成功率明显下降（InSpatio 的 INTACT 测试）；目前多数论文的真机任务数量、试验次数和设置仍有限。
- **任务复杂度与规模**。成功的案例多是小模型、少量仿真数据、4 项左右的任务；RoboJEPA 证明扩大规模能提升长时程规划，但 8B 计算成本高，且在真机上的任务仍以抓取、抬升、放置为主。还没有在灵巧操作、接触丰富长程任务上全面超过 VLA 的证据。
- **可解释性**。模型的预测结果是特征，不是画面，不容易检查模型“想象”的内容；JEPA4R 用解码器把特征还原成点云、LeWM 解码回图像，但这是事后可视化，不是预测目标本身。
- **评测口径与可复现性**。各工作的任务集、规划器、候选预算、是否用特权状态、是否允许局部验证都不同（例如 INTACT 的 95.61% 与 96.58% 是不同模式）；很多 2026 年结果是预印本自报，INTACT-zero 这类项目页演示缺少完整训练代码、权重和成功率统计，需要等独立复现。

## 和其他方向的关系

| 方向 | 和 JEPA 的关系 |
|---|---|
| [WAM](WAM概述.md) | 两者都是世界模型。WAM 联合预测未来的视觉表示和动作，起点多是视频生成模型；JEPA 在表示空间预测未来，通常不生成像素。2026 年的 LeWAM、JEPA Dots 把 JEPA 世界模型和动作头联合训练，成为 JEPA 式世界动作模型，边界开始变模糊；选型见 [世界模型与 WAM 的关系](世界模型与WAM的关系.md) |
| [VLA](VLA概述.md) | JEPA 可以作为 VLA 的视觉编码器预训练方法，也可以单独作为规划用的世界模型；VL-JEPA 把 JEPA 用到视觉语言；JEPA Dots 这类 JEPA 原生策略直接与 VLA 比较 |
| [RUA](RUA概述.md) | 目前没有直接关系：RUA 研究通用大模型通过工具接口控制机器人，JEPA 研究预测表征与规划。若未来 RUA 调用 JEPA 世界模型来预测动作后果，才产生交集 |

## 延伸阅读

- LeCun 的讲座：[How Could Machines Reach Human-Level Intelligence?](https://www.youtube.com/live/pjqKHOeykpK)（IIT Madras，2024-10-22）；[World Models: Enabling the Next AI Revolution](https://www.youtube.com/watch?v=LYZCbAyssgw)（NTU，2026-11）
- V-JEPA 2 博客与代码：[ai.meta.com/blog/v-jepa-2-world-model-benchmarks](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks)、[github.com/facebookresearch/vjepa2](https://github.com/facebookresearch/vjepa2)
- V-JEPA 2.1 论文：[arXiv:2603.14482](https://arxiv.org/abs/2603.14482)
- RoboJEPA 项目页：[robojepa.github.io](https://robojepa.github.io)；代码：[github.com/facebookresearch/robo_jepa](https://github.com/facebookresearch/robo_jepa)
- LeWAM 项目页：[le-wam.github.io](https://le-wam.github.io/)
- HWM 项目页：[kevinghst.github.io/HWM](https://kevinghst.github.io/HWM/)
- LeWorldModel 项目页：[le-wm.github.io](https://le-wm.github.io/)
- JEPA4R 项目页：[aigeeksgroup.github.io/JEPA4R](https://aigeeksgroup.github.io/JEPA4R)；代码：[github.com/AIGeeksGroup/JEPA4R](https://github.com/AIGeeksGroup/JEPA4R)
- JEPA Dots 论文：[arXiv:2611.24062](https://arxiv.org/abs/2611.24062)、Dots 2：[arXiv:2612.36972](https://arxiv.org/abs/2612.36972)
- INTACT 代码：[github.com/zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA)；SADL：[arXiv:2611.21596](https://arxiv.org/abs/2611.21596)
- 综述报道：[孙俊涵真搞成了 JEPA？18M 参数 0 真机数据 INTACT-zero 亮出实验结果](http://news.qq.com/rain/a/20261224A000RD00)（2026-12-24）
- 分析：[不生成像素，只预测世界：JEPA 想把物理理解塞进端侧设备](http://m.toutiao.com/group/7719344531807683107/)（2026-12）
- Science 报道：[As better chatbots get harder to build, AI turns to simulated worlds](https://www.science.org/content/article/better-chatbots-get-harder-build-ai-turns-simulated-worlds)，2026-06-25

## 待写的单篇笔记

- [ ] V-JEPA 2 / V-JEPA 2.1
- [ ] LeJEPA / LeWorldModel / LpWM
- [ ] DINO-WM
- [ ] INTACT / SADL / INTACT-zero
- [ ] RoboJEPA / HWM
- [ ] LeWAM（两篇同名工作）/ JEPA Dots
- [ ] JEPA4R

## 来源

- IIT Madras 新闻稿：[Meta Chief AI Scientist Dr. Yann LeCun delivers IIT Madras' Subra Suresh Distinguished Lecture](https://www.iitm.ac.in/happenings/press-releases-and-coverages/meta-chief-ai-scientist-dr-yann-lecun-delivers-iit-madras)，2024-10-22
- 论文：[I-JEPA](https://arxiv.org/abs/2301.08243)（2023）；[V-JEPA](https://arxiv.org/abs/2404.13501)（2024）；[V-JEPA 2](https://arxiv.org/abs/2506.09985)（2025-06）；[V-JEPA 2.1](https://arxiv.org/abs/2603.14482)（2026-03）；[VL-JEPA](https://arxiv.org/abs/2512.10942)（2025-12，ICLR 2026）；[LeJEPA](https://arxiv.org/abs/2511.08544)（2025-11）
- 规划与机器人：[DINO-WM](https://arxiv.org/abs/2411.04983)（2024-11，ICML 2025）；[LeWorldModel](https://arxiv.org/abs/2603.19312)（2026-03）；[HWM](https://arxiv.org/abs/2604.03208)（2026-04，CoRL 2026）；[RoboJEPA](https://arxiv.org/abs/2610.10515)（2026-10）；[INTACT](https://arxiv.org/abs/2607.26056)（2026-07，v2 2026-12）；[SADL](https://arxiv.org/abs/2611.21596)（2026-11）
- 2026 下半年的改进：[SCALE](https://arxiv.org/abs/2608.16287)（2026-08）；[TEMPO](https://arxiv.org/abs/2610.04988)（2026-10）；[PSG-JEPA](https://arxiv.org/abs/2608.06799)（2026-08）；[PhyLatent](https://arxiv.org/abs/2608.05720)（2026-08）；[LpWM](https://arxiv.org/abs/2608.22764)（2026-08）；[TI-JEPA](https://arxiv.org/abs/2610.04585)（2026-10）；[JEPA4R](https://arxiv.org/abs/2611.19771)（2026-11）
- 世界动作模型与语言条件：[LeWAM (UCSD)](https://arxiv.org/abs/2610.12818)、[LeWAM (NVIDIA)](https://arxiv.org/abs/2610.12407)（均 2026-10）；[JEPA Dots](https://arxiv.org/abs/2611.24062)（2026-11）；[JEPA Dots 2](https://arxiv.org/abs/2612.36972)（2026-12）；[JEPA-Anything](https://arxiv.org/abs/2609.20800)（2026-09）
- 争议与报道：[腾讯新闻：孙俊涵真搞成了 JEPA？](http://news.qq.com/rain/a/20261224A000RD00)，2026-12-24；[InfoQ：浙大“JEPA 博士”交作业，仅演示视频，五项关键证据未补齐](https://eu.36kr.com/en/p/4125730722976521)，2026-12-24；[观察者网：浙大博士生称“彻底解决 JEPA”](https://m.guancha.cn/CaiJing/2026_12_16_912673.shtml)，2026-12-16；[智东西：智澄 AI 联合清华、斯坦福发布 JEPA Dots](https://news.qcc.com/postnews/ffe36cc9669e5de6749c133169c1f138.html)，2026-12-07
- LeWorldModel 项目页：[LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels](https://le-wm.github.io/)
- Science，2026-06-25
