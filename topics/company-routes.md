---
type: topic
tags: [companies, industry, technical-routes, vla, world-model, open-source, commercialization, china, usa, overview]
created: 2026-12-28
updated: 2026-12-28
---

# 公司技术路线对比：模型层、本体全栈、数据与商业化

具身智能公司表面上都在讲「大模型 + 机器人」，但拆开看，技术路线分叉很明显：**谁做模型、谁做本体、数据从哪来、世界模型是真进策略还是外挂叙事、开源到什么程度、先落什么场景**。这篇专题基于本仓库 31 篇公司笔记（21 篇截至 2026-12-25/26，新增 10 篇截至 2026-12-28；多为公司自报或媒体转述），横向比较它们的公开技术路线。

先说明口径：

- **不是投资建议**；对比的是「公开技术路线与证据」，不是公司估值高低。
- 公司自报的成功率、开源承诺、订单和融资常有口径差异；本笔记标注了明显未核实项，引用前请回对应公司笔记核对来源。
- 没有覆盖 Figure、1X、Boston Dynamics、Tesla Optimus、Agility 等海外公司（仓库目前只有 [Physical Intelligence](../companies/physical-intelligence.md) 和 [NVIDIA](../companies/nvidia.md) 两篇海外公司笔记）。

## 一、31 家公司总览

