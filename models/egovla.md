---
type: model
title: "EgoVLA: Learning Vision-Language-Action Models from Egocentric Human Videos"
venue: "arXiv 2507.12440"
year: 2025
url: "https://arxiv.org/abs/2507.12440"
tags: [vla, hap, human-video, egocentric, dexterous-manipulation, humanoid, mano, retargeting, simulation-benchmark, ucsd]
created: 2026-12-25
updated: 2026-12-28
---

# EgoVLA：用第一人称人类视频预训练 VLA，再重定向到人形机器人双手

EgoVLA 是 **UC San Diego、UIUC、MIT、NVIDIA** 的合作工作：Ruihan Yang*、Qinxi Yu*、Yecheng Wu、Rui Yan、Borui Li、An-Chieh Cheng、Xueyan Zou、Yunhao Fang、Xuxin Cheng、Ri-Zhao Qiu、Hongxu Yin、Sifei Liu、Song Han、Yao Lu、Xiaolong Wang（Ruihan Yang 与 Qinxi Yu 共同一作），论文标题 *EgoVLA: Learning Vision-Language-Action Models from Egocentric Human Videos*，2025-07-16 放上 arXiv（2507.12440；v2 07-17、v3 07-18）。

核心思路：在一个 **VLA（NVILA-2B + action head）** 上，用约 **50 万** 图像-动作对的第一人称人类操作数据（HOI4D / HOT3D / HoloAssist / TACO）预训练，学习预测**未来人类手腕位姿 + MANO 手部关节**；部署时通过 **IK + retargeting** 把人类动作映射到机器人动作，再用少量机器人演示 fine-tune（没有机器人数据则 zero-shot 成功率为 0%）。同时提出 **Isaac Humanoid Manipulation Benchmark**：Unitree H1 + 两只 Inspire 灵巧手、12 个双手任务（7 短程 + 5 长程）、每任务 100 条遥操作演示，在仿真中验证人类预训练的价值。

