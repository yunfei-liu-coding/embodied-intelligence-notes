---
type: topic
tags: [evaluation, benchmark, simulation, real-to-sim, libero, simpler-env, roboarena, worldarena, overview]
created: 2026-12-25
updated: 2026-12-26
---

# 具身智能的评测：仿真基准、real-to-sim、真机评测与世界模型评测

机器人策略的评测有一个绕不过去的矛盾：**真机评测最可信但最贵、最慢、最难复现；仿真评测可批量跑但可能和真机不一致；离线指标最便宜但和真机相关性不稳定。**

这篇专题把仓库里的基准、仿真环境和评测工具串起来，回答：

1. 现有的评测分哪几类，各自测什么；
2. 常见仿真基准（LIBERO、LIBERO-Plus、CALVIN、RLBench）的规模、协议和陷阱；
3. real-to-sim 与 sim-real 相关性到底能信到什么程度（SimplerEnv、RoboLab、ABC-Sim）；
4. 真机评测怎么做才可信（RoboArena、报告纪律）；
5. 世界模型怎么评（WorldArena，和策略评测不是一回事）；
6. 为什么「LIBERO 95%」不能直接说「真机能做」，以及一个可操作的评测报告清单。

本笔记是横向整理，依据仓库内 [LIBERO](../datasets/libero.md)、[LIBERO-Plus](../datasets/libero-plus.md)、[CALVIN](../datasets/calvin.md)、[RLBench](../datasets/rlbench.md)、[RoboLab](../datasets/robolab.md)、[RoboArena](../datasets/roboarena.md)、[WorldArena](../datasets/worldarena.md)、[SimplerEnv](../code/simpler-env.md)、[vla-evaluation-harness](../code/vla-evaluation-harness.md)、[ABC-130K](../datasets/abc-130k.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md) 等单篇笔记写成；我没有运行评测或复现实验。

## 一、评测的五类做法

| 类别 | 代表 | 测什么 | 主要指标 | 优点 | 主要陷阱 |
|---|---|---|---|---|---|
| 标准仿真基准 | [LIBERO](../datasets/libero.md)、[CALVIN](../datasets/calvin.md)、[RLBench](../datasets/rlbench.md)、RoboCasa、RoboTwin 2 | 仿真里的多任务操作 / 长程语言条件 / few-shot | 成功率、子任务成功率、长程链各步成功率 | 便宜、可批量、可重复 | 训练与评测分布接近、基准饱和、协议差异大 |
| 扰动/鲁棒性基准 | [LIBERO-Plus](../datasets/libero-plus.md) | 相机、机器人初态、语言、光照、背景、噪声、布局 7 维扰动 | 分维度成功率 + Total | 揭露「高分的脆弱性」 | 仍是同一批基础任务；扰动不等于真实世界全部变化 |
| real-to-sim / 真机训练的仿真评测 | [SimplerEnv](../code/simpler-env.md)、[RoboLab](../datasets/robolab.md)、[ABC-Sim](../datasets/abc-130k.md) | 真机策略（尤其 DROID/Google Robot/WidowX 训练）在仿真中的表现 | 成功率、MMRV/Pearson、分级完成分、错误事件 | 可在不碰真机的情况下看泛化和失败模式 | sim-real 序可能翻转；任务覆盖有限 |
| 真机评测 | [RoboArena](../datasets/roboarena.md)、[ABC-Eval](../datasets/abc-130k.md) | 真实机器人上的成功率 / 偏好 | pairwise 胜率 / 偏好聚合排名、成功率、progress | 最接近最终目标 | 贵、样本少、lab 偏置、rubric 与任务选择影响大 |
| 世界模型评测 | [WorldArena](../datasets/worldarena.md) | 视频生成质量 + 作为数据引擎/策略评估器/动作规划器的效用 | 16 个感知指标 + EWMScore + 功能任务分数 | 同时看画质与决策价值 | 感知与功能可能脱节；依赖代理评估器 |

## 二、常见仿真基准：规模、协议与已知坑

### LIBERO：VLA 论文最常用的「入场券」，但已经饱和

