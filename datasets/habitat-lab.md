---
type: dataset
title: "Habitat-Lab: A Modular High-Level Library to Train Embodied AI Agents"
venue: "Habitat（ICCV 2019）/ Habitat 2.0（NeurIPS 2021）/ Habitat 3.0（arXiv 2023）；最新 Release v0.3.4"
year: 2019
url: "https://github.com/facebookresearch/habitat-lab"
tags: [benchmark, framework, embodied-ai, navigation, rearrangement, instruction-following, social-navigation, hitl, ppo, imitation-learning, reinforcement-learning, meta, fair, mit]
created: 2026-12-26
updated: 2026-12-26
---

# Habitat-Lab：在 Habitat-Sim 上定义任务、训练与评测具身智能体（导航、重排、指令跟随、人机协作）

Habitat-Lab 是 Meta FAIR 开源的**高层模块化库**，以 [Habitat-Sim](habitat-sim.md) 为核心仿真器，负责定义任务、配置机器人与传感器、训练策略（模仿学习、强化学习或不学习）和用标准指标评测。它覆盖单/多智能体室内任务：导航、物体重排、指令跟随、视觉问答、人机交互（跟随人类、社交导航、人机协作重排）。

本笔记依据 GitHub 仓库（2026-12-26 查询）、AI Habitat 官网与 Habitat 1.0/2.0/3.0 论文摘要整理；**我没有安装、运行或复现基准结果**。

## 概况

- 规模：任务与 episode 由仓库内 YAML 配置和外部任务数据集共同决定；代表性基准包括 Habitat 1.0 导航任务（PointNav、ObjectNav 等）、Habitat 2.0 重排任务（Tidy House、Prepare Groceries、Set Table）、Habitat 3.0 的 Social Navigation 与 Social Rearrangement；支持用户自定义任务与传感器/指标。
- 机器人本体：可配置多种商业机器人与人形化身（URDF），官方示例有 Fetch、Franka、AlienGo；Habitat 3.0 支持带外观与动作的人形化身，以及多智能体/人机协作。
- 采集方式：不依赖真机采集，通过仿真环境与 3D 场景生成 episode；提供 **Human-in-the-loop** 框架，人可用键盘/鼠标或 VR 接口与仿真机器人交互，用于采集具身数据和评测策略。
- 许可证：代码 **MIT**；任务数据集与训练模型跟随场景数据集——Matterport3D 任务数据为 CC BY-NC-SA 3.0 US，Gibson 遵循其 Terms of Use，HM3D 面向学术非商业。
- 架构：`habitat-lab` 核心（任务、环境、传感器、指标、Gym 接口、VectorEnv）+ `habitat-baselines`（PPO 等 RL/IL 基线）；依赖 Habitat-Sim。
- 版本与维护（2026-12-26 查询）：Stars 3,214、Forks 695，仓库未归档；最新 Release **v0.3.4**（2026-05-07），此前 v0.3.3（2025-01-27）、v0.3.2（2024-10-30）；最后 push 为 2026-05-07。README 顶部同样注明「Beyond v0.3.4 … no longer receiving official active development or maintenance by Meta internal teams」。

### 三个版本的演进

| 版本 | 论文 | 主要能力 |
|---|---|---|
| Habitat 1.0 | ICCV 2019，arXiv:1904.01201 | 照片级 3D 场景高速仿真；点导航/目标导航等任务；RL 与模仿学习训练、标准指标评测 |
| Habitat 2.0 | NeurIPS 2021，arXiv:2106.14405 | 引入物理仿真与 ReplicaCAD；家庭重排任务（Tidy House / Prepare Groceries / Set Table）及 RL/HRL 基线 |
| Habitat 3.0 | arXiv:2310.13724（2023） | 人形化身与人类在环（键鼠/VR）；Social Navigation（在未见环境定位并跟随人类）与 Social Rearrangement（人与机器人协作整理场景） |

## 评测协议

