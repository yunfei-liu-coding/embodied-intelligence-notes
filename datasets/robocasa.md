---
type: dataset
tags: [benchmark, simulation, kitchen, mobile-manipulation, robocasa, data-generation]
created: 2026-12-25
updated: 2026-12-25
---

# RoboCasa

RoboCasa 是德克萨斯大学奥斯汀分校（UT Austin）与 NVIDIA 合作的仿真框架和基准，2024-06-04 放到 arXiv（2406.02523），发表在 RSS 2024，作者是 Soroush Nasiriany、Abhiram Maddukuri、Lance Zhang、Adeet Parikh、Aaron Lo、Abhishek Joshi、Ajay Mandlekar、Yuke Zhu。

它的目标是用**真实感强的物理仿真**来放大机器人数据的规模：120 个厨房场景、2500 多个 3D 物体、100 个任务（25 个原子任务 + 75 个 LLM 生成的长时组合任务），用人遥操作提供种子示范，再用 MimicGen 自动合成 10 万条轨迹。

后续版本 **RoboCasa365** 在 2026-02 发布（ICLR 2026，arXiv:2603.04356），把规模扩到 365 个任务、2500 多个厨房场景、3200 多个物体，累计 2200 多小时机器人示范数据，并维护多任务基准榜单。现在仓库 `main` 分支是 RoboCasa365，原来的 2024 版在 `v0.2` 分支。

本笔记依据原始论文 v1、项目文档和仓库 README 写成，我没有运行过环境。

## 概况（2024 原版）