- **规模**：130 个任务、6,500 条示范（每任务 50 条）；常用四个套件 Spatial / Object / Goal / Long 各 10 个任务；Franka Panda + 平行夹爪，robosuite + MuJoCo。
- **协议**：每任务固定 50 个初始状态；原论文每任务 20 次 rollout、最大 600 步；VLA 论文常见做法是每个套件 500 次 rollout（10 任务 × 50 状态）、重复 3 个随机种子共 1,500 次取平均；各论文实际试验次数（10/20/50 次每任务）不同，分数会有几个百分点方差。
- **饱和**：2026 年头部方法在四套件平均已到 **97%–98%**（如 OpenVLA-OFT 97.1%、Next-WAM 98.4%），区分度很低；社区开始用加扰动或换协议的变体（LIBERO-Pro、LIBERO-Plus 等）。
- **已知坑**（详见 [LIBERO 笔记](../datasets/libero.md)）：
  - 原始示范含失败轨迹：OpenVLA 团队回放四套件各 500 条，成功数只有 432/454/428/379，过滤后共 **1,693 条**；常见 RLDS / LeRobot 版本是过滤后的 1,693 条，不是 2,000 条。
  - 第三人称图像上下颠倒：OpenVLA 在训练和评测时都把该图像旋转 180°，不同仓库约定不一致。
  - 分辨率与相机命名不统一：128×128 / 256×256 / 512×512 都有；字段名可能是 `agentview_image` / `image`、`robot0_eye_in_hand_image` / `wrist_image`。
  - 动作空间是仿真专用的 7 维 OSC 增量位姿 + 夹爪，和真机的关节目标 / 末端位姿要单独映射；动作归一化统计量要与模型匹配。
  - LIBERO-Long 任务长、早期模型得分低，小样本评测时方差最大。

### LIBERO-Plus：用 7 维扰动揭露「95% 其实很脆」

- **规模**：在 LIBERO 基础上沿 7 个维度加可控扰动，共 **10,030 个任务**，按模型准确率分 Level-1 到 Level-5 五个难度等级；另提供 20,000+ 条变化条件下的成功轨迹用于训练。
- **七个扰动维度**：Objects Layout、Camera Viewpoints、Robot Initial States、Language Instructions、Light Conditions、Background Textures、Sensor Noise。
- **关键发现**：
  - 对**相机视角**和**机器人初始位姿**极度敏感：原版 LIBERO 约 95% 的模型，加适中扰动后掉到 **30% 以下**。
  - **语言依赖弱**：语言改写的平均掉分最小，但空白指令/替换目标测试显示部分模型几乎退化成视觉-动作模型，替换目标后成功率接近零。
  - **腕部相机是关键**：去掉腕部相机的 OpenVLA-OFT_w 总分 **55.8**（正常 69.6），Camera 项从 56.4 掉到 **10.4**；背景/光照看起来稳是因为腕部相机视角近。
  - **组合扰动负交互**：成对扰动的组合差距 `Δ_ij < 0`，两个扰动同时出现时退化呈乘性而非加性。
- **榜单数字（README，2026-12 抓取）**：OpenVLA-OFT 原版 LIBERO 97.1、LIBERO-Plus 总分 **69.6**；OpenVLA 总分 **15.6**；π0 53.6、π0-FAST 61.6；作者基线 OpenVLA-OFT+（LIBERO-Plus mix-SFT）79.6。
- **协议差异**：LIBERO-Plus 的 `num_trials_per_task` 从 50 改成 **1**（每个任务是原版任务的系统扰动展开，不是固定 50 个初始状态）；报表按 7 个维度分别给成功率再给 Total。

### CALVIN：长程语言条件操作

- **数据**：约 **24 小时**遥操作 play data、约 **240 万交互步**、4 个室内环境（A/B/C/D）、20K 条语言指令；34 个任务、389 条唯一语言指令（每任务约 11 条同义句）；**只对 1% 数据标注语言**；PyBullet 仿真，7-DOF 连续控制 30 Hz，模态包括静态/腕部 RGB-D、触觉图像 120×160×2、本体状态。
- **协议**：短程 MTLC 32 个任务；长程 LH-MTLC 把 32 个任务组合成 **1,158 条唯一的 5 步子任务链**，每完成一个子任务才切换下一条语言指令，报告 1st–5th 各步成功率；训练/测试划分有 D→D、A,B,C,D→D、A,B,C→D 零样本迁移。
- **基线**：MCIL 短程 32 任务最高 **53.9%**，但 5 步链上仅 **0.08%**（各步成功率 48.9%→12.9%→2.6%→0.5%→0.08%）；说明长程组合和零样本新环境非常难。