| 公司 | 类型 / 本体 | 模型与算法路线 | 数据路线 | 开源 / 公开程度 | 落地与资本化 |
|---|---|---|---|---|---|
| [Physical Intelligence](../companies/physical-intelligence.md) | 模型层，不造硬件 | π0→π0.5→π0.7 流匹配 VLA；π1 转向「动作原生」预训练 | 自采 1 万+ 小时机器人数据（68 任务、9 种配置）；π1 加入互联网/人类视频 | openpi 开源 π0/π0-FAST/π0.5；π0.6 起新模型放 API | 通用操作策略，研究→产品 |
| [NVIDIA](../companies/nvidia.md) | 平台 / 基础设施，不造机器人 | GR00T 系列 VLA（双系统）；Cosmos 世界模型；GR00T 2 世界动作模型 | Isaac Teleop 遥操 + GR00T-Mimic/Dreams 合成 + 开源数据集 | Isaac Sim 开源；GR00T 1.7 允许商用；Newton 开源 | 工具链 + GPU/Jetson，全行业上游 |
| [宇树科技](../companies/unitree.md) | 四足 + 人形 + 组件 | UnifoLM 系列：WMA-0 世界模型、VLA-0、WLA-1.0（6B 世界+语言+动作）、ER-1 推理 | UnifoLM-WLA-1.0 约 2,500 小时真机数据；开源 G1/Z1 数据集 | WMA/VLA 等 15+ 仓库开源；自研电机/减速器/雷达 | 硬件出货与科研；科创板 688836.SH（2026-08 上市） |
| [智元机器人](../companies/agibot.md) | 全形态人形 + 灵巧手 + 四足 + 清洁 | GO-1 ViLLA（VLM+MoE+latent action）→ GO-2 异步双系统 → GO-3 Preview；GE 世界动作模型 | 自建 + 开源 AgiBot World（100 万+ 轨迹、217 任务）；觅蜂数据服务 | GO-1 权重、AgiBot World、Genie Sim/Studio、灵渠 OS | 3C 产线、文旅、租赁；2026 估值超 600 亿元，启动港股流程未递表 |
| [银河通用](../companies/galbot.md) | 轮式双臂（G1/S1） | 银河星脑、GroceryVLA 零售、LDA-1B 跨本体世界-动作模型 | 星坊合成数据预训练 + 真实数据对齐 | 模型/权重未见成体系开源 | 零售药房太空舱（20 余城 100+ 台）、宁德时代产线（媒体转述） |
| [星海图](../companies/galaxea.md) | 轮式双臂 R1 系列 + 双足 Kengo + 机械臂 | EFM-1 双系统（慢 VLM + 快 VLA）「一脑多形」；G0 系列 VLA；Fast-WAM 世界模型 | Real2Sim2Real；GOD 开放世界真机数据集；RSR 空间智能引擎 / EDP 平台 | G0 模型与部署代码开源；GOD 数据集开源 | 轮式双臂规模交付，2026 新增双足 |
| [智平方](../companies/ai2-robotics.md) | 轮式/通用 AlphaBot | RoboMamba、FiS-VLA 快慢双系统（自报 117.7 Hz、超 π0 约 30%）、4D 世界模型、类脑三层架构 | 「正反金字塔」数据观：量产前互联网/仿真/真机，进入场景后回环数据 | 宣称 AlphaBrain Platform 开源社区，2026-12-26 未核实到公开 GitHub/权重 | 工业柔性制造、生物制药、食品、零售；商业化与产能叙事强 |
| [千寻智能](../companies/spirit-ai.md) | 全尺寸人形 Moz1/Moz2 | Spirit v1.5（自报超 π0.5，RoboChallenge 66.09）→ v1.6 长程记忆；不走逐帧世界模型，用海量互联网视频预训练 | 「数据金字塔 / dirty data is key」：保留失败/扰动/遮挡；可穿戴采集降本约 1/10；20 万小时/10 万小时口径不一 | Spirit v1.5 称开源，未核实 GitHub/权重地址 | 先工业（宁德时代）→商服→家庭 |
| [自变量机器人](../companies/x-square.md) | 轮式双臂「量子 1/2 号」 | WALL-A VLA+世界模型融合 → WALL-B 世界统一模型 → WALL-WM 事件级世界模型 | 真实数据为主 + 自建数采工厂；XR Zero-G0 / Quanta Zero 无本体采集 | WALL-OSS（2025-09）、WALL-OSS-0.5、X-Tokenizer、XR Zero-G0 开源 | 完全端到端基座路线，不做「先硬件再补模型」 |
| [星动纪元](../companies/robotera.md) | 全尺寸双足 STAR1/L7 + 半身 + 灵巧手 | ERA-42 原生端到端；Ctrl-World 世界模型；VLAW VLA+世界模型协同；HiRT 分频 VLA、iRe-VLA 在线 RL | 物流与灵巧手真实作业数据回流；公司称灵巧手数据行业最多（未量化） | Humanoid-Gym 开源；模型开源情况未核实 | 物流分拣/供包，3C/汽车/商服；硬件高动态（400 N·m、3.6–4 m/s） |
| [它石智航](../companies/tars.md) | 工业机器人 + DexHand 灵巧手 | AWE（AI World Engine）3.0：「世界模型 × 动作生成」深度协同 | Human-Centric：自研 SenseHub 采集人的操作、力觉、决策数据；拒绝「遥操+纯仿真」捷径 | 未见官方 GitHub 或模型开源；数据开源仅公司表述 | 柔性线束装配等复杂工业任务 |
| [优必选](../companies/ubtech.md) | 工业人形 Walker S2 + 商业 + 家用 | Thinker 系列（Thinker-VLM/VLA/WM）；群脑网络 2.0 + Co-Agent 多机协同 | 十多年教育/服务/工业产线实训数据；具体规模未公开 | 称 Thinker 开源但未核实；整体闭源商业化 + 专利护城河 | 车厂搬运/分拣/质检；9880.HK，2023 上市 |
| [加速进化](../companies/booster-robotics.md) | 科研/竞赛双足 T1 | 不做通用大模型：聚焦 S0 运控 + SDK/ROS/仿真器 + 部分 S1；S1/S2 靠联合研究中心补齐 | 赛事、教育、开发者使用数据；无大规模工业数采工厂 | 支持 ROS/SDK/主流仿真器；Booster Studio 闭源 | 科研教育、足球赛事，定位「物理 AI 基础设施」 |
| [傅利叶](../companies/fourier.md) | 康复机器人基本盘 + GR 系列人形 | 不做自研 VLA/世界模型；强调主动交互、快慢双路径，大脑依赖外部合作（如极佳视界） | 小规模数采厂 + 开源 Fourier ActionNet（首批 3 万条/约 140 h，LeRobot 格式） | FFTAI 工具链、ActionNet、fourier-lerobot 等 | 康复康养（300 余科室/2,000+ 机构）+ 人形交互 |
| [众擎机器人](../companies/engineai.md) | 双足 SA/PM 系列 + 全尺寸 T800 | EngineAI Awaken 五层（2 Hz 语义 + 100 Hz 运控）；Awaken-HI 全身移动操作 VLA；BFM 行为基础模型 | 偏人类第一视角：Awaken-Human 约 5 万小时、1,702 万片段；仿真 Awaken-Human-Sim | Awaken-Human 数据公开；Awaken-HI 代码在 GitHub；RL/ROS 框架开源 | 低价走量（SA/PM 3.85–8.8 万元）；2026 才把约 60% 资源转向大脑 |
| [云深处](../companies/deep-robotics.md) | 四足/轮足/人形 DR 系列 | DEEPRobotics-Brain：DR-WM-1.0、DR-VLA-2.0、DR-Agent、DR-APO、DR-Benchmark | 电力/消防/工业巡检现场数据 + 仿真；未见公开轨迹数据集 | 开源 RL/SDK 工具链（DeepRoboticsLab）；模型未开源 | 行业应用为主（X30 等）；科创板 IPO 在审 |
| [小鹏机器人](../companies/xpeng-robotics.md) | 双足人形 IRON | 第二代 VLA 2.0 端到端；X-World 世界模型（arXiv 2603.19979）、X-Foresight/X-Cache/X-Mind；VLA 3.0 分 S2/S1/S0 | 广州 5 万㎡数据工厂（250+ 场景、15 类岗位）+ 自动驾驶视觉/世界模型数据 | VLA 2.0「开源」是面向商业伙伴授权；社区代码以研究项目为主 | 复用汽车芯片/供应链；目标 2027 年量产上市 |
| [松延动力](../companies/noetix.md) | 万元级小尺寸双足 + 仿生人形 | HERON-World Model；HERON-CRA 长时序记忆（>1 分钟，自报叠袜 97.8% vs 基线 38.5%）、HERON-Spatial 3D/4D | 教育/商演/文旅现场 + 仿真；不建大规模数采厂；2026 建独立模型团队 | SDK / RL 环境开源；HERON 模型未见代码 | 教育、文旅、商演、陪伴，先走量 |
| [逐际动力](../companies/limx-dynamics.md) | 四轮足 + 多形态双足 + 全尺寸人形 | 三层：S0 全身运控；S1 VLA/WAM（FluxVLA Engine、LimX VGM）；S2 具身 Agentic OS「LimX COSA」 | 人类视频零真机训练（LimX VGM）；TRON 2 原生支持 VLA 采数，社区开放真机数据 | FluxVLA/FluxBisim/FluxDAgger 等开源；GMR 重定向；部分 SDK 仓库与官网口径不一致 | 主动不把工厂当主场景，主攻商业服务，最终家庭 |
| [越疆科技](../companies/dobot.md) | 协作机械臂（10 万台）+ 双足/轮式/多足 | DOBOT-VLA → 空弈 DobotWAM 世界动作模型（自报 LIBERO 99.25%、UNOBench 登顶） | X-Trainer 双臂遥操（25 Hz、±0.05 mm）+ VR 采集；面向教育科研客户 | 机械臂/Atom SDK、ROS2、URDF 较完整；Dobot-VLA/WAM 权重代码未见 | 教育、工业、文娱、家庭；2432.HK（2024 上市） |
| [优艾智合](../companies/youibot.md) | 工业移动操作机器人 + 「天演」人形 | MAIC 工业具身模型 → FabriX「智合」边端双架构多模态 MoE + 机理先验 + 双回路校验；FabriGym、MOMABase | 工业现场真机遥操/运行数据；无公开轨迹数据集；「50 条数据训练达 90%」为公司口径 | 几乎没有自研开源（GitHub 仅 2 个 fork） | 半导体/工业物流、巡检运维；03671.HK 预期 2026-12-30 挂牌 |
| [乐聚智能](../companies/leju.md) | 全尺寸夸父 + 中小型鲁班 + 教育 Aelos | 公开模型少；夸父强调高动态双足（可跳跃）；2024 接入开源鸿蒙与华为云 CloudRobo | 主要靠科研教育/数据采集/园区客户；招股书拟投数据集；关节模组 82.82% 来自单一供应商 | 未见公开模型/权重/GitHub | 2025 营收 2.58 亿元、夸父 577 台；创业板 IPO 受理后 2026-09 因财务资料过期中止 |
| [星尘智能](../companies/astribot.md) | 绳驱人形 S 系列 / T 系列（T1 8.99 万元起） | Lumo 基座 + DuoCore 快慢系统；Lumo-2 面向家庭的隐式世界动作模型 | 视频/人体动捕 + 第一人称触觉、力觉、视觉数据 | 未见公开 GitHub/权重 | 零售、文旅、工业、科研教育；2026-10 估值 150 亿元 |
| [开普勒](../companies/kepler.md) | 工业人形 K2 大黄蜂 + 四足 + 灵巧手 | 分层 VLA+ 语义执行；强化学习 + 模仿学习运控；主打硬件先行、核心部件自研 | 工业现场实测为主；无公开数据集 | 未见模型/代码开源 | 上汽通用物流、兆丰、纯米；2025 营收 433.72 万元；2026-05 控股权拟以不超过 3 亿元转让给杭州柯林 |
| [原力灵机](../companies/dexmal.md) | 模型/框架 + 通用本体 Apex + 物流仓储（并购 Atomix） | 「具身原生」DM0（2.4B）→ DM0.5；DW0.5 世界模型；Dexbotic 2.0、DFOL、DexOS、MaaS | 互联网/导航/具身数据平衡 + 高熵采集 + DFOL 现场数据回流；Atomix 物流场景 | 称 DM0 全面开源、Dexbotic 2.0 开源（仓库地址待核实）；MaaS 按 token 售卖 | 物流拆零拣选 Ferrata、3C、重型机械；累计融资超 20 亿元、估值超 200 亿元 |
| [灵初智能](../companies/psirobot.md) | 轮式双臂 + 五指灵巧手 + 数采手套（「小全栈」） | Psi-R2（WAM，Wan2.2 视频骨干）+ Psi-W0（动作条件世界模型）双系统；数据飞轮 | 人类数据为核心：Psi-SynEngine / 21 自由度外骨骼手套，10 万小时储备；开源首批 1,000 小时 | 开源人类手部操作全模态数据集；模型权重未见公开 | 物流分拣、光模块检测/包装、手机装配；2026-03 融资 20 亿元、2026-08 A 轮超亿美元 |
| [穹彻智能](../companies/noematrix.md) | 模型层 + 多本体适配（轮式单臂、人形双臂） | Noematrix Brain 2.0「以力为中心」、力位混合后训练；新一代世界模型计划发布 | 外骨骼 CoMiner + 便携 RoboPocket「伴随式采集」；无锡「千企百万小时」联合体 | 未见公开 GitHub/权重/论文 | 零售药房「嵌入式升级」（2.5 ㎡、不改货架）、酒店洗衣、物流分拣；2026 A+A+ 数亿元 |
| [维他动力](../companies/vbot.md) | 消费级四足 Vbot 超能机器狗 + 人形 ATOM | 模型未公开；提出手足一体世界模型、Agentic OS 方向 | 消费级用户真实场景数据闭环；无公开数据集 | 未见开源 | 机器狗近 1.3 万元，2026-05 首批 500 台下线；2025 营收 4.85 万元 → 2026H1 1,093.72 万元 |
| [灵心巧手](../companies/linkerbot.md) | 灵巧手 Linker Hand 全系 + 机械臂/人形/数采手套（零部件） | 「灵心造物大模型」细节少；LinkerSkillNet 技能库 + Dex-Serl 真机 RL + Linker Studio | 灵巧手联网数据 + Open TeleDex 遥操 + ETG/FFG 手套 | 未见模型/代码开源（产品参数公开详细） | 称月销超千台、单月超 4,000 台、高自由度灵巧手份额 80%+；2026-04 B+ 轮估值约 200 亿元 |
| [戴盟机器人](../companies/daimon.md) | 视触觉传感器 + 触觉灵巧手 + 数据与模型（感知零部件） | VTLA 视觉—触觉—语言—动作；Touch-R1 触觉推理（NeurIPS 2026）；Daimon-TWM 触觉锚定世界模型 | Daimon-Infinity 含触觉全模态数据集 + 带力/触觉反馈遥操；开源数据下载超 1,000 万次（口径） | 开源触觉数据集、TouchReason-1M/Bench；权重未核实 | 传感器万片/数万片出货，客户含 OpenAI、Figure、Meta、BMW 等；近半年融资 10 亿元 |
| [帕西尼感知](../companies/paxini.md) | 多维触觉传感器 + 触觉灵巧手 + TORA 人形 + 数据工厂 | OmniVTLA 全模态大模型（细节少）；霍尔式 ITPU 多维触觉 | 「以人为中心」全模态实采；天津、宿迁、武汉、自贡数据工厂；称具身数据合规出海 | 未见开源 | 比亚迪、京东「客户变股东」；京东分拣、吉利线束；累计融资 35 亿元，2026-09 IPO 辅导备案 |

