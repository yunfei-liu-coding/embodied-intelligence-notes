---
type: paper
title: "SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model"
venue: "CoRL 2026 (Oral)"
year: 2026
url: "https://arxiv.org/abs/2610.28480"
tags: [locomotion, humanoid, world-model, model-based-rl, differentiable-world-model, bptt, motion-tracking, mujoco, unitree-g1]
created: 2026-12-25
updated: 2026-12-28
---

# SuperMimic：用「一个可微世界模型」把全身动作跟踪的训练算力降到 1/1000

SuperMimic 是 UC Berkeley 的工作：Qiayuan Liao、Yiyang Shao*、Junfeng Long*、Kevin Zakka、Roberto Horowitz、Pieter Abbeel、Koushil Sreenath（* 共同一作，† 共同指导），论文标题 *SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model*，2026-10-20 放到 arXiv（2610.28480，v3 2026-11-19），被 **CoRL 2026 接收为 Oral**。

它针对「人体动作跟踪（humanoid motion tracking）」这条用 RL 训练全身控制器的路线：现有 SOTA（如 NVIDIA 的 [SONIC](../models/sonic.md)）需要**128 张 L40 训 7 天（约 21,000 GPU 小时）**，或者用 per-motion 专家 + 蒸馏。SuperMimic 换了一条路——**从 MuJoCo Warp 的 logged transitions 学一个可微的、显式的世界模型（MLP dynamics），策略在这个模型里用 BPTT 做 analytic gradient 更新**。结果：**1 张 H100、3 小时**就超过 SONIC 的 normalized return；9.8 小时（2 张 H100）后在 129,514 个 benchmark motions 上**零失败**；并且策略零样本迁移到真实 **Unitree G1**。