### RLBench：100 个手工任务 + 自动演示 + few-shot

- **规模**：100 个手工设计任务、Franka Panda 7-DoF、V-REP/CoppeliaSim；每任务有 variation、每 variation 有 episode 三层结构；观测为过肩立体 RGB-D + 腕部单目 + 分割 mask；动作空间可选绝对/增量关节速度、关节位置、力矩、末端速度、末端位姿。
- **特色**：任务搭建时指定 waypoints，用运动规划器**无限生成专家演示**，不需要人工遥操作；论文定义了 M 个训练任务 + N 个未见任务、每个看 K 条演示的 few-shot 挑战。
- **现状与坑**：原始 RLBench 论文没有 baseline 结果表；后续 PerAct 等工作用 keyframe 设定、在 18 个任务子集上以 100 demos/任务评测；任务数、相机配置、成功判定、帧率随版本变化，引用时需要注明口径；社区也没有形成统一的 few-shot 官方榜单。

### 其他基准

- **RoboCasa / RoboTwin 2**：厨房 / 双臂操作的大规模仿真训练与生成环境，详见 [RoboCasa](../datasets/robocasa.md)、[RoboTwin 2](../datasets/robotwin-2.md)；RoboTwin 2.0 也是 [WorldArena](../datasets/worldarena.md) 的评测底座（50 个任务场景、2,500 条视频）。
- **SAPIEN**：提供 PartNet-Mobility 关节物体和物理仿真，是 ManiSkill / [SimplerEnv](../code/simpler-env.md) 的底层平台，见 [SAPIEN](../datasets/sapien.md)。

## 三、real-to-sim 与 sim-real 相关性：能信多少？

### SimplerEnv：把真机场景复现到仿真里

- 基于 SAPIEN + ManiSkill2，复现 **Google Robot** 和 **WidowX / Bridge** 共 **10 类任务**（抓可乐罐、抓随机物体、移近、开合抽屉、放勺子/胡萝卜等）。
- 两种设置缩小域差：
  - **Visual Matching**：把真实评测画面 inpainting 到仿真背景，并匹配物体/机器人纹理；
  - **Variant Aggregation**：生成大量环境变体（背景、光照、桌面纹理、干扰物、初始位姿），对多次评测取平均。
- **指标**：用 **MMRV** 和 **Pearson 相关系数**衡量「仿真排名与真机排名的一致性」，仓库 `utils/metrics.py` 内置了真机参考成绩 `REAL_PERF`；论文/仓库反复强调：**看排名一致性，不要期待单个任务仿真分数等于真机分数**。
- **使用提示**：动作空间顺序（Δxyz、旋转增量、夹爪开合方向）错了成功率会接近 0；它被 RT-1、RT-1-X、Octo、OpenVLA、OpenVLA-OFT、π0/π0.5、GR00T N1.7 等工作报告，是 VLA 论文最常见的仿真对照之一。

### RoboLab：只让真机训练的模型进仿真，测「域外泛化」

- 在 IsaacLab 中评测，场景/任务可手工或由 LLM agent 生成（800+ 不同场景/任务）；**RoboLab-120**：120 个任务、120 个任务按 Visual / Relational / Procedural 三轴 × 三难度分类；平均每任务 2.02 个子任务、9.0 个物体。
- **关键设计**：策略**只用真机数据（DROID）训练，不与仿真数据 co-train**——它测的是真实世界泛化，而不是「适应仿真」。
- **结果（说明仿真和真机都不是简单 proxy）**：
  - 整体成功率很低：最好的 **π0.5 仅 31.9%**，π0-FAST 18.2%、GR00T N1.6 8.0%、π0 5.9%、PaliGemma 1.9%；说明 DROID 训练的 SOTA 策略在 RoboLab 的分布偏移下有明显域外差距（68.7% 的 benchmark 物体在 DROID 训练词表里；单目标 70% 成功率，到三物体掉到 20%）。
  - 在 **6 个简单真机任务**上对比 real vs sim：π0.5 **79.5% vs 74.0%**、π0-FAST **34.1% vs 42.0%**，接近；但 **π0 是明显 outlier：真机 63.2% vs 仿真 18.0%**——同一策略的 sim-real 排序可能翻转。