- **任务即配置**：任务、场景、机器人、传感器、指标、episode 数据集写在 YAML 中（如 `habitat/config/benchmark/rearrange/skills/pick.yaml`），可用 `overrides` 改参数，例如限制 `max_episode_steps`。
- **Gym 入口**：`gym.make("HabitatRenderPick-v0")` 加载现成任务；或用 `habitat.get_config(...)` + `habitat.gym.make_gym_from_config(config)` 从配置创建环境。
- **指标与数据**：仓库不自带统一榜单，而是按任务数据集（如 PointNav、ObjectNav、Rearrangement）约定成功率、SPL 等指标；评测要在指定 split 与版本上进行，**不同任务/版本的数字不可直接横比**。
- **Habitat Challenge**：在 EvalAI 上**提交代码而非预测**，在未见环境中评测泛化；2019–2023 年举办（官网口径：2021 年 45 支队伍、400 次提交；2020 年 27 队、563 次提交）。
- **多进程调试**：默认 `VectorEnv` 很快但报错信息少；调试时 `export HABITAT_ENV_DEBUG=1` 会切到较慢、较详细的 `ThreadedVectorEnv`，结束记得 unset。

## 已知问题

- **维护停摆风险**：Meta 内部团队在 v0.3.4 后不再官方积极维护；虽未归档，但最后 push 停留在 2026-05-07，新特性与 bug 修复依赖社区 fork。
- **与 sim 的版本耦合**：Habitat-Lab、Habitat-Sim、任务数据集与 Python/gym 版本必须匹配；README 示例仍用旧 `gym` 接口，新环境需按 release note 调整。
- **数据集门槛与许可**：HM3D、Matterport3D、Gibson 等需申请/接受条款、体积大且多为非商业许可；测试用 `habitat_test_scenes` 没有语义标注。
- **物理与操作能力有限**：强项是导航、重排与社交协作；精细接触、软体、触觉等远弱于 MuJoCo / SAPIEN / Isaac Lab，不适合做 VLA 灵巧操作主基准。
- **仿真到现实 gap**：渲染与动力学仍是简化模型；人形化身行为与真实人类有差异，Habitat 3.0 论文也只称自动化评测能给出与真人协作时策略相对排序的「指示」。
- **人类在环评测成本高**：键鼠/VR 接口真实但依赖人工，难以大规模自动复现；交互脚本在部分 Ubuntu 版本有已知 X11 报错（README 注明 macOS 可正常运行）。
- **安装链路长**：需先装带 Bullet 的 Habitat-Sim，再装 `habitat-lab` 与 `habitat-baselines`；Docker 镜像每年随挑战赛更新约一次，未必覆盖最新版本。

## 怎么使用

安装（以 README 的 stable 流程为例）：

```bash
conda create -n habitat python=3.9 cmake=3.14.0
conda activate habitat
conda install habitat-sim withbullet -c conda-forge -c aihabitat

git clone --branch stable https://github.com/facebookresearch/habitat-lab.git
cd habitat-lab
pip install -e habitat-lab          # 核心库
pip install -e habitat-baselines    # RL/IL 基线与额外依赖
```

下载最小测试数据并跑通 Pick 任务：

```bash
python -m habitat_sim.utils.datasets_download --uids habitat_test_scenes --data-path data/
python -m habitat_sim.utils.datasets_download --uids habitat_test_pointnav_dataset --data-path data/
python examples/example.py
```

最小 Python 调用（与原 README 一致，旧 `gym` 接口）：

```python
import gym
import habitat.gym

env = gym.make("HabitatRenderPick-v0")
observations = env.reset()
terminal = False
while not terminal:
    observations, reward, terminal, info = env.step(env.action_space.sample())
```

