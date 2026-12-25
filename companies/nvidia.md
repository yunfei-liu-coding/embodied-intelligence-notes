---
type: company
tags: [simulation, vla, world-model, gpu, hardware, platform]
created: 2026-12-25
updated: 2026-12-25
---

# 英伟达（NVIDIA）

纳斯达克代码 NVDA，总部美国圣克拉拉。官网：nvidia.com，机器人开发者入口：developer.nvidia.com/isaac

这篇笔记的重点是它在机器人领域的工具链。公司主业是 GPU 和数据中心，机器人相关收入在财报里没有单独披露。

## 定位和产品

英伟达不制造机器人，它提供的是从数据采集、仿真、训练到部署的整套工具，以及运行这些工具的算力。

| 层次 | 产品 |
|---|---|
| 算力 | 数据中心 GPU（训练）、RTX PRO 工作站（仿真和训练）、Jetson Thor（机器人本体上的推理） |
| 仿真 | Isaac Sim、Isaac Lab、Newton 物理引擎 |
| 模型 | GR00T 系列（操作策略）、Cosmos 系列（世界模型） |
| 数据 | Isaac Teleop 遥操作采集、GR00T-Mimic 和 GR00T-Dreams 合成数据工具、开源数据集 |
| 部署 | Isaac ROS |
| 参考整机 | Isaac GR00T Reference Humanoid Robot（2026-06-01 发布，基于宇树 H2 Plus） |

## 团队来源

- 创始人黄仁勋在 2026 年不再担任 CEO，CFO Colette Kress 任临时 CEO。这是新华社对 2026 年 11 月财报的报道，交接原因和后续安排我没有查到。
- 机器人模型主要由公司内的 GEAR 团队研发。Newton 的一个求解器 Kamino 由迪士尼研究院开发，另一个求解器 MuJoCo Warp 与 Google DeepMind 的 MuJoCo 同源。

## 融资和客户

### 营收

2027 财年第三季度（截至 2026-10-25）：

| 项目 | 金额 | 同比 |
|---|---|---|
| 总营收 | 1158 亿美元 | +103% |
| 数据中心业务 | 1076 亿美元（约占 93%） | +110% |
| 边缘计算（含 PC、游戏、机器人和汽车） | 82 亿美元 | +42% |

来源是英伟达财报。机器人业务的单独收入没有披露。

### 客户和合作方

以下均为英伟达官方或博客中提到的采用方：

- **GR00T 平台**：1X、Agility Robotics、ANYbotics、Skild AI、Boston Dynamics、傅利叶、Galbot、NEURA Robotics、小鹏机器人。
- **GR00T 2**：富士康（服务器产线自动化）、西门子（工业场景评估）、Nexuni（洗衣处理）。
- **Newton**：Skild AI、三星、光轮智能。
- **参考整机**：Ai2、苏黎世联邦理工学院、斯坦福机器人中心、加州大学圣迭戈分校。
- **生态合作**：与 Hugging Face 合作，把 GR00T 1.7、Isaac Teleop 等接入 LeRobot。

## 技术路线

### 1. Isaac GR00T 开发平台

这是英伟达机器人工具链的主线，覆盖人形机器人开发的每个阶段。下表来自英伟达 2026-07 的技术博客。

| 阶段 | 工具 | 作用 |
|---|---|---|
| 搭建仿真环境 | Isaac Lab-Arena | 创建用于数据生成、训练和测试的仿真环境 |
| 采集数据 | Isaac Teleop | 通过 XR 设备采集人类示范数据，支持 CloudXR |
| 训练策略 | GR00T 1.7 和训练脚本 | 用仿真和真机数据做后训练 |
| 评估策略 | Isaac Lab-Arena | 部署到真机前，在仿真里闭环测试 |
| 部署 | Isaac ROS 和 Jetson Thor | 导出为可部署的包，在机器人上实时推理 |

平台是模块化的，可以只用其中一部分，接入自己的工具链。

### 2. GR00T 系列模型

GR00T 是视觉-语言-动作（VLA）模型，采用双系统结构：视觉语言模型负责理解，扩散 Transformer 负责生成动作。

| 版本 | 发布时间 | 要点 |
|---|---|---|
| GR00T N1 | 2025-03 | 首个开放的人形机器人基础模型，技术报告为 arXiv:2503.14734 |
| GR00T N1.5 | 2025-06 | 视觉语言模型在训练中冻结；加入 FLARE 损失，可以从人类视频学习 |
| GR00T N1.6 | 2025-12-15 | 换用 Cosmos-Reason-2B 作为骨干；动作模型扩大到 32 层；预测相对动作 |
| GR00T 1.7 | 2026-07 | 首个允许商用的版本；用约 3.2 万小时真机数据和约 0.8 万小时仿真数据训练；支持导出 ONNX 和 TensorRT |
| GR00T 2 | 2026-11-09 发布 | 基于 Cosmos 的世界动作模型；训练数据含 10 万小时人类第一视角视频 |

