---
type: topic
tags: [humanoid, whole-body-control, loco-manipulation, system-0, motion-tracking, overview]
created: 2026-12-26
updated: 2026-12-26
---

# 人形机器人：全身控制、数据、平台与评测

人形机器人是具身智能里“身体最复杂”的一条线：双足不稳定、自由度多（常见 20–70+ DoF）、移动与操作强耦合、接触丰富、真机数据昂贵。它也是 [System 0/1/2](system-0-1-2.md) 三层架构落地最集中的场景：Helix 02 的 1 kHz S0、SONIC 的 50 Hz 全身追踪、HoloMotion 的端侧 300 Hz 小脑，都落在“人形/全身控制”上。

本笔记横向整理这条线的**控制栈、方法、数据、平台、评测和产业现状**，重点回答三个问题：

1. 人形的全身控制器现在怎么做，接口是什么；
2. 上层 VLA/规划器怎么和人形控制器对接；
3. 哪些数字和说法是公开自报、哪些还不能横向比较。

材料来自本仓库已有笔记（[SONIC](../models/sonic.md)、[System 0/1/2](system-0-1-2.md)、[灵巧操作与双臂](dexterous-bimanual.md)、[GR00T 2](../models/groot2.md)、[宇树](../companies/unitree.md)、[智元](../companies/agibot.md) 等）以及 2026-12-26 前的公开论文、厂商页面和媒体报道。**各厂商参数和演示口径差异很大，很多是自报或媒体转述，我没有独立核实，也没有运行任何系统。**

## 一、人形为什么难

| 难点 | 具体表现 | 工程后果 |
|---|---|---|
| 双足不稳定 | 支撑面小，重心、接触、步态时刻变化 | 需要 100 Hz–1 kHz 的平衡/接触控制，不能只靠慢速 VLA |
| 高自由度 | 常见 19–76 DoF，手部再叠加 6–22 DoF | 动作空间大、探索难、数据维度高；HumanoidBench 里加一对 Shadow 手后动作空间到 61 维 |
| 移动+操作耦合 | 边走边拿、蹲下、用脚踩踏板、用髋关门 | 传统“走—停—抓—再走”状态机切换慢、不自然 |
| 接触与力 | 手、脚、髋、腿都可能接触；需要触觉/力反馈 | 仅视觉不够；反射和安全层要绕过慢策略 |
| 数据昂贵 | 全身遥操作需要多个操作员、设备复位 | 真机数据规模远小于桌面操作；推动人类第一视角/全身数据 |
| 评测难 | 真机成本高、危险、方差大；仿真与真机有差距 | 没有统一榜单；仿真基准只能作参考 |

对比桌面固定臂：固定臂通常只需要 S1（VLA）+ 经典 PD/IK 伺服；人形的移动操作、接触丰富任务和自然全身动作，才更迫切需要**学习型全身控制器（S0）**和**分层接口**。

## 二、控制栈与接口

### 1）三层架构在人形上的映射

| 层 | 人形上的职责 | 典型频率 | 代表系统 |
|---|---|---|---|
| System 2 | 任务理解、长程规划、场景/语言推理 | 1–10 Hz 或按需触发 | Helix 02 S2、GO-2 慢系统、HoloAgent/HoloBrain |
| System 1 | 视觉运动策略、动作块、全身/上半身目标 | 10–200 Hz | Helix 02 S1（200 Hz 全身关节目标）、SONIC 上的 GR00T N1.5、HoloBrain |
| System 0 | 平衡、接触、全身协调、反射与安全 | 100–1000 Hz | Helix 02 S0（10M，1 kHz）、HOVER、SONIC、HoloMotion、经典 PD/MPC/阻抗控制 |

细节和选型见 [System 0/1/2 三层架构](system-0-1-2.md)。人形场景里要特别注意：**不是所有系统都有 learned S0**；很多系统只有“VLA + 传统全身控制器”，或者把 S0 叫成“小脑”但与 S1 混用。

### 2）上层给下层的命令空间

人形全身控制器的接口大致有五类，来自 [HOVER](../models/sonic.md) 等工作的分类和后续发展：

