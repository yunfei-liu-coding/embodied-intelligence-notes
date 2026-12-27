# 芯片公司如何宣传具身智能 / 机器人 / 物理 AI

> 用途：写「具身智能 / 物理 AI」入门宣传稿时，参考半导体与算力芯片公司的对外叙事、用词、架构讲法和证据类型。
> 整理日期：2026-12-27
> 覆盖：NVIDIA、AMD、沐曦 MetaX、摩尔线程 Moore Threads；附地平线/地瓜、高通作为参照。
> 说明：用户口述的「沐熙」按 **沐曦（MetaX）** 整理。

相关笔记：[具身智能 / 物理 AI 入门宣传参考资料清单](embodied-ai-promo-references.md)、[英伟达（NVIDIA）](../companies/nvidia.md)、[优必选（UBTECH）](../companies/ubtech.md)、[VLA](../topics/vla.md)、[Sim2Real](../topics/sim2real.md)、[世界模型与 WAM](../topics/world-model-wam.md)。

---

## 一句话结论

芯片公司介绍具身智能 / 机器人 / 物理 AI 时，基本共用同一套公式：

> **先给品类命名或占位 → 讲清「为什么是现在」→ 用一句话架构把复杂栈讲简单 → 强调「不造机器人，做底座 / 大脑」→ 用生态伙伴 + 量化证据建立可信度 → 用开源和开发者入口接住人。**

差别在站位：**NVIDIA 定义品类，AMD 讲开放端侧「机器人大脑」，沐曦讲国产算力 + 场景绑定，摩尔线程讲「全功能 GPU / 算渲仿一体」，地瓜讲规模化量产，高通讲低功耗安全边缘。**

---

## 逐家拆解

### 1. NVIDIA：品类定义者，把「Physical AI」做成行业词

**核心话术**

- 定义句：「物理 AI 是 AI 的下一个前沿——把智能从屏幕里带到物理世界。」
- 定位句：「**NVIDIA 是平台公司，我们不造机器人**，但提供几乎每个加速计算（包括物理 AI）的核心技术。」
- 架构句：「**机器人 / 物理 AI 是一个『三台计算机』问题**：DGX 训练、RTX 仿真、Jetson 端侧部署。」
- 动员句（黄仁勋）：「**Physical AI 已经到来——每家公司都会成为机器人公司。**」
- 市场句：「全球三分之二的 GDP 在物理世界。」

**为什么这么讲**

- 把「机器人」从硬件品类升维成「训练—仿真—部署」的算力问题，天然落到自己的三条产品线上。
- 「不造机器人」消除与客户的竞争关系，让机器人公司敢用它的栈。

**产品栈（作为证据）**

Isaac Sim / Lab / ROS、Isaac GR00T 基础模型、Cosmos 世界模型、Omniverse、Jetson Thor、Newton 物理引擎；配套 Cosmos Coalition、开发者课程、GTC 主舞台。

**证据类型**：生态名单（FANUC、ABB、YASKAWA、KUKA、Figure、Agility、Boston Dynamics、1X、AGIBOT 等）、GTC 发布、开放模型与数据集。
**语气**：定义标准、平台中立、开放生态、宏大叙事。

---

### 2. AMD：不抢定义权，抢占「机器人大脑」的开放端侧

**核心话术**

- 标题：「**Powering the next era of autonomous robotics**」「**Setting a New Standard for the Robot Brain**」。
- 定位句：「行业首个**开放、全集成**的自主机器人平台。」
- 系统句：「AMD 产品组合覆盖**从脊柱到关节、从传感器到大脑**的整机计算需求。」
- 价值词：**确定性、更低时延、异构计算（CPU+GPU+NPU+FPGA）、可量产**。
- 把「Physical AI」当应用场景标签，不抢定义权，而是抢「大脑」这个具体位置。

**产品栈**

Kria AI SOM（锐龙 AI 嵌入式 X199：16 核 CPU、40 CU GPU、最高 50 TOPS NPU、128GB LPDDR5X、85W）+ Spartan UltraScale+ FPGA 载板；AMD Robotics Software Suite、ROCm、ROS 2、EtherCAT/TSN、CAN-FD、GMSL 摄像头；开发者平台 $5,499 MSRP。