## 二、五条技术路线拆解

### 1）模型层 vs 本体全栈：谁在卖「大脑」

- **模型层/基础设施**：
  - [Physical Intelligence](../companies/physical-intelligence.md) 不造硬件，只做跨本体 VLA：从 π0（PaliGemma + 流匹配动作块）到 π0.7（记忆、在线 RL、条件控制），再到 π1（Qwen3-8B 主干、动作/图像/视频/文本「动作原生」预训练）。它的路线问题是**数据全自采、算力自付，但开源只到 π0.5、新模型转 API**。
  - [NVIDIA](../companies/nvidia.md) 不造机器人，卖「数据采集（Isaac Teleop）→ 仿真（Isaac Sim/Lab/Newton）→ 合成数据（GR00T-Mimic/Dreams）→ 模型（GR00T + Cosmos）→ 部署（Isaac ROS/Jetson）」全栈，靠硬件/生态收费。
  - **模型/数据 + 轻本体**：[原力灵机](../companies/dexmal.md)（具身原生 DM0/DM0.5 + Dexbotic/DFOL/DexOS，并购 Atomix 拿物流场景，后补 Apex 本体）、[灵初智能](../companies/psirobot.md)（「小全栈」：Psi-R2/Psi-W0 + 人类数据，核心零部件定制而非深度自研）、[穹彻智能](../companies/noematrix.md)（Noematrix Brain 适配轮式单臂/人形双臂等多本体）。它们都强调模型/数据是核心，硬件不是主战场或只做集成。
