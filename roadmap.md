# 学习路线

面向工程师的路线：目标不是读完论文，而是能选型、能复现、能接进自己的机器人。

这个领域几个月就有新模型。路线分两层：**基础部分只读关键节点，主线跟着 2025–2026 年的模型走**。原来的路线把 ACT、Diffusion Policy、RT-1、RT-2 当主线，它们主要是 2022–2023 年的工作；这些方法现在仍有价值，但只作为理解概念的来源，不再作为学习主战场。

标记说明：`[x]` 表示已有笔记或已完成；复现情况在条目里单独注明。

## 阶段 1：基础节点

目标：知道每一代方法解决了什么问题，不逐篇复现。

- [x] **RT-2**（2023）：VLA 的起点，动作离散成语言 token。看它怎么把机器人数据混进 VLM 微调即可。笔记见 [papers/2023-rt2.md](papers/2023-rt2.md)。
- [x] **Diffusion Policy**（2023）：扩散模型做动作头，理解连续动作生成。笔记见 [papers/2023-diffusion-policy.md](papers/2023-diffusion-policy.md)。
- [x] **ACT**（2023）：动作块（action chunking）和模仿学习基础，后面 VLA 的动作块思路都来自这里。笔记见 [code/act.md](code/act.md)。
- [x] **OpenVLA**（2024）：开源 VLA 基线，离散 token 路线。笔记见 [papers/2024-openvla.md](papers/2024-openvla.md)，推理和微调尚未跑通。
- [x] **π0**（2024）：动作专家加流匹配，后面 π0.5、π1 和多数开源模型的结构起点，优先级高于 RT-1 和 Octo。笔记见 [models/pi0.md](models/pi0.md)。

## 阶段 2：当前主线（2025–2026）

按三条路线选型，每条至少读懂一篇，最好跑通一个：

| 路线 | 代表模型 | 工程看点 |
|---|---|---|
| 开源 VLA 微调 | OpenVLA / OpenVLA-OFT、SmolVLA、π0.5 | 当前最成熟的工程路线，关注显存、LoRA、推理速度、许可证 |
| 闭源或大厂方案 | π0.6、π0.7、π1、GR00T N1.7、GR00T 2 | 看数据配方、训练方法和评测口径，判断方向 |
| 世界动作模型（WAM） | DreamZero、GR00T 2 | 同时预测未来视频和动作，2026 年的新分支 |

已有笔记：

- [x] [π0.5](models/pi05.md)（2025-04，Physical Intelligence）：多源数据混合训练，openpi 开源。
- [x] [π1](models/pi1.md)（2026-12，Physical Intelligence）：动作原生预训练，闭源。
- [x] [GR00T N1.7](models/groot-n17.md)（2026）：NVIDIA 开源权重，支持商用。
- [x] [GR00T 2](models/groot2.md)（2026-11）：改为世界动作模型结构。
- [x] [DreamZero](models/dreamzero.md)（2026-02，NVIDIA）：WAM 代表工作。

待补笔记，按优先级：

- [x] [SmolVLA](models/smolvla.md)（2025-06，Hugging Face）：0.45B 参数，消费级显卡可微调，建议作为第一次动手的模型；笔记已完成，训练和推理待跑通。
- [x] **OpenVLA-OFT**（2025-02，RSS 2025）：连续动作块加并行解码，解决原始 OpenVLA 6 Hz 的硬伤；新项目用 OpenVLA 时应优先看这个。笔记见 [code/openvla-oft.md](code/openvla-oft.md)。
- [x] **π0.6 / π0.7**：强化学习后训练（π*0.6）、用结构化条件描述轨迹（π0.7）；闭源。笔记见 [models/pistar06.md](models/pistar06.md)、[models/pi07.md](models/pi07.md)。
- [x] **RT-2**（作为 VLA 概念来源，与阶段 1 同一条）：[papers/2023-rt2.md](papers/2023-rt2.md)。

## 阶段 3：动手跑通

目标：至少跑通一条端到端链路，能说清显存、延迟和成功率。