- **失败分析**：除了成功率，还记录分级完成分、错误事件（抓错物体、掉落、抓夹碰撞）、轨迹平滑度（SPARC），用 NPE 做环境参数敏感度分析（结果：**腕部相机是最大敏感因素**）。

### ABC-Sim：同构平台上的 sim-real 相关性

- [ABC-130K](../datasets/abc-130k.md) 用 MuJoCo + Blender 重渲染做了 **400 小时 / 20 个任务**的仿真数据；在 3 个匹配任务、12 个不同 checkpoint 上：strict success Pearson **r = 0.85**（p=4.2e-4），task progress **r = 0.91**（p=5.0e-5）。
- 但只在 3 个任务、12 个 checkpoint 上验证，作者也把它当「有限证据」而不是通用结论。

### 离线指标能不能替代真机？

不能直接替代，但某些离线指标比 loss 有用：

- [ABC-130K](../datasets/abc-130k.md) 在内部 7,000 小时语料上：**验证 action error 与真机表现 r = −0.89，验证 loss 与真机表现 r = −0.04**——val loss 降了真机可能没变好。
- [Data Scaling Laws](../papers/2024-data-scaling-laws.md)：MSE 与真机分数整体强相关（Pearson r = −0.98、Spearman ρ = −1.00），但单看新物体泛化时只有 **r = −0.73**；作者明确说 MSE 不能完全替代真机评测。

## 四、真机评测：贵且难复现，怎么让它可信

### RoboArena：把评测众包成分布式双盲 pairwise

- **网络**：7 所学术机构 + NVIDIA 合作方，使用 DROID 平台（Franka Panda + Robotiq 2F-85 + ZED-mini 腕部 + ZED 2 外置）；**7 个 DROID 通用策略**、**600+ 次成对真机评测**、**4,284 条策略 rollout**、几十个场景、数百条任务指令。
- **协议**：评测员向中心随机领取一对策略 A/B，**双盲**（只拿到两个远程策略服务器地址）；评测员可自由选地点、摆物体、写任务指令，但对同一对策略必须连续跑 rollout、初始条件尽量匹配，最后给二元偏好（可选 long-form 反馈）。
- **排名算法**：Bradley-Terry、在线 Elo、论文提出的任务感知 **TASK**（带潜任务变量、tie 模型、EM 优化）；指标为与 oracle 排名的 Pearson r 和 MMRV。
- **结果**：pairwise 排名显著优于传统集中式评测；**约 100 次 pairwise 比较**即可收敛到高质量排名；最强策略是 π0-FAST-DROID；在线运行到 2026 年 12 月。GPT-4o 的任务分类与人类专家一致性 94.6%（448 样本）。
- **局限**：oracle 本身是从 4,284 条 rollout 的 progress 分数聚合出来的参考排序，不是地面真值成功率；DROID-only、操作-only、志愿者驱动、依赖远程策略服务器；长期仍受 Goodhart 和样本偏差影响。

### 真机评测的报告纪律

无论用 RoboArena 还是自己评测，报告里至少要写清：

- 模型与 checkpoint（训练数据、是否包含评测任务/环境，避免泄漏）；
- 基准名称与版本/commit；任务数和任务列表；
- 每个任务/套件的 **rollout 次数、随机种子、初始状态如何采样或固定、最大步数**；
- 成功判定标准（rubric、是否人工评分、是否只记完全成功）；
- 观测和动作预处理（分辨率、相机、旋转、是否含状态、归一化统计量）；
- 硬件、执行频率、推理延迟；
- 评测代码发布或可复现链接。

ABC 的 **ABC-Eval** 是较好的样板：>100 小时真机评测日志 + 固定 rubric，论文每个评测任务 50 trials，评测数据和日志全部发布。

## 五、世界模型的评测：和策略评测不是一回事

[WorldArena](../datasets/worldarena.md) 针对「只看视频画质、忽略下游决策价值」的问题，把具身世界模型评测拆成两部分：