**证据类型**：开放 SDK、Day 0 支持、开发平台开卖、与 NVIDIA Jetson Thor 的对比（宣称实时性 3.4x、并发 agent 2.3x、CPU 容量 1.6x，属 AMD 自述口径）。
**语气**：挑战者、开发者优先、开放、工程务实。

---

### 3. 沐曦 MetaX：国产算力底色 + 场景绑定 + 云边协同

**核心话术**

- 底色词：**国产全栈高性能 GPU**、**MXMACA 异构计算软件栈**、**自主可控**。
- 战略句：「**1+6+X**」战略；成为**国家人工智能应用中试基地（具身智能）共建合伙人**。
- 架构句：「**云侧训练 + 端侧推理**」；与优必选合资**曦选创智**，打造**「国产大脑」/「大小脑一体」SoC**，明确以**对标 NVIDIA Thor** 为目标。
- 生态句：「Day 0 适配具身世界模型」「支持 4000+ 机器人并行仿真」「千卡监督微调 + 强化学习后训练全流程验证」。

**产品栈**

曦云 C 系列 GPU + MXMACA 软件栈（云侧训练 / 推理）；曦选创智端侧 SoC 与计算模组（规划 2027 年提供开发验证平台、2028 年量产）；物理引擎 Fysics / Fysiverse 适配。

**证据类型**：中试基地 / 政府背书、与优必选的合资与融资（5 亿元天使轮、投后 40 亿元）、Day 0 模型适配、大规模并行仿真、整机厂商联合验证。
**语气**：自主可控、国家战略、产业共建、务实落地（工业巡检、智慧物流、民生服务）。

---

### 4. 摩尔线程：用「全功能 GPU / 算渲仿一体」做差异化

**核心话术**

- 标题：「**具身智能，从仿真走向真实世界**」。
- 差异化句：「**全功能 GPU：『算渲仿』一体化算力底座**」——单颗芯片同时集成 **AI 计算 + 图形渲染 + 物理仿真与科学计算 + 视频编解码**，区别于只做 AI 的 GPU。
- 架构句：「**云边端协同**」：云端 MTT S5000 + 夸娥 KUAE 集群（万卡→十万卡）；仿真 MT Lambda；端侧长江 SoC / MTT E300（50 TOPS）。
- 愿景句：打造面向物理实体的「**智能体工厂**」（模型训练工厂 / 词元生产工厂 / 智能体生产工厂）。
- 逻辑句：「具身智能要同时算语言、图形和物理规则，所以需要『算渲仿』一体的通用 GPU。」

**产品栈**

MTT S5000 + KUAE 集群、MT Lambda（Lambda-Sim / Lab、MuJoCo-Warp-MUSA、Newton-MUSA、MT AlphaCore、MT Photon、Torch-MUSA）、长江 SoC / MTT E300、MUSA 统一架构、ROS 2。

**证据类型**：开源（MuJoCo-Warp-MUSA 较 CPU 最高 40x 加速）、智源 RoboBrain 2.5 千卡训练、RLinf 官方 CI 接入、EvoPhys-World 世界模型、π0.5 双臂装配真机成功率 92%、与国际主流 GPU 的曲线对齐。
**语气**：技术硬核、国产替代、开源共建、性能对标国际主流。

---

### 5. 其他可参照

| 公司 | 占位词 | 一句话话术 | 证据 |
|---|---|---|---|
| **地瓜机器人 / 地平线** | 「物理 AI」「机器人智能化底座」 | 「软硬一体的具身智能基础设施，不做本体」 | 旭日芯片累计出货 1000 万片、100+ 品类、客户覆盖率 70%+、25 万开发者、RoboGo 平台（训练到真机周期 3 个月→1 周） |
| **高通** | 「Physical AI」「Brain of the Robot」 | 「从家用机器人到全尺寸人形，低功耗安全级边缘 AI」 | Dragonwing IQ10（700 TOPS、18 核 Oryon、安全岛）、IQ10 RRD 参考设计、NEURA「大脑 + 神经系统」、MoveIt / ROS 2 / MLOps 数据飞轮 |

---

## 横向对比表