- [x] **用 LeRobot 跑通一个小任务**：2026-12-25 在 Apple M4 Pro / MPS 上跑通 SmolVLA 的 200 步冒烟微调和离线推理，记录见 [models/smolvla.md](models/smolvla.md)；完整 2 万步训练和实机 rollout 还没做。
- [ ] **复现一个开源 VLA 微调**：二选一——π0.5 的 LoRA（openpi，22.5 GB 显存起）或 OpenVLA 的 LoRA（单卡约 27 GB 起），在 LIBERO 或自己的小数据集上。
- [ ] **在 LIBERO 或 SimplerEnv 上复现一组公开分数**，记录环境、依赖版本和随机种子。
- [ ] **测一次推理延迟和显存**：对比 bf16 / int4，记录 GPU 型号和 Hz（OpenVLA 论文给的基线是 RTX 4090 上约 6 Hz）。
- [ ] 把跑通的结果回填到对应笔记的“复现情况”，并更新本页进度记录。

## 阶段 4：专题深入

每个专题在 `topics/` 下写一篇对比或综述。

已有：

- [x] [VLA 概述](topics/VLA概述.md)
- [x] [WAM 概述](topics/WAM概述.md)
- [x] [RUA 概述](topics/RUA概述.md)
- [x] [JEPA 概述](topics/JEPA概述.md)
- [x] [System 0/1/2 三层架构](topics/System-0-1-2三层架构.md)

待写，按价值排序：

- [x] [VLA 的动作输出方式](topics/动作输出方式.md)：离散 token、diffusion、flow matching，串联 RT-2、OpenVLA、Octo、π0、π0.5、SmolVLA。
- [x] [**数据**](topics/数据.md)：采集成本、遥操作方案、清洗与混合配比、跨本体泛化（Open X-Embodiment、DROID）。
- [x] [**评测**](topics/评测.md)：LIBERO、SimplerEnv、真机评测的差异，以及为什么基准分数不能直接对应真机。
- [x] [**仿真到现实**](topics/仿真到现实.md)：四条通道、gap 来源、域随机化/real-to-sim/延迟匹配/混合训练与可信度。
- [x] [**灵巧操作与双臂**](topics/灵巧操作与双臂.md)：任务、手型与平台、真机/人类/合成数据、方法与评测口径。
- [x] [**人形机器人**](topics/人形机器人.md)：全身控制、数据、平台与评测。
- [x] [**世界模型和 WAM 的关系**](topics/世界模型与WAM的关系.md)：在 [WAM 概述](topics/WAM概述.md) 基础上细化。
- [x] [**硬件与传感器**](topics/硬件与传感器.md)：深度相机、力觉、触觉（含 2026 触觉基础模型 FTP-1/𝒩₀）、数采硬件与厂商生态（据 Embodied-AI-Guide 硬件篇整理）。
- [x] [**控制与机器人学基础**](topics/控制与机器人学基础.md)：PID/LQR/MPC/阻抗、FK/IK、SLAM、ROS 2、WBC 入门路径与动作重定向（据 Embodied-AI-Guide 控制篇整理）。
- [x] [**软件基础设施 2026 更新**](topics/软件基础设施.md)：Newton / MuJoCo Warp / mjlab 物理后端洗牌、2026 新基准与数据集、LeRobot / XPolicyLab 工具链（据 Embodied-AI-Guide 基础设施篇整理）。

入门导读与资源：[Embodied-AI-Guide 导读](resources/embodied-ai-guide.md)（术语速查、按背景学习路线、新人 FAQ、社区/会议/论文列表/趋势报告）。

## 阶段 5：读源码

每个仓库写一篇 `code/` 笔记，说明目录结构、数据流和自己借鉴到的实现。

- [x] [LeRobot](code/lerobot.md)
- [x] [openpi](code/openpi.md)
- [x] [OpenVLA](code/openvla.md)
- [x] [OpenVLA-OFT](code/openvla-oft.md)
- [x] [Isaac-GR00T](code/isaac-groot.md)
- [x] [Octo](code/octo.md)
- [x] [robosuite](code/robosuite.md)
- [x] [ACT / act-plus-plus](code/act.md)
- [x] [SimplerEnv](code/simpler-env.md)
- [x] [vla-evaluation-harness](code/vla-evaluation-harness.md)
- [x] [RDT-1B](code/rdt.md)
- [x] [legged_gym](code/legged-gym.md)
- [x] [rsl_rl](code/rsl-rl.md)
- [x] [unitree_rl_gym](code/unitree-rl-gym.md)
- [x] [unitree_rl_lab](code/unitree-rl-lab.md)
- [x] [ManiSkill](code/maniskill.md)
- [x] [DreamZero](code/dreamzero.md)
- [x] [LeRobot 深度阅读：数据集格式、processor 流水线、rollout 延迟补偿](code/lerobot-deep.md)