GR00T 1.7 的细节（当前主力版本）：

- **规模**：30 亿参数。
- **输入输出**：输入图像、语言指令和机器人状态，输出连续动作；动作区间上限为 40 步，官方示例通常用 8 到 16 步。
- **许可证**：代码是 Apache 2.0，模型权重是 NVIDIA Open Model License，允许商用。
- **代码仓库**：`NVIDIA/Isaac-GR00T`，权重在 Hugging Face。
- **下载量**：官方页面称模型下载超过 27 万次。

GR00T 2 的官方数据：

- 50 个评测任务中，不做任务专用示范也能完成 40 个。
- 每个任务给 1 条示范时平均成功率 71%，给 5 条时为 95%。
- 在 RoboCasa365、RoboLab、RoboDojo、MolmoSpaces 四个基准上进入前三。

合成数据工具：

| 工具 | 发布时间 | 作用 |
|---|---|---|
| GR00T-Mimic | 2025-03 | 用少量人类示范，借助 Omniverse 和 Cosmos 扩增已有数据 |
| GR00T-Dreams | 2025-05 | 输入一张图片，用 Cosmos Predict 生成机器人在新环境执行新任务的视频，再提取动作数据 |

英伟达称 GR00T N1.5 用 GR00T-Dreams 生成的数据训练，只用了 36 小时，而人工采集需要近三个月。

### 3. 仿真和物理引擎

| 工具 | 定位 | 要点 |
|---|---|---|
| Isaac Sim | 基于 Omniverse 的机器人仿真应用 | 负责场景搭建、机器人导入、物理、渲染、传感器和 ROS 2 集成；已在 GitHub 开源 |
| Isaac Lab | GPU 加速的机器人学习框架 | 定义任务的观测、动作、奖励和重置，连接物理后端和强化学习库 |
| Isaac Lab-Arena | 策略评估框架 | 在 Isaac Lab 之上组合场景、机器人和任务，运行评估并输出指标 |
| Newton | GPU 加速的开源物理引擎 | 基于 Warp 和 OpenUSD，是 Isaac Lab 可选的物理后端 |
| MuJoCo Warp | Newton 中的求解器 | 把 MuJoCo 的计算搬到 GPU 上并行执行 |
| PhysX | 英伟达自家的物理引擎 | Isaac Sim 的传统物理后端 |

Isaac Sim 6.0（2026 年 6 月发布）的主要变化：

- **Newton 后端**：支持用 Newton 做机器人导入、搭建和软件在环测试。
- **统一执行器**：执行器模型移到 Newton 仓库，Isaac Lab 训练和 Isaac Sim 测试可以用同一套。
- **AI 助手集成**：新增 Isaac Sim MCP 服务器和 Agent Skill，可以让 AI 编程助手操作仿真器。
- **传感器**：渲染类传感器可以按不同频率采集；新增声学传感器和结构光相机。
- **其他**：可以通过浏览器远程访问图形界面；Windows 上原生支持 ROS 2。

Isaac Lab 3.0（2026 年 11 月发布）的主要变化：

- 可以在 PhysX 和 Newton 之间切换，也可以不安装 Isaac Sim、单独运行 Newton。
- 新增面向基础模型（如 GR00T）的强化学习后训练库。
- 可以用智能体辅助搭建训练环境。

Newton 1.0（2026 年 3 月发布）的主要能力：

- **刚体求解器**：Kamino 处理闭链机构，比如灵巧手和足式系统；MuJoCo Warp 用于大规模并行训练。
- **可变形体**：用 VBD 求解器模拟线缆、布料和橡胶；用 iMPM 模拟颗粒地形。
- **性能**：官方称在 RTX PRO 6000 Blackwell 上，相比 MJX，运动任务加速 252 倍，操作任务加速 475 倍。

### 4. Cosmos 世界模型

Cosmos 是面向物理 AI 的世界模型系列，在机器人这边主要用于生成合成数据。

| 模型 | 作用 |
|---|---|
| Cosmos Predict | 根据文本、图像或视频生成视频世界；GR00T-Dreams 用的是这一类 |
| Cosmos Reason | 带思维链推理的视频理解模型，用来筛选合成数据 |
| Cosmos Transfer | 把仿真渲染结果转成真实感视频，用于仿真到现实的增强 |
| Cosmos 3 | 英伟达称计划接入 LeRobot，用于在真机数据不足时生成数据 |

GR00T 系列的视觉语言骨干也来自 Cosmos Reason。

### 5. 部署

- **Jetson Thor**：机器人本体的计算模块。旗舰型号 Jetson AGX Thor T5000 配 Blackwell GPU（2070 FP4 TFLOPS）、14 核 Arm CPU 和 128 GB 统一内存，功耗可在 40 到 130 瓦之间配置。
- **Isaac ROS**：GPU 加速的 ROS 2 软件包，用于把训练好的策略部署到机器人上。
- **RTX PRO 6000 Blackwell**：工作站和服务器产品，用于仿真和训练。

