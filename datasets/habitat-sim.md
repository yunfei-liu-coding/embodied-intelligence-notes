---
type: dataset
title: "Habitat-Sim: A Flexible, High-Performance 3D Simulator for Embodied AI"
venue: "ICCV 2019（Habitat 平台论文）；最新 Release v0.3.3"
year: 2019
url: "https://github.com/facebookresearch/habitat-sim"
tags: [simulator, embodied-ai, navigation, 3d-scans, rgb-d, bullet, physics, rendering, meta, fair, mit]
created: 2026-12-26
updated: 2026-12-26
---

# Habitat-Sim：为具身 AI 追求极致速度的 3D 仿真器（HM3D、MP3D、ReplicaCAD 等场景 + Bullet 物理）

Habitat-Sim 是 Meta FAIR（原 Facebook AI Research）开源的 C++/Python 3D 仿真器，与高层库 [Habitat-Lab](habitat-lab.md) 配套，代表论文是 ICCV 2019 的 *Habitat: A Platform for Embodied AI Research*（arXiv:1904.01201）。设计哲学写在 README 第一段：**优先仿真速度，而不是仿真能力的广度**。它主要服务导航、重排、指令跟随、人机协作等室内具身任务，不是为 VLA 精细操作设计的。

本笔记根据 GitHub 仓库（2026-12-26 查询，仓库已归档）、Habitat 官网与论文摘要整理；**我没有安装、运行或复现性能数字**。

## 概况

- 规模：内置支持多类 3D 场景资产——真实扫描类 HM3D（1,000 个高分辨率室内 3D 扫描）、Matterport3D、Gibson、Replica、HSSD；CAD 类 ReplicaCAD、YCB、Google Scanned Objects；也支持用户导入其他数据集。
- 机器人本体：通过 URDF 描述，官方示例包括 Fetch（移动操作）、Franka（固定基座臂）、AlienGo（四足）以及定制机器人。
- 采集方式：本身不采集数据，使用现成 3D 扫描/CAD 与基准 episode；可下载测试场景与物体，也可在交互 viewer 里手动操作。
- 许可证：代码 **MIT**；场景与任务数据各有条款——Matterport3D 任务数据集为 CC BY-NC-SA 3.0 US，Gibson 有单独 Terms of Use，HM3D 面向学术非商业研究；**代码开源不等于数据可商用**。
- 传感器与物理：可配置 RGB-D 相机、egomotion 等传感器；刚体与关节动力学通过 **Bullet** 物理引擎集成（`withbullet` 构建）。
- 性能（官方 README 口径，未实测）：渲染 Matterport3D 场景单线程可达几千 FPS、单 GPU 多进程超过 10,000 FPS；Fetch 在 ReplicaCAD 中交互超过 8,000 SPS（每步 = 渲染 1 张 128×128 RGB-D + 1/30 s 刚体动力学）。
- 版本与维护（2026-12-26 查询）：Stars 3,847、Forks 568；最新 Release 为 **v0.3.3**（2026-02-12 发布）；README 顶部注明「Beyond v0.3.4 this project is no longer receiving official active development or maintenance by Meta internal teams」，GitHub API 显示仓库 `archived: true`。

### 能力边界速览

| 能力 | 支持情况 |
|---|---|
| 室内外 3D 扫描场景渲染 | 强项，批渲染与多进程吞吐高 |
| 导航 / 重排 / 指令跟随任务 | 需要配合 Habitat-Lab 定义 |
| 刚体与关节物体交互 | 有（Bullet），但精度与速度弱于 MuJoCo / Isaac Lab |
| 软体、布料、流体、触觉 | 不支持或很弱 |
| 机械臂精细操作 benchmark | 非定位，社区通常选 SAPIEN / MuJoCo / Isaac Lab |

## 评测协议