## 阶段 6：输出

- [ ] 选一个小数据集微调一个开源 VLA，记录完整过程和踩坑。
- [x] [**开源 VLA 选型对比**](topics/开源VLA选型对比.md)：显存、延迟、微调成本、许可证。
- [x] [**公司技术路线对比**](topics/公司技术路线对比.md)，已有公司笔记：[Physical Intelligence](companies/物理智能.md)、[NVIDIA](companies/英伟达.md)、[宇树](companies/宇树科技.md)、[智元](companies/智元机器人.md)。国内补充：[银河通用](companies/银河通用.md)、[星海图](companies/星海图.md)、[智平方](companies/智平方.md)、[千寻智能](companies/千寻智能.md)、[自变量机器人](companies/自变量机器人.md)、[星动纪元](companies/星动纪元.md)、[它石智航](companies/它石智航.md)、[优必选](companies/优必选.md)、[加速进化](companies/加速进化.md)、[傅利叶](companies/傅利叶.md)、[众擎机器人](companies/众擎机器人.md)、[云深处](companies/云深处.md)、[小鹏机器人](companies/小鹏机器人.md)、[松延动力](companies/松延动力.md)、[逐际动力](companies/逐际动力.md)、[越疆科技](companies/越疆科技.md)、[优艾智合](companies/优艾智合.md)。国内创业公司补充：[乐聚智能](companies/乐聚智能.md)、[星尘智能](companies/星尘智能.md)、[开普勒](companies/开普勒机器人.md)、[原力灵机](companies/原力灵机.md)、[灵初智能](companies/灵初智能.md)、[穹彻智能](companies/穹彻智能.md)、[维他动力](companies/维他动力.md)、[灵心巧手](companies/灵心巧手.md)、[戴盟机器人](companies/戴盟机器人.md)、[帕西尼感知](companies/帕西尼感知.md)。2026-12-28 按行业榜单补充：[璇玑动力](companies/璇玑动力.md)、[具微科技](companies/具微科技.md)、[鹿明机器人](companies/鹿明机器人.md)、[非夕科技](companies/非夕科技.md)、[临界点](companies/临界点.md)、[擎朗智能](companies/擎朗智能.md)、[微亿智造](companies/微亿智造.md)、[Sharpa](companies/Sharpa.md)。

## 未来计划