- 论文：[EgoVLA: Learning Vision-Language-Action Models from Egocentric Human Videos](https://arxiv.org/abs/2507.12440)（[HTML v1](https://arxiv.org/html/2507.12440v1)）
- 项目页：[rchalyang.github.io/EgoVLA](https://rchalyang.github.io/EgoVLA/)
- 代码：[github.com/RchalYang/EgoVLA_Release](https://github.com/RchalYang/EgoVLA_Release)（2026-12-25 查 `git ls-remote HEAD` = `09645b9`）

本笔记依据论文 HTML v1 和项目页写成，我没有运行代码或复现实验。

## 解决什么问题

1. **机器人数据受硬件限制**：遥操作采集受机器人数量/场景限制，规模远小于人类视频；
2. **人类视频的价值不只是 scale，更是场景和任务的丰富度**：人类日常操作覆盖机器人遥操作采不到的场景/任务；
3. **如何把「预测人类手腕 + 手」的 VLA 变成机器人策略**：动作空间不同（人类是手腕位姿 + MANO 手，机器人是 H1 关节/末端 + Inspire 手）、外观/感知/运动学不同；
4. **缺少可复现的人形双手操作评测**：真机评测昂贵危险，需要一个类似 LIBERO/SIMPLER 的仿真 benchmark。

## 方法

### 人类数据：Ego-Centric Human Manipulation Dataset（约 50 万图像-动作对）

四个来源混合（比例见论文 Fig. 3）：

| 来源 | 内容 | 说明 |
|---|---|---|
| **HOI4D** | 4,000 段视频，单手操作（pick-place、reorient、铰接物体交互） | — |
| **HOT3D** | 833 分钟视频、33 个刚体物体 | 精确 3D 手部 + 相机位姿标注 |
| **HoloAssist** | 166 小时复杂任务（换电池、组装家具、机器设置） | 手部位姿标注较噪，为防过表示**均匀采样 1/10** |
| **TACO** | 2,317 条动作序列、151 个 tool-action-object 三元组 | 工具使用 |

- 包含 RGB 观测、wrist pose、hand pose、camera pose；
- **数据处理**：第一人称视频相机持续运动，因此用 **world-frame 相机位姿**把未来手腕位置投影回当前相机坐标系，保证监督一致；RGB 按 **3 FPS** 采样（兼顾算力与时间连续性）；
- 总计约 **500,000 个 image-action pairs**。

### EgoVLA 模型

- **Backbone**：**NVILA-2B**（紧凑、视觉语言理解强、易 fine-tune）；
- **输入**：
  - 视觉历史：**6 帧 RGB**（当前 + 前 5 帧，间隔 0.2s，覆盖 1 秒历史），384×384；
  - 语言指令：描述**当前要执行的技能**（不做高层规划，确保语言→动作的清晰映射）；
  - action query tokens；
  - **人类本体感知**：手腕平移/旋转 + 手部 pose 参数，经 MLP 后送入 action head；
- **输出 / 统一动作空间**：
  - 手腕位姿：相机系 3D 平移 + **rot6D** 旋转；
  - 手部关节：**MANO 手模型前 15 个 PCA 分量**（手部关节参数化）；
- **损失**：`L = λ_trans·L_wrist_trans + λ_rot·L_wrist_rot + λ_joint·L_joint`，均为 L2 回归；
- 训练用 32 张 A100。

### 人类动作 → 机器人动作（统一动作空间 + retargeting）

- **MANO 参数作为人-机共享动作空间**：训练机器人手部时，优化 MANO 参数使**指尖位置与机器人手（Inspire）指尖位置一致**；
- 部署时用一个**小 MLP** 把预测的指尖位置映射为机器人手的关节指令；
- 手腕动作则通过 IK / retargeting 转换为机器人末端执行；再用**少量机器人遥操作演示 fine-tune** 得到 EgoVLA 策略。

### 评测：Isaac Humanoid Manipulation Benchmark

- 基于 **NVIDIA Isaac Lab / IsaacSim**；**Unitree H1 人形 + 两只 Inspire 灵巧手**；
- **12 个双手任务**（项目页称 Ego Humanoid Manipulation Benchmark）：
  - **短程（7）**：Push-Box、Flip-Mug、Pour-Balls、Close-Drawer、Open-Drawer、Open-Laptop、Stack-Can；
  - **长程（5）**：Sort-Cans、Insert-Cans、Unload-Cans、Insert-And-Unload-Cans、Stack-Can-Into-Drawer；
- 每任务 **100 条**成功演示（用 **OpenTelevision + Meta Quest 3** 采集），episode 长度 100–500 帧；
- 环境：5 种房间纹理 × 5 种桌面纹理 = 25 种视觉背景组合；演示用 Room 1/2/3 + Table 1；**Unseen = 22 种没见过的背景**；
- 评测：Seen 每任务 **27 rollouts**（3 背景×9）；Unseen 每任务 **66 rollouts**（22 背景×3）；物体初始位置在训练未见区域随机（最多 20cm×20cm 范围）；
- 指标：**SR（Success Rate）** 与 **PSR（Progress Rate，已完成子任务占比）**。

## 实验结果

### 1）人类动作建模（§5.1）

- 在 Human Ego-Centric Manipulation Dataset 上训练后，未来手腕平移预测平均误差约 **8 cm**；投影到 2D 图像平面的归一化误差约 **0.13**，与 HOI-forecast 等 SOTA 相当；
- **指令跟随**：在 HOI4D 评测样本上改语言指令（视觉不变），如把 "Put it in the drawer" 改成 "Take it out of the drawer"、把 "Put something in it" 改成 "Open and close the door"，预测的手腕轨迹相应改变（进抽屉 / 出抽屉；放入柜子 / 操作柜门）——说明模型学到了语义意图。

### 2）机器人评测（Tables 1 & 2）

Baseline：**EgoVLA-NoPretrain**（同一个预训练 VLM 但不用人类视频预训练，只在机器人演示上 fine-tune）和 **ACT**（每任务一个专家模型，官方推荐配置）。

**短程任务（平均，SR / PSR）**

| 方法 | Seen SR | Seen PSR | Unseen SR | Unseen PSR |
|---|---:|---:|---:|---:|
| ACT（每任务专家） | 24.87 | 59.79 | 24.89 | 54.22 |
| EgoVLA-NoPretrain | 64.55 | 71.87 | 51.28 | 62.63 |
| EgoVLA (50% 机器人演示) | 48.15 | 61.73 | — | — |
| **EgoVLA** | **77.78** | **84.92** | **69.11** | **76.26** |

**长程任务（平均，SR / PSR）**

| 方法 | Seen SR | Seen PSR | Unseen SR | Unseen PSR |
|---|---:|---:|---:|---:|
| ACT（每任务专家） | 2.22 | 26.47 | 0.61 | 23.51 |
| EgoVLA-NoPretrain | 26.67 | 54.93 | 11.21 | 36.20 |
| EgoVLA (50% 机器人演示) | 7.41 | 39.70 | — | — |
| **EgoVLA** | **45.93** | **80.78** | **28.79** | **69.11** |

关键观察（论文 §5.2）：

- **Zero-shot 部署 = 0% 全任务**：“zero-shot deployment on humanoid robots without fine-tuning on robot data results in 0% success across all tasks”——外观、感知、运动学差异导致必须 post-train；
- **EgoVLA 在 Seen 短程/长程都大幅超过 EgoVLA-NoPretrain**：短程 77.78 vs 64.55 SR；长程 45.93 vs 26.67；长程上大约 **+20% 绝对 SR**；
- **细粒度/长程任务收益最大**：Stack-Cans、Sort-Cans、Insert-And-Unload-Cans、Flip-Mugs 等；
- **Unseen 背景泛化**：短程 69.11 vs 51.28（NoPretrain）、长程 28.79 vs 11.21；长程 Unseen 的 PSR 仍较高（69.11 vs Seen 80.78），说明失败主要发生在最后阶段而不是早期子目标；
- **ACT 专家模型在长程任务几乎完全失败**（Seen SR 2.22%），因为单个专家要同时从零学低层操作 + 长程多阶段规划，而 VLA 通用模型可复用共享低层技能；
- **机器人数据量消融**：EgoVLA (50%) 只用一半机器人演示时，短程 48.15、长程 7.41（从 45.93 掉到 7.41）——说明人类预训练虽然显著提升效率和泛化，但**仍不能替代机器人数据 post-training**；
- **数据混合消融（Fig. 7/8）**：在 Unseen 背景短程任务上，预训练用的人类数据源组合越多样，泛化性能持续越好；
- **空间分布（Fig. 8）**：在 Unseen 背景下，物体生成在任意位置（20cm×20cm 范围）都有较高成功率，靠近双臂高效操作区域更高。

## 局限

- **需要带手/腕位姿标注的人类数据**：HOI4D/HOT3D/HoloAssist/TACO 都有 pose 标注；普通无标注第一人称视频不能直接用；
- **不能 zero-shot**：必须在目标机器人上 fine-tune 少量机器人数据；论文明确列在 Limitation 与未来工作；
- **只在仿真里评测**：没有真机实验，虽然用了 Isaac Lab 物理仿真和从 Quest 3 遥操作采的演示；
- **任务和平台有限**：12 个桌面双手操作任务、单一 Unitree H1 + Inspire 手配置；物体 ±20cm 随机化、25 种背景；
- **动作空间只到手腕 + 指尖**：MANO 15 维 PCA + 指尖位置 MLP 映射到关节，精度受限于 retargeting；没有触觉/力反馈；
- **模型 2B 较小**：NVILA-2B；无大规模 scaling 研究（对比 [EgoScale](egoscale.md) 的 20,854 小时）；
- **仿真到真机的 sim-to-real gap 未验证**：论文说 benchmark 不做直接 sim-to-real 迁移；
- **长程任务 Seen Unseen 差距明显**：28.79% vs 45.93% SR，Unseen 下仍有一半以上任务失败；
- **无 RL/世界模型**：只是 SFT 式 VLA 预训练 + fine-tune。

## 我的分析

- **EgoVLA 是 HAP 方向上「显式人类动作空间 + 统一 MANO」路线的代表**：它和 [EgoScale](egoscale.md) 都选择「人类视频要带动作标注」：
  - 相同点：都用相对 wrist 动作 + 手部参数作为统一动作空间；预训练后都要在机器人数据上 fine-tune；都证明人类预训练提升下游性能；
  - 不同点：EgoScale 用 20,854 小时 + 22-DoF 手指关节 retarget（绝对 scale、scaling law），EgoVLA 用 ~50 万对（约几十小时量级拆成 3 FPS 样本）+ **MANO 15 维 PCA + 指尖位置映射**，更强调「统一动作空间」与**仿真人形双手 benchmark**；EgoScale 是真机 Galaxea R1Pro + G1 三指手，EgoVLA 是 Isaac Lab H1 + Inspire；
  - EgoVLA 的 zero-shot=0 与 50% 机器人数据掉到 7.41% 说明：**人类预训练是强先验但不能替代机器人数据**——与 EgoScale 摘要「Rather than replacing robot data…」一致。
- **和 PI 的 [Emergence of Human to Robot Transfer in VLA](human-robot-transfer-vla.md) 对比**：PI 那篇用 3D hand tracks 当动作、只有几小时人类数据、靠大规模 diverse robot 预训练涌现迁移，且不需要专门人形身体；EgoVLA 反过来是「人类数据为主预训练 + 少量机器人 fine-tune」，并显式用 MANO 统一动作空间。PI 的结论（要 strong pretraining）与 EgoVLA 的结论（人类预训练强、但必须 post-train）互补：**没有机器人数据和强 base 时人类数据不 work**。
- **和 [LAPA](lapa.md)/[LARA](lara.md)/[LAPO](lapo.md) 对比**：LAPA 等用 latent action 避免人类动作标注；EgoVLA 用 pose 标注做显式 MANO/wrist 监督；它证明只要有 AR/VR/动捕标注的 egocentric 数据（HOI4D、HOT3D、HoloAssist、TACO），显式动作监督可以很好地预训练 VLA，并指出 Quest 3/Vision Pro/Aria 等设备会降低数据门槛。
- **Benchmark 价值**：Isaac Humanoid Manipulation Benchmark（H1 + Inspire、12 任务、25 视觉背景、SR/PSR、100 demos/task、OpenTelevision + Quest3）是 EgoVLA 另一项可复用贡献，与 [LIBERO] 类评测、[SIMPLER] 仿真评测、RoboArena 等互补——但没有开源到很成熟？论文提供 benchmark 描述与代码仓库 EgoVLA_Release（截至 2026-12-25 HEAD 09645b9）。
- **与 [GR00T N1](gr00t-n1.md) 的对比**：GR00T N1 用 VLM + DiT flow-matching、人类数据经 latent action 打标；EgoVLA 用 VLM + 回归 action head（非 diffusion/flow），NVILA-2B 预测 MANO/wrist，更轻更直接但动作是多模态问题（回归常被指会取均值）；不过它靠仿真 benchmark 证明有效。
- **局限本质**：EgoVLA 证明「人类动作标注预训练 + 统一动作空间 + 少量机器人 fine-tune」在仿真人形上有效（短程 77.78%、长程 45.93% Seen），但离通用灵巧人形还远（长程 Unseen 28.79%）；未来方向是减少 pose 标注依赖、提升 zero-shot、真机验证、更大规模。

## 相关笔记

- HAP：[EgoScale](egoscale.md)、[Emergence of Human to Robot Transfer in VLA](human-robot-transfer-vla.md)、[EgoDex](../datasets/egodex.md)
- 模型：[GR00T N1](gr00t-n1.md)、[π0](pi0.md)、[π0.5](pi05.md)、[π0.7](pi07.md)、[LAPA](lapa.md)、[LARA](lara.md)、[LAPO](lapo.md)
- 世界模型：[DreamDojo](dreamdojo.md)、[Cosmos](cosmos.md)、[Mundo](mundo.md)
- 论文：[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[HPT](../papers/2024-hpt.md)、[DAgger](../papers/2010-dagger.md)、[ACT](../code/act.md)
- 数据/评测：[EgoDex](../datasets/egodex.md)、[Ego4D](../datasets/ego4d.md)、[Something-Something v2](../datasets/something-something-v2.md)
- 专题：[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)

## 来源

- 论文：[EgoVLA: Learning Vision-Language-Action Models from Egocentric Human Videos](https://arxiv.org/abs/2507.12440)，v1 2025-07-16 / v3 07-18；[HTML v1](https://arxiv.org/html/2507.12440v1)；§3–§5、Table 1/2、Fig. 3/6/7/8、§7 Limitation、Appendix 1–6
- 项目页：[rchalyang.github.io/EgoVLA](https://rchalyang.github.io/EgoVLA/)（统一 MANO 动作空间、Ego Humanoid Manipulation Benchmark、定量结果图）
- 代码：[github.com/RchalYang/EgoVLA_Release](https://github.com/RchalYang/EgoVLA_Release)（2026-12-25 查询 HEAD `09645b9`）
- 数据出处：HOI4D 4,000 视频、HOT3D 833 分钟、HoloAssist 166h（取 1/10）、TACO 2,317 序列、~50 万 pairs、NVILA-2B、6 帧 384×384、8cm/0.13、各表数字、50% 消融 7.41%、zero-shot 0% 均摘自论文 HTML v1 / 项目页。