Habitat-Sim 本身是仿真器，不定义任务成功率；任务、episode 与指标由 [Habitat-Lab](habitat-lab.md) 与基准数据集定义。仓库里可复现的评测主要有两类：

- **渲染/仿真性能基准**：`examples/benchmark.py` 可复现 ICCV 2019 论文的 benchmark 表（需自备 MP3D 示例场景）；`examples/example.py` 跑完会打印 FPS 统计（如 `640 x 480, total time: 3.208 sec. FPS: 311.7` 风格）。
- **传感器/感知输出验证**：语义传感器（带标注的 Matterport3D 场景）、深度噪声模型（PyRobot noise、Redwood depth noise，使用需引用对应工作）、点云与最短路径示例。

引用 Habitat 平台工作时，仓库要求同时引用 Habitat 1.0（ICCV 2019）、Habitat 2.0（NeurIPS 2021）和 Habitat 3.0（arXiv:2310.13724）。论文里的 FPS/SPS 是特定硬件与场景下的官方口径，横向对比要注明 GPU、场景和分辨率。

## 已知问题

- **维护停摆风险**：Meta 内部团队不再官方维护，habitat-sim 仓库已归档；sim 最新 Release 为 v0.3.3，落后于 lab 的 v0.3.4（2026-05-07）。长期项目需锁定版本，并关注社区 fork。
- **速度优先的代价**：渲染速度优先于照片级真实与物理广度；接触密集操作、软体、触觉等能力缺失，物理精度有限。
- **安装与 headless**：需要 Python ≥ 3.9、CMake ≥ 3.22；推荐 conda，`headless` 模式依赖 EGL、**不支持 macOS**；旧教程的环境与依赖版本容易和当前 Release 冲突。
- **数据下载门槛高**：HM3D、Matterport3D、Gibson 等需单独接受条款/申请，体积大；测试场景 `habitat_test_scenes` 没有语义标注。
- **许可复杂**：代码 MIT，但 Matterport3D / Gibson / HM3D 各自限制非商业或学术用途；商用前要逐数据集确认。
- **与 Lab 的版本耦合**：sim、lab、任务数据集、Python/gym 接口需要版本匹配，单独升级一个组件容易报错。

## 怎么使用

推荐 conda 安装（需先装好 conda）：

```bash
conda create -n habitat python=3.12 cmake=3.27
conda activate habitat
# 有显示器
conda install habitat-sim withbullet -c conda-forge -c aihabitat
# 无显示器集群：加 headless（依赖 EGL，不支持 macOS）
conda install habitat-sim withbullet headless -c conda-forge -c aihabitat
```

- 需要最新特性可用 nightly：把 `-c aihabitat` 换成 `-c aihabitat-nightly`；旧版本用 `habitat-sim=0.1.6` 形式指定。
- 也可以用 pip 从源码编译、Docker（每年随 Habitat Challenge 更新约一次）或源码开发模式，见 `BUILD_FROM_SOURCE.md`。

下载最小测试资产并跑通：

```bash
# 测试场景与物体（场景不带语义标注）
python -m habitat_sim.utils.datasets_download --uids habitat_test_scenes --data-path /path/to/data/
python -m habitat_sim.utils.datasets_download --uids habitat_example_objects --data-path /path/to/data/

# 物理交互用的 ReplicaCAD（约 140 MB；预烘焙光照版 replica_cad_baked_lighting 约 480 MB）
python -m habitat_sim.utils.datasets_download --uids replica_cad_dataset --data-path /path/to/data/

# 无头冒烟 + 物理示例
python examples/example.py --scene /path/to/data/scene_datasets/habitat-test-scenes/skokloster-castle.glb --enable_physics
# 交互 viewer
python examples/viewer.py --scene /path/to/data/scene_datasets/habitat-test-scenes/skokloster-castle.glb
```

常见问题：远程机器报 GLFW/X11 错误时先 `unset DISPLAY`（使用 headless 模式）；有物理交互需求必须安装带 `withbullet` 的版本。