- **本体 + 模型全栈**：智元、宇树、星海图、星动纪元、自变量、小鹏、优必选、众擎、逐际、智平方、千寻、它石、银河通用、乐聚、星尘、开普勒、维他动力（消费级四足 + 人形）等。好处是软硬件联合设计（动作空间、相机、灵巧手、运控接口自己定），坏处是模型很难脱离自家硬件独立验证，且同时烧硬件、模型和数据三份钱。
- **只做本体/平台，不做通用大模型**：[加速进化](../companies/booster-robotics.md)（S0 + SDK/OS，把 S1/S2 留给上层）、[傅利叶](../companies/fourier.md)（康复本体 + 交互，模型靠合作）、[优艾智合](../companies/youibot.md)（工业移动操作项目制 + 场景模型）；以及以核心零部件/感知为主、模型作为配套的 [灵心巧手](../companies/linkerbot.md)（灵巧手 + 技能库）、[戴盟机器人](../companies/daimon.md)（视触觉传感器 + 触觉手 + 触觉模型）、[帕西尼感知](../companies/paxini.md)（触觉传感器 + 灵巧手 + 人形 + 数据工厂）。

### 2）VLA 内部：从单模型到双系统/分层

几乎所有公司 2026 年的 VLA 都强调「快慢结合 / 分层」：

- **异步双系统**：[智元 GO-2](../companies/agibot.md)「动作思维链 + 异步双系统：低频规划、高频跟随」；[星海图 EFM-1](../companies/galaxea.md)「慢思考 VLM + 快执行 VLA」；[智平方 FiS-VLA](../companies/ai2-robotics.md) 快慢双系统；[小鹏 VLA 3.0](../companies/xpeng-robotics.md) S2/S1/S0 三层；[逐际 COSA](../companies/limx-dynamics.md) S0/S1/S2 + 具身 Agentic OS；[众擎 Awaken](../companies/engineai.md) 五层、2 Hz 语义 + 100 Hz 运控解耦。
- **单模型 VLA + 动作块**：[PI π0→π0.7](../companies/physical-intelligence.md)、[宇树 UnifoLM-VLA/WLA](../companies/unitree.md)、[越疆 DOBOT-VLA](../companies/dobot.md)、[云深处 DR-VLA-2.0](../companies/deep-robotics.md)。
- **2026-12 新增样本**：[原力灵机 DM0→DM0.5](../companies/dexmal.md) 走「具身原生」预训练，强调多源数据混合和跨本体迁移；[灵初 Psi-R2](../companies/psirobot.md) 用视频生成骨干同时输出未来帧和动作，再配 Psi-W0 做评估和 RL；[穹彻 Noematrix Brain](../companies/noematrix.md) 强调「以力为中心」的力位混合后训练；[乐聚](../companies/leju.md)、[星尘](../companies/astribot.md)、[戴盟](../companies/daimon.md)、[帕西尼](../companies/paxini.md) 更多是产品级或论文级描述，系统细节公开有限。
- **本仓库 [System 0/1/2](system-0-1-2.md)** 提供了统一视角：S0 全身运控、S1 VLA 技能、S2 慢规划/记忆/世界模型。大多数中国公司的差异不在「是否三层」这种口号，而在 S0 是学出来的还是传统控制、S1 数据多少、S2 是否真的闭环。