- 用配置创建环境：`config = habitat.get_config("benchmark/rearrange/skills/pick.yaml", overrides=["habitat.environment.max_episode_steps=20"])`。
- 交互式调试 Fetch 在 ReplicaCAD 中操作：`pip install pygame==2.0.1 pybullet==3.0.4` 后运行 `python examples/interactive_play.py --never-end`。
- 文档：[Habitat-Lab 文档](https://aihabitat.org/docs/habitat-lab/index.html)、[Habitat 2.0 快速上手](https://aihabitat.org/docs/habitat2/)、2020 教程系列；Docker 镜像见 README 的 `fairembodied/habitat-challenge`。

## 我的判断

- **生态位置**：Habitat 是「室内导航 / 重排 / 指令跟随 / 社交导航 / 人机协作」方向的标准基础设施；sim 提供速度与 3D 场景，lab 提供任务抽象、训练和评测，2019–2023 年的相关论文与 Challenge 大量基于它，至今做 VLN、ObjectNav、Rearrange 仍绕不开。
- **与 VLA 操作生态互补**：仓库现有的操作类基准（[LIBERO](libero.md)、[RoboCasa](robocasa.md)、[RoboTwin 2.0](robotwin-2.md)、[RLBench](rlbench.md)、[CALVIN](calvin.md)）解决的是桌面/家务操作与 VLA 评测；Habitat 更偏移动、长程导航、语言指令与多人/人机交互，两者不是替代关系。
- **2026 年的使用建议**：锁定 v0.3.4 与匹配的 sim 版本；若需持续维护，评估社区 fork；不要把 Habitat 当作新操作项目的首选仿真器。
- **值得借鉴的设计**：任务/episode 配置外置、Gym 与 VectorEnv 接口、Human-in-the-loop 设施，以及 Habitat 3.0 把「社会性协作」引入具身评测的思路；这种“任务与仿真器解耦”的工程方式对自建系统很有参考价值。
- **研究选题线索**：3.0 的 Social Navigation / Social Rearrangement 仍是较新方向，且论文展示了「机器人主动让路」等涌现行为；如果做 LLM/VLM 驱动的人机协作或长程导航，这是现成的仿真试验场。

## 相关笔记

- 模型：[VLA 概述](../topics/vla.md)（操作类 VLA 与导航/移动路线对照）
- 代码/仿真器：[Habitat-Sim](habitat-sim.md)、[MuJoCo](../code/mujoco.md)、[Isaac Lab](../code/isaac-lab.md)、[ManiSkill](../code/maniskill.md)、[robosuite](../code/robosuite.md)、[SimplerEnv](../code/simpler-env.md)
- 数据/基准：[SAPIEN](sapien.md)、[RLBench](rlbench.md)、[CALVIN](calvin.md)、[LIBERO](libero.md)、[LIBERO-Plus](libero-plus.md)、[RoboCasa](robocasa.md)、[RoboTwin 2.0](robotwin-2.md)、[DROID](droid.md)、[AgiBot World](agibot-world.md)
- 公司：[NVIDIA](../companies/nvidia.md)
- 专题：[评测](../topics/eval.md)、[Sim2Real](../topics/sim2real.md)、[软件基础设施](../topics/infrastructure.md)、[控制与机器人学基础](../topics/control-foundations.md)
- 资源：[模拟器选型与仓库清单](../resources/README.md)、[Embodied-AI-Guide 导读](../resources/embodied-ai-guide.md)

## 来源

- [facebookresearch/habitat-lab](https://github.com/facebookresearch/habitat-lab) 及 [GitHub API](https://api.github.com/repos/facebookresearch/habitat-lab)、[Releases](https://github.com/facebookresearch/habitat-lab/releases)，2026-12-26 查询（Stars 3,214、Forks 695、最新 Release v0.3.4 发布于 2026-05-07）
- [AI Habitat 官网](https://aihabitat.org/)（Habitat 组成、Challenge 统计、任务定位），2026-12-26 查看
- [Habitat-Lab 文档](https://aihabitat.org/docs/habitat-lab/index.html)、[Habitat 2.0 文档](https://aihabitat.org/docs/habitat2/)
- 论文：Habitat（[arXiv:1904.01201](https://arxiv.org/abs/1904.01201)，ICCV 2019）、Habitat 2.0（[arXiv:2106.14405](https://arxiv.org/abs/2106.14405)，NeurIPS 2021）、Habitat 3.0（[arXiv:2310.13724](https://arxiv.org/abs/2310.13724)，2023；摘要：人形仿真、Human-in-the-loop、Social Navigation 与 Social Rearrangement）
- 仓库 README 与示例脚本（安装、Gym 入口、数据下载、交互调试），2026-12-26 查看
