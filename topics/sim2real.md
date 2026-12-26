---
type: topic
tags: [sim2real, real2sim, domain-randomization, sim-real, evaluation, manipulation, locomotion, overview]
created: 2026-12-25
updated: 2026-12-26
---

# 仿真到现实（Sim-to-Real / Real-to-Sim）：差距、手段与可信度

在机器人学习里，「仿真」和「现实」之间有四条通道，方向不同，要解决的问题也不同：

1. **在仿真里训练策略 → 部署到真机**（经典的 sim-to-real，强化学习和运动控制最常见）；
2. **真机数据训练策略 → 放进仿真评测**（real-to-sim 的代理评测，如 SimplerEnv、RoboLab）；
3. **仿真数据与真机数据混合训练**（VLA / 双臂操作最常见的用法，如 RoboCasa、RoboTwin 2、GR00T N1）；
4. **用仿真器/生成模型造数据或当评估环境**（RoboTwin 2 合成数据、WorldArena 的功能评测、世界模型）。

这篇专题要把 [评测](eval.md) 里提过的 sim-real 话题展开：sim2real gap 到底来自哪、常用手段有什么证据、什么时候能信仿真、什么时候不能。

本笔记是横向整理，依据仓库内 [RoboCasa](../datasets/robocasa.md)、[RoboTwin 2](../datasets/robotwin-2.md)、[ABC-130K](../datasets/abc-130k.md)、[UMI](../datasets/umi.md)、[LIBERO](../datasets/libero.md)、[LIBERO-Plus](../datasets/libero-plus.md)、[RoboLab](../datasets/robolab.md)、[SimplerEnv](../code/simpler-env.md)、[legged_gym](../code/legged-gym.md)、[unitree_rl_lab](../code/unitree-rl-lab.md)、[Isaac Lab](../code/isaac-lab.md)、[SuperMimic](../papers/2026-supermimic.md)、[GR00T N1](../models/gr00t-n1.md)、[HPT](../papers/2024-hpt.md)、[DayDreamer](../papers/2022-daydreamer.md) 等单篇笔记写成；我没有运行仿真或真机实验。

## 一、四条通道一览

| 通道 | 方向 | 代表工作 | 主要手段 | 关键证据 / 结论 |
|---|---|---|---|---|
| 仿真训练 → 真机 | 控制/RL（ locomotion、运动模仿） | [legged_gym](../code/legged-gym.md)、[unitree_rl_lab](../code/unitree-rl-lab.md)、[SuperMimic](../papers/2026-supermimic.md) | 执行器建模、域随机化、观测噪声、随机推力、Sim2Sim 预演、部署状态机 | 执行器 LSTM + 摩擦/质量/PD 随机化成为足式 RL 标配；G1 上 Sim2Sim（unitree_mujoco）→ Sim2Real；SuperMimic 用带噪本体感知 + goal input 零样本上真机 G1 |
| 真机训练 → 仿真评测 | real-to-sim 评测 | [SimplerEnv](../code/simpler-env.md)、[RoboLab](../datasets/robolab.md)、[ABC-Sim](../datasets/abc-130k.md) | Visual Matching、Variant Aggregation、系统辨识、真机数据训练策略直接进仿真 | SimplerEnv 用 MMRV/Pearson 看排名一致性；ABC-Sim r=0.85/0.91；RoboLab 中 π0 真机 63.2% vs 仿真 18.0%，排序可能翻转 |
| 仿真 + 真机混合训练 | 操作 VLA / 双臂 | [RoboCasa](../datasets/robocasa.md)、[RoboTwin 2](../datasets/robotwin-2.md)、[GR00T N1](../models/gr00t-n1.md)、[HPT](../papers/2024-hpt.md) | 仿真数据生成（MimicGen / MLLM 代码 + 规划）、强域随机化、少量真机演示 co-train | RoboCasa：见过的物体 13.6%→24.4%，未见物体 2.6%→9.3%；RoboTwin 2：10 条真机 + 1000 条随机化合成平均 +24.4 个百分点；GR00T N1 数据金字塔含仿真 1,742.6 h + 神经生成 827.3 h |
| 仿真/生成作为数据与评测底座 | 数据引擎、评估器、规划器 | [RoboTwin 2](../datasets/robotwin-2.md)、[WorldArena](../datasets/worldarena.md) | 自动生成 50 个双臂任务、LLM 写任务代码、IDM/VLM 判定 | RoboTwin 2 有五类域随机化和 50 任务榜单；WorldArena 用 RoboTwin 2.0（50 场景、2,500 视频）测世界模型的下游效用 |