## 我的判断

- 英伟达是机器人工具链里覆盖最全的一家，从采集到部署的每个环节都有对应产品，并且各环节之间的数据格式是打通的。
- 开放程度在提高：Isaac Sim 开源，GR00T 1.7 允许商用，Newton 是开源项目。代价是整套流程默认依赖英伟达的 GPU 和 Jetson。
- 版本迭代很快，从 GR00T N1 到 GR00T 2 不到两年，接口和文档变动频繁。学习时以官方文档当时的版本为准，不要依赖旧教程。
- 对工程师而言，按目的可以这样入手：
  - 微调 VLA：从 `NVIDIA/Isaac-GR00T` 的 GR00T 1.7 开始，用 LIBERO 做验证。
  - 强化学习训练：用 Isaac Lab 加 Newton 后端。
  - 合成数据：看 GR00T-Dreams 和 Cosmos Predict。
  - 遥操作采集：用 Isaac Teleop。

## 相关笔记

- 代码：[Isaac-GR00T](../code/isaac-groot.md)、[Isaac Lab](../code/isaac-lab.md)、Isaac Sim、Newton（笔记待写）；[LeRobot](../code/lerobot.md)
- 模型：GR00T N1、GR00T 1.7、GR00T 2、Cosmos（笔记待写）
- 同类公司：[宇树科技](unitree.md)（参考整机使用它的 H2 Plus）；[智元机器人](agibot.md)（GR00T N1.6 的训练数据包含其 Genie-1 机器人的数据）
- 参考资源：[仓库清单](../resources/README.md)

## 来源

- 英伟达技术博客：[Develop Humanoid Robot Policies End-to-End with NVIDIA Isaac GR00T](https://developer.nvidia.com/blog/develop-humanoid-robot-policies-end-to-end-with-nvidia-isaac-gr00t/)，2026-07-07
- 英伟达开发者页面：[Isaac GR00T LLM Info](https://developer.nvidia.com/isaac/gr00t/llm-info.md)，2026-08 更新，2026-12-25 查看
- 英伟达博客：[Practice Makes Precise（GR00T 2、Isaac Lab 3.0）](https://blogs.nvidia.com/blog/robotics-simulation-advancements-corl/)，2026-11-09
- 英伟达新闻稿：[NVIDIA Announces Isaac GR00T Reference Humanoid Robot for Academic Research](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-NVIDIA-Isaac-GR00T-Reference-Humanoid-Robot-for-Academic-Research/default.aspx)，2026-06-01
- 英伟达新闻稿：[NVIDIA Powers Humanoid Robot Industry With Cloud-to-Robot Computing Platforms](https://investor.nvidia.com/news/press-release-details/2025/NVIDIA-Powers-Humanoid-Robot-Industry-With-Cloud-to-Robot-Computing-Platforms-for-Physical-AI/default.aspx)，2025-05-19
- 英伟达博客：[National Robotics Week](https://resources.nvidia.com/en-us-playlist-for-robotics/national-robotics-we)，2026-04-10
- 英伟达技术博客：[Newton Adds Contact-Rich Manipulation and Locomotion Capabilities](https://developer.nvidia.com/blog/newton-adds-contact-rich-manipulation-and-locomotion-capabilities-for-industrial-robotics)，2026-03-16
- 英伟达技术博客：[Building Generalist Humanoid Capabilities with GR00T N1.6](https://developer.nvidia.com/blog/building-generalist-humanoid-capabilities-with-nvidia-isaac-gr00t-n1-6-using-a-sim-to-real-workflow)，2026-01-08
- 英伟达开发者论坛：[Isaac Sim 6.0 General Availability](https://forums.developer.nvidia.com/t/isaac-sim-6-0-general-availability/372621)，2026-06-08
- 英伟达文档：[The Isaac Platform](https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-lab/.hotfixes/2026-11.3/87449422/before/latest/isaac-lab-basics/01-the-isaac-platform.html)，2026-12-25 查看
- 英伟达研究：[GR00T N1.6](https://research.nvidia.com/labs/gear/gr00t-n1_6/)，2025-12-15；[GR00T N1.5](https://research.nvidia.com/labs/gear/gr00t-n15/)，2025-06-09
- NVIDIA 台湾博客：[NVIDIA 与 Hugging Face 为 LeRobot 导入全新模型与框架](https://blogs.nvidia.com.tw/blog/hugging-face-lerobot-models-frameworks-open-robotics/)，2026-07-06
- 英伟达：[2027 财年第三季度财务报告](https://blogs.nvidia.cn/blog/nvidia-announces-financial-results-for-third-quarter-fiscal-2027/)，2026-11-17
- 新华社：[Nvidia's Q3 revenue surges 103 pct](http://www.chinaview.cn/20261118/b1f7504d3a354394bbeee197c16b8e7d/c.html)，2026-11-18