- **感知评测**：6 个子维度、16 个数值指标——Visual Quality（Image Quality、Aesthetic、JEPA Similarity）、Motion Quality（Dynamic Degree、Flow Score、Motion Smoothness）、Content Consistency、Physics Adherence（Interaction Quality、Trajectory Accuracy）、3D Accuracy（Depth、Perspectivity）、Controllability（Instruction Following、Semantic Alignment、Action Following）；归一化到 [0,100] 后算术平均得到 **EWMScore**。
- **功能评测**：把世界模型当三种下游角色：
  - **Data Engine**：用世界模型 + 逆动力学模型合成视频-动作对，按 10%/20%/30%/50%/100% 比例混入合成数据训练 π0.5，看策略增益；
  - **Policy Evaluator**：让不同能力的策略与世界模型交互 rollout，用 VLM 判成功，看世界模型给出的成功率与 RoboTwin 仿真器成功率的相关性；
  - **Action Planner**：世界模型 + IDM 闭环输出动作，在 RoboTwin 仿真器执行测任务成功率。
- **人类评测**：70 位标注员、3,500 条视频 pairwise 胜率。
- **关键结论**：14 个模型（CogVideoX、Wan 2.2/2.6、Veo 3.1、Genie Envisioner、GigaWorld、TesserAct、Cosmos-Predict 2.5、WOW、RoboMaster、Vidar、IRASim、CtrlWorld 等）上，**感知与功能存在显著差距**：EWMScore 与人类判断相关 r=0.825，但与数据合成 r=0.600、与动作规划 r=0.360。高视觉质量不等于强具身任务能力。

对做 VLA/策略的人：世界模型的 FVD、画质分数或「视频看起来像」不能拿来当策略能力证据；要评就评它的下游功能（数据增益、策略评估相关性、闭环规划成功率），并且注意 WorldArena 的功能评测目前建立在 RoboTwin 2.0 + IDM/VLM 判定的代理链上。

## 六、评测基础设施：让「跑一遍」可复现

[vla-evaluation-harness](../code/vla-evaluation-harness.md) 是 AllenAI 开源的统一评测框架，值得参考的不只是工具本身，还有它的工程约定：

- **模型 × 基准解耦**：模型服务器与基准环境通过 WebSocket 通信，基准跑在独立 Docker 容器里，每个 benchmark 的依赖（MuJoCo、SAPIEN、Isaac Lab、PyBullet、OmniGibson、JAX 等）互不污染；模型端是单文件 `uv` 脚本。
- **性能**：episode 分片 + `predict_batch` 两层并行；README 报告 DB-CogACT 7B 在 LIBERO Spatial 上从约 **14 小时降到约 18 分钟**（50 shards、B=16、1×H100，2000 episode 约 **47×** 加速）。
- **记录**：SQLite 记录每一步与每个 episode 结果，可导出 JSONL/JSON；支持训练中一行 API 在线评测。
- **复现报告**：`docs/reproductions/` 逐代码库记录分数、置信区间、任务级差异和坑；例如复现值 vs 论文值：OpenVLA **76.2 vs 76.5**、π0.5 **97.7 vs 96.9**、OpenVLA-OFT **96.7 vs 97.1**、X-VLA **97.4 vs 98.1**、π0.5 via LeRobot **100%**、GR00T N1.7 **99%**；`common-pitfalls.md` 归纳了动作范围、图像通道顺序、prompt 格式、种子、评测协议等常见问题。
- **支持的基准**：LIBERO、LIBERO-Pro、LIBERO-Plus、RoboCasa、RoboCasa365、RoboTwin 2.0、RoboDojo（Tier 1）；SimplerEnv、CALVIN、RoboMME、MolmoSpaces-Bench（Tier 2）；以及社区贡献的 LIBERO-Mem、RoboCerebra、MIKASA-Robo、ManiSkill2、VLABench、DuoBench、Kinetix、LADDER、BEHAVIOR-1K、OCBench 等。

## 七、为什么基准分数不能直接对应真机能力

把仓库里的证据汇总成一张清单：