一个容易混淆的点：**对 RL/运动控制，sim2real 是「把策略学出来」；对 VLA/操作，仿真更多是「造数据、做预训练、做代理评测」**。两者面对的 gap 相同，但证据和手段不一样。

## 二、sim2real gap 从哪来

| 差距来源 | 具体表现 | 仓库里的证据 | 常用对策 |
|---|---|---|---|
| **视觉外观** | 纹理、背景、光照、视角、相机标定、渲染真实感 | LIBERO-Plus 加相机/光照/背景扰动后，原版约 95% 的模型掉到 30% 以下；OpenVLA-OFT 去掉腕部相机后 Camera 项 56.4→10.4；RoboLab 的 NPE 敏感度分析指出**腕部相机是最大敏感因素** | 真实图像 inpainting、前景纹理匹配（SimplerEnv Visual Matching）；背景/纹理/光照随机化（RoboTwin 2、ManiSkill）；多视角/腕部相机 |
| **物理与接触** | 摩擦、质量、关节/驱动、接触力、柔体/布料/液体 | RoboTwin 2 明确指出布料、液体、柔性物体不在任务范围内，接触力/摩擦/相机噪声都比真实简单；RoboCasa 指出控制器（OSC vs 非 OSC）、频率、相机标定、光照、底盘位置差异；legged_gym 把摩擦/质量/PD 增益/随机推力都做随机化 | 域随机化；系统辨识（SimplerEnv `tools/sysid`）；执行器网络/模型（legged_gym LSTM、Isaac Lab actuator 增益/延迟/饱和）；Isaac Lab 的可微 Newton 物理 |
| **时序与延迟** | 相机/状态/控制延迟、推理延迟、控制频率不一致 | UMI 指出真机上各流有几十到几百毫秒延迟，不处理会看到过时观测、发出不同步动作；RoboCasa 仿真 20 Hz、真机 15 Hz；RoboTwin 2 动作默认 50 Hz、各论文视频帧率处理不同 | 延迟匹配：降采样 RGB 到 10–20 Hz、按时间戳插值本体状态、丢弃已过期动作、提前发送命令补偿执行延迟（UMI）；用时间戳对齐 |
| **动作空间与控制器** | 仿真 OSC 增量位姿 vs 真机关节目标/末端位姿；夹爪开合方向；动作顺序 | LIBERO 是 7 维 OSC 增量 + 夹爪；SimplerEnv 明确提醒动作顺序/夹爪方向错了成功率接近 0；RoboCasa 真机与仿真的控制器不同 | 复现同一动作接口；先用真机录像/轨迹在仿真回放验证动作映射（SimplerEnv 调试脚本）；真机部署用导出配置（unitree `deploy.yaml`） |
| **本体与状态估计** | 本体状态维度、相机内外参、底盘位置、观测噪声 | RoboCasa 真机与仿真底盘位置、相机标定不同；RoboLab 是 DROID 机器人配置（ZED 2i + ZED-mini）复现；SuperMimic 部署时给带噪本体感知 + goal input | 观测随机化/加噪声；匹配相机与机器人模型；用本体专用编码器/适配器（GR00T N1、HPT stem） |
| **任务与语言分布** | 任务长尾、物体/场景分布、语言表述 | RoboLab 只有 68.7% 的基准物体出现在 DROID 训练词表；单目标 70%→三物体 20%；LIBERO-Plus 空白指令/替换目标显示语言依赖弱；RoboTwin 2 随机化语言句式模板 | 任务/指令模板多样化；LLM 生成指令（RoboTwin 2、RoboLab）；在评测里显式报告分布偏移 |
| **评测与协议** | 训练/评测同分布、rollout 次数、种子、初始状态 | LIBERO 训练与评测环境几乎相同，头部 97%–98% 饱和；LIBERO-Plus 换扰动后总分大幅下降；vla-evaluation-harness 复现表显示同一模型在不同实现差几个点 | 用独立扰动基准、真机小样本、real-to-sim 代理交叉验证；记录完整协议（见 [评测](eval.md)） |