### 3）世界模型 / WAM 路线：几乎人人都有，证据差异最大

先区分两件事（详见 [世界模型与 WAM 的关系](world-model-wam.md)）：

- **世界模型作为策略内部模块（WAM）**：未来预测与动作生成联合训练、推理时进入决策；
- **世界模型作为外挂/数据引擎/叙事**：视频生成、仿真数据合成或演示，但不一定进入动作策略。

| 公司 | 世界模型相关模型 | 定位（按公开笔记） |
|---|---|---|
| [NVIDIA](../companies/nvidia.md) | Cosmos、GR00T 2 | 世界模型 + VLA 结合的平台化产品，发布与基准成绩为官方口径 |
| [宇树](../companies/unitree.md) | UnifoLM-WMA-0、WLA-1.0 | WMA 可作为交互式仿真器生成数据或接动作头；WLA 统一世界/语言/动作 |
| [智元](../companies/agibot.md) | GE 系列世界动作模型、GO-2 | 与 Genie Sim 数据平台和 GO 系列策略协同，细节公开有限 |
| [星动纪元](../companies/robotera.md) | Ctrl-World、VLAW | 与 Chelsea Finn 团队合作；VLAW 主打 VLA 与世界模型协同进化；WorldArena 排名为公司/媒体转述 |
| [自变量](../companies/x-square.md) | WALL-B、WALL-WM、WALL-OSS | 从 VLA 转向「世界统一模型」；WALL-WM 强调事件级对齐而非逐帧；有开源代码 |
| [它石智航](../companies/tars.md) | AWE 3.0 | 「世界模型 × 动作生成」，未公开论文/权重/评测细节 |
| [银河通用](../companies/galbot.md) | LDA-1B | 跨本体世界-动作模型，公开程度低于开源公司 |
| [星海图](../companies/galaxea.md) | Fast-WAM | 世界模型方向，与 G0 VLA 并列；论文/仓库待核实 |
| [智平方](../companies/ai2-robotics.md) | 4D 世界模型、类脑三层 | 叙事完整，论文/权重基本未公开 |
| [云深处](../companies/deep-robotics.md) | DR-WM-1.0 | 以论文/发布稿公开，未见开源代码 |
| [小鹏](../companies/xpeng-robotics.md) | X-World、X-Foresight、X-Cache、X-Mind | X-World 有技术报告（arXiv 2603.19979），其余为 CVPR 2026 披露 |
| [松延动力](../companies/noetix.md) | HERON-World Model、HERON-CRA/Spatial | 自报长时序记忆指标，未见代码/论文 |
| [越疆](../companies/dobot.md) | 空弈 DobotWAM | 自报 LIBERO/UNOBench 成绩，未见论文与第三方复现 |
| [逐际动力](../companies/limx-dynamics.md) | X-World、LimX VGM | VGM 用人类视频零真机训练；X-World 是 2026-11 生态计划一部分 |
| [加速进化](../companies/booster-robotics.md)、[傅利叶](../companies/fourier.md) | 不做自研通用世界模型 | 路线选择不同：聚焦本体/运控或交互/康复 |
| [原力灵机](../companies/dexmal.md) | DW0.5 | 作为 DFOL 2.0 的高保真仿真器驱动机器人 RL，公司称真机数据需求降 60%、训练成本降 40% |
| [灵初智能](../companies/psirobot.md) | Psi-W0 | 动作条件世界模型，用于策略评估、人类→机器人数据转换和 RL 训练；公司披露的细节相对多 |
| [星尘智能](../companies/astribot.md) | Lumo-2 | 面向家庭的「隐式世界动作模型」，仅发布口径，未见论文/权重 |
| [戴盟机器人](../companies/daimon.md) | Daimon-TWM | 触觉锚定世界模型，强调接触物理；未见论文/权重细节 |
| [穹彻智能](../companies/noematrix.md) | 未命名 | 2026-06 报道称计划发布新一代具身智能世界模型，截至 2026-12 未见名称或论文 |
| [乐聚](../companies/leju.md)、[开普勒](../companies/kepler.md)、[维他动力](../companies/vbot.md)、[灵心巧手](../companies/linkerbot.md)、[帕西尼](../companies/paxini.md) | 未见公开自研世界模型 | 分别以本体/工业场景、灵巧手、触觉感知与数据为主（帕西尼有 OmniVTLA 全模态模型，但不是世界模型口径） |

**判断（我的分析）**：到 2026 年底，世界模型已经变成融资与发布会的标准配置；真正能核对的是「有没有论文、权重、代码、第三方基准」。目前可复现证据相对多的是开源倾向较强的宇树、自变量、星海图、逐际、星动（论文/开源框架），而它石、智平方、松延、越疆等主要是公司口径，需要打折看。

### 4）数据路线：三条路，成本与真实性权衡

