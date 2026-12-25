---
type: code
repo: "ARISE-Initiative/robosuite"
commit: "5ce6643f3092639d08f7b0f90ed1c6a84f50552c"
tags: [code, simulation, manipulation, mujoco, benchmark, robosuite, controllers]
created: 2026-12-25
updated: 2026-12-25
---

# robosuite（ARISE-Initiative/robosuite）

基于 MuJoCo 的模块化机器人操作仿真框架和基准，由 Stanford SVL、UT RPL 和 NVIDIA GEAR 维护，属于 ARISE Initiative。它提供标准化的操作任务、可组合的机器人/场景/物体生成 API、多种控制器和遥操作设备、多模态传感器以及示范采集工具。LIBERO、robomimic 等大量操作学习项目都建立在它之上。

本笔记依据 2026-12-25 的 `main` 分支（commit `5ce6643`，2026-07-11）、最新 release `v1.5.2`（2025-12-23）和官方文档整理。

- 仓库：<https://github.com/ARISE-Initiative/robosuite>
- 官网 / 文档：<https://robosuite.ai/>、<https://robosuite.ai/docs/overview.html>
- 论文：*robosuite: A Modular Simulation Framework and Benchmark for Robot Learning*（arXiv:2009.12293，2020）
- 许可证：MIT
- 版本：`__version__ = "1.5.2"`；tag 有 `v1.4.0`（2022-11-29）、`v1.5.0`（2024-10-30）、`v1.5.1`（2025-02-08）、`v1.5.2`（2025-12-23）

## 解决什么问题

- **标准化的操作基准**：Lift、Stack、NutAssembly、PickPlace、Door、Wipe、ToolHang、TwoArm* 等任务，给模仿学习和强化学习提供可复现环境。
- **程序化搭建环境**：任务由 arena（桌面/料箱/多桌/peg 等）+ robot（含夹爪/底座/安装座）+ objects 组合成 MuJoCo XML，换机器人、换物体、加相机主要靠配置而不是改模型文件。
- **统一控制器接口**：机械臂有 OSC、IK、关节位置/速度/力矩；v1.5 引入 composite controller，可以把双臂、底盘、躯干、夹爪、灵巧手组合成"按部位分工"的控制器体系，并支持 whole-body IK（含 mink 后端）。
- **采集示范与遥操作**：键盘、SpaceMouse、DualSense、MuJoCo viewer 拖拽等设备，配合 `DataCollectionWrapper`、`DemoSamplerWrapper` 录 HDF5，供 robomimic 训练。
- **视觉和渲染**：离屏 RGB、深度、分割，域随机化，以及 nvisii、Isaac Sim 等写实渲染后端。

## 目录结构和核心模块