- 论文：[SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model](https://arxiv.org/abs/2610.28480)（v1 2026-10-20，v3 2026-11-19）
- 项目页：[supermimic.github.io](https://supermimic.github.io/)（有网页 demo 可直接在浏览器里跑策略）
- 代码：[HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic)（2026-12-25 查 `HEAD` 为 `d654454`）

本笔记依据论文 PDF v3 和项目页写成，我没有运行代码或复现实验。

## 解决什么问题

「跟踪大规模人类动作数据」成了通用、富有表现力的人形全身控制主流路线，但**scale 到很多动作非常贵**：

1. **Model-free 强化学习（PPO）**：为每个动作训 specialist，再蒸馏合并（会损失质量/能力）；或者直接用一个策略硬训（brute-force）——需要 cluster 级算力（SONIC：128 L40 × 7 天 ≈ 21k GPU-h）；
2. **样本效率低**：PPO 每个 policy update 都要在模拟器里 rollout 大量 step；
3. **难以测量 scaling law**：数据量从 1 到 264 小时，算力都要跟着涨，研究成本高。

SuperMimic 的洞察：**人形动力学是共享的**（所有动作共用同一套 body dynamics），可以用一个**可微世界模型**摊销所有动作的学习，从而把「环境交互/rollout」搬到模型内部的 fast imagination 里，并且用一阶梯度（BPTT）替代无梯度/策略梯度估计。

## 方法

### 训练循环（三个交替阶段）

1. **收集数据**：当前 policy 在 MuJoCo Warp（GPU 版 MuJoCo）里 rollout，把 transitions 放进 replay buffer；
2. **拟合世界模型**：在世界模型上用 `k=8` 步的自回归 replay window 拟合，起点是 logged state，rollout 用 logged action；
3. **更新策略**：从 replay buffer 采状态，在当前 policy 的短 imagined rollout（horizon `H`，默认 32 步）上，**BPTT 通过冻结的世界模型**反传 analytic policy gradient（每个 rollout 的初始状态来自 replay，`o` 加传感器噪声）；critic 预测 horizon 之外的 bootstrap value。

**注意**：SuperMimic **从不微分模拟器**。它拟合的是从标准刚体模拟器（MuJoCo Warp）logged transitions 得到的**可微世界模型**，因此兼容非光滑接触、黑盒模拟器。

### 世界模型的结构（附录 C，Table A.4）

- **Dynamics `f_ω`**：MLP `(2048, 2048, 2048)`，输入 `(ŝ_t, a_t, ξ)` 输出 `ŝ_{t+1}`（`ξ` 是 sim context / 场景特征）；
- **Reward `r_ω`** 和 **observation `g_ω(ŝ_t, ξ)`**、**termination `d_ω`**（可以是解析计算或学习头）；
- 训练目标（Eq. 1）：`L_WM = E[Σ_{j=1..k} (||ŝ_j − s_j||² + (r̂_j − r_j)² + ||ō_j − o_j||² + BCE(d̂_j, d_j))]`，k=8；
- **Policy**：goal-conditioned，`z` 32 维（tanh 有界）的 latent，motion encoder 编 K=10 未来 reference frames → `z`，与最近 10 帧 observation 拼接后经 shared decoder 输出 action；velocity interface 用单独 encoder；
- **Critic**：每个 interface 一个小型 MLP `(256, 128)`；
- **奖励**：motion-tracking reward 用 **BeyondMimic** 的 dense tracking reward；
- 训练用 MuJoCo Warp，所有成本在 NVIDIA H100（80GB SXM5, Lambda on-demand）上测。

### 想象 rollout 的收益（为什么快）

- **世界模型 rollout 比 MuJoCo Warp 快 >10×**（在实践用的 batch size：2k–16k 并行环境，实测 11×–26×；64k 时最高 62×）；
- **一阶梯度减少想象步数**：在 LAFAN1 walk/run/sprint 上，SuperMimic 用 actor-critic 更新达到 PPO on world-model rollout（PPO-WM）的最佳 return，所需 imagined steps **少约 64×**（Fig. 5b）；
- **Critic 让 horizon 更短**：无 critic 时 `H ≤ 16` 训练会失败；有 critic 时 `H=16` 匹配无 critic 的 `H=32`，`H=32` 最快到达 0.82 return；`H=64→128` 到达时间近 3 倍且最终 return 更低；`H=128` 是 H100 上能放下的最长 horizon；
- 所有成本口径「3 小时」包括完整训练循环（采集 + 拟合模型 + 更新策略），不含 checkpoint 评测。

## 实验结果

### 1）算力效率 vs SONIC（§4.1）

| 方法 | 训练方式 | 硬件 | 训练时间 | GPU-h | 动作数据 | Normalized return | 129,514 动作中失败数 |
|---|---|---|---|---:|---:|---|---:|
| SONIC（released checkpoint） | model-free PPO in simulator | 128× NVIDIA L40 | 168 h（7 天） | ~21,000 | 611 h 全量 | 0.90 | 179 |
| **SuperMimic** | BPTT through learned world model | 1× H100 | **3 h** | **3** | 264.56 h（BONES-SEED 公开子集） | **>0.90** | 25 |
| **SuperMimic** | 同上 | 2× H100 | **9.8 h** | 19.6 | 同上 | — | **0** |

- 3 小时 1 张 H100 就超过 SONIC released checkpoint 的 normalized return（0.90）；论文说从这之后每个 checkpoint 在 return 和失败动作数上都至少领先「SONIC 与 SuperMimic 最佳结果之间差距的一半」；
- 9.8 小时 2 张 GPU 后：**129,514 个 benchmark motions 零失败**；
- 失败动作分组（项目页 Table）：Side rolls 22（SONIC 22/失败 → SuperMimic 1GPU 2 → 2GPU 0）；Flips 360/180/90 共 44（SONIC 44 → 1 → 0）；Crossed legs 10（9 → 0 → 0）；Lying/resting/standing up 99（28 → 8 → 0）；Broad jumps 24（15 → 0 → 0）；Dance routine 8（8 → 0 → 0）；其余 129,307（53 → 14 → 0）；
- **公平性说明**（项目页 FAQ）：SONIC 用 128 L40，SuperMimic 用 1 H100；SuperMimic 数据是 SONIC 611h 的公开子集 BONES-SEED 264.56h（少 2.3×）；H100 vs L40 峰值 fp32 0.74×、tensor core 5.5×——数据少 2.3× + 峰值算力最多 5.5× 解释不了 1000× 的 GPU-h 差距；
- 口径：GPU-h 约 7200× 差距（3 vs 21,000），wall-clock 约 56×，论文保守写「>1000× GPU-hours」「>50× wall-clock」。

### 2）Scaling：世界模型误差稳定、算力增长慢（§4.2）

- 从 **1 到 264 小时**动作数据（264× 数据增长），世界模型的预测误差**保持稳定（0.007–0.011）**；
- 达到目标 return 所需的 GPU-hours **增长很慢**——论文据此说「现在可以在 1 张 GPU/次实验的预算下测量 motion-tracking 的 scaling law」；
- 这直接回应了「world model 会不会数据多了学不准」的担忧：共享动力学 + MLP 拟合，预测误差没有随数据规模恶化。

### 3）真机：零样本迁移到 Unitree G1（§4.4）

- 同一个 policy（无 per-motion 调参）部署到真实 **Unitree G1**，完成多种动作包括 **acrobatic（如翻跟头/侧滚翻转等）** 与日常动作；
- 项目页有真机视频（Real Unitree G1）；论文强调 sim-to-real 用带噪本体感知 + goal input（部署 actor），world model 只用于训练（条件 sim context）。

### 4）下游接口：速度指令（§4.5）

- 同一个学到的世界模型直接训练一个 **velocity encoder**（输入归一化速度指令 `(vx, vy, ωz)` + 最近 10 帧 observation 特征 → latent z）；
- 用 RL（自己的速度跟踪 reward）训练的 velocity encoder，比 distillation baseline 更准确地跟踪速度指令；
- 论文把它作为「同一世界模型可支持多下游接口」的初步研究；也指出 concurrent 训练与顺序训练等价（共享 decoder 不接收 velocity reward），留作 future work。

## 局限（论文 §6 自述 + 补充）

- **多接口训练还不成熟**：velocity encoder 与 motion tracker 联合训练时，velocity reward 只更新 velocity encoder、不更新 shared decoder；是否/何时联合训有帮助还需研究；
- **依赖 MuJoCo 刚体物理**：世界模型从 MuJoCo Warp 的 logged transitions 学；如果换模拟器/真实动力学，模型需重训/适应；它不做 real-robot online learning；
- **世界模型只用于训练**：部署时不用世界模型做规划/预测，策略是反应式的；与 [Dreamer](../papers/2020-dreamer.md)/[DayDreamer](../papers/2022-daydreamer.md) 的「在线世界模型」不同；
- **动作库是参考动作跟踪**：motion tracking 是跟随给定 reference；不是语言指令/自主任务；没有 reward 设计之外的泛化任务；
- **真机实验规模有限**：论文的真机是定性的 diverse/acrobatic motions 展示，没有报告大规模真机成功率/量化统计；
- **对比基线口径**：SONIC baseline 只是 released checkpoint（不是重新训练/最佳 SONIC 变体）；不同硬件 L40 vs H100；数据 264.56h vs 611h——**不能直接说「SuperMimic 全面优于 SONIC」**，而是在「训练算力效率」上的强对比；
- **MLP 世界模型**：用 MLP 拟合人形动力学，长期预测稳定性靠 k=8 自回归训练和 critic；复杂接触/地形/多物体场景未验证；
- **无外部感知/视觉**：状态来自 simulator/本体感知，不是从相机像素学；不能直接用于开放世界视觉操作；
- **缺少失败动作的定量原因分析**：25 个失败动作具体类型/原因未在正文展开（项目页分组给了部分）。

## 我的分析

- **SuperMimic 是「Dyna + 可微世界模型」在人形控制上的现代胜利**：回到 [Dyna](../papers/1991-dyna.md) 的经典思想——用学到的模型做规划/想象，减少真实交互；但它不是 Dyna-Q 的 1 步表格备份，而是 MLP 的 8 步自回归世界模型 + 32 步 BPTT + critic bootstrap，接近「Dreamer + analytic gradient」的混合体。它证明了：**对于人形全身控制，显式可微 world model + BPTT 在算力效率上能碾压 model-free PPO 三个数量级**。
- **和 SONIC / [DeepMimic](2018-deepmimic.md) 的关系**：DeepMimic（2018）用 model-free PPO/GAIL 学单动作模仿；SONIC（2025）把 model-free PPO + motion 数据 + 大算力扩展到通用人形跟踪；SuperMimic 用 model-based 路线把「scale 数据」的代价降下来。三者构成「单动作 model-free → 通用大算力 model-free → 通用可微世界模型」的演进线。SONIC 数据 611h vs 264h 的差异也需要公正看待，但 1000× GPU-h 差距不是数据量能解释的。
- **为什么快？三个乘数叠加**：
  1. world model rollout 比 MuJoCo Warp 快 >10×（GPU 并行、无需 5ms substeps）；
  2. BPTT analytic gradient 比 PPO 的 imagined steps 少 ~64×；
  3. critic bootstrap 让 horizon 从 32 缩到 16 仍有效；
  加上「所有动作共享一个 dynamics model」的摊销，乘起来就是 1000× 的差距——这是**模型共享 + 可微 + 梯度下降**三重奏，而非单一 trick。
- **「预测误差 0.007–0.011 不随数据 scale 变差」很关键**：说明 MLP 世界模型容量足够、共享动力学可拟合；这回应了「world model 误差会累积」的常见质疑——至少在刚体人形 + 短 horizon BPTT 下成立。更困难的接触（手、软体）是否仍成立未知。
- **和 WAM/具身大模型的关系**：SuperMimic 属于 locomotion world model，不是 VLA/WAM（无视觉、无语言、无操作）。但它的方法论对 WAM 有启发：**可微显式世界模型 + BPTT 比端到端 model-free 更 sample/compute efficient**（至少在低维状态控制中）。而 [Mundo](../models/mundo.md) 这类显式物理世界模型，如果做成可微/可训练，或许也能走类似路线；[DreamDojo](../models/dreamdojo.md)/[UWM](../models/uwm.md) 等像素空间 WAM 仍在像素/视频层面，计算贵得多。
- **对「compute 作为瓶颈」的论点**：论文标题/摘要直接说「removes compute as the bottleneck to scaling humanoid whole-body control」，并说 now affordable to measure scaling laws at 1 GPU/run。这和 [Data Scaling Laws](2024-data-scaling-laws.md) 的问题意识一样：低算力下做 scaling law 研究。若 1 GPU 就能跑一次实验，人形控制的 scaling law（数据量 vs 性能曲线）会像 CV/NLP 一样变得可测——这是一个很有价值的生态级变化。

## 相关笔记

- 模型/论文：[SONIC](../models/sonic.md)、[DeepMimic](2018-deepmimic.md)、[Dyna](1991-dyna.md)、[Dreamer](2020-dreamer.md)、[DayDreamer](2022-daydreamer.md)、[DreamerV3](2023-dreamerv3.md)、[PlaNet](2019-planet.md)、[SimPLe](2019-simple.md)
- 世界模型：[Mundo](../models/mundo.md)、[UWM](../models/uwm.md)、[Kairos](../models/kairos.md)
- 数据/方法：[Data Scaling Laws](2024-data-scaling-laws.md)
- 相关代码：[unitree-rl-gym](../code/unitree-rl-gym.md)、[unitree-rl-lab](../code/unitree-rl-lab.md)、[mujoco](../code/mujoco.md)
- 专题：[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model](https://arxiv.org/abs/2610.28480)，v1 2026-10-20，v3 2026-11-19；CoRL 2026 (Oral)；PDF v3 的 Table 1、Eq.1/2、§3–§4、§6、附录 C
- 项目页：[supermimic.github.io](https://supermimic.github.io/)（3h/1 GPU、9.8h/2 GPU、失败分组表、与 SONIC 的公平性 FAQ、网页 demo、真机视频）
- 代码：[HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic)（`HEAD` `d654454`，2026-12-25 查询）
- 数据出处：3h vs 168h / 21k GPU-h、129,514 motions、179 vs 25 vs 0、264.56h BONES-SEED、0.007–0.011 误差、>10×（11–62×）、~64× imagined steps、H=16/32/128、MLP 结构等均摘自论文 PDF v3 / 项目页。