| 数据路线 | 代表公司 | 做法 | 优势 / 风险 |
|---|---|---|---|
| **真机遥操作 + 数采工厂** | 智元（AgiBot World，100 万+ 轨迹、217 任务，开源）、自变量（自建数采工厂 + XR Zero-G0 无本体采集）、它石（SenseHub 采人的操作/力觉/决策）、星动（物流与灵巧手回流）、优必选（产线实训）、优艾（工业现场）、星海图（Real2Sim2Real、GOD 数据集） | 自建采集场地/设备与操作员；有的把数据和模型开源当生态入口 | 真实接触/力/视觉最可信；贵、慢、场景与操作员偏置；开源数据能带来标准话语权 |
| **仿真合成 + 真实对齐** | 银河通用（星坊合成数据预训练 + 真实对齐）、NVIDIA（GR00T-Mimic/Dreams，称 N1.5 用合成数据训练 36 小时 vs 人工采集近三个月）、智元 Genie Sim、宇树仿真 | 用仿真/视频生成扩量，再用少量真机接地 | 便宜、可扩长尾；sim-real gap 大（RoboTwin 2 clean→hard 掉分、布料/触觉缺失，见 [仿真到现实](sim2real.md)） |
| **人类视频 / 可穿戴 / 无本体采集** | 千寻（可穿戴采集降本约 1/10，累计 20 万/10 万小时口径不一）、众擎（Awaken-Human 约 5 万小时第一视角人体动作）、小鹏（自动驾驶数据 + 5 万㎡ 数据工厂）、PI（π1 加入互联网与第一人称人类视频）、逐际（VGM 人类视频零真机）、傅利叶（ActionNet 3 万条/140 h，LeRobot 格式） | 不依赖机器人遥操，用人体数据/视频扩大先验 | 规模上限高、成本低；没有力/触觉，手部/本体 retarget 有 gap，依赖标注与 SLAM/姿态估计（见 [数据](data.md)） |

**共同做法**：没有一家只靠单一路线。典型是「人类视频/仿真预训练 → 真机遥操/数据工厂对齐 → 场景回流」。数据开源成了中国公司抢生态位的手段：智元 AgiBot World、星海图 GOD、傅利叶 ActionNet、众擎 Awaken-Human、宇树 G1/Z1 数据集、自变量 XR Zero-G0。

2026-12-28 新增的 10 家又补充了几条数据路线：

- **人类操作数据 / 穿戴采集**：[灵初](../companies/psirobot.md)（21 自由度外骨骼触觉手套，10 万小时人类数据，开源 1,000 小时）、[穹彻](../companies/noematrix.md)（CoMiner 外骨骼 + RoboPocket 便携采集）、[星尘](../companies/astribot.md)（真实世界视频 + 人体动捕 + 第一人称触觉/力觉数据）。
- **触觉多模态数据**：[戴盟](../companies/daimon.md)（Daimon-Infinity、TouchReason-1M，开源数据集下载超 1,000 万次）、[帕西尼](../companies/paxini.md)（「以人为中心」全模态实采，天津/宿迁/武汉/自贡数据工厂）。
- **消费级真实场景闭环**：[维他动力](../companies/vbot.md) 把机器狗直接卖给消费者，用真实使用数据反哺模型。
- **工业现场与场景数据**：[乐聚](../companies/leju.md)（2025 年数据采集成为夸父第一大应用场景，占 44.94%）、[开普勒](../companies/kepler.md)（工厂实测）、[原力灵机](../companies/dexmal.md)（Atomix 物流场景 + DFOL 数据回流）、[灵心巧手](../companies/linkerbot.md)（联网灵巧手的操作数据）。

### 5）本体、价格带与落地场景

- **双足全尺寸人形**：优必选 Walker S2（工业，52 DoF）、智元远征 A2/A3、千寻 Moz1/Moz2（工业电池线→商服）、星动 STAR1/L7（物流分拣）、小鹏 IRON（2027 量产目标）、众擎 T800（高动态）、它石 A 系列（工业专用形态，不强调「人形」）。
- **轮式双臂务实派**：银河通用 G1/S1（零售药房/重载工业）、星海图 R1 系列、智元精灵 G1/G2（3C 产线）、自变量量子 1/2 号、智平方 AlphaBot、优艾智合「天演」。轮式降低平衡与成本门槛，先让双臂稳定干活。
- **科研/教育/竞赛**：加速进化 T1、松延 N2/E1/Bumi、越疆 Atom 系列与协作臂、宇树 Go2/G1、众擎 SA/PM。价格带从宇树 R1 2.69 万元起、众擎 SA/PM 3.85–8.8 万元、宇树 G1+ 9.5 万元、智元灵犀 X2 9.8 万元/远征 A2 19.8 万元，到松延「万元级」。
- **行业专用/四足**：云深处四足/轮足（电力、消防、工业巡检）；优艾智合半导体/工业物流移动操作；维他动力消费级四足（近 1.3 万元）和开普勒四足规划。
- **新增全尺寸人形与价格带**：乐聚夸父（2025 年均价 30.81 万元，工业上料用轮式底盘 + 人形双臂）、星尘 T1（8.99 万元起，绳驱）、开普勒 K2（24.8 万元起，混动架构）、维他 ATOM、帕西尼 TORA；乐聚 Aelos 0.83 万元、鲁班 6.78 万元（2025 年均价）。
- **模型/数据派的轮式或模块化本体**：原力灵机 Apex、灵初 Ψ-SynRobot（轮式双臂 + 灵巧手）、穹彻（适配轮式单臂/人形双臂）。
- **零部件与感知**：灵心巧手 Linker Hand（从 O6 普惠到 O30/L30 Pro 科研，覆盖连杆/腱绳/直驱）、戴盟视触觉传感器与触觉手、帕西尼触觉传感器/灵巧手/数据工厂。
- **康复/交互**：傅利叶（康复产品 300 余科室、2000+ 机构）+ GR 系列 Care-bot。

### 6）开源与证据透明度分级