```text
robosuite/
├── robosuite/
│   ├── __init__.py                # 导出全部环境、控制器、机器人、夹爪；robosuite.make
│   ├── macros.py                  # 全局常量：默认仿真步长 0.002s、图像约定、日志级别等
│   ├── environments/
│   │   ├── base.py                # MDP 基类（step、reset、reward、done、渲染）
│   │   ├── robot_env.py           # 单/多机器人加载、夹爪、控制器初始化
│   │   └── manipulation/          # lift、stack、nut_assembly、pick_place、door、wipe、
│   │                              # tool_hang、two_arm_lift/peg_in_hole/handover/transport
│   ├── controllers/
│   │   ├── parts/                 # arm/osc.py、arm/ik.py、generic/joint_{pos,vel,tor}.py、gripper/
│   │   ├── composite/             # composite_controller.py、factory：把多个 part 组合起来
│   │   └── config/                # default/parts、default/composite、robots/*.json 控制器配置
│   ├── models/
│   │   ├── arenas/                # table_arena、bins_arena、pegs_arena、wipe_arena 等
│   │   ├── robots/                # robot_model.py、注册表 REGISTERED_ROBOTS
│   │   ├── bases/                 # 固定底座、移动底盘（Omron）、Spot、GR1 浮动/腿式底座
│   │   ├── grippers/              # Panda、Rethink、Robotiq、Jaco、Inspire、Fourier 灵巧手等
│   │   ├── objects/               # primitive、composite、composite_body、group 等参数化物体
│   │   └── tasks/、assets/        # 任务模型与网格/材质/XML 资产
│   ├── robots/                    # FixedBaseRobot、MobileRobot、WheeledRobot、LeggedRobot
│   ├── devices/                   # keyboard、spacemouse、dualsense、mjgui（viewer 拖拽）
│   ├── renderers/                 # 离屏上下文（EGL/GLFW/OSMesa）、MjViewer/OpenCV、nvisii 配置
│   ├── wrappers/                  # GymWrapper、DataCollectionWrapper、DemoSamplerWrapper、
│   │                              # DomainRandomizationWrapper、VisualizationWrapper
│   ├── sensors/、utils/、demos/    # 传感器模型与绑定、摄像头/变换工具、16 个示例脚本
│   └── examples/third_party_controller/  # WholeBodyMinkIK、mink 遥操作
├── docs/                          # 安装、模块文档（environments/robots/controllers/renderers…）
├── requirements.txt、requirements-extra.txt、setup.py
└── tests/
```

核心模块：