## 我的判断

- **定位清晰**：Habitat-Sim 是「室内导航 + 大规模 3D 扫描 + 高吞吐渲染/物理」的首选底座，VLN、ObjectNav、重排、社交导航方向的论文和 RL/IL 训练大量基于它；仓库性能数字（>10,000 FPS 渲染、>8,000 SPS Fetch）至今仍有竞争力。
- **与操作类仿真器分工**：做桌面操作、VLA 微调、精细接触，通常用 [SAPIEN](sapien.md)/[ManiSkill](../code/maniskill.md)、[MuJoCo](../code/mujoco.md)、[Isaac Lab](../code/isaac-lab.md)、[LIBERO](libero.md)、[RoboTwin 2.0](robotwin-2.md)；做移动操作/导航/人机协作再回到 Habitat。仓库现有 [软件基础设施](../topics/infrastructure.md) 也建议按「操作看 SAPIEN/MuJoCo，运动控制看 Isaac Lab」选型。
- **2026 年使用要接受维护风险**：Meta 停止官方维护且 sim 已归档，但 Habitat 3.0 生态、数据与社区 fork 仍在；新项目应固定 commit/版本，别追 nightly；若要长期维护，评估社区 fork 或自建补丁。
- **许可先看数据**：研究复现可用 HM3D/MP3D（非商业），但商用或对外服务要仔细核对每个场景数据集的条款。
- **对工程师**：即使不做导航，Habitat 的 episode 配置、VectorEnv、Gym 接口和 headless 集群仿真方式也值得参考；代码演示 `examples/` 是学习「任务定义与仿真器解耦」的好样本。

## 相关笔记

- 模型：[VLA 概述](../topics/vla.md)（导航/移动操作路线可对照 VLA 操作路线）
- 代码/仿真器：[Habitat-Lab](habitat-lab.md)、[MuJoCo](../code/mujoco.md)、[Isaac Lab](../code/isaac-lab.md)、[ManiSkill](../code/maniskill.md)、[robosuite](../code/robosuite.md)、[SimplerEnv](../code/simpler-env.md)、[SAPIEN](sapien.md)、[RLBench](rlbench.md)、[CALVIN](calvin.md)、[LIBERO](libero.md)
- 公司：[NVIDIA](../companies/nvidia.md)
- 专题：[Sim2Real](../topics/sim2real.md)、[评测](../topics/eval.md)、[软件基础设施](../topics/infrastructure.md)、[数据](../topics/data.md)
- 资源：[模拟器选型与仓库清单](../resources/README.md)、[Embodied-AI-Guide 导读](../resources/embodied-ai-guide.md)

## 来源

- [facebookresearch/habitat-sim](https://github.com/facebookresearch/habitat-sim) 及 [GitHub API](https://api.github.com/repos/facebookresearch/habitat-sim)、[Releases](https://github.com/facebookresearch/habitat-sim/releases)，2026-12-26 查询（Stars 3,847、Forks 568、archived、最新 Release v0.3.3）
- [AI Habitat 官网](https://aihabitat.org/)（Habitat 组成、Challenge、设计与性能说明），2026-12-26 查看
- [Habitat-Sim 文档](https://aihabitat.org/docs/habitat-sim/index.html)、[DATASETS.md](https://github.com/facebookresearch/habitat-sim/blob/main/DATASETS.md)
- [HM3D 数据集页](https://aihabitat.org/datasets/hm3d/)（1,000 个室内 3D 扫描、学术非商业），2026-12-26 查看
- 论文：Habitat（[arXiv:1904.01201](https://arxiv.org/abs/1904.01201)，ICCV 2019）、Habitat 2.0（[arXiv:2106.14405](https://arxiv.org/abs/2106.14405)，NeurIPS 2021）、Habitat 3.0（[arXiv:2310.13724](https://arxiv.org/abs/2310.13724)，2023）