| 等级 | 特征 | 公司/工作 |
|---|---|---|
| A：代码/权重/数据至少两项公开 | 可直接下载复现或微调 | PI（π0/π0-FAST/π0.5 + openpi）；NVIDIA（Isaac Sim、GR00T 1.7 权重可商用）；智元（GO-1、AgiBot World、Genie 平台）；宇树（UnifoLM-WMA/VLA、数据集）；自变量（WALL-OSS/0.5、X-Tokenizer、XR Zero-G0）；星海图（G0 代码 + GOD）；逐际（FluxVLA/FluxBisim/GMR）；傅利叶（ActionNet + FFTAI 工具链）；众擎（Awaken-Human 数据、Awaken-HI 代码）；加速进化/云深处/越疆/松延（SDK/ROS/RL 工具链） |
| B：有论文或部分开源，但模型/训练未完整开放 | 可看方法、难直接复现 | 星动（Humanoid-Gym 开源，ERA-42/VLAW 未开）；云深处（Brain 论文/发布稿）；小鹏（X-World 报告、VLA 2.0 商业授权）；优必选（称 Thinker 开源未核实）；千寻（Spirit v1.5 称开源，仓库/权重地址未核实） |
| C：以公司发布/媒体口径为主 | 数字与能力需第三方验证 | 银河通用（模型未开）；智平方（未核实开源）；它石（AWE 3.0 无 GitHub/论文细节）；松延（HERON 仅发布）；越疆（DobotWAM 自报榜单）；优艾（FabriX 与 90% 口径） |

**新增 10 家的透明度**：原力灵机称 DM0 全面开源、Dexbotic 2.0 开源（仓库/许可证待核实）；灵初智能开源 1,000 小时人类手部操作数据集，但模型权重未核实；戴盟有 NeurIPS 2026 论文（Touch-R1）并开源触觉数据与基准，权重未核实；其余乐聚、星尘、开普勒、穹彻、维他、灵心巧手、帕西尼以公司发布/媒体口径为主，未见可下载模型或论文。

**自报数字举例（均需打折）**：智元 GO-2 自报 LIBERO 98.5%、Genie Sim 零样本 82.9%；智平方 FiS-VLA 自报 117.7 Hz、超 π0 约 30%；千寻 RoboChallenge 66.09；众擎 Awaken 自报微调 2 小时、长程成功率 >98%、Awaken-HI 新组合指令 90%；越疆空弈 DobotWAM 自报 LIBERO 99.25%；松延 HERON-CRA 自报叠袜 97.8% vs 基线 38.5%；逐际 COSA 0.5 仅演示 3 分钟无剪辑，无成功率；优艾「50 条数据训练 90%」未给任务；灵初 Psi-R2 称 MolmoSpaces 总榜第一、<100 条轨迹微调、100 ms 推理；星尘称万台级产能、全球首个绳驱量产；灵心巧手称月销超 4,000 台、全球高自由度灵巧手份额 80%+、最大负载 50 kg；戴盟 Touch-R1-7B 在自建基准 60.1 分；乐聚「全球第三/第四」、开普勒「数千台意向订单」。**这些多为内部任务/自选基线，不等于第三方复现。**

### 7）资本化与商业化节奏

- **已上市**：优必选（9880.HK，2023）、越疆（2432.HK，2024-12）、宇树（688836.SH，2026-08，2026-12-16 市值约 3,083 亿元）；云深处科创板 IPO 在审；优艾智合预计 2026-12-30 港股挂牌。新增：乐聚智能 2026-05 创业板 IPO 获受理、2026-09 因财务资料过期中止；帕西尼 2026-09 在北京证监局办理 IPO 辅导备案；开普勒 2026-05 公告拟以不超过 3 亿元出让控股权给杭州柯林（交易完成后纳入合并报表）。
- **高估值未上市**：智元 2026-12 估值超 600 亿元、2025 营收 10.5 亿元、2026H1 近 20 亿元、出货 9,700 台，但报道称整机毛利率未转正、港股尚未递表；其余多家（星海图、自变量、千寻、星动等）2025–2026 融资活跃，但各笔记未逐一核实估值，不在这里排序。新增公司中：原力灵机累计融资超 20 亿元、估值超 200 亿元；灵心巧手 2026-04 B+ 轮估值约 200 亿元；星尘智能 2026-10 估值 150 亿元；灵初智能 2026-03 天使 + Pre-A 共 20 亿元、2026-08 A 轮超亿美元；戴盟机器人近半年融资 10 亿元；维他动力累计超 7 亿元，2026-10 江特电机增资对应投前估值 30 亿元；穹彻智能 2026 年 A/A+ 轮各数亿元。
- **对照**：宇树 2025 营收 16.99 亿元、毛利率 60.13%、净利 2.78 亿元；2026 前三季度营收 18.17 亿元、净利 3.87 亿元——硬件出货与模型公司叙事不同轨。智元走「多形态产品矩阵 + 开源生态」，宇树走「硬件成本与出货」，PI/NVIDIA 走模型与平台，优艾走「项目制工业交付（定制 10%–30%、验收 250–300 天）」。新增对照：乐聚 2025 营收 2.58 亿元、净亏 6,978 万元；开普勒 2025 营收 433.72 万元、净亏 6,694 万元；维他动力 2025 营收 4.85 万元、2026H1 1,093.72 万元、仍亏 5,006 万元——估值/融资与营收规模的分化比前 21 家更大。
- **提醒**：估值、出货量、订单和「产能产线建设」多为公司口径或媒体转述；营收 ≠ 利润，毛利率和验收周期更能反映商业化质量。

## 三、对工程师和读者的实用判断