## 三、常用手段与仓库里的证据

### 1）域随机化（Domain Randomization）

- **RoboTwin 2 的五类随机化**：场景杂物（RoboTwin-OD 干扰物、排除视觉/语义相似物）、背景纹理（1.1 万张纹理库）、光照（颜色/类型/强度/位置）、桌面高度、语言指令（MLLM 多句式模板、每条轨迹独立采样）。
- **足式 RL 的经典配方**：[legged_gym](../code/legged-gym.md) 的 `domain_rand`（摩擦、质量、PD 增益、随机推力）和 `noise`（观测噪声），加上执行器 LSTM 网络 `anydrive_v3_lstm.pt`；[Isaac Lab](../code/isaac-lab.md) 把域随机化做成 `EventManager` 的事件 term，执行器延迟/饱和/摩擦在配置层描述；[ManiSkill](../code/maniskill.md) 的 `SceneBuilder` + shader/材质随机化 + `sim_freq`/相机参数随机化。
- **效果不是免费的**：RoboTwin 2 单任务 50 条干净示范下，从 Easy 到 Hard：ACT 29.7→1.7、Diffusion Policy 28.0→0.6、DP3 55.2→5.0、RDT 34.5→13.7、π0 46.4→16.3。非预训练方法在 Hard 下几乎归零，预训练过的 RDT/π0 也掉 20.8 / 30.1 个百分点。DP3 少样本最好，部分原因是仿真里能拿到完美点云和干净背景分割——这本身是另一种「仿真特权信息」。
- **随机化范围不统一**：不同论文的 Hard 随机化范围、初始状态数（100 场景 vs 1000 场景）不一致，跨论文比较 RoboTwin 分数有风险。

### 2）真实感建模与 real-to-sim 视觉匹配

- **[SimplerEnv](../code/simpler-env.md)** 两种设置：
  - *Visual Matching*：把真实评测图像 inpainting 成仿真背景，匹配前景物体和机器人纹理，低成本把画布拉近真机；
  - *Variant Aggregation*：不追求一致，生成大量背景/光照/桌面纹理/干扰物/初始位姿变体，对多次评测取平均。
- **[ABC-Sim](../datasets/abc-130k.md)** 用 MuJoCo 重建 + Blender 重渲染，产出 400 小时 / 20 任务：在 3 个匹配任务、12 个 checkpoint 上 strict success Pearson r=0.85、task progress r=0.91。
- **SAPIEN** 的意义之一就是提供物理合理、视觉真实的关节物体资产（PartNet-Mobility），减少视觉 sim-to-real gap，见 [SAPIEN](../datasets/sapien.md)。
- 代价是工程重：RoboCasa 厨房资产约 10 GB、渲染和仿真慢；简化渲染又可能丢失真实视觉线索。

### 3）系统辨识、执行器建模与 Sim2Sim 预演

- **执行器建模**：legged_gym 用训练好的 LSTM 执行器网络模拟电机响应；Isaac Lab 的 `actuators/` 建模增益、延迟、饱和；[unitree_rl_lab](../code/unitree-rl-lab.md) 的 `export_deploy_cfg.py` 把训练时的关节 PD、默认姿态、指令范围、观测缩放导出为 `deploy.yaml`，部署控制器按同一套参数组装观测和执行 PD 目标。
- **Sim2Sim 先过一遍**：Unitree 流程要求先在 `unitree_mujoco` 里跑 Sim2Sim（按 8 放脚、按 9 关弹性带等），确认策略和状态机正常，再上真机。
- **系统辨识**：SimplerEnv 提供 `tools/sysid/` 校准新机器人/新环境动力学；这是「digital twin」从可看走向可评测的步骤。
- **部署安全**：unitree 真机运行前要关闭机器人自带高层控制程序；策略经 ONNX Runtime + C++ 状态机（Passive / FixStand / RLBase / Mimic）执行。