1. **训练/评测同分布**：LIBERO 的训练与评测环境几乎相同，[RoboLab](../datasets/robolab.md) 直接把 domain overlap 列为现有 benchmark 的痛点；[LIBERO-Plus](../datasets/libero-plus.md) 加相机/初态扰动后，95% 级模型掉到 30% 以下。
2. **视觉捷径与腕部相机依赖**：OpenVLA-OFT 去掉腕部相机后 LIBERO-Plus 总分 69.6→55.8，Camera 项 56.4→10.4；模型对背景不敏感不一定是鲁棒语义，可能只是腕部相机提供了近距几何线索。
3. **语言指令可能没被真正使用**：空白指令下部分模型表现几乎不变；替换目标物体后仍执行原任务、在新任务上成功率接近零。
4. **协议细节差几个点**：rollout 次数（10/20/50 次每任务）、随机种子、初始状态、最大步数、图像旋转、分辨率、相机命名、是否用状态、动作归一化；同一模型在不同代码库复现可能差 0.4–1.2 个点甚至更多（harness 复现表），不同论文之间更不可直接横比。
5. **仿真动作空间与真机不同**：LIBERO 用 7 维 OSC 增量位姿 + 夹爪；SimplerEnv 里动作顺序/夹爪方向错了成功率接近 0；仿真里的 OSC 增量要映射到真机控制器（关节目标/末端位姿）。
6. **仿真代理可能排序翻转**：RoboLab 上 π0 真机 63.2% 但仿真 18.0%；RoboLab 最好策略 π0.5 在仿真也只有 31.9%。
7. **真机评测自身也有偏差**：只在单一实验室、少数任务上测容易高估泛化性；RoboArena 因此采用跨机构分布式 pairwise；同时它自己的 oracle 也是 progress 聚合而非地面真值。
8. **基准饱和与数据泄漏风险**：LIBERO 头部 97%–98% 已接近天花板；模型预训练数据不透明时，很难确认评测任务/场景是否出现在训练中；LIBERO 原始示范还混有失败轨迹（2,000→1,693）。

## 八、实践建议

### 选评测组合

- **快速迭代**：LIBERO（四套件，按常见协议报 500 rollout × 3 seeds）或 RoboTwin 2 / RoboCasa；同时报一个扰动版（LIBERO-Plus）看鲁棒性，不要只报原版。
- **真机训练的策略**：加 SimplerEnv（Google Robot / WidowX 的 real-to-sim 排名一致性）或 RoboLab（只看真机训练分布偏移下的表现），明确标出这是仿真 proxy。
- **真实世界结论**：小规模真机 + 固定 rubric + 每任务 50 trials（参考 ABC-Eval），最好跨场景/跨实验者；有资源或社区条件时用 RoboArena 式 pairwise 盲评，而不是只在自己 lab 的 10 个任务上排名。
- **世界模型**：单独用 WorldArena 式「感知 + 功能」评测；不要用视频画质分数替代下游策略指标。

### 看什么指标

- 主指标：成功率；长程任务同时报各阶段成功率（CALVIN 的 1st–5th、LIBERO-Long 分任务）。
- 过程指标：分级完成分、错误事件（抓错物体、掉落、碰撞）、轨迹质量（SPARC）、失败模式分类——比单一成功率更能指导改进。
- 离线指标只作筛选：优先看 val action error（ABC r=−0.89）与分级分数，不要只看 val loss（r=−0.04）或 MSE（新物体泛化仅 r=−0.73）。

### 报告模板（可直接抄）

```text
模型：
  - 名称 / checkpoint / 训练数据与阶段（是否包含评测任务，是否 co-train 仿真数据）
评测配置：
  - benchmark 名称与版本/commit；任务数与任务列表
  - rollouts 次数、随机种子、初始状态集（固定/采样）、最大步数
  - 成功判定（自动/人工 rubric）
  - 观测预处理（分辨率、相机、旋转、是否含状态）
  - 动作空间与归一化统计量
  - 硬件、控制频率、推理延迟
结果：
  - 每任务/每套件成功率 ± 方差；总分
  - 子阶段成功率、错误事件、失败案例
  - 复现脚本 / 日志链接
```

### 工程约定

- 固定并记录环境、数据、代码版本；用 Docker 隔离每个 benchmark 的依赖；用分片 + 批量推理控制成本（harness 的 47× 加速来自这两层）。
- 用真实视频帧/轨迹在仿真里回放，先排查动作映射、相机对齐、旋转表示是否一致，再怀疑策略（SimplerEnv 的调试脚本就是范例）。
- 每次评测保存 per-episode 记录（状态、动作、视频、结果），而不是只留一个总分。