| 命令类型 | 内容 | 典型用途 | 代表 |
|---|---|---|---|
| 根节点/速度指令 | 根速度、高度、朝向角 | 导航、不平地面行走 | HOVER root tracking 模式、SONIC 实时规划器 |
| 局部关节角 | 各关节目标角度 | 影子模仿、上身操作、表达性动作 | Helix 02 S1 输出全身关节目标；HOVER joint angle 模式 |
| 运动学位置/关键点 | 头部、双手、腰部等刚体点的 3D 位置 | 遥操作、loco-manipulation | HOVER kinematic position 模式；HoloMotion-2 稀疏控制点 |
| 运动 token | 离散或连续潜变量，由控制器解码成全身动作 | 让 VLA 直接预测低维目标 | SONIC 64 维 FSQ 通用动作 token；HUMANO 的 SONIC-based motion-latent 接口 |
| 动作块/轨迹 | 未来多步关节目标或末端轨迹 | 动作块策略直接输出 | π 系列、GR00T、ACT/Diffusion 等；HoloMotion-2 同时支持稠密轨迹与稀疏点 |

一个重要的工程趋势是：**接口越稀疏，上层越轻；接口越稠密，精度越高但规划负担越重**。SONIC 的直接对比是 VLA 预测 64 维 token 平均 68%，预测显式 SMPL 姿势只有 27%；HoloMotion-2 把控制点从 14 个减到 5 个，Human Tracker 成功率从 76.78% 只降到 75.92%（厂商自报）。

## 三、全身控制方法

### 1）运动追踪作为预训练任务

**核心思路**：把“模仿人体动作”作为人形控制的通用预训练目标。动作捕捉数据每帧给出完整姿态，监督密集、不用手工设计奖励；模型、数据、算力都能 scaling。之后用上层规划器、VLA 或人类遥操作给参考动作，控制器负责平衡和全身协调。

| 工作 | 单位/时间 | 本体 | 关键做法 | 关键数字/结论 |
|---|---|---|---|---|
| **HOVER**（ICRA 2025，arXiv:2410.21229） | NVIDIA GEAR + CMU 等 | Unitree H1，19 DoF | 先用 PPO 训练“特权 Oracle”追踪重定向后的 AMASS 全身动作，再用 DAgger 动作级蒸馏到学生策略；学生输入加 mode mask + sparsity mask，一个策略覆盖 15+ 控制模式（根速度/关节角/运动学位置） | 1.5M 参数；论文称在 4 种已有模式下多数指标优于单独训练的 specialist；**论文把自动模式切换列为未来工作** |
| **[SONIC](../models/sonic.md)**（arXiv:2511.07820，Science Robotics 2026） | NVIDIA GEAR | Unitree G1，29 DoF | 动作追踪 PPO + 三种指令模态（机器人动作/SMPL/混合关键点）编码到 64 维 FSQ 通用 token；模型=42M、数据=100M 帧、算力=128 GPU；通用 token 接 VLA | G1 真机 124 条动作 123 条成功；VLA 通过 64 维 token + 14 维手部关节接 GR00T N1.5，6 个任务平均 75%；训练成本约 21k GPU 小时 |
| **HoloMotion / HoloMotion-2**（地平线；HoloMotion-2 技术报告 arXiv:2611.41643，2026-12-01） | 地平线机器人实验室 | Unitree G1 真机演示 | 从动作跟踪器转向生成式运控基座：0.4B 稀疏 MoE + 流匹配；HoloMotion-2 支持时空稀疏控制点输入，5 步去噪同步完成动作生成与跟踪；再用可微世界模型做闭环物理 RL | 地平线称 HoloMotion-1 端侧 300 Hz；HoloMotion-2 端侧 6.4 ms（P99 7.8 ms，Jetson Orin NX）、控制 50 Hz；数据约 131 万段/2,971 小时；HumanTracker 平均 76.78%（DAgger 阶段 48.94%）；稠密下称优于 SONIC/1.1；已知短板：地面动作子集 28.66%，代码和权重待开放 |

**怎么理解这些数字**：SONIC 是公开论文+开源权重，可复现性较好；HOVER 更早、模型很小（1.5M），价值在“多模式统一”的设计；HoloMotion 是 2026 年底的厂商预印本，延迟和对比成绩主要是厂商口径，需等代码/权重开放后验证。

### 2）生成-追踪管线：从人类数据到全身动作

这类工作把“生成”和“追踪”拆开：上层模型根据视觉/语言生成人体动作，下层控制器负责重定向和平衡跟踪（仍属于 S2/S1 + S0 的分层）。