### 4）在动作与接口上绕开精确仿真

- **[UMI](../datasets/umi.md)** 的三个设计：
  - **同一夹爪 + 同一相机相对位置**：采集和部署观测几乎一致，不需要相机-机器人-世界标定，换机器人只换同款夹爪；
  - **相对末端 SE(3) 轨迹**：相对当前末端坐标系的动作序列，不依赖全局坐标系，不需要绝对位姿标定；
  - **延迟匹配**：这是真机部署的硬需求——不做延迟匹配动态抛掷动作明显抖动；做了之后动态抛掷分类达到 105/120 = 87.5%。
- 这类「让采集/部署接口本身消除 gap」的思路，比单纯加随机化便宜，但依赖任务/硬件设计（单臂夹爪、腕部鱼眼）。
- **[SuperMimic](../papers/2026-supermimic.md)** 的部署 actor 用带噪本体感知 + goal input，世界模型只在训练时用；同一策略零样本部署到真实 Unitree G1（论文只给定性视频，没有大规模成功率统计）。

### 5）仿真与真机数据混合

- **[RoboCasa](../datasets/robocasa.md) 真机迁移**（Franka + 移动底盘、DROID 硬件、20 Hz 仿真、15 Hz 真机、3 个真实厨房任务、每任务 50 条真机示范）：
  - 见过的物体：只用真机 13.6% → 真机 + RoboCasa 仿真 **24.4%**（相对提升 79%）；
  - 未见过的物体：2.6% → **9.3%**（约 2.6 倍）；
  - 绝对成功率仍然低，论文把控制器、频率、相机标定、光照、底盘位置都列为差异来源。
- **[RoboTwin 2](../datasets/robotwin-2.md) 真机迁移**（COBOT-Magic 双臂平台 4 个任务，策略 RDT）：
  - 10 条真机 + 1000 条 RoboTwin 2 随机化合成，四种评测设置平均成功率比只用 10 条真机高 **24.4 个百分点**；
  - 只用合成数据零样本，在两种未见背景设置上分别有 **21.0 / 20.5 个百分点**的提升；
  - 场景越杂、背景越陌生，合成数据收益越大；但仿真物理对布料/液体/柔性物体无能为力。
- **[GR00T N1](../models/gr00t-n1.md) 数据金字塔**：总计 8,375.7 h = 真实机器人 3,288.8 h + 人类第一人称 2,517.0 h + 仿真 1,742.6 h + 神经生成 827.3 h；仿真（RoboCasa、DexMimicGen、GR-1 仿真）与神经轨迹在低数据（10% 演示）下提升下游成功率。仿真平均 45.0% vs 真机平均 76.8%（两套任务不同，口径不可直接比）。
- **[HPT](../papers/2024-hpt.md)**：预训练数据含 7 个仿真数据集，加入仿真与人类视频带来收益或至少不损失；在未见仿真任务上微调提升 20%+。
- **混合的通用逻辑**：仿真负责覆盖长尾、自动标注、廉价扩量；真机负责 grounding（触觉/力/真实视觉/接触）。

### 6）不加仿真的路线：真机在线学习

[DayDreamer](../papers/2022-daydreamer.md) 给出另一条路：不建仿真器，用世界模型在真机交互中在线学习，四足机器人 A1 约 1 小时从仰面躺倒学会行走（有特定奖励、无人工重置，存在硬件磨损与安全风险）；机械臂在特定抓放任务上接近人类演示学习速度。这不能扩展到所有任务（样本量、安全、硬件门槛），但它说明 sim2real 不是唯一选项。

## 四、哪些数字可以信、哪些要打折