- [future.md](future.md)：来自 [awesome-rua-vla-wam](https://github.com/DravenALG/awesome-rua-vla-wam) 全部星标条目的待读/待写清单（98 项，按 RUA / VLA / WAM / 世界模型 / 策略 / 运动控制 / LAM / HAP / 数据集 / 第一人称人类数据 / 评测基准 / 物理引擎 / 软件分类）。2026-12-25 已全部完成（98/98），每篇均有对应笔记。

## 进度记录

| 日期 | 完成内容 | 备注 |
|---|---|---|
| 2026-12-25 | VLA、WAM、RUA、JEPA 四篇方向概述 | `topics/` |
| 2026-12-25 | LeRobot、openpi 两篇代码笔记 | `code/`，只读了源码 |
| 2026-12-25 | π0.5、π1、GR00T N1.7、GR00T 2、DreamZero、SmolVLA 模型笔记 | `models/` |
| 2026-12-25 | OpenVLA 论文笔记 | `papers/2024-openvla.md`，尚未跑通 |
| 2026-12-25 | SmolVLA 200 步冒烟微调 + 离线推理（M4 Pro / MPS） | 记录见 `models/smolvla.md`；未接实机 |
| 2026-12-25 | 专题：VLA 的动作输出方式 | `topics/动作输出方式.md` |
| 2026-12-25 | 数据集：LIBERO | `datasets/libero.md` |
| 2026-12-25 | 数据集：Open X-Embodiment | `datasets/open-x-embodiment.md` |
| 2026-12-25 | 代码：Isaac Lab、MuJoCo | `code/isaac-lab.md`、`code/mujoco.md` |
| 2026-12-25 | future.md 清单 98 条全部写完（RUA 9、VLA 17、WAM 20、世界模型 6、策略 10、运动控制 3、LAM 5、HAP 3、机器人数据集 4、第一人称人类数据 4、评测基准 11、物理引擎 3、软件与硬件 3） | 逐篇提交并推送 |
| 2026-12-25 | roadmap 回填 ACT、OpenVLA-OFT 已有笔记 | `code/act.md`、`code/openvla-oft.md` |
| 2026-12-25 | 专题：数据（采集成本、遥操作、清洗混合、跨本体泛化） | `topics/数据.md`，未运行 |
| 2026-12-25 | 专题：评测（仿真基准、real-to-sim、真机评测、世界模型评测） | `topics/评测.md`，未运行 |
| 2026-12-25 | 专题：仿真到现实（gap、域随机化、real-to-sim、混合训练） | `topics/仿真到现实.md`，未运行 |
| 2026-12-25 | 专题：灵巧操作与双臂（任务、手型、数据与方法、评测） | `topics/灵巧操作与双臂.md`，未运行 |
| 2026-12-25 | 代码：OpenVLA、OpenVLA-OFT、Isaac-GR00T、Octo、robosuite、ACT/act-plus-plus、SimplerEnv、vla-evaluation-harness、RDT-1B、legged_gym、rsl_rl、unitree_rl_gym、unitree_rl_lab、ManiSkill | 阶段 1/2 仓库，均只读源码 |
| 2026-12-25 | 模型：π0 | `models/pi0.md`，基于论文 v4 和 openpi 源码，未运行 |
| 2026-12-25 | 论文：RT-2 | `papers/2023-rt2.md`，闭源，未运行 |
| 2026-12-25 | 论文：Diffusion Policy | `papers/2023-diffusion-policy.md`，未运行 |
| 2026-12-25 | 模型：π0.7 | `models/pi07.md`，闭源，未运行 |
| 2026-12-25 | 模型：π*0.6（RECAP） | `models/pistar06.md`，闭源，未运行 |
| 2026-12-25 | 论文：FAST 动作分词器 | `papers/2025-fast.md`，未运行 |
| 2026-12-25 | 论文 + 代码：SimpleVLA-RL | `papers/2025-simplevla-rl.md`，读论文和源码，未运行 |
| 2026-12-25 | 模型：Cosmos Policy | `models/cosmos-policy.md`，未运行 |
| 2026-12-25 | 模型：Fast-WAM | `models/fast-wam.md`，未运行 |
| 2026-12-25 | 模型：LingBot-VA | `models/lingbot-va.md`，未运行 |
| 2026-12-25 | 数据集/基准：RoboTwin 2.0 | `datasets/robotwin-2.md`，未运行 |
| 2026-12-25 | 基准：LIBERO-Plus | `datasets/libero-plus.md`，未运行 |
| 2026-12-25 | 基准：RoboCasa | `datasets/robocasa.md`，未运行 |
| 2026-12-25 | 数据集：DROID | `datasets/droid.md`，未使用数据训练 |
| 2026-12-25 | 数据集：AgiBot World | `datasets/agibot-world.md`，未使用数据训练 |
| 2026-12-25 | 模型：SONIC | `models/sonic.md`，未运行 |
| 2026-12-25 | 数据采集与硬件：UMI | `datasets/umi.md`，未复现 |
| 2026-12-25 | 论文：Code as Policies | `papers/2022-code-as-policies.md` |
| 2026-12-25 | 论文：SayCan | `papers/2022-saycan.md` |
| 2026-12-25 | 论文：Inner Monologue | `papers/2022-innermonologue.md` |
| 2026-12-25 | 论文：ProgPrompt | `papers/2022-progprompt.md` |
| 2026-12-25 | 论文：VoxPoser | `papers/2023-voxposer.md` |
| 2026-12-25 | 论文：ReKep | `papers/2024-rekep.md` |
| 2026-12-25 | 论文：Zero-Shot Planner | `papers/2022-zero-shot-planner.md` |
| 2026-12-25 | 论文：X-Harness | `papers/2026-x-harness.md`，未运行 |
| 2026-12-25 | 论文：PEAR | `papers/2026-pear.md`，未运行 |
| 2026-12-25 | 模型：Xiaomi-Robotics-1 | `models/xiaomi-robotics-1.md`，未运行 |
| 2026-12-25 | 模型：MolmoAct 2 | `models/molmoact2.md`，未运行 |
| 2026-12-25 | 模型：VLANeXt | `models/vlanext.md`，未运行 |
| 2026-12-25 | 论文：Gemini Robotics | `papers/2025-gemini-robotics.md`，未运行 |
| 2026-12-25 | 论文：TinyVLA | `papers/2024-tinyvla.md`，未运行 |
| 2026-12-25 | 论文：3D-VLA | `papers/2024-3d-vla.md`，未运行 |
| 2026-12-25 | 模型：Cosmos 3 | `models/cosmos3.md`，未运行 |
| 2026-12-25 | 模型：Kairos | `models/kairos.md`，未运行 |
| 2026-12-25 | 模型：UWM | `models/uwm.md`，未运行 |
| 2026-12-25 | 模型：UVAM（UVA） | `models/uvam.md`，未运行 |
| 2026-12-25 | 模型：GR-1 | `models/gr1.md`，未运行 |
| 2026-12-25 | 模型：UniPi | `models/unipi.md`，未运行 |
| 2026-12-25 | 论文：DreamerV3 | `papers/2023-dreamerv3.md`，未运行 |
| 2026-12-25 | 论文：DayDreamer | `papers/2022-daydreamer.md`，未运行 |
| 2026-12-25 | 论文：Diffuser（Diffusion Planning） | `papers/2022-diffuser.md`，未运行 |
| 2026-12-25 | 论文：DreamerV2 | `papers/2021-dreamerv2.md`，未运行 |
| 2026-12-25 | 论文：SimPLe | `papers/2019-simple.md`，未运行 |
| 2026-12-25 | 论文：Dreamer | `papers/2020-dreamer.md`，未运行 |
| 2026-12-25 | 论文：PlaNet | `papers/2019-planet.md`，未运行 |
| 2026-12-25 | 论文：World Models | `papers/2018-world-models.md`，未运行 |
| 2026-12-25 | 论文：Dyna | `papers/1991-dyna.md`，未运行 |
| 2026-12-25 | 模型：Mundo | `models/mundo.md`，未运行 |
| 2026-12-25 | 模型：Puffin-World | `models/puffin-world.md`，未运行 |
| 2026-12-25 | 模型：DreamDojo | `models/dreamdojo.md`，未运行 |
| 2026-12-25 | 模型：Cosmos | `models/cosmos.md`，未运行 |
| 2026-12-25 | 模型：Genie | `models/genie.md`，未运行 |
| 2026-12-25 | 论文：ACVP | `papers/2015-acvp.md`，未运行 |
| 2026-12-25 | 论文：Data Scaling Laws | `papers/2024-data-scaling-laws.md`，未运行 |
| 2026-12-25 | 论文：HPT | `papers/2024-hpt.md`，未运行 |
| 2026-12-25 | 论文：DP3 | `papers/2024-dp3.md`，未运行 |
| 2026-12-25 | 论文：RT-1 | `papers/2022-rt1.md`，未运行 |
| 2026-12-25 | 论文：PerAct | `papers/2022-peract.md`，未运行 |
| 2026-12-25 | 论文：DAgger | `papers/2010-dagger.md`，未运行 |
| 2026-12-25 | 论文：SuperMimic | `papers/2026-supermimic.md`，未运行 |
| 2026-12-25 | 论文：DeepMimic | `papers/2018-deepmimic.md`，未运行 |
| 2026-12-25 | 模型：LAPA | `models/lapa.md`，未运行 |
| 2026-12-25 | 模型：GR00T N1 | `models/gr00t-n1.md`，未运行 |
| 2026-12-25 | 模型：LAPO | `models/lapo.md`，未运行 |
| 2026-12-25 | 模型：LARA | `models/lara.md`，未运行 |
| 2026-12-25 | 模型：Latent Action World Models In The Wild | `models/latent-action-worlds.md`，未运行 |
| 2026-12-25 | 模型：EgoScale | `models/egoscale.md`，未运行 |
| 2026-12-25 | 模型：Emergence of Human to Robot Transfer in VLA | `models/human-robot-transfer-vla.md`，未运行 |
| 2026-12-25 | 模型：EgoVLA | `models/egovla.md`，未运行 |
| 2026-12-25 | 数据集：ABC-130K | `datasets/abc-130k.md`，未运行 |
| 2026-12-25 | 数据集：Open-AoE | `datasets/open-aoe.md`，未运行 |
| 2026-12-25 | 数据集：EgoDex | `datasets/egodex.md`，未运行 |
| 2026-12-25 | 数据集：Ego4D | `datasets/ego4d.md`，未运行 |
| 2026-12-25 | 数据集：Something-Something v2 | `datasets/something-something-v2.md`，未运行 |
| 2026-12-25 | 基准：RoboLab | `datasets/robolab.md`，未运行 |
| 2026-12-25 | 基准：WorldArena | `datasets/worldarena.md`，未运行 |
| 2026-12-25 | 基准：RoboArena | `datasets/roboarena.md`，未运行 |
| 2026-12-25 | 基准：CALVIN | `datasets/calvin.md`，未运行 |
| 2026-12-25 | 仿真环境：SAPIEN | `datasets/sapien.md`，未运行 |
| 2026-12-25 | 基准：RLBench | `datasets/rlbench.md`，未运行 |
| 2026-12-25 | 物理引擎：NVIDIA PhysX | `code/physx.md`，未运行 |
| 2026-12-25 | 物理引擎：PyBullet | `code/pybullet.md`，未运行 |
| 2026-12-25 | 软件：ROS / ROS 2 | `code/ros.md`，未运行 |
| 2026-12-26 | 专题：System 0/1/2 三层架构（三条来源、代表系统、层间接口、选型） | `topics/System-0-1-2三层架构.md`，调研文档 |
| 2026-12-26 | 专题：人形机器人、世界模型与 WAM 的关系 | `topics/人形机器人.md`、`topics/世界模型与WAM的关系.md`，均未运行 |
| 2026-12-26 | 代码：DreamZero、LeRobot 深度阅读（v3 数据集、processor、RTC 延迟补偿） | `code/dreamzero.md`、`code/lerobot-deep.md`，均只读源码/文档 |
| 2026-12-26 | RUA 待写单篇：OpenRUA、uni-robot-agent、Fast-RUA；基准：RoboDojo、RoboWild | `papers/2026-openrua.md`、`papers/2026-uni-robot-agent.md`、`papers/2026-fast-rua.md`、`datasets/robodojo.md`、`datasets/robowild.md`，均未运行 |
| 2026-12-26 | 国内具身智能公司笔记：智平方、银河通用、星海图、千寻智能、自变量、星动纪元、它石智航、优必选、加速进化 | `companies/`，基于公开报道与公司披露，未实地调研 |
| 2026-12-26 | 国内具身智能公司笔记：傅利叶、众擎机器人、云深处、小鹏机器人、松延动力、逐际动力、越疆科技、优艾智合 | `companies/`，含 IPO/招股书媒体转述与第三方份额，未实地调研 |
| 2026-12-26 | 整理 Embodied-AI-Guide：硬件与传感器、控制与机器人学基础、软件基础设施 2026 更新三篇专题 + 导读与社区资源 | `topics/硬件与传感器.md`、`topics/控制与机器人学基础.md`、`topics/软件基础设施.md`、`resources/embodied-ai-guide.md`，仅整理公开资料，未实测 |
| 2026-12-26 | 补齐数据集/仿真器：Habitat-Sim、Habitat-Lab | `datasets/habitat-sim.md`、`datasets/habitat-lab.md`，按模板整理，未安装运行；注明 Meta 在 v0.3.4 后停止官方维护、habitat-sim 已归档 |
| 2026-12-28 | 专题：公司技术路线对比（21 家公司模型/数据/开源/落地对比） | `topics/公司技术路线对比.md`，基于公司笔记与公开口径，未实地调研 |
| 2026-12-28 | 专题：开源 VLA 选型对比（显存、延迟、微调成本、许可证） | `topics/开源VLA选型对比.md`，基于模型/代码/评测笔记整理，未系统运行 |
| 2026-12-28 | 国内具身智能创业公司笔记（新增 10 家）：乐聚智能、星尘智能、开普勒、原力灵机、灵初智能、穹彻智能、维他动力、灵心巧手、戴盟机器人、帕西尼感知；公司技术路线对比同步扩充至 31 家 | `companies/`、`topics/公司技术路线对比.md`，基于公开报道、公司官网/公告与媒体转述，未实地调研 |
| 2026-12-28 | 按具身智能榜单/独角兽榜补充 8 家公司笔记：璇玑动力、具微科技、鹿明机器人、非夕科技、临界点、擎朗智能、微亿智造、Sharpa；公司技术路线对比扩充至 39 家 | `companies/`、`topics/公司技术路线对比.md`，基于 2026 年企业榜、IT桔子/钛媒体榜单及公开报道，未实地调研 |