| 工作 | 时间 | 做法 | 数据 | 结果/状态 |
|---|---|---|---|---|
| **ZeroWBC**（arXiv:2603.09170） | 2026-03（v3 2026-06） | 微调 VLM，从第一视角图像+语言生成未来全身运动 token；解码成连续动作、重定向到人形；由通用交互式运动追踪策略执行；引入面向交互的追踪奖励，优先全局根节点和关键部位轨迹 | 人类第一视角视频 + 同步全身动作 + 文本 | 在 Unitree G1 上验证，无需机器人遥操作示范；采用“一次生成、开环追踪”，适合静态场景交互，动态闭环仍是限制 |
| **λ0 / HumanVerse**（arXiv:2610.18950，阿里高德 + ATH） | 2026-10 | 无本体全身采集（第一视角视频 + 同步身体/手部动作）；视角和手臂外观对齐、动作参考和控制器输入离线修正；三阶段训练得到全身移动操作基座模型 | **HumanVerse**：500 小时、32,993 条，覆盖家庭/商店/工厂/办公/室外；媒体称使用 Qwen3.5-2B VLM + SONIC 控制器 + BrainCo Revo2 手 | 论文称 SIMPLE 90.0%、真机移动操作 62.5%；去掉 HumanVerse mid-training 后真机掉到 22.5%（媒体转述）；代码 Apache 2.0，训练数据未开放 |
| **Ψ0**（南加州大学/上海 AI Lab，项目页与媒体） | 2026-03 | 先在 800 小时第一视角人类操作视频预训练，再用 30 小时人形机器人数据后训练流匹配动作专家 | 人类视频 + 少量人形数据 | 宣称开放训练管线、权重和推理引擎；本页未读论文，待单独核实 |

几个观察：

- **人类数据正在从“手部轨迹”扩展到“全身+移动”**。ZeroWBC 和 λ0 都把第一视角视频与全身动作配对；λ0 的数据规模到了 500 小时，采集效率宣称是机器人遥操作的 3.4 倍（厂商口径）。
- **重定向和对齐仍是精度瓶颈**。λ0 需要离线修正动作参考和控制器输入来减少末端误差；ZeroWBC 用交互式追踪奖励保住手和根节点。
- **Open-loop 生成 + 低频重规划**的延迟优势明显，但对动态扰动和接触的闭环能力有限；与上层 VLA 闭环或扩散策略结合是自然的下一步。

### 3）分层 VLA + 全身控制器

当前最成熟的人形移动操作范式是“上层策略出全身命令/运动 token，下层控制器执行”：