| 问题 | 仓库里的数字 | 怎么解读 |
|---|---|---|
| 仿真能当评测代理吗？ | SimplerEnv 用 MMRV/Pearson 衡量排名一致性；ABC-Sim r=0.85/0.91；RoboLab 6 个简单任务上 π0.5 79.5 vs 74.0、π0-FAST 34.1 vs 42.0 | **看排名/趋势，不看单任务绝对分数**；相关性的验证任务/checkpoint 很少（ABC 3 任务 12 ckpt，RoboLab 6 任务） |
| 什么时候代理会失效？ | RoboLab：π0 真机 63.2% 但仿真 18.0%（outlier），作者认为该策略像是对真机所选任务调优；RoboLab 最好策略 π0.5 在仿真也只有 31.9% | 策略可能对真机任务分布或仿真分布过拟合；用单一仿真器排名需要加真机/多环境验证 |
| 域随机化够不够？ | RoboTwin 2：ACT/DP Hard 下几乎归零（29.7→1.7、28.0→0.6）；DP3 55.2→5.0；π0 46.4→16.3 | 随机化能暴露脆弱性，但不解决预训练分布；预训练过的模型仍然掉 20–30 个点 |
| 仿真数据对真机有没有用？ | RoboCasa 13.6→24.4 / 2.6→9.3；RoboTwin 2 +24.4 pp（10 真机 + 1k 合成）；只用合成数据在未见背景 +21.0/+20.5 pp | 有用，尤其低数据/新背景；绝对成功率仍低，不能替代真机数据 |
| 离线指标可信吗？ | ABC：val action error r=−0.89，val loss r=−0.04；Data Scaling Laws：MSE 与新物体泛化 r=−0.73 | 优先看 action error / 分级分，不要只看 loss 或 MSE |

## 五、按场景的实践清单

### 通用步骤

1. 定义**部署时的真实接口**：观测（相机/状态/频率）、动作表示（关节/末端/相对）、控制器（OSC/PD）、延迟预算；
2. 在仿真里复现同一接口，写清动作顺序、旋转表示、夹爪开合方向（SimplerEnv 的经验：错了成功率接近 0）；
3. 系统辨识/执行器建模（sysid、`export_deploy_cfg.py`、执行器网络）；
4. 决定手段组合：视觉匹配（画布）+ 域随机化（泛化）+ 延迟匹配/接口设计（动态任务）+ 少量真机 co-train（接地）；
5. 先 Sim2Sim（unitree_mujoco），再小规模真机；
6. 用 real-to-sim 代理（SimplerEnv/RoboLab）做交叉验证，但不要拿它替代真机评测；涉及世界模型用 [WorldArena](../datasets/worldarena.md) 类功能评测。

### 操作 VLA

- 腕部相机很关键（RoboLab 敏感度分析、LIBERO-Plus 去腕部相机掉分）；相机位姿/内外参与真机对齐。
- 视觉随机化（纹理、背景、光照、桌面高度）+ 语言模板；对应 RoboTwin 2 五类随机化。
- 低频控制与动作块（action chunk）要对齐执行频率与推理延迟；参考 UMI 的时间戳插值、丢弃过期动作、补偿执行延迟。
- 小数据先 SFT，必要时加被动 leader DAgger 干预（ABC），再混仿真/合成数据。

### 双臂操作

- RoboTwin 2 是当前常见的双臂合成数据/榜单：50 任务、50 Hz 动作、MLLM 生成任务代码 + 域随机化；论文基准是单任务 50 条干净示范，后续论文多用 `2500 干净 + 25000 随机化` 多任务设定，跨论文比较先核对训练数据量。
- 真实迁移证据（COBOT-Magic 4 任务 + RDT）显示「10 条真机 + 1000 合成」比只用 10 条真机高 24.4 个百分点；
- 注意 RoboTwin 2 的物理边界：布料、液体、柔性物体不在范围，接触力和相机噪声比真实简单。

### 人形与运动控制

- legged_gym 配方：执行器 LSTM 网络、摩擦/质量/PD 增益随机化、观测噪声、随机推力；Isaac Lab 的 EventManager + actuator 模型；
- unitree_rl_lab：用 `deploy.yaml` 把训练时的 PD/默认角/指令范围/观测缩放导出给 C++ 控制器，先在 unitree_mujoco 做 Sim2Sim，再上真机；
- 模仿运动：SuperMimic 的带噪本体感知 + goal input，世界模型只用于训练；零样本到 G1（定性展示）；
- 语言/视觉操作类 sim2real 与运动控制不同：前者更依赖数据混合和真实感渲染。

## 六、局限与未解问题