1. **想做研究/复现**：优先看 A 级开源材料——PI openpi、NVIDIA Isaac/GR00T、智元 AgiBot World/GO-1、宇树 UnifoLM、自变量 WALL-OSS、星海图 G0、逐际 FluxVLA、众擎 Awaken-Human、傅利叶 ActionNet；新增可查原力灵机 DM0/Dexbotic（称开源）、灵初 1,000 小时人类手部数据集、戴盟触觉数据集/Touch-R1；对只给发布稿的公司，先查是否有论文/权重/第三方评测。
2. **看 demo 先分清自主 vs 遥操**（也与 Embodied-AI-Guide 的新人提醒一致）；看成功率先问演示条数、任务数、是否自选基线、是否同一硬件。许多「90%+」是单任务/自建场景自报。
3. **选路线看场景**：
   - 工业固定工位/可容忍轮式：轮式双臂 + 遥操数据工厂更成熟（银河通用、智元精灵、星海图、优艾）；
   - 需要双足越障/人形形态：优必选、智元远征、千寻、星动、小鹏（尚在量产前）；
   - 预算有限做教育科研：宇树、加速进化、松延、越疆、众擎；
   - 做通用机器人研究：PI π0.5/π1、NVIDIA GR00T、智元 GO-1、自变量 WALL-OSS 是最容易拿来改的起点。
4. **世界模型/WAM 标签不能直接当能力**：看是否进入策略、是否有第三方基准（WorldArena、LIBERO、RoboTwin、RoboArena 等，见 [评测](eval.md)），以及是闭源演示还是可下载代码。
5. **数据是自己的还是别人的**：智元、自变量、星海图、众擎、傅利叶、宇树都在开源数据/工具；如果一家公司说「数据是护城河」同时不公开任何规模细节，其模型能力判断只能停留在定性。

## 四、局限与未解问题

- **信息主要为二手**：基于公司官网、发布会、招聘/媒体报道与少量论文，多数没有实地调研或独立测试；公司口径更新快，2026 年内的估值、融资、上市状态可能已经变化。
- **样本不全**：只有 31 家公司，缺 Figure、1X、Boston Dynamics、Tesla、Agility、Sanctuary 等海外本体公司，也缺北京/上海人形机器人创新中心、鹿明机器人、千觉机器人、星际光年、超维传感、他山科技等国内主体；已收录公司中，乐聚、星尘、开普勒、穹彻、维他、灵心巧手、帕西尼等新增公司多为 2026-12-28 检索，信息新鲜但二手程度更高。
- **模型/产品名称多且不稳定**：GO-3 Preview、GR00T 2、Awaken 等很多只有发布会或预览页；同一模型存在不同称呼。
- **成功率不可横比**：各公司评测任务、基线、训练数据、硬件配置不同；自报 LIBERO/UNOBench/RoboChallenge 分数没有统一协议。
- **开源承诺可能变化**：本仓库记录的是 2026-12-25/26 前后公开状态；「计划开源」「将开源」不等于已可下载，许可证（如 ActionNet 的 CC BY-NC-SA 4.0、Awaken-Human-Sim 仅限学术）也限制商用。
- **商业化与估值不等于技术领先**：智元毛利率、宇树收入结构、优艾项目制交付等提醒要区分「出货/营收规模」与「模型通用性」；未上市公司的估值缺乏统一审计。

## 相关笔记

- 公司：[Physical Intelligence](../companies/physical-intelligence.md)、[NVIDIA](../companies/nvidia.md)、[宇树科技](../companies/unitree.md)、[智元机器人](../companies/agibot.md)、[银河通用](../companies/galbot.md)、[星海图](../companies/galaxea.md)、[智平方](../companies/ai2-robotics.md)、[千寻智能](../companies/spirit-ai.md)、[自变量机器人](../companies/x-square.md)、[星动纪元](../companies/robotera.md)、[它石智航](../companies/tars.md)、[优必选](../companies/ubtech.md)、[加速进化](../companies/booster-robotics.md)、[傅利叶](../companies/fourier.md)、[众擎机器人](../companies/engineai.md)、[云深处](../companies/deep-robotics.md)、[小鹏机器人](../companies/xpeng-robotics.md)、[松延动力](../companies/noetix.md)、[逐际动力](../companies/limx-dynamics.md)、[越疆科技](../companies/dobot.md)、[优艾智合](../companies/youibot.md)、[乐聚智能](../companies/leju.md)、[星尘智能](../companies/astribot.md)、[开普勒](../companies/kepler.md)、[原力灵机](../companies/dexmal.md)、[灵初智能](../companies/psirobot.md)、[穹彻智能](../companies/noematrix.md)、[维他动力](../companies/vbot.md)、[灵心巧手](../companies/linkerbot.md)、[戴盟机器人](../companies/daimon.md)、[帕西尼感知](../companies/paxini.md)
- 其他专题：[VLA 概述](vla.md)、[WAM 概述](wam.md)、[世界模型与 WAM 的关系](world-model-wam.md)、[System 0/1/2](system-0-1-2.md)、[数据](data.md)、[评测](eval.md)、[仿真到现实](sim2real.md)、[灵巧操作与双臂](dexterous-bimanual.md)、[硬件与传感器](hardware.md)、[控制基础](control-foundations.md)、[软件基础设施](infrastructure.md)
- 参考资源：[Embodied-AI-Guide 导读](../resources/embodied-ai-guide.md)、[资源清单 README](../resources/README.md)

## 来源

本笔记是仓库内 31 篇公司笔记的横向综述；各公司的具体数字、融资、产品、引用来源与查询日期以对应公司笔记的「来源」小节为准（主要为 2026-12-25/26 及 2026-12-28 的公司官网、官方博客、招股书/财报报道、媒体转述及论文）。本笔记没有做独立实地调研，也未运行或复现任何公司模型；列出公司不等于推荐。