| 维度 | NVIDIA | AMD | 沐曦 MetaX | 摩尔线程 | 地瓜 | 高通 |
|---|---|---|---|---|---|---|
| 品类主词 | Physical AI | Physical AI + Robot Brain | 具身智能 / 国产算力 | 具身智能 + 物理 AI | 物理 AI / 具身智能 | Physical AI |
| 一句话定位 | 平台公司，不造机器人 | 开放全集成机器人大脑 | 国产全栈 GPU 底座 | 全功能 GPU，算渲仿一体 | 机器人智能化底座 | 低功耗安全边缘大脑 |
| 架构比喻 | 三台计算机 | 脊柱到关节、传感器到大脑 | 云侧训练 + 端侧推理 | 云边端 + 智能体工厂 | 软硬一体 + 端云协同 | 大脑 + 神经系统 |
| 主打产品 | Isaac / GR00T / Cosmos / Jetson | Kria AI SOM + FPGA | 曦云 C + 曦选创智 SoC | S5000 + MT Lambda + E300 | 旭日 S600 / 7 系列 | Dragonwing IQ10 |
| 目标客户 | 全球机器人 / 工业巨头 | 开发者、AMR / 人形 | 国产整机厂、模型厂 | 国产机器人与模型生态 | 机器人厂商 | 人形 / AMR / 工业 |
| 主要证据 | 生态名单、GTC、开放模型 | 开放 SDK、对比数据 | 中试基地、合资、Day 0 适配 | 开源、千卡训练、真机实测 | 出货量、客户覆盖率、开发者 | 参考设计、合作伙伴 |
| 语气 | 定义者、宏大 | 挑战者、务实 | 自主可控、产业共建 | 技术硬核、开源 | 规模化、生态 | 安全、能效、可扩展 |

---

## 对入门宣传稿的直接借鉴

1. **用词选择**：面向海外 / 技术读者用 **Physical AI**；面向国内产业用 **具身智能**；要强调落地就说 **机器人**。建议开头定义 Physical AI，再落到具身智能 / 机器人。
2. **必写的四段式**：`定义品类 → 为什么是现在 → 一句话架构 → 案例 / 生态`。「为什么是现在」可直接借 NVIDIA 的「端到端模型 + 仿真成熟 + agentic AI」三要素。
3. **一句话架构**传播效率最高，模板：`训练在哪 → 仿真在哪 → 端侧跑在哪`（NVIDIA 三台计算机、摩尔云边端、沐曦端云协同都是这个结构）。
4. **「不造机器人，做底座」** 是芯片公司共同姿态，能同时讨好整机厂和资本；稿子若定位平台 / 参考，可明确这句话。
5. **证据优先用可量化数字**：加速比、并行环境数、出货量、客户覆盖率、开发者数、真机成功率；再补 1–2 个头部伙伴名。
6. **对标要谨慎**：AMD / 沐曦「对标 Thor」是公司自述或目标口径，引用时注明「官方宣称 / 规划」；「国产英伟达」「机器人界英伟达」是媒体标签，不是官方自称。

---

## 参考资料

> 以下条目的原文正文（抓取所得纯文本）已按编号保存在 [promo-originals/index.md](promo-originals/index.md) 中，可在对应分类目录下按 `R###` 查找。

### NVIDIA

