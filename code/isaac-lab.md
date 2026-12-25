---
type: code
repo: "isaac-sim/IsaacLab"
commit: "b417cecc7e0158b4cf1d85f021547ceaef2237a5"
tags: [code, simulation, physics, isaac-lab, nvidia, rl, imitation-learning, gpu]
created: 2026-12-25
updated: 2026-12-25
---

# Isaac Lab（isaac-sim/IsaacLab）

NVIDIA 开源的 GPU 加速机器人学习框架，定位是 Isaac Gym 的后续项目。它把“物理仿真 + 渲染 + 传感器 + 任务环境 + 强化学习/模仿学习训练 + 策略部署”放进同一套 Python 框架，面向大规模并行仿真和 sim-to-real。

本笔记依据 2026-12-25 的 `main` 分支（commit `b417cec`）、最新 release `v3.1.0`（2026-12-19）和官方文档整理。

- 仓库：<https://github.com/isaac-sim/IsaacLab>
- 文档：<https://isaac-sim.github.io/IsaacLab/main/>
- 论文：[Isaac Lab 论文（arXiv:2511.04831）](https://arxiv.org/abs/2511.04831)
- 许可证：主体 BSD-3-Clause；`isaaclab_mimic` 及相关脚本为 Apache-2.0；使用 Isaac Sim 时另受 Isaac Sim 自身许可约束

## 版本与生态现状（2026-12）

最近一年框架发生了较大变化，旧教程和旧代码不能直接套用：

| 版本 | 发布时间 | 说明 |
|---|---|---|
| `v3.1.0` | 2026-12-19 | 当前最新 release，对应 Isaac Sim 6.3，Python 3.12 |
| `v3.0.0` | 2026-10-20 | 多后端架构正式版，对应 Isaac Sim 6.2 |
| `v2.3.x` | — | 旧版主线，对应 Isaac Sim 4.5 / 5.0 / 5.1 |

- **3.0 起是“多后端”框架**：物理后端支持 **Newton**（默认，基于 NVIDIA Warp，不需要 Isaac Sim）和 **OvPhysX**（不依赖 Omniverse Kit 的 PhysX），渲染支持 **Newton Warp / Newton Optix** 和 **OVRTX**，Isaac Sim 变成可选后端而不是必需依赖。
- Newton 后端下又有多套求解器：MJWarp（MuJoCo Warp）、Kamino、VBD（软体/布料）、MPM（颗粒材料）。
- CLI 用 `uv` 管理环境，任务通过 `--task` 注册名启动，物理/渲染/可视化通过 `physics=...`、`renderer=...`、`visualizer=...` 预设切换。
- 论文里强调的能力：GPU 并行物理、照片级渲染、执行器模型、多频率传感器仿真、数据采集管线、域随机化，以及后续接入可微 Newton 物理引擎。
- 官方称提供 16 种以上常用机器人模型、30 个以上可直接训练的环境，支持 RSL RL、SKRL、RL Games、Stable Baselines 等 RL 库。

## 解决什么问题

- **大规模并行 RL**：在单机/多卡 GPU 上并行上千个环境，训练四足、人形、机械臂、灵巧手策略，是当前人形机器人 locomotion / whole-body control 论文最常用的训练框架之一。
- **统一仿真到部署链路**：同一套 task 配置既可以训练、评估、录视频，也可以导出策略和部署配置。
- **模仿学习与数据生成**：`isaaclab_mimic` 做示范增强和自动数据生成，`robomimic` 训练，遥操作采集示范。
- **VLA / 大模型接入**：仓库自带 `scripts/large_models/`（π0.5 的 serve/evaluate 脚本）、GR00T 相关 locomanipulation 数据生成示例，适合做 VLA 的仿真评测和后训练。
- **替代 Isaac Gym**：Isaac Gym 已停止维护；新项目直接使用 Isaac Lab。

## 目录结构和核心模块

以 `main` 分支为准（3.1）：

```text
IsaacLab/
├── source/
│   ├── isaaclab/                 # 核心库：env、manager、asset、sensor、actuator、sim、renderer
│   ├── isaaclab_newton/          # Newton 物理后端（MJWarp / Kamino / VBD / MPM）
│   ├── isaaclab_ov/              # OvPhysX 物理后端 + OVRTX 渲染
│   ├── isaaclab_isaacsim/        # Isaac Sim 集成
│   ├── isaaclab_tasks/           # 内置任务（core + contrib）
│   ├── isaaclab_assets/          # 机器人、物体、材质等资产配置
│   ├── isaaclab_rl/              # RL 库封装（rsl_rl、rl_games、torchrl 等）
│   ├── isaaclab_mimic/           # 模仿学习数据生成（Apache-2.0）
│   ├── isaaclab_teleop/          # 遥操作设备与流程
│   ├── isaaclab_contrib/         # 社区贡献模块
│   ├── isaaclab_experimental/    # 实验特性
│   ├── isaaclab_neural/          # 学习型机器人动力学模型
│   └── isaaclab_visualizers/     # 可视化器
├── scripts/
│   ├── reinforcement_learning/   # train.py、play.py、train_multigpu.py、ray/
│   ├── imitation_learning/       # robomimic、isaaclab_mimic、locomanipulation_sdg
│   ├── environments/             # random_agent、zero_agent、teleop、state_machine
│   ├── large_models/             # pi05 serve / evaluate / codec
│   ├── tools/                    # URDF/MJCF/网格转换、录制与回放示范、HDF5/MP4 互转
│   └── tutorials/                # 入门脚本
├── notebooks/                    # 交互式 notebook（explore、training）
├── docker/                       # 容器配置
└── docs/                         # 文档与 API
```

核心包 `isaaclab` 内部：

| 模块 | 作用 |
|---|---|
| `envs/` | `DirectRLEnv`（自己实现 step 逻辑）、`ManagerBasedRLEnv`（配置各管理器）、`DirectMARLEnv` 多智能体；以及对应的 `Cfg` 配置类 |
| `managers/` | 观测、动作、奖励、终止、事件（域随机化）、指令、课程、录制记录等管理器 |
| `assets/` | 机器人（Articulation）、刚体、柔体、地形等资产封装 |
| `sensors/` | 相机、IMU、接触、射线等传感器 |
| `actuators/` | 电机/执行器模型（增益、延迟、饱和等） |
| `physics/` | 物理后端抽象与预设选择 |
| `renderers/` | 渲染器抽象（Newton Warp、OVRTX 等） |
| `sim/` | 仿真上下文、USD 资产生成与转换、视图封装 |
| `scene/` | 场景与交互式场景（`InteractiveScene`） |
| `controllers/` | 关节/末端控制器、差分 IK |
| `terrains/` | 地形生成与课程 |
| `mdp/` | 常用的观测、奖励、终止等可复用项 |
| `cli/` | 新版 `isaaclab` 命令行（train/play/list_envs 等） |

内置任务（`isaaclab_tasks/core`）包括：`cartpole`、`lift`、`reach`、`handover`、`reorient`、`locomotion`、`motion_tracking`、`cabinet`、`pendulum`、`fourbar_pole`、`velocity` 等；`contrib` 里还有 G1 地形行走、H2、Franka 倒水、装配、抽屉、键盘、多任务操作、微鸭子（microduck）、UR10、导航等大量示例。

## 数据流

### Manager-based RL（推荐入门）

```text
任务注册（gym.register id） + 环境配置 Cfg
        │
        ▼
ManagerBasedRLEnv
  ├── 初始化：SimulationContext → 场景资产/传感器 → 各 Manager 读取 Cfg
  │
  ▼
reset
  ├── EventManager：重置状态、施加域随机化
  ├── ObservationManager：从资产和传感器组装 obs 向量/字典
  ▼
循环
  ├── policy（通过 isaaclab_rl 适配 rsl_rl / skrl / rl_games / sb3 等）输出 action
  ├── ActionManager：按 action term 缩放、裁剪、写入执行器目标
  ├── 物理后端（physics=... 选择 Newton 或 OvPhysX）推进若干子步
  ├── Sensor / 渲染器更新
  ├── RewardManager、TerminationManager 计算 reward 和 done
  ├── EventManager 处理 reset / 随机化事件
  └── RecorderManager / logger 记录数据、视频、checkpoint
```

- `DirectRLEnv` 把上述逻辑写在环境类的 `_pre_physics_step`、`_apply_action`、`_get_observations`、`_get_rewards`、`_get_dones`、`_reset_idx` 里，适合紧耦合逻辑或从 IsaacGymEnvs 迁移。
- 多后端通过同一套资产/传感器/场景 API 暴露，切换后端只改启动预设：`physics=newton_mjwarp`、`physics=ovphysx`、`renderer=ovrtx` 等。

### 模仿学习数据流

```text
遥操作 / 脚本采集示范（scripts/tools/record_demos.py、TELEOP 任务）
        │  录制 HDF5（状态、动作、图像、语言等）
        ▼
isaaclab_mimic / robomimic（标注、生成增强示范、训练策略）
        │
        ▼
play / 策略导出 / 在仿真或实机部署
```

### VLA 相关

`scripts/large_models/` 提供 π0.5 的编码、服务和评测脚本（`pi05_codec.py`、`pi05_serve.py`、`pi05_evaluate.py`），`scripts/imitation_learning/locomanipulation_sdg/gr00t/` 提供 GR00T 数据转换与策略服务示例。这些脚本说明 Isaac Lab 也正在被当作 VLA 的仿真后端和评测环境。

## 怎么跑起来

### 1. 先看平台要求（重要）

| 项目 | 要求 |
|---|---|
| 操作系统 | Linux x86_64（Ubuntu 22.04+）、Linux aarch64（包括 DGX Spark）、Windows 11 x86_64 |
| Python | 3.12 |
| GPU | CUDA NVIDIA GPU（默认 CUDA 13 栈要求 Turing 及以上，compute capability ≥ 7.5） |
| 驱动 | Linux x86_64 要求 595.58.03；Linux aarch64 580.159；Windows 595.97（以文档为准） |
| macOS | **不支持** |

也就是说：**Apple Silicon Mac 跑不了 Isaac Lab**，需要 Linux/Windows 的 NVIDIA 机器或云端 GPU 工作站。本仓库此前在 M4 Pro 上的 LIBERO / SmolVLA 实验与 Isaac Lab 无关。

### 2. 安装与启动（官方推荐的 uv 方式）

```bash
# 安装 uv
curl -LsSf https://astral.sh/uv/install.sh | sh

git clone https://github.com/isaac-sim/IsaacLab.git
cd IsaacLab

# 用默认 Newton 后端训练 Cartpole
uv run isaaclab train --rl_library rsl_rl \
   --task Isaac-Cartpole-Direct physics=newton_mjwarp

# 用 OvPhysX 后端（需要 extra）
uv run --extra ovphysx isaaclab train --rl_library rsl_rl \
   --task Isaac-Cartpole-Direct physics=ovphysx

# 回放策略并可视化
uv run isaaclab play --rl_library rsl_rl \
   --task Isaac-Cartpole-Direct --viz newton
```

`uv run` 会自动解析并安装核心依赖；`--extra <name>` 装入可选组件，`--extra all` 会装入常用的 `ov`、`rl-games`、`sb3`、`skrl`、`rsl-rl`、`rerun`、`viser` 等（不包含 `mimic`、`teleop`、`rlinf` 等专用 extra，需要按名字单独指定）。

常用辅助命令：

```bash
# 列出环境及其可用物理/渲染预设
uv run isaaclab list_envs --show_presets

# 查看某个任务支持哪些预设
uv run isaaclab train --rl_library rsl_rl --task Isaac-Cartpole-Camera-Direct --help
```

### 3. 版本兼容与踩坑

- **Isaac Sim 版本必须对齐**：`release/3.1.0` ↔ Isaac Sim 6.3，`release/3.0.0` ↔ Isaac Sim 6.2，`v2.3.x` ↔ Isaac Sim 4.5 / 5.0 / 5.1；用错版本通常表现为导入失败或扩展加载失败。
- **2.x → 3.x 变化大**：默认后端、包拆分、CLI、预设机制都和旧教程不同。网上很多教程仍基于 2.x 的 `python scripts/.../train.py --task ...` 写法，照抄前先确认版本。
- **无头服务器**：默认 Newton 训练不需要 RTX 硬件；但相机渲染要选对应渲染器和 extra，并且节点需要有支持的 GPU/驱动。大规模训练参考 `features/hpc_clusters.rst`、`multi_gpu.rst`、`ray/`。
- **Docker**：`docker/` 下提供容器配置；云平台也有官方部署文档。
- **在 Mac 上只想学物理仿真**：优先用 [MuJoCo](mujoco.md) 或 MuJoCo Playground（macOS arm64 有原生 wheel），Isaac Lab 只作为阅读源码/云端实验的对象。

## 值得借鉴的实现

- **Manager-based 的 MDP 拆解**：把观测、动作、奖励、终止、事件分别做成可配置的 term，配置是 dataclass，manager 负责调度。新增任务大多只需改配置，不必写完整环境循环；域随机化也变成 EventManager 里的几个 term。
- **多后端抽象 + 预设**：资产、传感器、场景 API 不随物理/渲染后端变化，用户只选 `physics=`、`renderer=`、`visualizer=`，这是大规模框架解耦的工程范例。
- **资产与执行器建模**：执行器延迟、齿轮比、饱和、摩擦等在配置层描述，配合 `convert_urdf.py` / `convert_mjcf.py` / `convert_mesh.py` 等工具，形成完整的机器人模型接入链路。
- **可复用的任务模板**：`scripts/environments/` 的 random/zero agent、teleop、state machine 示例，加上 `play.py`、`record_demos.py`、HDF5 工具，把调试、采集、回放串成一个工作流。
- **脚手架和工程化**：`uv.lock`、`pyproject.toml` 的可选依赖分组、pre-commit、GitHub workflow、benchmark 脚本、notebook 入门，适合当大型 Python 项目的工程参考。
- **代价**：依赖重、启动慢、版本迭代快（2.x 到 3.x 的迁移成本高），以及不同后端之间求解器行为存在差异，跨版本/跨后端复现论文结果需要记录清楚环境和预设。

## 相关笔记

- 代码：[MuJoCo](mujoco.md)、[LeRobot](lerobot.md)、[openpi](openpi.md)
- 公司：[NVIDIA](../companies/nvidia.md)、[Physical Intelligence](../companies/physical-intelligence.md)
- 模型：[GR00T N1.7](../models/groot-n17.md)、[GR00T 2](../models/groot2.md)、[π0.5](../models/pi05.md)、[SmolVLA](../models/smolvla.md)
- 数据集：[LIBERO](../datasets/libero.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 专题：[动作输出方式](../topics/action-output.md)、[VLA 概述](../topics/vla.md)

## 来源

- [isaac-sim/IsaacLab 仓库（main，commit `b417cec`）](https://github.com/isaac-sim/IsaacLab)
- [Isaac Lab 官方文档：Installation](https://isaac-sim.github.io/IsaacLab/main/source/setup/installation/index.html)
- [Isaac Lab 文档：Backends and Presets / Physics Backends / Renderers](https://isaac-sim.github.io/IsaacLab/main/)
- [Isaac Lab 论文（arXiv:2511.04831）](https://arxiv.org/abs/2511.04831)
- [GitHub Releases（v3.1.0 / v3.0.0 等）](https://github.com/isaac-sim/IsaacLab/releases)