- **环境**：`robosuite.make(env_name, robots=..., controller_configs=..., has_renderer=..., use_camera_obs=..., ...)`，外层返回标准 Gym 风格接口（`step/reset/render/close`）；需要 Gym 包装时用 `robosuite.wrappers.GymWrapper`。
- **机器人**：内置 `Panda`、`Sawyer`、`UR5e`、`IIWA`、`Kinova3`、`Baxter`、`Jaco`、`XArm7`（固定底座），`GR1`/`GR1FixedLowerBody`/`GR1ArmsOnly`/`GR1FloatingBody`、`SpotWithArm(+Floating)`（腿式），`PandaOmron`、`Tiago`（轮式），`PandaDexRH/LH`（灵巧手）。更多机器人来自 [robosuite_models](https://github.com/ARISE-Initiative/robosuite_models)。
- **控制器**：`load_composite_controller_config(controller="BASIC")` 等预设；配置文件在 `controllers/config/`，按机器人（如 `default_panda.json`、`default_gr1.json`）指定各部位的控制器类型与参数。
- **任务环境**（`environments/manipulation`）：`Lift`、`Stack`、`NutAssembly`、`PickPlace`、`Door`、`Wipe`、`ToolHang`、`TwoArmLift`、`TwoArmPegInHole`、`TwoArmHandover`、`TwoArmTransport`。

## 数据流

```text
robosuite.make("TwoArmLift", robots=[...], controller_configs=..., ...)
   │
   ├── Arena 模型（桌面/料箱/相机位置）
   ├── Robot 模型（底座 + 机械臂 + 夹爪 + 安装座）→ MJCF 合并
   ├── 参数化物体（Box/Ball/Composite 等，可随机采初始位姿）
   └── 控制器：CompositeController = 各部位 PartController（OSC/IK/JOINT_*）
           按 control_freq 把 agent action 转成关节目标/力矩
        │
        ▼
MujocoEnv（内部 timestep 0.002s，每个 control step 内做若干物理子步）
   ├── 观测：低维（eef 位姿、夹爪、物体状态/传感器）+ 图像（agentview、eye_in_hand 等 RGB/depth/seg）
   ├── reward / done：按任务定义（可开 reward_shaping）
   └── info：成功标志、传感器数据等
        │
        ▼
策略 / 遥操作设备 / 示范采集 HDF5 → robomimic 等下游训练
```

典型动作是控制器空间的动作（如单臂 OSC 7 维：Δ位置 3 + Δ旋转 3 + 夹爪 1），不是直接关节力矩；动作维度和含义由所选控制器决定。

## 怎么跑起来

### 安装

官方支持 macOS 和 Linux（Windows 需手工处理 dll/EGL 问题），推荐 Python 3.10。

```bash
# 只装核心
pip install robosuite

# 或从源码装（开发推荐）
git clone https://github.com/ARISE-Initiative/robosuite.git && cd robosuite
pip install -r requirements.txt        # 实际内容只有 "-e ."
pip install -r requirements-extra.txt  # 可选：gym、teleop 设备、IK 等
```

- `setup.py` 依赖：`mujoco>=3.3.0,<3.10`（注释写明 3.10 改了 `mj_fullM` 签名会让控制器崩溃）、`qpsolvers[quadprog]>=4.3.1`、`numpy/scipy/numba/pynput/opencv-python` 等。
- 额外依赖 `mink==0.0.5`（extras `"mink"`）：GR1 的默认全身 IK 控制器 `WholeBodyMinkIK` 需要它，缺失时 `import robosuite` 会打印警告。
- 渲染：macOS 默认 `MUJOCO_GL=cgl`，Linux 通常用 EGL/OSMesa；官方写实渲染（nvisii）和 Isaac Sim 渲染需要各自安装，不是 `pip install robosuite` 就带。

### 快速验证与示例

```bash
python -m robosuite.demos.demo_random_action     # pip 安装后的冒烟测试
python robosuite/demos/demo_control.py           # 控制器切换
python robosuite/demos/demo_composite_robot.py   # 复合机器人 / 全身控制
python robosuite/demos/demo_domain_randomization.py
python robosuite/demos/demo_collect_and_playback_data.py   # 录制并回放示范
```

macOS 上如果使用默认 `mjviewer` 渲染器，需要在命令前加 `mjpython`：

```bash
mjpython robosuite/demos/demo_random_action.py
```

Python 里创建环境（来自官方文档，TwoArmLift 示例）：

```python
import robosuite
from robosuite.controllers import load_composite_controller_config

controller_config = load_composite_controller_config(controller="BASIC")
env = robosuite.make(
    "TwoArmLift",
    robots=["Sawyer", "Panda"],
    gripper_types="default",
    controller_configs=controller_config,
    env_configuration="opposed",
    has_renderer=True,
    has_offscreen_renderer=False,
    control_freq=20,
    horizon=200,
    use_object_obs=True,
    use_camera_obs=False,
)
obs = env.reset()
while not env.done:
    low, _ = env.step([0.0] * env.action_dim)
    env.render()
env.close()
```

### 踩坑记录

- **MuJoCo 版本上限**：`<3.10`。想把 robosuite 和最新 [MuJoCo](mujoco.md) 4.x 放同一环境时以 robosuite 的约束为准，或者分两个 venv。
- **旧教程的控制器写法已过时**：v1.5 之前是 `controller_configs=load_controller_config(default_controller="OSC_POSE")` 之类的扁平配置；1.5 改为 part/composite 结构和 `load_composite_controller_config`。照搬旧代码会报参数错误。
- **LIBERO 等下游项目锁旧版本**：LIBERO 基于较早的 robosuite/MuJoCo 版本，和 1.5.2 直接混装经常出现任务定义或渲染差异，按 [LIBERO 笔记](../datasets/libero.md) 的建议单独建环境并固定版本。
- **macOS 图形渲染**：默认 viewer 要 `mjpython`；无显示器或服务器用 `has_offscreen_renderer=True` + 合适的 `MUJOCO_GL`（EGL/OSMesa），否则 `mujoco.Renderer` 初始化失败。
- **Windows 问题**：`robosuite.log` 路径不存在（需建 `C:\tmp`）、`mujoco.dll` 找不到、以及 EGL 改成 WGL（文档给了修改 `binding_utils.py` 的步骤）。
- **GR1 需要 mink**：不装 `mink==0.0.5` 时 GR1 的默认 IK 控制器不可用，会退化或报错。
- **渲染后端不是核心依赖**：nvisii、Isaac Sim 等写实渲染要单独装和配，CI 和普通安装只保证基础 MuJoCo 渲染。
- **`requirements.txt` 只有 `-e .`**：真正依赖在 `setup.py` 的 `install_requires`，增加了依赖不要只改 txt。

## 值得借鉴的实现

- **把任务写成"模型 + 配置"的组合**：Arena、Robot、Gripper、Object 都是独立模型类，通过 `parse_string` 合并成 MJCF；新任务主要是组合已有组件加奖励/成功率函数。做自己的仿真基准时可以直接复用这套分层。
- **按部位拆控制器 + 组合器**：`parts/` 里每种控制器只关心一个关节组（机械臂的 OSC/IK、夹爪、移动底盘、灵巧手），`composite/` 按机器人配置文件组装并调度。这让双臂、轮式、人形共用同一套环境接口，新增本体只加 JSON 配置。
- **控制器配置外置成 JSON**：`controllers/config/robots/default_panda.json` 等把增益、控制模式、输入输出范围写清楚，方便复现和对比。
- **Wrappers 覆盖研究常见需求**：Gym 接口、示范录制/采样、域随机化、可视化、传感器噪声/损坏（demos 里有 `demo_sensor_corruption.py`），可以直接拿来做 sim-to-real 实验。
- **多模态观测统一**：低维状态和 `agentview`/`robot0_eye_in_hand` 的 RGB、深度、分割在同一个 `obs` 字典里返回，VLA 数据采集和评测常用这个组合。
- **遥操作和示范采集是一等公民**：设备抽象（键盘、SpaceMouse、DualSense、viewer 拖拽）+ HDF5 数据格式和回放脚本，配合 robomimic 形成完整的模仿学习链路。
- **工程细节**：MIT 许可、pre-commit、GitHub Actions 测试/文档/PyPI 发布、各类 demo 脚本齐全；`demos/` 是很好的 API 示例库。
- **局限**：环境是 CPU 物理仿真（单环境），大规模并行训练需要上 Isaac Lab、MuJoCo Playground/MJWarp 等；本体资产有限，更多机器人要装 `robosuite_models`；版本和 MuJoCo 绑定较紧。

## 相关笔记

- 代码：[MuJoCo](mujoco.md)、[Isaac Lab](isaac-lab.md)、[SimplerEnv](simpler-env.md)、[LeRobot](lerobot.md)
- 数据集：[LIBERO](../datasets/libero.md)（基于 robosuite + MuJoCo 的操作基准）
- 公司：[NVIDIA](../companies/nvidia.md)（GEAR 参与维护）
- 专题：[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)

## 来源

- [ARISE-Initiative/robosuite（main，commit `5ce6643`，2026-07-11）](https://github.com/ARISE-Initiative/robosuite)
- [README.md](https://github.com/ARISE-Initiative/robosuite/blob/main/README.md)、[docs/installation.md](https://github.com/ARISE-Initiative/robosuite/blob/main/docs/installation.md)、[docs/modules/environments.md](https://github.com/ARISE-Initiative/robosuite/blob/main/docs/modules/environments.md)
- 源码：[setup.py](https://github.com/ARISE-Initiative/robosuite/blob/main/setup.py)、[robosuite/robots/__init__.py](https://github.com/ARISE-Initiative/robosuite/blob/main/robosuite/robots/__init__.py)、[robosuite/controllers/](https://github.com/ARISE-Initiative/robosuite/tree/main/robosuite/controllers)
- [robosuite 论文（arXiv:2009.12293）](https://arxiv.org/abs/2009.12293)、[robosuite 文档](https://robosuite.ai/docs/overview.html)
- [robosuite_models](https://github.com/ARISE-Initiative/robosuite_models)、[robomimic](https://arise-initiative.github.io/robomimic-web/)