| 材料 | 类型 | 时间 | 可用点 |
|---|---|---|---|
| [The State and Future of Physical AI: Robotics, NVIDIA Isaac, and AI Factories（AI Day Seoul 2026）](https://www.nvidia.com/en-us/on-demand/session/aidayseoul26-ad1007/) | 演讲 | 2026-11 | 原话「NVIDIA 是平台公司，不造机器人」；「三台计算机：DGX 训练、RTX 仿真、Jetson 部署」；「三分之二 GDP 在物理世界」；端到端模型 + 仿真 + agentic AI 三要素。 |
| [NVIDIA Robotics 官方页](https://www.nvidia.com/es-es/industries/robotics/) | 官网 | 2026 | 三台计算机方案；人形、安全、数字孪生、合成数据、机器人学习等用例；Apptronik、Foxconn、Boston Dynamics 等案例。 |
| [Humanoid Robots 用例页](https://www.nvidia.com/en-us/use-cases/humanoid-robots/) | 产品页 | 2026 | 三套 AI 系统（DGX / OVX+RTX / Jetson Thor）；Isaac GR00T；Isaac Sim / Lab；GR00T 训练数据构成。 |
| [NVIDIA and Global Robotics Leaders Take Physical AI to the Real World](https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world) | 新闻稿 | 2026-03-16 | GTC 生态名单（FANUC、ABB、YASKAWA、KUKA、Figure、Agility、Boston Dynamics、1X、AGIBOT 等）；Cosmos 3；Isaac Lab 3.0；GR00T N1.7；黄仁勋「每家公司都会成为机器人公司」。 |
| [Japan's Robotics and Manufacturing Leaders Build on NVIDIA Cosmos](https://investor.nvidia.com/news/press-release-details/2026/Japans-Robotics-and-Manufacturing-Leaders-Build-on-NVIDIA-Cosmos-to-Advance-Physical-AI-Frontier/default.aspx) | 新闻稿 | 2026-07-15 | Cosmos 3 Edge 端侧世界模型；Cosmos Coalition 开放联盟；日本产业生态（FANUC、Yaskawa、Kawasaki、Sony、SoftBank 等）。 |
| [NVIDIA 生成式物理 AI 术语页](https://www.nvidia.com/en-us/glossary/generative-physical-ai/) | 术语页 | 2026 | Physical AI 的定义；合成数据、Omniverse、Cosmos、Isaac 的关系。 |
| [NVIDIA Physical AI 学习路径](https://docs.nvidia.com/learning/physical-ai/) | 文档 | 2026 | Isaac Sim / Lab / ROS、GR00T、Jetson Thor 的学习与开发者入口。 |
| [NVIDIA GTC 主题演讲](https://www.nvidia.com/gtc/keynote/) | 活动页 | 2026 | 年度发布与叙事主舞台。 |

### AMD

| 材料 | 类型 | 时间 | 可用点 |
|---|---|---|---|
| [AMD Kria AI Robotics Developer Platform](https://www.amd.com/en/products/system-on-modules/kria/ai/robotics-developer-platform.html) | 产品页 | 2026 | 「行业首个开放、全集成自主机器人平台」；X199（16 核、40 CU、50 TOPS NPU、128GB LPDDR5X、85W）；Spartan UltraScale+ FPGA 载板；$5,499 MSRP；Day 0 支持 Robotics Software Suite。 |
| [AMD Kria AI 机器人开发者平台（中文）](https://www.amd.com/zh-cn/products/system-on-modules/kria/ai/robotics-developer-platform.html) | 产品页 | 2026 | 中文口径：面向物理 AI 与机器人；异构计算；确定性、低时延；ROCm；开放生态。 |
| [即刻订购 AMD Kria AI 机器人开发平台（中文博客）](https://www.amd.com/zh-cn/blogs/2026/order-the-amd-kria-ai-robotics-developer-platform-now.html) | 博客 | 2026-12-11 | 「感知、推理和行动」；工厂机器人、AMR、移动操作、人形；「覆盖从脊柱到关节、传感器再到大脑」；「机器人大脑」定位。 |
| [AMD Kria AI Solutions](https://www.amd.com/en/products/system-on-modules/kria/ai.html) | 产品页 | 2026 | 「Powering the next era of autonomous robotics」「Setting a New Standard for the Robot Brain」。 |

### 沐曦 MetaX

| 材料 | 类型 | 时间 | 可用点 |
|---|---|---|---|
| [沐曦成为国家人工智能应用中试基地（具身智能）共建合伙人](https://www.metax-tech.com/ndetail/12605.html) | 公司新闻 | 2026-05-18 | 「1+6+X」战略；MXMACA 软件栈；为具身智能大模型训练、推理及机器人终端提供底层算力；工业巡检、智慧物流、民生服务场景。 |
| [曦选创智官网](https://xilect.com/) | 官网 | 2026 | 沐曦 × 优必选联合创立；「为中国具身智能打造自主可控的『国产大脑』」；端侧计算平台；云侧训练 + 端侧执行。 |
| [曦选创智完成 5 亿元天使轮融资](http://www.cnstock.com/commonDetail/827402) | 新闻 | 2026-11-11 | 「大小脑一体」SoC；以全面超越 NVIDIA Thor 为研发目标；2027 年开发验证平台、2028 年首款 SoC；陈维良「端云协同」表述。 |
| [优必选与沐曦合资公司曦选创智完成融资](http://www.cnstock.com/commonDetail/827587) | 新闻 | 2026-11-12 | 投后估值 40 亿元；聚焦自主可控具身智能端侧芯片与计算平台；面向半结构化环境机器人应用。 |
| [沐曦、优必选联手造芯片（21 世纪经济报道）](https://www.cqrb.cn/news/234/2026-11-12/2819060.html) | 媒体 | 2026-11-12 | 国产 GPGPU 架构路线；以机器人场景牵引「大小脑一体」SoC 与计算模组；对标 NVIDIA Thor；为整机厂和模型厂提供国产算力选择。 |
| [国产 GPU 开启具身智能训练验证（上海证券报）](http://finance.china.com.cn/industry/20261221/6330688.shtml) | 媒体 | 2026-12-21 | 沐曦曦云 C 系列完成千卡监督微调 + 多场景强化学习后训练全流程验证；国产算力在具身智能的验证阶段与卡点（仿真、工具链、云边协同）。 |

### 摩尔线程 Moore Threads

| 材料 | 类型 | 时间 | 可用点 |
|---|---|---|---|
| [具身智能与边缘计算解决方案](https://www.mthreads.com/solution/EmbodiedIntelligence) | 解决方案页 | 2026 | 「具身智能，从仿真走向真实世界」；全功能 GPU「算渲仿」一体化；仿真要高吞吐、训练要大规模、部署要低时延；云边端全栈；MT Lambda / KUAE / 长江 SoC / MTT E300（50 TOPS）。 |
| [具身智能开发者页](https://developer.mthreads.com/embodied-ai) | 开发者页 | 2026 | MT Lambda × MT Robot；仿真—训练—部署工具链；Torch-MUSA、MuJoCo-Warp-MUSA、Newton-MUSA、MT AlphaCore；RoboBrain 2.5 千卡训练、EvoPhys-World 案例。 |
| [RLinf 官方 CI 接入国产 GPU](https://www.mthreads.com/news/350) | 公司新闻 | 2026-09-22 | 「算、渲、仿」一体；「智能体工厂」；云边端全栈；π0.5 双臂装配真机成功率 92%；与国际主流 GPU 训练曲线对齐（r=0.976）。 |
| [MT Lambda-Sim v0.6 更新](https://developer.mthreads.com/news/105) | 产品新闻 | 2026-11-27 | 高保真物理仿真与渲染平台；USD/URDF、批量 IK、刚体/柔性体/流体多物理场、超大规模场景；国产 GPU 仿真与渲染能力。 |
| [摩尔线程开源 MuJoCo Warp MUSA](https://www.mthreads.com/news/290) | 公司新闻 | 2026-03-30 | 具身智能领域首个基于 MUSA 的全功能 GPU 加速物理仿真后端；四足 Go2 训练较 CPU 最高约 40 倍加速；宇树 G1 人形动作跟踪；Sim2Real 真机验证；长江 SoC 端侧部署。 |

### 地瓜机器人 / 地平线

| 材料 | 类型 | 时间 | 可用点 |
|---|---|---|---|
| [地瓜机器人旭日芯片出货超千万片](http://www.cnstock.com/commonDetail/839753) | 新闻 | 2026-12-08 | 累计出货 1000 万片、100+ 机器人品类、S600/S100 客户覆盖率 70%+、25 万开发者、42 个国家、旭日 7 系列、Agentic Making、RoboGo 平台（训练到真机 3 个月→1 周）。 |
| [地瓜机器人完成 4 亿美元 C 轮融资](https://www.zgcgroup.com.cn/xwzx/jtyw/art/2026/art_259cff1720224070879ebead65427b22.html) | 新闻 | 2026-09-17 | 2026 上半年营收数倍增长；旭日芯片累计出货 800 万片；具身智能进入量产级出货；S600 获它石智航、千寻智能、自变量、优必选等 20+ 客户；客户覆盖率 50%+。 |
| [芯片出货超千万后，地瓜胡春旭预判明年具身智能爆发场景](https://www.nfnews.com/content/K3BDBGVDoY.html) | 媒体 | 2026-12-08 | DDC 2026；端云协同判断；「算力不是越大越好」；旭日 7 系列 16–100 TOPS；品类爆款（扫地机、割草机、陪伴、运动）。 |
| [资本加注「机器人界英伟达」，地瓜机器人再融资 4 亿美元](https://static.nfnews.com/content/202609/17/c12826578.html) | 媒体 | 2026-09-17 | 「机器人界英伟达」为媒体标签；地瓜由地平线 AIoT 团队拆分；定位机器人智能化「底座型公司」，不做机器人本体。 |

### 高通 Qualcomm

| 材料 | 类型 | 时间 | 可用点 |
|---|---|---|---|
| [Qualcomm Introduces a Full Suite of Robotics Technologies](https://www.qualcomm.com/news/releases/2026/01/qualcomm-introduces-a-full-suite-of-robotics-technologies-power) | 新闻稿 | 2026-01-05 | 「Powering Physical AI from Household Robots up to Full-Size Humanoids」；Dragonwing IQ10；「Brain of the Robot」；安全级、高能效、可扩展；Figure 合作。 |
| [NEURA Robotics and Qualcomm Strategic Collaboration](https://www.qualcomm.com/news/releases/2026/03/neura-robotics-and-qualcomm--enter-strategic-collaboration-to-ad) | 新闻稿 | 2026-03-10 | 「Brain + Nervous System」参考架构；认知与超低时延实时控制；Neuraverse 仿真/训练/编排平台；标准化运行时与部署接口。 |
| [Dragonwing Robotics 官方页](https://www.qualcomm.com/internet-of-things/applications/robotics-processors) | 产品页 | 2026 | 「silicon-to-skills」；sense、reason、plan、act 一体化；MoveIt、ROS 2、持续学习闭环；开发者板与参考设计。 |
| [Dragonwing IQ10 Robotics Reference Design](https://www.qualcomm.com/news/onq/2026/06/dragonwing-iq10-robotics-reference-design) | 博客 | 2026-06-02 | 全栈参考设计；最高 700 TOPS；多模态传感器、确定性控制、MLOps/DevOps；工业、AMR、人形。 |
| [Dragonwing IQ10 Series](https://www.qualcomm.com/internet-of-things/products/iq10-series) | 产品页 | 2026 | 700 TOPS（INT8 稠密 350 TOPS）、18 核 Oryon、Adreno GPU、20+ 摄像头传感器、SIL-3 安全岛、长生命周期。 |

---

## 引用与核验说明

- **公司自述需标注**：加速比、并行环境数、出货量、客户覆盖率、成功率、对比数据（如 AMD 对比 Jetson Thor、曦选创智「超越 Thor」）多为公司口径或规划目标；宣传稿中建议写「据公司披露 / 官方宣称」。
- **媒体标签不是官方自称**：「国产英伟达」「机器人界英伟达」等是媒体或市场说法，引用时需区分。
- **时间截面**：本笔记以 2026-12 为截面；芯片型号、价格、软件版本与量产计划迭代快，正式发布前请复核最新信息。
- **规划不是事实**：曦选创智 2027 年验证平台、2028 年量产等为规划节点，引用时写明「计划」。
- **补充线索（未逐条核验链接）**：央视网 2026-07-23 报道 Fysics / Fysiverse 物理引擎适配沐曦平台、支持 4000+ 机器人并行仿真；证券时报 2026-12-09 报道曦云 C 系列完成大晓机器人 Kairos 3.2 具身世界模型 Day 0 适配；上海证券报 2026-07-15 报道地瓜旭日 S600 为 560 TOPS、20+ 家头部客户。写稿引用前建议回到原始报道核对。
- **图片 / 视频版权**：官网演示、发布会与 GTC 画面用于商业宣传前需取得授权，本笔记只提供来源线索。

---

*本笔记由公开资料整理，链接与数据以各公司官网及原始报道为准。*