- **保真度边界**：刚体物理仍难覆盖布料、液体、柔性物体、接触力、触觉；相机噪声与真实光学差异也被简化（RoboTwin 2、LIBERO）。
- **随机化没有标准**：RoboTwin 2 的 Easy/Hard 范围、初始状态数（100 vs 1000 场景）、控制频率在不同论文里不一致；「加了多少随机化」不可复比。
- **sim-real 相关性样本少**：ABC-Sim 只在 3 个任务、12 个 checkpoint 上验证；RoboLab 只在 6 个简单任务、少量策略上对比；π0 出现真机 63.2% vs 仿真 18.0% 的反例。
- **real-to-sim 依赖真机图像与标定**：SimplerEnv 的 Visual Matching 需要真机背景 inpainting；RoboLab 用 DROID 机器人/相机配置；换平台要重做。
- **仿真成本不低**：RoboCasa 厨房资产约 10 GB、渲染慢；RoboTwin 2 依赖 Vulkan/SAPIEN/mplib/Point3D 等重依赖；大规模随机化数据仍要 GPU/渲染时间。
- **动作/接触仿真与真机控制器的 gap 仍在**：OSC vs 非 OSC、频率、延迟、关节 PD 差异都在 RoboCasa/UMI 里被列为失败来源；没有通用自动对齐方案。
- **真机验证成本高**：加上仿真只能降低成本，但最终结论仍需真机（尤其接触力、触觉、动态/柔体任务）。
- **人类数据 vs 仿真数据的关系未定**：GR00T N1/EgoScale 表明人类视频是对仿真之外的另一极数据源，两者如何配比、能否互补（人类先验 + 仿真物理）还缺系统研究。

## 相关笔记

- 仿真环境与数据集：[RoboCasa](../datasets/robocasa.md)、[RoboTwin 2](../datasets/robotwin-2.md)、[ABC-130K](../datasets/abc-130k.md)、[LIBERO](../datasets/libero.md)、[LIBERO-Plus](../datasets/libero-plus.md)、[RoboLab](../datasets/robolab.md)、[SAPIEN](../datasets/sapien.md)、[UMI](../datasets/umi.md)
- 代码与框架：[SimplerEnv](../code/simpler-env.md)、[ManiSkill](../code/maniskill.md)、[Isaac Lab](../code/isaac-lab.md)、[legged_gym](../code/legged-gym.md)、[unitree_rl_lab](../code/unitree-rl-lab.md)、[robosuite](../code/robosuite.md)、[MuJoCo](../code/mujoco.md)、[PhysX](../code/physx.md)、[vla-evaluation-harness](../code/vla-evaluation-harness.md)
- 论文与模型：[HPT](../papers/2024-hpt.md)、[GR00T N1](../models/gr00t-n1.md)、[SuperMimic](../papers/2026-supermimic.md)、[DayDreamer](../papers/2022-daydreamer.md)、[SimpleVLA-RL](../papers/2025-simplevla-rl.md)
- 其他专题：[评测](eval.md)、[数据](data.md)、[WAM 概述](wam.md)、[软件基础设施 2026 更新](infrastructure.md)、[控制与机器人学基础](control-foundations.md)

## 来源

本笔记是仓库内专题综述，数字与事实均转引自上述单篇笔记；各笔记标注的原始来源包括：

- RoboCasa（arXiv 2406.02523，RSS 2024）；RoboTwin 2.0（arXiv 2506.18088）；ABC-130K（arXiv 2606.27375）；UMI（arXiv 2402.10329，v3）；LIBERO（arXiv 2306.03310，v2）；LIBERO-Plus（arXiv 2510.13626）；RoboLab（arXiv 2604.09860，v1）；SimplerEnv（arXiv 2405.05941）；GR00T N1（arXiv 2503.14734）；HPT（arXiv 2409.20537，v1）；SuperMimic（arXiv 2610.28480）；DayDreamer（arXiv 2206.14176）；legged_gym / unitree_rl_lab / Isaac Lab / ManiSkill 笔记对应各自 GitHub 仓库（2026-12-25 查询 commit）。
- 具体版本、commit、表格口径和抓取时点以各单篇笔记的「来源」小节为准；引用前请核对原文。
