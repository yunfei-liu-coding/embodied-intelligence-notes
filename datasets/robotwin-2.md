---
type: dataset
tags: [benchmark, simulation, bimanual, robotwin, data-generation, domain-randomization]
created: 2026-12-25
updated: 2026-12-25
---

# RoboTwin 2.0

RoboTwin 2.0 是上海交大、上海 AI Lab、香港大学等团队在 2025-06-22 发布的双臂操作数据生成框架和评测基准（arXiv:2506.18088，v2 2025-08-27）。作者包括 Tianxing Chen、Zanxin Chen、Baijun Chen、Zijian Cai 等，通讯作者是姚穆（Yao Mu）等。

它的定位不只是"一个基准"，而是**基座模型时代合成数据的生产工具**：用多模态大模型自动写任务脚本、在仿真里自动生成示范，再通过五类强域随机化缩小 sim-to-real 差距，最后用统一的 50 个双臂任务做横向评测。2025 年下半年开始，RoboTwin 2.0 成为双臂 VLA/WAM 论文最常报的仿真成绩之一（[SimpleVLA-RL](../papers/2025-simplevla-rl.md)、[Fast-WAM](../models/fast-wam.md)、[LingBot-VA](../models/lingbot-va.md) 都评测了它）。

- 论文：[RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation](https://arxiv.org/abs/2506.18088)
- 项目页：[robotwin-platform.github.io](https://robotwin-platform.github.io/)
- 代码：[RoboTwin-Platform/RoboTwin](https://github.com/RoboTwin-Platform/RoboTwin)（MIT 许可，读码时 commit `1170211`）
- 文档：[robotwin-platform.github.io/doc](https://robotwin-platform.github.io/doc/)
- 数据：[HuggingFace TianxingChen/RoboTwin2.0](https://huggingface.co/datasets/TianxingChen/RoboTwin2.0)

## 概况

- **规模**：50 多个双臂协同任务；预采集超过 10 万条双臂操作轨迹，放在 HuggingFace 上。
- **机器人本体**：支持 5 种平台，每种都是双臂配置——Aloha-AgileX、Piper、Franka、UR5、ARX-X5。官方基准默认用 Aloha-AgileX；论文里机器人包括 6 自由度（Aloha-AgileX、Piper、ARX-X5）和 7 自由度（Franka、UR5）两类。
- **仿真底座**：基于 SAPIEN 物理引擎，动作规划用 mplib 做运动规划，不是简单的末端位姿 lerp。安装时需要 Vulkan 依赖（`libvulkan1`、`mesa-vulkan-drivers`、`vulkan-tools`）。
- **物体库 RoboTwin-OD**：147 类、731 个物体实例，每个物体带语义标签、操作相关标注和 15 条自动生成加人工校验的语言描述。
  - 534 个自建实例（111 类）：用 Rodin 从图像重建 3D 网格，再做凸分解和网格合并，保证碰撞模型物理正确。
  - 153 个物体（27 类）来自 Objaverse，主要做干扰物，增加视觉和语义多样性。
  - 44 个关节物体实例（9 类）来自 SAPIEN PartNet-Mobility。
  - 每个物体标注关键点和轴：放置点、功能点、抓取点、抓取轴，显式编码可供性（affordance）。
- **背景纹理库**：先用 LLM 和网页抓取得到 1000 条表面描述，Stable Diffusion v2 每条生成 20 张，共 2 万张，经人工过滤保留 1.1 万张高质量纹理。
- **采集方式**：不是人类遥操作，而是 MLLM 生成任务代码 + 仿真执行，再用渲染结果驱动运动规划生成轨迹。
- **许可证**：代码 MIT；数据集和物体库的使用条款见 HuggingFace 页面。

### 任务生成管线

```text
任务名称 + 自然语言描述
        │
        ▼
代码生成 Agent（给定 API 列表、示例、约束）──► 初版任务程序
        │
        ▼
在仿真里执行 10 次 ──► 结构化日志：成功/失败、失败原因、局部执行统计
        │                         │
        │                         ▼
        └──── VLM 观察者逐帧看渲染结果，定位失败步骤、判断是逻辑错还是 API 用错
        │
        ▼
代码修复 Agent 结合日志和 VLM 诊断改程序 ──► 重新执行，最多连续 5 轮
        │
        ▼
达到成功率阈值后输出"专家程序"，批量生成带域随机化的示范
```

- 论文报告自动代码生成的成功率提升 10.9%（摘要口径；表 1 里 RoboTwin 2.0 + 多模态反馈平均成功率 71.3%，比 1.0 的 63.9% 高 7.4 个百分点，比 2.0 无反馈的 62.1% 高 9.2 个百分点）。
- 任务都比"抓取—放到"复杂，包含双臂交接、开合关节、按压、倒液体等；60 自由度机械臂空间约束下的抓取姿态由"本体感知抓取适配"生成：每个物体给多组候选抓取姿态，再做朝向可达性的角度扰动和并行运动规划。
- 低自由度机械臂收益更大：Aloha-AgileX、Piper、ARX-X5 的成功率分别提高 13.5、22.7、5.6 个百分点，Franka 和 UR5 基本不变（平均提升 8.3 个百分点）。

### 五类域随机化

| 维度 | 做法 |
|---|---|
| 场景杂物 | 从 RoboTwin-OD 采样与任务无关的干扰物，带放置标注和碰撞检测；排除与目标物体视觉/语义相似的干扰物 |
| 背景纹理 | 桌面和背景从 1.1 万张纹理库随机选 |
| 光照 | 光源颜色、类型、强度、位置都在物理合理范围内随机 |
| 桌面高度 | 在一定范围内均匀随机，改变视角和物体间空间关系 |
| 语言指令 | MLLM 生成多种句式模板和物体描述（几何、外观、部件属性），每条轨迹独立采样，例如"Use left arm to place sauce can..." |

## 评测协议

### 标准设置

- **任务**：50 个双臂任务，默认本体 Aloha-AgileX。
- **训练数据**：论文基准里是单任务、每任务 50 条干净示范。后续论文常改用多任务设置（例如 2500 条干净 + 25000 条随机化示范，见下）。
- **评测条件**：
  - **Easy**：干净场景，固定初始布局。
  - **Hard**：开启杂物、光照、纹理、桌面高度随机化，物体位姿和布局也随机。
- **次数**：每个任务 100 次 rollout（有些后续工作用 100 次 × 50 任务，也有 1000 个场景）。
- **指标**：成功率。按任务步数通常分 Horizon=1/2/3 三档汇报，便于看长程能力。
- **榜单**：[robotwin-platform.github.io/leaderboard](https://robotwin-platform.github.io/leaderboard)。

### 论文原始基准分数（单任务 50 条干净示范）

| 方法 | Easy | Hard |
|---|---:|---:|
| ACT | 29.7 | 1.7 |
| Diffusion Policy | 28.0 | 0.6 |
| DP3 | 55.2 | 5.0 |
| RDT | 34.5 | 13.7 |
| π0 | 46.4 | 16.3 |

论文的解读：非预训练方法（ACT、DP、DP）在 Hard 条件下几乎归零；预训练过的 RDT、π0 更抗扰动，但从干净到随机化仍掉 20.8 和 30.1 个百分点；DP3 少样本最好，部分原因是仿真里能拿到完美点云和干净背景分割。

### 后续论文的分数（多任务训练，不要直接和上表对比）

2025 年底到 2026 年的方法通常在 RoboTwin 2.0 上用多任务混合数据训练（2500 干净 + 25000 随机示范），成绩明显提高：

| 方法 | Clean | Rand. | 平均 | 来源协议 |
|---|---:|---:|---:|---|
| π0 | 65.9 | 58.4 | 62.2 | [Fast-WAM](../models/fast-wam.md) 表 |
| π0.5 | 82.7 | 76.8 | 79.8 | 同上 |
| Motus | 88.7 | 87.0 | 87.8 | 同上 |
| LingBot-VA（具身预训练） | 92.9 | 91.5 | 92.2 | [LingBot-VA](../models/lingbot-va.md) |
| Fast-WAM（无具身预训练） | 91.9 | 91.8 | 91.8 | Fast-WAM |

对比时要先看训练数据量和训练步数是否一致；RoboTwin 论文自己报的基准是**单任务 50 条示范**，而后续论文大多是**多任务大量示范 + 更强 VLA 预训练**。

### 真实世界迁移实验结果（论文）

在 COBOT-Magic 双臂平台上测 4 个任务（Stack Bowls、Handover Block、Pick Bottle、Click Bell），策略用 RDT。对比三种训练方式：10 条干净真机示范；同样 10 条真机 + 1000 条 RoboTwin 2.0 随机化合成轨迹；只用 1000 条合成轨迹。评测四种组合：干净/杂物桌面 × 见过/未见背景。

- 10 条真机 + 1k 合成，四种设置平均成功率比只用 10 条真机高 24.4 个百分点（论文原话）。
- 只用合成数据零样本，在两种未见背景设置上分别也有 21.0 和 20.5 个百分点的提升；训练时没见过"见过的背景"，对应格子空缺。
- 场景越杂、背景越陌生，合成数据的收益越大。

## 已知问题

- **仿真物理和真实差距**。布料、液体、柔性物体不在任务范围内；接触力、摩擦、相机噪声都比真实简单。论文说 2.0 提升了 fidelity，但真实双臂操作仍有明显差距。
- **评测协议不统一**。论文基准是单任务 50 示范；后续研究多用多任务训练，数字口径不同；同一模型在不同论文里的 RoboTwin 分数可能差 10 到 20 个百分点。
- **Easy/Hard 与初始状态数**。不同论文的 Hard 随机化范围和随机种子不一致（有的 100 场景，有的 1000 场景），跨论文对比有风险。
- **动作与频率设置**。仿真动作默认 50 Hz，但视频帧率和运动规划频率各论文处理不同；LingBot-VA 就明确把视频从 50 Hz 降到 12.5 Hz、动作保持 50 Hz。
- **生成数据的任务分布有偏**。自动生成的 50 个任务偏向刚体、桌面、双臂，不能代表移动操作、灵巧手或长时家务。
- **自动代码生成仍有失败**。无反馈时平均成功率 62.1%，需要多模态反馈和最多 5 轮修复才能达到较高成功率；部分任务仍可能生成不了可用的专家程序。
- **代码和依赖重**。需要 Vulkan、SAPIEN、mplib、PyTorch3D 等；RoboTwin 的 README 要求特定 commit 的 RoboTwin、指定依赖版本，GPU 渲染有环境坑。

## 怎么使用

按照官方文档安装（可从 README 的简短步骤入门）：

1. 系统依赖：`sudo apt install libvulkan1 mesa-vulkan-drivers vulkan-tools`。
2. 克隆仓库并切到指定版本（文档指定 commit；后续其他项目会要求 `2eeec322` 等特定版本）：
   ```bash
   git clone https://github.com/RoboTwin-Platform/RoboTwin.git
   cd RoboTwin && git checkout <文档要求的 commit>
   ```
3. 修改 `script/requirements.txt` 的版本（`sapien==3.0.0b1`、`mplib==0.2.1`、`gymnasium==0.29.1` 等），然后 `bash script/_install.sh`。
4. 下载资产：`bash script/_download_assets.sh`。
5. 数据：从 HuggingFace 下载预生成示范，或用自己的任务代码生成。RoboTwin 2.0 的数据格式已有人转成 LeRobot 格式（例如 LingBot-VA 发布的 `robbyant/robotwin-clean-and-aug-lerobot`）。
6. 评测：按各模型的仓库脚本跑，例如 LingBot-VA 用 server-client 方式启动，Fast-WAM 用 `experiments/robotwin/run_robotwin_manager.py`。

## 和 LIBERO 的对比

| 项目 | [LIBERO](libero.md) | RoboTwin 2.0 |
|---|---|---|
| 本体 | 单臂 Franka | 双臂，5 种平台 |
| 任务数 | 130（常用 4 套件 40 任务） | 50+ |
| 数据来源 | 人类遥操作 6500 条 | MLLM 自动写代码 + 仿真生成，10 万+ 轨迹 |
| 重点 | 知识迁移、语言条件、长程 | 双臂协调、域随机化、sim-to-real、数据生成 |
| 难度分布 | 以 10 到 30 步为主 | Horizon 1/2/3，长程任务更多 |
| 使用现状 | VLA 论文标配基准 | 双臂 VLA / WAM / RL 论文标配基准 |

## 相关笔记

- 数据集：[LIBERO](libero.md)、[Open X-Embodiment](open-x-embodiment.md)
- 模型：[Fast-WAM](../models/fast-wam.md)、[LingBot-VA](../models/lingbot-va.md)、[π0](../models/pi0.md)、[π0.5](../models/pi05.md)
- 论文：[SimpleVLA-RL](../papers/2025-simplevla-rl.md)
- 代码：[ManiSkill](../code/maniskill.md)、[robosuite](../code/robosuite.md)、[SimplerEnv](../code/simpler-env.md)
- 路线：[roadmap.md](../roadmap.md)

## 来源

- 论文：[RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation](https://arxiv.org/abs/2506.18088)，v1 2025-06-22，v2 2025-08-27；[HTML v2](https://arxiv.org/html/2506.18088v2)
- 项目页：[robotwin-platform.github.io](https://robotwin-platform.github.io/)
- 代码：[RoboTwin-Platform/RoboTwin](https://github.com/RoboTwin-Platform/RoboTwin)，commit `1170211`，MIT
- 数据：[TianxingChen/RoboTwin2.0](https://huggingface.co/datasets/TianxingChen/RoboTwin2.0)
- 前一版：[RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins](https://arxiv.org/abs/2504.13059)，CVPR 2025 Highlight
