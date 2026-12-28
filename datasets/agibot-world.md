---
type: dataset
tags: [dataset, bimanual, humanoid, dexterous-hand, tactile, real-world, agibot]
created: 2026-12-25
updated: 2026-12-28
---

# AgiBot World

AgiBot World（智元机器人 / AgiBot，论文里也叫 AgiBot World Colosseo）是香港大学、智元机器人、上海创智学院、上海 AI Lab 合作的大规模真实机器人操作数据集和平台，v1 在 2025-03-09 放到 arXiv（2503.06669，v5 2026-10-20），发表在 IROS 2025。第一作者 Qingwen Bu。

它要做的事是：用统一的人形双臂机器人平台和标准化采集流程，做出**规模大一个数量级、质量可控、覆盖真实场景**的操作数据。最终数据集包含超过 100 万条轨迹、2976 小时、217 个任务、87 个技能、106 个场景，由 100 多台同构机器人采集。基于这份数据，他们训练了通用策略 **GO-1**（Genie Operator-1），并在 2025-09-19 开源了模型权重和代码。

- 论文：[AgiBot World Colosseo: A Large-scale Manipulation Platform for Scalable and Intelligent Embodied Systems](https://arxiv.org/abs/2503.06669)
- 项目页：[agibot-world.com](https://agibot-world.com/)
- 代码和工具：[OpenDriveLab/AgiBot-World](https://github.com/OpenDriveLab/AgiBot-World)
- 数据：[HuggingFace AgiBotWorld-Beta](https://huggingface.co/datasets/agibot-world/AgiBotWorld-Beta)（100 万条，约 43.8 TB）、[AgiBotWorld-Alpha](https://huggingface.co/datasets/agibot-world/AgiBotWorld-Alpha)（约 9.2 万条，约 8.5 TB）；也可从 OpenDataLab 下载

本笔记依据论文 v5、项目页和仓库 README（commit `98f136e`）写成，我没有用过数据训练。

## 规模

| 项目 | 数字 |
|---|---:|
| 轨迹数（v5 最新） | 1,001,552 条 |
| 总时长 | 2,976.4 小时 |
| 任务数 | 217 |
| 技能数 | 87 |
| 场景数 | 106（超过 100 个 1:1 还原的真实场景） |
| 机器人 | 100 多台同构 AgiBot G1 |
| 物体 | 3,000 多种 |
| 采集场地 | 超过 4,000 平方米 |
| 覆盖领域 | 5 个：家庭、零售、工业、餐厅、办公 |
| 时长分布 | 平均约 30 秒，部分任务超过 2 分钟 |
| 发布版本 | Alpha（2024-12/2025-01，约 9.2 万条，约占全量 14% / 10% 子集）、Beta（2025-03，100 万条） |

对比：OXE 有 140 万条但本体、视角、质量不统一；DROID 7.6 万条 350 小时；AgiBot World 用**同构机器人**把规模做到 100 万条 / 3000 小时，这是它的主要卖点。

## 采集平台和流程

### 硬件

- 机器人是 AgiBot G1：双臂+移动底盘的人形上半身配置，每只手是有 6 自由度的手指灵巧手（也能装平行夹爪），腕部/手部带视触觉传感器（visuo-tactile sensors）。
- 相机是头部 + 左右腕部三路视角，部分数据带触觉信息。
- 支持从夹爪到灵巧手、从视觉到触觉的扩展，任务是接触力敏感或精细操作时用灵巧手和触觉。

### 采集流程

- 大规模采集设施按真实场景搭了家庭（卧室、厨房、客厅、阳台）、零售（货架、生鲜区）、工业、餐厅、办公等 106 个场景，超过 3000 种物品。
- 任务设计强调**连续长程操作**：不是只采 5 秒以内的单个原子技能，而是"做一杯咖啡""整理货架"这种多个技能串联的完整任务；平均 30 秒，最长的超过 2 分钟。
- 技能覆盖除了抓放，还刻意包含切、插插头、倒水、擦桌子、叠衣物等不常见但高价值的技能。
- **人在回路（HIL）**：采集后由人工审核标记成功/失败/错误状态，保留并标注错误恢复（error recovery）轨迹；业内常用的失败数据是宝贵资源，但需要标注出哪一步错了、怎么恢复的。
- 标注层级：任务级指令、场景和物品标签、技能（子任务分段）标注、子步骤关键帧和指令、失败恢复的错误状态。
- 数据频率 30 Hz（GO-1 预训练动作块长度和控制频率都设为 30；在 LIBERO 等 10 Hz 数据上微调时改成 10）。

## GO-1：基于 AgiBot World 的通用策略

论文提出 **ViLLA**（Vision-Language-Latent-Action）分层框架，GO-1 是其完整实现，分三阶段训练：

```text
Stage 1  潜在动作模型 LAM：从视频帧对 (I_t, I_{t+H}) 学逆动力学编码器 + 前向解码器，
         用 VQ-VAE 把潜在动作量化成 k=4 个离散 token；训练数据包括 Ego4D 人类视频
Stage 2  潜在规划器 Latent Planner：VLM（InternVL2.5-2B）加 24 层 Transformer，
         以多视角图像和语言为条件预测潜在动作 token，作为具身无关的高层规划
Stage 3  Action Expert：扩散动作专家，以 VLM、潜在规划器输出、本体状态和语言为条件，
         解码 30 步连续动作块，和潜在规划器联合训练
```

- 潜在动作的作用是把网页规模的人类视频和跨本体数据变成"伪动作标签"，弥补有动作标注的机器人数据不足；论文说潜在规划器平均带来 0.12 的任务完成分提升。
- 动作专家用扩散目标建模连续动作分布；潜在规划器用掩码语言建模预测离散 token。
- 开源模型有两个版本：GO-1（完整版，含潜在规划器）和 GO-1 Air（去掉潜在规划器的轻量版）。

### 开源和使用

- 代码基于 [LeRobot](../code/lerobot.md) 数据集 v2.1 格式，Python 3.10、CUDA 12.4 测试过；仓库里有 LIBERO、AgileX、RoboTwin 的微调和部署示例。
- 显存要求（README）：

| 用途 | 显存 | 显卡示例 |
|---|---|---|
| 推理 | 约 7 GB | RTX 4090 |
| 全量微调（batch 16） | 约 70 GB | A100 80GB / H100 |
| 只微调动作专家（batch 16） | 约 24 GB | RTX 4090 / A100 40GB |

- 部署提供 `GO1Infer` 本地推理类和远程推理服务端（HTTP，适合真机没大显存或依赖冲突的情况）。
- 微调命令：`RUNNAME=xxx bash go1/shell/train.sh /path/to/config`，配置分 `DatasetArguments`、`GOModelArguments`、`GOTrainingArguments`、`SpaceArguments`；有单张 RTX 4090 的 debug 脚本。
- 数据读取：用 OpenDataLab CLI 或 `huggingface-cli` 下载原始数据，再用 `any4lerobot` 转成 LeRobot 数据集；可视化用仓库的 `scripts/visualize_dataset.py --task-id ...`，在 rerun.io 里看相机、状态和动作。

## 论文实验和结论

全部评测在真机上进行（作者把"还没做仿真环境"列为局限）。

### 数据质量对策略学习的影响

用 RDT 做预训练对比：

| 对比 | 结果 |
|---|---|
| AgiBot World vs OXE 预训练 | 分布内任务完成分 0.77 vs 0.47，分布外 0.67 vs 0.38，平均提升约 0.30 |
| Alpha 子集（236 小时）vs OXE（约 2000 小时） | 数据量只有 OXE 的约 1/8，成功率更高，说明质量比单纯堆量重要 |
| 人工审核过的 528 条 vs 未审核的 482 条（擦桌子任务） | 数据更少但经过审核的那组任务完成分高 0.18 |

### GO-1 的任务表现

评测 6 个任务：补货上架（Restock Bag）、收拾餐桌（Table Bussing）、倒水（Pour Water）、补货饮料（Restock Beverage）、叠短裤（Fold Shorts）、擦桌子（Wipe Table）。每个任务 10 次 rollout，含 seen 场景和 2 个未见场景（位置泛化、视觉干扰、语言泛化）。

- GO-1 显著好于 RDT-1B 和 π0，尤其在"倒水"（对物体位置鲁棒性要求高）和"补货饮料"（指令跟随）上。
- 复杂任务成功率超过 60%，整体比 RDT 提升 32%；加入潜在规划器在"叠短裤"和"补货饮料"上提升最大。
- 预训练后还要用目标任务的示范微调（lr 2e-5、batch 768、30k 步），论文里的数字是微调后的结果。

### 数据规模 scaling

- 用 Alpha 的 10%、Alpha 全量、Beta 全量训练，轨迹数从 9.2k 到 100 万，四个预训练任务的零样本表现随轨迹数呈幂律增长，Pearson 相关系数 r = 0.97。

## 2026 年更新

项目页在 2026 年上线了 **AGIBOT WORLD 2026** 数据集介绍，和论文 v1 版相比有几处变化：

- 100% 真实场景采集，采用"自由式采集"：遥操作员按现场情况自行设计操作步骤，不按固定脚本。
- 覆盖物体类别、初始位置、操作顺序多个维度的泛化，依靠可移动底盘、头部运动、腰部旋转、升降俯仰扩大采集姿态范围。
- 采集包含力控和有接触/力反馈信息，支持柔顺操作和复杂接触行为的学习。
- 标注层级：高层指令、段级任务描述、动作序列的步骤级拆解、原子技能标签（例如"拉""放"）、目标物体 2D 边界框；保留并标注错误恢复轨迹。
- 想用最新版数据、力控或步骤级标注，优先看项目页 2026 版；README 里的 Alpha/Beta 下载链接对应 2025 年论文版本。

## 已知问题

- **许可证非商业**：数据和代码统一 CC BY-NC-SA 4.0，不能直接商用，且二次分发要同协议；做产品或商业模型要换数据。
- **自采硬件依赖**：数据全是 AgiBot G1 + 6 自由度灵巧手/夹爪采集，动作维度和手型固定。跨本体到 Franka、UR5、ALOHA 需要做动作映射或只用视觉部分；GO-1 的微调也大多基于同构本体。
- **数据体积巨大**：Beta 约 43.8 TB，下载和存储门槛高；Alpha 约 8.5 TB 更适合起步。HuggingFace 有 1 万条 subtask 层次数据集等子集可先用。
- **真机评测不可直接复现**：论文所有分数来自作者的真机场景和内部任务，没有公开的标准仿真环境（作者也说仿真在开发中），外部无法直接对比或复现这些数字。
- **质量审核成本**：人在回路审阅保证了质量，但也是人力和时间的瓶颈；论文显示没审核的数据多也未必更好。
- **标注语言和质量**：任务指令、子任务描述主要来自采集现场，语言多样性和规范性不如众包多标注的 DROID；失败恢复数据的错误类型标注是否完整需要看具体子集。
- **版本之间不通用**：Alpha、Beta 和 2026 版在规模、字段、采集模式上有变化；GO-1 代码默认 LeRobot v2.1 和 30 Hz 设置，换数据要改配置。

## 和 DROID 的对比

| 项目 | [DROID](droid.md) | AgiBot World |
|---|---|---|
| 规模 | 7.6 万条 / 350 小时 | 100 万条 / 2976 小时 |
| 本体 | Franka Panda 单臂 + 移动桌 | AgiBot G1 双臂移动人形，灵巧手/夹爪，触觉 |
| 场景 | 564 个，实验室、办公室、住宅，分布式采集 | 106 个，1:1 还原的家庭/零售/工业/餐厅/办公 |
| 采集 | 50 人分布式，Meta Quest 2 遥操作，15 Hz | 100 多台同构机器人，集中采集设施，30 Hz，HIL 审核 |
| 语言 | 众包 3 条/条 | 任务指令、子任务分段、步骤关键帧指令 |
| 特色 | 场景和相机视角多样性、相机标定 | 规模、长程任务、灵巧手/触觉、错误恢复 |
| 许可 | CC-BY 4.0 | CC BY-NC-SA 4.0 |
| 适合用途 | 场景泛化、跨本体预训练、单臂微调 | 双臂/人形/灵巧操作预训练、长程规划、GO-1 微调 |

## 相关笔记

- 公司：[智元机器人（AgiBot）](../companies/智元机器人.md)
- 数据集：[DROID](droid.md)、[Open X-Embodiment](open-x-embodiment.md)、[LIBERO](libero.md)、[RoboTwin 2.0](robotwin-2.md)
- 模型：[LingBot-VA](../models/lingbot-va.md)（预训练用了 AgiBot World）、[π0.5](../models/pi05.md)、[RDT-1B](../code/rdt.md)（论文对照组）
- 代码：[LeRobot](../code/lerobot.md)（数据格式和训练框架）、[vla-evaluation-harness](../code/vla-evaluation-harness.md)
- 专题：[VLA 概述](../topics/VLA概述.md)

## 来源

- 论文：[AgiBot World Colosseo: A Large-scale Manipulation Platform for Scalable and Intelligent Embodied Systems](https://arxiv.org/abs/2503.06669)，v1 2025-03-09，v5 2026-10-20；[HTML v5](https://arxiv.org/html/2503.06669v5)；IROS 2025
- 项目页：[agibot-world.com](https://agibot-world.com/)（含 AGIBOT WORLD 2026 介绍）
- 代码：[OpenDriveLab/AgiBot-World](https://github.com/OpenDriveLab/AgiBot-World)，commit `98f136e`，CC BY-NC-SA 4.0
- 数据：[AgiBotWorld-Beta](https://huggingface.co/datasets/agibot-world/AgiBotWorld-Beta)、[AgiBotWorld-Alpha](https://huggingface.co/datasets/agibot-world/AgiBotWorld-Alpha)、[OpenDataLab](https://opendatalab.com/OpenDriveLab/AgiBot-World)
- 模型：[GO-1](https://huggingface.co/agibot-world/GO-1)、[GO-1 Air](https://huggingface.co/agibot-world/GO-1-Air)