- **SONIC + GR00T N1.5**：VLA 预测 78 维动作（64 维通用 token + 14 维手部关节），覆盖 6 个真机任务（放苹果、拿胡萝卜、踩垃圾桶、拿汽水罐开踏板丢进去、电钻放盒搬到架子），平均成功率 75%。
- **HUMANO 基准**：所有策略统一通过 SONIC 的 64 维运动 token 接口对比，说明社区开始把“策略-控制器接口”当成标准协议来设计（见 [HUMANO](https://arxiv.org/abs/2611.41337)）。
- **HoloBrain / HWM + HoloMotion-2**：地平线称 HoloBrain-0.5 可以与 HoloMotion-2 闭环完成开冰箱取水、递送衣物、脚踩翻盖垃圾桶等任务；HoloMotion 内部有稀疏点接口，上层只给双手和腰部少量控制点。
- **π 系列/GR00T**：更多是通用 VLA，输出动作块或全身关节/末端目标；人形部署时仍依赖底层控制器跟踪（不一定有独立 learned S0）。

## 四、本体与平台

下面只列有公开信息、且和本仓库相关的平台。**参数来自厂商页面、官方新闻或媒体报道，口径不一，很多未独立核实**；“自由度/手部 DoF”一栏尤其容易因为是否含手、是否含头颈而冲突。

| 平台 | 时间 | 形态/参数（公开口径） | 软件/模型 | 产业进展 | 备注 |
|---|---|---|---|---|---|
| **Figure 03 + Helix 02** | Figure 03：2025-10；Helix 02：2026-01-27 | 约 1.68 m、约 60 kg；6 相机、掌心相机、指尖触觉（约 3 g 力）；无线充电；媒体对自由度口径不一（30 / 41 DoF，手部 16 DoF） | Helix 02：S2 慢推理；S1 200 Hz 全身关节目标；S0 10M 参数、1 kHz；>1,000 小时重定向人体运动 + 20 万并行环境仿真 RL；替代 109,504 行手写 C++ | 真实厨房连续约 4 分钟洗碗机任务；Figure 02 曾在宝马 Spartanburg 部署约 11 个月（媒体称装配 9 万余件、助力 3 万余台 X3）；闭源 | 2026-05 有媒体质疑其 33 小时直播存在人工操控，官方未公开日志；演示需谨慎看待 |
| **Tesla Optimus Gen-3** | 2026-05 报道启动量产 | 约 173 cm、57 kg、1.2 m/s、最大负载 20 kg；22 自由度手（报道）；2.3 kWh 电池；12 摄像头；HW4.0；第三方汇总另有 73 DoF/25 kg/6.5 km/h 等冲突数字 | 复用 FSD 纯视觉模型，端侧 HW4/AI5 | 弗里蒙特产线改造，设计年产能称 100 万台；上海工厂称投入 50 台内部总装测试；2026 下半年面向企业客户交付、2027 外部场景（媒体口径） | 官方财报/产线信息与媒体转述混杂；量产和部署规模以公司披露为准 |
| **小鹏 IRON** | 2026-09 产线启用；2026-11 科技日 | 官方：全身 76 DoF、单手 21 DoF、超过 1,500 个触点、核心区域触觉覆盖率 >80%；3 颗图灵 AI 芯片、有效算力 2,250 TOPS | 图灵具身智能架构：S2 认知决策、S1 运动策略、S0 实时执行，与硬件打通；VLA 3.0 / IRON VLM | 2026-08 机器人业务融资超 9 亿美元、投后估值超 63 亿美元；计划 2026 年底规模量产、2027-01 硬件量产、2027 Q1 门店导购 | 官方新闻口径；量产时间和实际可靠性仍需观察 |
| **宇树 Unitree** | G1 2024；H2 2026 | G1 常用于研究（29 DoF）；H2 约 1.82 m、68 kg、31 DoF（公司笔记）；H2 Plus 与 NVIDIA 合作，配 Sharpa Wave 触觉手 + Jetson AGX Thor | UnifoLM-WMA-0 / VLA-0 / WLA-1.0（6B，64 任务：54 桌面 + 10 全身）；开源 RL/仿真仓库 | 2026-08 科创板上市；2025 年人形出货 5,500+ 台；2026 H1 约 5,900 台（SAG 经媒体转述） | 详见 [宇树](../companies/unitree.md) |
| **智元 AgiBot** | 2026 | 远征 A2/A3/A3 Ultra（全尺寸双足）、灵犀 X2（轻量双足）、精灵 G2（轮式双臂）、酷拓四足 | GO-1（ViLLA）、GO-2（异步双系统，LIBERO 98.5%，媒体口径）、GO-3 Preview、GE 系列世界动作模型 | 2026 H1 出货 9,700 台、份额约 44%（SAG）；精灵 G2 在龙旗 3C 产线 7×24 双班 | 详见 [智元](../companies/agibot.md)；参数以官网为准 |
| **优必选 UBTech** | Walker S2：2025-07；U1：2026-06 | Walker S2：52 DoF、176 cm、73 kg、15 kg 负载、2 m/s、3 分钟热插拔换电；U1：88 DoF、消费级超仿生人形 | Thinker（公司称开源）、Thinker-VLM/VLA、Thinker-WM、群脑网络 2.0 + Co-Agent | 2025 年全尺寸人形销量 1,079 台、收入 8.2 亿元；2026 Q3 全球出货份额 19.8% | 详见 [优必选](../companies/ubtech.md)；参数和销量以年报/公司披露为准 |
| 其他 | — | 傅利叶 GR-3、1X NEO、Agility Digit、Boston Dynamics Atlas、小米 CyberOne 等 | — | 各有工业/家庭/科研试点 | 本页未逐一核实参数，读公司材料时注意口径 |

国内其他具身智能公司单篇（2026-12-26 新增）：[银河通用](../companies/galbot.md)、[星海图](../companies/galaxea.md)、[智平方](../companies/ai2-robotics.md)、[千寻智能](../companies/spirit-ai.md)、[自变量机器人](../companies/x-square.md)、[星动纪元](../companies/robotera.md)、[它石智航](../companies/tars.md)、[加速进化](../companies/booster-robotics.md)、[傅利叶](../companies/fourier.md)、[众擎机器人](../companies/engineai.md)、[云深处](../companies/deep-robotics.md)、[小鹏机器人](../companies/xpeng-robotics.md)、[松延动力](../companies/noetix.md)、[逐际动力](../companies/limx-dynamics.md)、[越疆科技](../companies/dobot.md)、[优艾智合](../companies/youibot.md)。

**平台侧的三个判断**：

- **硬件继续分化**：全尺寸双足（Figure 03、Optimus、IRON、A2/H2）、轻量双足（G1、灵犀 X2）、轮式双臂（精灵 G2）并存。轮式/固定底盘在稳定性、成本和负载上更务实；双足的价值在“为人设计的环境”（台阶、坐凳、窄通道）。
- **触觉成为下一轮差异点**：Figure 03 指尖 3 g、IRON 触点覆盖 >80%、Optimus 报道中的指尖触觉阵列，都把触觉接入控制回路，而不只是安全急停。
- **演示视频 ≠ 可靠自主**：Figure 的 4 分钟厨房演示和 33 小时直播争议、各家的长程演示，都需要看是否连续运行、是否远程操控、是否有日志/失败率。产业上更可信的数字是宝马、龙旗这类有客户参与的部署，但同样多为厂商/媒体口径。

## 五、数据从哪来

| 数据类型 | 代表 | 规模/特点 | 作用与局限 |
|---|---|---|---|
| 全身动作捕捉 | SONIC；HoloMotion；BONES-SEED | SONIC 自采约 700 小时、超 1 亿帧；公开 BONES-SEED 142,220 条/约 288 小时/522 演员；HoloMotion 称约 131 万段/2,971 小时 | 训练全身追踪器的主力；动作质量高，但需要人体→机器人重定向，动作类别偏“表演” |
| 第一视角人类全身数据 | λ0/HumanVerse；ZeroWBC；EgoDex（手部为主）；GR00T 2 Human-1M | HumanVerse 500 小时/32,993 条/8,700 万姿态帧；ZeroWBC 用人类视频+同步全身动作+文本；GR00T 2 称 40 万+小时第一视角视频（10 万小时已开放） | 便宜、可规模化，覆盖移动+姿态+手；缺机器人动作、接触力，存在视角/形态/重定向差异 |
| 机器人遥操作 | SONIC VLA 任务数据；AgiBot World；ABC-130K；λ0 真机评测；HUMANO 仿真遥操作 | AgiBot World 100 万+条/2,976 小时；SONIC VLA 每任务 200–3,900 条；HUMANO 5,000 条 ID + 30,000 条 OOD 仿真示范；LocoManiLab 51.5 小时仿真遥操作 | 最贴近真机动作分布；采集贵、场景有限；全身遥操作尤其贵（ZeroWBC 称人形全身遥操作需 2 人 8 小时采约 100 条，而单人 2 小时可采约 300 条第一视角示范） |
| 仿真与合成 | HUMANO；LocoManiLab；Humanoid World；Isaac Lab/MuJoCo | HUMANO 90 场景/2K 资产/100 任务；Humanoid World 50 个真实场景重建 + 1K 资产 + 100 任务；LocoManiLab 234 任务/5 类家居场景 | 可规模化和做受控 OOD；接触、布料、液体、触觉和真实动力学仍有差距 |

**配比经验**：当前有效的人形配方大多是“人类视频/动捕预训练 → 少量真机/仿真数据对齐 → 目标任务微调”。例如 λ0 的三阶段、Ψ0 的 800 小时人类视频 + 30 小时人形数据、HUMANO 的仿真预训练提升下游。数据规模和多样性对结果的影响普遍大于单纯堆真机示范，但这也意味着**“人类数据 scaling law”目前多是各团队自报，跨工作的口径并不统一**。

## 六、评测与基准

| 基准/工作 | 时间 | 规模与设置 | 测什么 | 已知结论/注意点 |
|---|---|---|---|---|
| **HumanoidBench**（arXiv:2403.10506） | 2024-03 | MuJoCo；Unitree H1 + 双 Shadow 手；27 任务（12 运动 + 15 全身操作）；动作 61 维、观测 151 维；全身 448 个触觉 taxel；位置控制 50 Hz | RL 算法在长程、高维全身任务上的表现 | DreamerV3、TD-MPC2、SAC、PPO 等 flat RL 多数任务低于成功阈值；分层 RL（低层行走/到达技能 + 高层规划）明显更好；加灵巧手会显著拖慢学习 |
| **HUMANO**（arXiv:2611.41337） | 2026-11-30 | 100 任务/8 套件/90 场景/2K+ 资产；5K 同分布 + 30K OOD 示范；17.5K 评测 episode；7 种 OOD 设置（含语言变化）；统一 SONIC motion-latent 接口 | 通用人形移动操作策略的多任务和泛化 | 多任务仍比单任务难，但随示范规模提升；第三方解读列出 GR00T N1.7 ID 28.5%、π0.5 23.9%；传感器噪声和视角变化最伤；G1 初步 sim-to-real 可迁移 |
| **LocoManiLab**（arXiv:2610.30876） | 2026-10 | 234 个原子/组合任务、5 类家居场景、51.5 小时仿真遥操作；12 个策略 + 统一控制器，另 2 个策略 × 5 个控制器；视觉扰动等级 | 策略×控制器×数据的系统评测和真机部署 | 未见任务/场景成功率下降，视觉扰动越大越差；3 个仿真任务与真机设置接近，策略排名基本一致；强调“同一任务成功率”掩盖稳定性和用力差异 |
| **Humanoid World**（arXiv:2612.11498） | 2026-12-07 | 50 个真实家庭/酒店/餐厅/办公场景重建（LiDAR + 3DGS）；1K 资产（刚体/铰接/可变形/颗粒/液体）；100 任务（40 基础交互 + 20 灵巧 + 40 长程组合）；G1 / H2 | 从仿真到真实世界的长程全身移动操作 | 现有 IL/VLA/WAM 在长程和灵巧上仍吃力；G1 上基础交互可零样本迁移，长程组合需少量真机微调 |

**评测缺口**：

- **没有统一的公开真机榜单**。各家的任务、平台、遥操作数据、成功定义、trial 次数都不一致；HumanoidBench/HUMANO/LocoManiLab 都是仿真为主。
- **控制器的指标和策略的指标要分开报**：追踪类的 MPJPE-L、存活率、跟踪误差、力峰值、接触冲量、跌倒率；策略类的任务成功率、progress、步数、人工干预率。
- **长程任务和接触丰富任务是分水岭**：Humanoid World 和 HUMANO 都发现长程/灵巧/条件分支是主要失败源；仿真分数不能直接推到真机。
- **WAM/世界模型评测是另一条线**：WorldArena 评的是世界模型感知和功能，不是人形全身控制本身（见 [WorldArena](../datasets/worldarena.md)）。

## 七、产业与部署现状

- **工业先落地**：Figure 02 在宝马 Spartanburg 约 11 个月（媒体称装配 9 万余件、助力 3 万余台 X3）；Agility Digit 在电商仓储称完成超 10 万次托盘搬运（赛迪前瞻转述）；智元精灵 G2 在龙旗 3C 产线 7×24 双班；Optimus 优先在特斯拉内部工厂做总装/电池搬运测试。
- **家庭是长期目标**：Figure 03 明确定位家庭（软质包覆、无线充电、约 3 g 指尖触觉）、1X NEO 等也在做家庭；Helix 02 的厨房演示是当前最有代表性的长程自治样例，但仍是演示。
- **中国厂商进入量产和融资竞争**：宇树科创板上市，智元估值超 600 亿元并筹备港股，小鹏机器人首轮融资超 9 亿美元/估值超 63 亿美元；2026 H1 全球人形出货约 1.91 万台，智元 44%、宇树 31%（SAG 经媒体转述）。
- **对工程师的可用资源**：研究/复现主要围绕 Unitree G1/H1、H2 等开放平台，以及 SONIC、HOVER、Isaac Lab/MuJoCo、Unitree RL 仓库；Figure/Optimus/IRON 主要是闭源参考。

## 八、工程取舍与选型建议

### 1）要不要做人形

- **固定桌面操作**：人形性价比最低。用固定臂 + VLA + PD/IK 即可，HumanoidBench/HUMANO 的人形复杂性在这里是负担。
- **轮式双臂**：如果环境不是为人设计、不需要上下楼/台阶，轮式底盘稳定、成本低，适合导览/零售/3C 工位。
- **双足人形**：只有在“为人设计的环境”、需要移动+操作一体化、或需要人类运动数据和人类形态迁移时才值得；代价是控制和数据成本高一个量级。

### 2）控制器选型

| 需求 | 建议路线 | 代表/备注 |
|---|---|---|
| 快速控制/导航/遥操作，需要统一多模式 | 多模式运动追踪控制器（HOVER 类） | 模型小、部署简单；模式切换需上层指定，自动切换未解决 |
| 通用全身动作追踪 + 开源可复现 | SONIC 类（动作追踪 + 通用 token） | 提供权重、部署栈和训练代码；训练成本高（约 21k GPU 小时，微调建议 64 卡） |
| 端侧实时、生成式稀疏控制 | HoloMotion 类 | 0.4B MoE、5 步流匹配、6.4 ms 端侧（厂商口径）；代码/权重待开放；地面动作弱 |
| 不需要高动态、只需稳定移动/简单操作 | 经典 MPC/全身控制 + PD/阻抗 | 可验证、可解释、安全边界清晰；复杂接触/非结构化环境需学习型提升 |
| 上层想直接预测全身动作 | 让上层输出运动 token/稀疏控制点 | SONIC 64 维 token、HUMANO 统一接口；比显式 SMPL 更适合 VLA |

### 3）数据策略

- **先 backbone 再任务**：人体动捕/第一视角全身数据做预训练，再用真机或仿真对齐与微调；不要一开始就只采目标任务真机数据。
- **数据采集按接口设计**：如果上层最终输出运动 token/稀疏点，采集时就要保证全身同步和重定向质量；如果需要高精度接触，必须补真机/触觉数据。
- **人类数据不是免费午餐**：需要视角匹配、手臂/形态对齐、重定向和末端误差修正（λ0 的离线修正、ZeroWBC 的交互式追踪奖励）。

### 4）上线前的检查清单

- 控制器和上层接口是否稳定：命令频率、动作块长度、观测延迟、模式切换是否平滑？
- S0 是否匹配真机：换本体/负载/地面/关节控制器后，是否重新验证跟踪误差和力峰值？（参见 [System 0.5](system-0-1-2.md) 的结论）
- 安全：急停、反射、跌倒保护、限幅是否独立于慢速策略？触觉/力反馈是否进入控制回路？
- 评测：是否同时报了仿真和真机、每个任务多少次 trial、成功定义、是否有长程和未见场景测试？
- 可复现：权重/代码/数据的许可证是否允许商用？依赖的模型和数据是否开放？

## 九、常见误区

- **“人形就是通用机器人的唯一形态”**：双足的价值依赖环境和任务；固定臂/轮式在多数商业场景更便宜稳定（见 [灵巧操作与双臂](dexterous-bimanual.md)）。
- **“全身控制是一个大 VLA 就够”**：人形的高频平衡和接触（100–1000 Hz）很难由慢速 VLA 直接承担；目前可复现的高性能方案都保留了专用全身控制器（S0）。
- **“运动追踪只是表演/跳舞”**：追踪是高密度监督的预训练任务；SONIC/HOVER/HoloMotion 的最终目的是给上层操作提供通用全身接口，追踪只是它的“预训练语料”。
- **“人类视频可以直接替代机器人数据”**：λ0/ZeroWBC 展示的是有效路径，但都需要对齐/重定向，且真机成功率（λ0 62.5%）仍有很大提升空间；不能忽略 embodiment gap。
- **“仿真分数高就能上真机”**：HumanoidBench/HUMANO/LocoManiLab 的结果都依赖仿真资产、控制器和任务设置；真机接触、延迟、硬件差异会显著掉分。
- **“开源演示视频能代表产品能力”**：Figure 的直播争议和各家的精心剪辑都提醒：看连续运行、远程操控声明、失败率和第三方部署，而不是单条视频。
- **“自由度越高越强”**：IRON 的 76 DoF、Figure 的手部自由度高，但控制、数据、可靠性、成本同样重要；自由度口径还常因是否含头颈/手而不同。

## 相关笔记

- 专题：[System 0/1/2 三层架构](system-0-1-2.md)、[灵巧操作与双臂](dexterous-bimanual.md)、[WAM 概述](wam.md)、[世界模型与 WAM 的关系](world-model-wam.md)、[仿真到现实](sim2real.md)、[评测](eval.md)、[数据](data.md)、[控制与机器人学基础](control-foundations.md)、[硬件与传感器](hardware.md)
- 模型：[SONIC](../models/sonic.md)、[GR00T N1](../models/gr00t-n1.md)、[GR00T N1.7](../models/groot-n17.md)、[GR00T 2](../models/groot2.md)、[DreamZero](../models/dreamzero.md)、[DreamDojo](../models/dreamdojo.md)、[π1](../models/pi1.md)
- 数据集/基准：[AgiBot World](../datasets/agibot-world.md)、[ABC-130K](../datasets/abc-130k.md)、[EgoDex](../datasets/egodex.md)、[WorldArena](../datasets/worldarena.md)、[RoboCasa](../datasets/robocasa.md)
- 代码/引擎：[Isaac Lab](../code/isaac-lab.md)、[MuJoCo](../code/mujoco.md)、[legged_gym](../code/legged-gym.md)、[unitree_rl_gym](../code/unitree-rl-gym.md)、[unitree_rl_lab](../code/unitree-rl-lab.md)
- 公司：[宇树](../companies/unitree.md)、[智元](../companies/agibot.md)、[NVIDIA](../companies/nvidia.md)

## 来源

- HOVER：[HOVER: Versatile Neural Whole-Body Controller for Humanoid Robots](https://hover-versatile-humanoid.github.io/)，ICRA 2025，arXiv:2410.21229
- SONIC：本仓库 [SONIC 笔记](../models/sonic.md)；[论文](https://arxiv.org/abs/2511.07820)、[项目页](https://nvlabs.github.io/GEAR-SONIC/)
- HoloMotion：地平线机器人实验室，[项目主页](https://horizonrobotics.github.io/robot_lab/holomotion_2)、技术报告 [arXiv:2611.41643](https://arxiv.org/pdf/2611.41643)；[DoNews](https://www.donews.com/news/detail/4/6826165.html)（2026-12-23）、[网易](https://www.163.com/dy/article/LEPBUCQ005561FZH.html)（2026-12-22）报道
- ZeroWBC：[arXiv:2603.09170](https://arxiv.org/abs/2603.09170)（v3 2026-06-24）
- λ0 / HumanVerse：[arXiv:2610.18950](https://arxiv.org/abs/2610.18950)（v1 2026-10-13）；[DoNews](https://www.donews.com/news/detail/4/6751568.html)（2026-10-23）；AI Weekly 转载 TechNode（2026-10-26）
- HUMANO：[arXiv:2611.41337](https://arxiv.org/abs/2611.41337)（2026-11-30）；[项目代码/页面见论文](https://arxiv.org/html/2611.41337v1)
- LocoManiLab：[arXiv:2610.30876](https://arxiv.org/html/2610.30876v4)（2026-10-28）；项目页 locomanilab.github.io
- HumanoidBench：[arXiv:2403.10506](https://arxiv.org/pdf/2403.10506)；[项目页](https://humanoid-bench.github.io/)
- Humanoid World：[arXiv:2612.11498](https://arxiv.org/abs/2612.11498)（2026-12-07）；项目页 humanoidworld.github.io
- Figure / Helix 02：[Figure 官方 Helix 02](https://www.figure.ai/news/helix-02)（2026-01-27）；[赛迪前瞻分析](https://c.m.163.com/news/a/L0714IM205348OX3.html)（2026-06-24）；[36氪/极客公园](https://m.36kr.com/p/3660015217206145)（2026-01-29）；Figure 03 参数汇总与直播争议见 [Aparobot](https://www.aparobot.com/robots/figure-03)、[网易](https://www.163.com/dy/article/KT4JF5H40556HT7C.html)（2026-05-17）
- 小鹏 IRON：[小鹏官方新闻](https://www.xiaopeng.com/news/company_news/5592.html)（2026-09-09）、[融资新闻](https://www.xiaopeng.com/news/company_news/5585.html)（2026-08-25）；[中新网](https://www.chinanews.com.cn/cj/2026/11-25/10737811.shtml)（2026-11-25）；[中国经济网](http://www.ce.cn/cysc/newmain/yc/jsxw/202611/t20261126_3306828.shtml)（2026-11-26）
- Tesla Optimus Gen-3：媒体转述见 [太平洋汽车](http://news.qq.com/rain/a/20260503A0448A00)（2026-05-03）、[网易](https://www.163.com/dy/article/KS6VI926052781GQ.html)（2026-05-05）、[湘财证券周报](http://stock.finance.sina.com.cn/stock/view/paper.php?autocallup=no&isfromsina=no&reportid=831668910492&symbol=sh000001)；第三方参数站 specslib 有冲突口径，未作为事实依据
- 宇树、智元：本仓库 [宇树笔记](../companies/unitree.md)、[智元笔记](../companies/agibot.md) 及其来源
- Ψ0、LocoManiLab 等汇总：[Humanoid Intelligence Research Hub](https://humanoidintel.ai/research/)（2026-12）