## 九、局限与未解问题

- **没有统一榜单**：策略、世界模型、真机 pairwise、不同仿真器的协议各异，跨论文数字不能直接比较；harness 汇总论文报告值也只是「中位数 + 分歧」。
- **扰动基准的边界**：[LIBERO-Plus](../datasets/libero-plus.md) 只覆盖原版 LIBERO 任务的系统扰动，任务种类和新物体有限；真实世界的物理/接触/延迟变化更复杂。
- **RoboLab 的口径**：论文 v1 主结果用 80 任务子集（35 simple/28 moderate/16 complex），后来项目页口径是 120 任务；real-vs-sim 只在 6 个简单任务上对比；策略池只覆盖 DROID 训练的部分策略。
- **真机 pairwise 的代价**：RoboArena 的 oracle 由 progress 聚合而来，不是真正地面真值；DROID-only、操作-only、志愿者驱动，长期有 Goodhart 风险；小实验室很难获得足够跨机构样本。
- **世界模型的功能评测仍是代理链**：WorldArena 用 IDM 提取动作、VLM 判成功、RoboTwin 2.0 做底座；EWMScore 是 16 项等权算术平均，权重和维度选择本身带主观性；感知-功能 gap 的根因（动力学、可控性、奖励对齐）还没统一解释。
- **基准污染难检测**：预训练数据不透明，评测任务可能通过公开数据进入训练；目前多数论文只做零样本/微调口径说明，缺少系统化的泄漏审计。
- **评测成本**：真机评测仍是瓶颈；real-to-sim 降低成本的代价是确定性下降，sim-real 相关性往往只在少数任务/checkpoint 上验证（ABC 3 任务 12 checkpoint；RoboLab 6 任务）。

## 相关笔记

- 基准与仿真：[LIBERO](../datasets/libero.md)、[LIBERO-Plus](../datasets/libero-plus.md)、[CALVIN](../datasets/calvin.md)、[RLBench](../datasets/rlbench.md)、[RoboLab](../datasets/robolab.md)、[RoboArena](../datasets/roboarena.md)、[WorldArena](../datasets/worldarena.md)、[SAPIEN](../datasets/sapien.md)、[RoboCasa](../datasets/robocasa.md)、[RoboTwin 2](../datasets/robotwin-2.md)
- 评测工具与代码：[SimplerEnv](../code/simpler-env.md)、[vla-evaluation-harness](../code/vla-evaluation-harness.md)、[robosuite](../code/robosuite.md)、[ManiSkill](../code/maniskill.md)
- 论文与模型：[OpenVLA](../papers/2024-openvla.md)、[Data Scaling Laws](../papers/2024-data-scaling-laws.md)、[HPT](../papers/2024-hpt.md)、[PerAct](../papers/2022-peract.md)、[ABC-130K](../datasets/abc-130k.md)
- 其他专题：[数据](data.md)、[VLA 概述](vla.md)、[VLA 的动作输出方式](action-output.md)、[WAM 概述](wam.md)、[软件基础设施 2026 更新](infrastructure.md)

## 来源

本笔记是仓库内专题综述，所有数字与事实均转引自上述单篇笔记；各笔记标注的原始来源包括：

- LIBERO（arXiv 2306.03310，v2）与代码仓库；LIBERO-Plus（arXiv 2510.13626）与 GitHub README 榜单（2026-12 抓取）；CALVIN（arXiv 2112.03227，RA-L 2022；HTML v4 / PDF v1）；RLBench（arXiv 1909.12271，v1）；RoboLab（arXiv 2604.09860，v1）；RoboArena（arXiv 2506.18123，v1）；WorldArena（arXiv 2602.08971，v1）；SimplerEnv（arXiv 2405.05941）；VLA Evaluation Harness（v0.9.0，main commit `6d76f0e`）；ABC-130K（arXiv 2606.27375）；Data Scaling Laws（arXiv 2410.18647，v1）。
- 具体版本、commit、表格口径和 2026-12-25 抓取时点以各单篇笔记的「来源」小节为准；引用前请核对原文。