- **规模**：100 个任务；120 个厨房场景；2500 多个 3D 物体、150 多个物体类别，几十种可交互家具和家电；10 万条以上轨迹。
- **机器人本体**：Franka Emika Panda 7 自由度机械臂加 Omron 移动底盘（类似 Omni-Frankie），支持移动操作；文档称也支持人形等跨本体组合。
- **仿真底座**：robosuite + MuJoCo；比 LIBERO 多了移动底盘、更多可交互家电（微波炉、咖啡机、烤箱、水龙头、抽屉、柜门）和程序化生成的厨房布局。
- **资源生成**：物体资产部分用 text-to-3D 模型生成，环境纹理用 text-to-image 模型生成（先 LLM 生成纹理描述，再由生成模型出图）；生成数据和人工资产混用。
- **许可证**：代码 MIT；资产和数据集 CC BY 4.0（RoboCasa365 沿用）。
- **当前仓库**：[robocasa/robocasa](https://github.com/robocasa/robocasa)，读码时 `main` 为 RoboCasa365（commit `8471065`），2024 原版分支 `v0.2`（commit `756598a`）。

### 任务体系

| 类型 | 数量 | 说明 |
|---|---:|---|
| 原子任务 | 25 | 覆盖 8 类基础感觉运动技能：抓放、开关门、开关抽屉、拧旋钮、拨杆、按按钮、插入、导航；每个任务只考一个技能 |
| 组合任务 | 75 | 先把任务归类到 20 个高层厨房活动（泡咖啡、洗碗、备菜、烤面包、取食材、烧水、摆桌、清理、烹饪、蒸菜等），再用 GPT-4 / Gemini 1.5 给每个活动生成具体任务，由人筛选修正后写成代码 |

任务例：ArrangeVegetables（把两个蔬菜从水槽放到切菜板）、MicrowaveThawing（把冷冻食品放进微波炉并启动）、RestockPantry（把柜台上的罐子按柜子里已有罐子的位置摆进去）、PreSoakPan（把锅和海绵放进水槽并开水龙头）、PrepareCoffee（从柜子取杯子放咖啡机下按按钮）。

### 数据集

| 数据 | 规模 | 来源 |
|---|---:|---|
| 人工种子示范 | 1250 条 | 4 名操作员用 3D SpaceMouse 遥操作，每个原子任务 50 条，每条在随机厨房布局、风格和 AI 纹理场景中采集 |
| MimicGen 合成 | 72,000 条 | 用 50 条人工示范作种子，自动为 24 个原子任务各生成 3000 条；身份物体是 Objaverse 资产 |
| AI 生成物体补充 | 28,000 条 | 用 AI 生成物体生成的额外轨迹，合起来构成 10 万条数据集 |

MimicGen 的原理：把每条人工示范切分成以物体为中心的子任务段，新场景里按目标物体实际位姿变换每段，再拼接成新轨迹；生成尝试用拒绝采样，只保留成功轨迹，并在多个仿真进程间并行。

注意：厨房导航任务没有用 MimicGen 生成，因为当时 MimicGen 不能生成移动操作轨迹。

### 论文实验和结果

论文用 robomimic 的 BC-Transformer 做行为克隆，输入图像和本体状态，输出末端位姿增量加夹爪动作。

**原子任务多任务学习**（24 个原子任务，评估 50 次 × 5 个固定厨房场景，物体实例都未见过，其中 2 个场景风格也没见过）：

| 训练数据 | 规模 | 平均成功率 |
|---|---:|---:|
| Human-50 | 1250（每任务 50） | 28.8% |
| Generated-100 | 2,400（每任务 100） | 随规模递增（图中约 31%） |
| Generated-300 | 7,200（每任务 300） | 约 40% |
| Generated-3000 | 72,000（每任务 3000） | **47.6%** |

结论：合成数据越多，多任务策略成功率越高，最终明显超过只用人工数据。门和抽屉容易学，抓放、插入这类物体多样或灵巧度高的技能难学。

**组合任务单任务学习**（5 个代表任务，每任务 50 条人工示范，对比从零训练和用原子任务合成数据预训练后微调）：

| 任务 | 从零训练 | 预训练后微调 |
|---|---:|---:|
| ArrangeVegetables | 2.0% | 12.0% |
| MicrowaveThawing | 0% | 2.0% |
| RestockPantry | 0% | 6.0% |
| PreSoakPan | 0% | 4.0% |
| PrepareCoffee | 0% | 0% |

结论：组合任务在 2024 年非常难，从零训练 5 个任务里 4 个是 0；预训练有帮助但整体成功率仍很低，长程阶段切换和精细操作是主要失败原因。这也是后来 VLA/WAM 论文经常报 RoboCasa 分数的原因——它填补了 LIBERO 没有的移动操作、家电、长程组合任务。

**真机迁移**（Franka 装在移动底盘上，用 DROID 硬件基础设施，20 Hz 仿真、15 Hz 真机，3 个真实厨房抓放任务，每任务 50 条真机示范）：

| 物体 | 只用真机示范 | 真机 + RoboCasa 仿真 | 相对提升 |
|---|---:|---:|---:|
| 见过的物体 | 13.6% | 24.4% | 79% |
| 未见过的物体 | 2.6% | 9.3% | 约 2.6 倍 |

仿真数据对未见物体也有帮助，但绝对成功率仍低。论文指出仿真和真机存在控制器（OSC vs 非 OSC）、频率、相机标定、光照、底盘位置等差异。

## RoboCasa365（2026 更新）

原来 2024 版的 100 个任务在多任务基准上已不足以支撑现在的 VLA/WAM 评测。2026-02-18 发布 RoboCasa365（v1.0，ICLR 2026，arXiv:2603.04356），主要变化：

- **365 个任务**（约 300 个组合任务）、**2500 多个厨房场景**、**3200 多个 3D 物体**。
- **数据量**：600 多小时人类遥操作示范 + 1600 多小时自动生成轨迹，共 2200 多小时。
- **基准和榜单**：[robocasa.ai/leaderboard.html](https://robocasa.ai/leaderboard.html)，2026-04-06 上线，支持 Diffusion Policy、π 系列、GR00T 等通用策略对比，2026-10-28 起接受 agentic 提交（以基础策略为核心的新模型或 agent 封装）。
- **子任务标注**：2026-07-07 起，目标组合任务数据集带逐帧子任务标注（子任务编号、原子技能名、pick/place/navigate 阶段、自然语言指令），支持分层策略学习；2026-10-14 发布全 300 个组合任务的子任务标注管线。
- **版本注意**：2026-05-12 的 v1.0.1 把所有任务 horizon 长度统一增加 1.5 倍，并用最新版本跑评测，否则分数不可比。

如果现在要选 RoboCasa 做实验，默认应该基于 RoboCasa365 的多任务 benchmark，而不是 2024 版的 100 任务单任务设置。

## 已知问题

- **版本和协议混乱**：2024 原版（100 任务、单任务 50 示范）和 RoboCasa365（365 任务、多任务 benchmark、horizon 曾改过 1.5 倍）差别很大。论文里说的 "RoboCasa 平均成功率" 可能指 24 个厨房任务（如 [Cosmos Policy](../models/cosmos-policy.md) 报 67.1%、GR00T-N1 49.6%），也可能指 365 任务多任务榜单，比较前要核对任务集、示范数、horizon 和场景分割。
- **移动操作模拟仍简化**：底盘运动学、导航、障碍物不多；机械臂在移动底盘上配合的物理交互和真实移动机器人有差距。
- **组合任务在旧版很难**：2024 版 BC-Transformer 在组合任务上最高只有 12%，说明当年的数据/模型在长程组合上不够；现在的 VLA 分数高不代表任务简单，可能是预训练和动作头进步。
- **生成物体和纹理有分布偏差**：AI 生成的纹理看起来真实但物理和光照不保证；论文也把评估场景全部换成人工纹理，避免"看到生成纹理就认出场景"。
- **渲染和仿真慢**：厨房场景资产多、物体多，并行采样和训练成本比 LIBERO 高；仓库下载的厨房资产约 10 GB。
- **安装依赖特定分支**：README 要求 robosuite 用 master 分支，且仓库 main 与 v0.2 的 robosuite 版本要求不同；老代码和文档（例如新项目仍引用 `tree/v0.2`）可能和 main 不兼容。
- **数据许可**：代码 MIT，但资产和数据集 CC BY 4.0，商用或再分发需要署名。

## 怎么使用

官方 README 步骤（以当前 RoboCasa365 为主）：

```bash
conda create -c conda-forge -n robocasa python=3.11
conda activate robocasa

# 1. robosuite 用 master 分支
git clone https://github.com/ARISE-Initiative/robosuite
cd robosuite && pip install -e .

# 2. 安装 RoboCasa
cd .. && git clone https://github.com/robocasa/robocasa
cd robocasa && pip install -e .

# 3. 配置宏并下载资产（约 10 GB）
python -m robocasa.scripts.setup_macros
python -m robocasa.scripts.download_kitchen_assets
```

基础使用：

```python
import gymnasium as gym
import robocasa
from robocasa.utils.env_utils import run_random_rollouts

env = gym.make(
    "robocasa/PickPlaceCounterToCabinet",
    split="pretrain",  # 'pretrain' 或 'target'
    seed=0,
)
run_random_rollouts(env, num_rollouts=3, num_steps=100, video_path="/tmp/test.mp4")
```

- 在 Mac 上用 `mjpython` 代替 `python` 跑演示脚本。
- 查看任务/场景/物体演示：`python -m robocasa.demos.demo_tasks`、`demo_kitchen_scenes`、`demo_objects --obj_types aigen`。
- 遥操作采集：`python -m robocasa.demos.demo_teleop`，支持键盘和 SpaceMouse。
- 数据下载、策略训练和评测见 [robocasa.ai/docs](https://robocasa.ai/docs/introduction/overview.html) 的对应章节，排行榜在 [robocasa.ai/leaderboard.html](https://robocasa.ai/leaderboard.html)。
- 要复现 2024 论文实验：切到 `v0.2` 分支并按其文档安装（robosuite 版本要求不同）。

## 和其他基准的关系

| 基准 | 场景 | 任务 | 重点 |
|---|---|---|---|
| [LIBERO](libero.md) | 桌面 | 130（常用 40） | 语言条件、终身学习、单臂 |
| [LIBERO-Plus](libero-plus.md) | 桌面 | 10,030 | 鲁棒性扰动 |
| [RoboTwin 2.0](robotwin-2.md) | 桌面 | 50+ 双臂 | 双臂、域随机化、数据生成 |
| RoboCasa | 厨房 | 100 / 365 | 移动操作、家电、长程家务、多任务 benchmark |

## 相关笔记

- 基准：[LIBERO](libero.md)、[LIBERO-Plus](libero-plus.md)、[RoboTwin 2.0](robotwin-2.md)；代码：[SimplerEnv](../code/simpler-env.md)
- 模型：[Cosmos Policy](../models/cosmos-policy.md)（在 RoboCasa 上报 67.1%）、[π0.5](../models/pi05.md)、[GR00T 2](../models/groot2.md)、[π0](../models/pi0.md)
- 公司：[NVIDIA](../companies/nvidia.md)
- 代码：[robosuite](../code/robosuite.md)、[ManiSkill](../code/maniskill.md)、[vla-evaluation-harness](../code/vla-evaluation-harness.md)
- 专题：[VLA 概述](../topics/vla.md)

## 来源

- 论文：[RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots](https://arxiv.org/abs/2406.02523)，2024-06-04，RSS 2024；[HTML v1](https://arxiv.org/html/2406.02523v1)
- 项目页：[robocasa.ai](https://robocasa.ai/)
- 文档：[v0.2 Overview](https://robocasa.ai/docs/build/html/v0.2/introduction/overview.html)、[最新文档](https://robocasa.ai/docs/introduction/overview.html)
- 代码：[robocasa/robocasa](https://github.com/robocasa/robocasa)，`main` commit `8471065`（RoboCasa365），`v0.2` commit `756598a`（2024 原版），代码 MIT、资产 CC BY 4.0
- RoboCasa365：[README](https://github.com/robocasa/robocasa)、[论文 arXiv:2603.04356](https://arxiv.org/abs/2603.04356)，ICLR 2026；[排行榜](https://robocasa.ai/leaderboard.html)
