---
type: code
repo: "mani-skill/ManiSkill"
commit: "62ff3a5896b4d5b4cf0ac4c8d79afe600c9404a3"
tags: [code, simulation, manipulation, sapien, gpu-parallel, benchmark, imitation-learning, rl, sim2real, raytracing]
created: 2026-12-25
updated: 2026-12-25
---

# ManiSkill 3（mani-skill/ManiSkill）

基于 SAPIEN 引擎的开源机器人仿真与训练框架，专注操作技能（manipulation）。核心特点：**GPU 并行仿真与渲染**（单卡 4090 可 30,000+ FPS 采集 RGBD+分割数据）、**异构并行**（不同并行环境可以完全不同场景/物体集合）、**可组合的任务构建 API**（Actor/Articulation/SceneBuilder + `@register_env`）、光线追踪渲染、real2sim 评测环境（Bridge/SO100/WidowXAI/RoboCasa 等）和 sim2real 示例，并内置 RL/IL/VLA 基线（PPO、SAC、TD-MPC2、BC、ACT、Diffusion Policy、Octo/RDT/RT-x 评测）。

论文：*ManiSkill3: GPU Parallelized Robotics Simulation and Rendering for Generalizable Embodied AI*（RSS 2025，arXiv:2410.00425）。

本笔记依据 2026-12-25 的 `main` 分支（commit `62ff3a5`，2026-08-01）、最新 tag `v3.0.1`（2026-04-20）和 README / 文档 / 源码整理。仓库原在 `haosulab/ManiSkill`，现重定向到 `mani-skill/ManiSkill`。

- 仓库：<https://github.com/mani-skill/ManiSkill>
- 文档：<https://maniskill.readthedocs.io/>
- 论文：<https://arxiv.org/abs/2410.00425>
- PyPI 包名：`mani_skill`（最新稳定 `3.0.1`，另有 `mani_skill-nightly`）
- 许可证：代码 Apache-2.0；**资产 CC BY-NC 4.0**（仅非商用；刚体环境代码为宽松许可）；ManiSkill2 对应 `v0.5.3` tag 及旧论文（ICLR 2023）

## 解决什么问题

- **视觉操作数据采集太慢**：CPU 物理仿真 + 单个渲染器每秒只有几帧到几十帧；ManiSkill3 用 PhysX GPU 仿真 + SAPIEN 并行渲染，把 RGBD+分割采集拉到数万 FPS，使大规模视觉模仿学习/世界模型数据生成成为可能。
- **异构场景并行**：每个并行子环境可以有不同的机器人（不同自由度）、不同物体、不同场景，SAPIEN 用统一 GPU buffer 和 padding 处理差异；`Actor.merge`/`Articulation.merge` 提供重新组织数据的"视图"。
- **任务与基线一站式**：桌面抓取/堆叠/插孔、绘制、灵巧手、人形、移动操作、四足、数字孪生（Bridge/SO100）等任务 + 训练/评测脚本都在同一仓库，降低复现成本。
- **real2sim 与 sim2real**：提供 Bridge、SO100/WidowXAI 真机场景复现（见 [SimplerEnv](simpler-env.md) 的 maniskill3 分支），以及 `Sim2RealEnv` 让策略从仿真迁移到真实 SO100 等设备。
- **VLA 评测与预训练**：RDT-1B 用了 ManiSkill 示范数据做预训练/微调评测，Octo、RT-x 通过 SimplerEnv 的 ManiSkill3 环境评测，官方文档有专门章节。

## 目录结构和核心模块

```text
ManiSkill/
├── mani_skill/
│   ├── __init__.py                 # __version__="3.0.1"，ASSET_DIR/DEMO_DIR 等路径
│   ├── envs/
│   │   ├── sapien_env.py           # BaseEnv / 渲染核心；gym.make 的真正入口
│   │   ├── tasks/
│   │   │   ├── tabletop/           # PickCube、PushCube、StackCube、PegInsertionSide、PlugCharger、
│   │   │   │                       # PickSingleYCB、PickClutterYCB、AssemblingKits、PlaceSphere、
│   │   │   │                       # LiftPegUpright、PokeCube、PullCube、PullCubeTool、PushT、
│   │   │   │                       # RollBall、TurnFaucet、TwoRobotPickCube/StackCube 等
│   │   │   ├── drawing/            # DrawSVG、DrawTriangle、TableTopFreeDraw
│   │   │   ├── dexterity/          # 灵巧手操作（Allegro、Inspire 等）
│   │   │   ├── humanoid/           # Unitree G1 / H1 人形任务
│   │   │   ├── mobile_manipulation/# 移动操作、RoboCasa
│   │   │   ├── quadruped/          # Unitree Go2 / Anymal 四足
│   │   │   ├── digital_twins/      # BridgeDatasetEval、SO100 真机孪生环境
│   │   │   ├── control/            # CartpoleBalance 等控制任务
│   │   │   ├── fmb/                # 功能操作基准（Functional Manipulation Benchmark）
│   │   │   └── rotate_cube.py、empty_env.py
│   │   ├── scenes/                 # 场景基类与方法
│   │   └── ...
│   ├── agents/
│   │   ├── base_agent.py、multi_agent.py、registration.py
│   │   ├── robots/                 # panda(+wristcam/stick)、fetch、xarm6/7、ur_10e、widowx(+AI)、
│   │   │                           # so100、koch、xlerobot、googlerobot、allegro/dclaw/inspire 灵巧手、
│   │   │                           # unitree_go2/g1/h1、anymal_c、trifingerpro、humanoid 等
│   │   └── controllers/            # pd_joint_pos、pd_joint_vel、pd_joint_pos_vel、pd_ee_pose、pd_base_vel、
│   │                               # passive_controller、kinematics（mplib/pinocchio 相关）
│   ├── utils/
│   │   ├── building/               # actor_builder、articulation_builder、urdf_loader、mjcf_loader、
│   │   │                           # actors/ycb、articulations/partnet_mobility、ground
│   │   ├── scene_builder/          # ai2thor（ProcTHOR/RoboTHOR 场景）、kitchen_counter、table 等场景生成器
│   │   ├── structs/                # Actor、Articulation、Link、Region 等 GPU buffer 视图
│   │   ├── sensors/                # 相机、接触力、IMU 等传感器封装
│   │   ├── download_asset.py、download_demo.py  # 向 ~/.maniskill 下载资产/示范（可改 MS_ASSET_DIR）
│   │   └── visualization/          # 渲染、视频录制、点云、光线追踪
│   └── examples/                   # 命令行示例：demo_random_action、benchmarking/gpu_sim、
│                                   # replay_trajectory、motionplanning、teleop、download_demo 等
├── examples/
│   ├── baselines/                  # ppo、ppo_fast/ppo_rgb、sac、sac_rgbd、tdmpc2、bc、act、diffusion_policy、
│   │                               # rlpd、rfcl、sac_moe、stable_baselines3（各自带 train/eval 脚本和 README）
│   └── tutorials/1_quickstart.ipynb
├── docs/source/                    # user_guide（concepts、data_collection、datasets、learning_from_demos、
│                                   # reinforcement_learning、vision_language_action_models、tutorials/sim2real、
│                                   # wrappers）、robots/、tasks/、roadmap
├── scripts/、tests/、docker/
├── setup.py、pyproject.toml、CITATION.cff
└── README.md、LICENSE、LICENSE-3RD-PARTY
```

### 平台支持（README 表格）

| 系统 / GPU | CPU 仿真 | GPU 仿真 | 渲染 |
|---|---|---|---|
| Linux / NVIDIA GPU | ✅ | ✅ | ✅ |
| Windows / NVIDIA GPU | ✅ | ❌ | ✅ |
| Windows / AMD GPU | ✅ | ❌ | ✅ |
| WSL / Anything | ✅ | ❌ | ❌ |
| macOS / Anything（含 Apple Silicon） | ✅ | ❌ | ✅ |

- **macOS 可以跑 CPU 仿真 + 标准渲染**（MoltenVK + Vulkan SDK），但不能用 GPU 并行仿真。官方定位是"适合推理、本地调试、开发自定义任务/机器人"，大规模渲染/RL 训练仍应上 CUDA GPU（甚至 Colab 也会快很多）。

### 核心设计（`docs/user_guide/concepts/gpu_simulation.md`）

- **一个 PhysX 场景 + 多个子场景**：所有并行环境放进同一 GPU 场景，每个环境占一个 sub-scene；SAPIEN 管理 GPU buffer，articulation 的 DOF 按全局最大值 padding。
- **Batched everything**：`gym.make(..., num_envs>1)` 后 obs/reward/done 都是 batched 张量（GPU 仿真在 CUDA，CPU 仿真在 CPU）；`num_envs=1` 时返回 numpy 非批次格式（CPU 特例）。
- **Managed Objects and Views**：`Actor`/`Articulation`/`Link` 是 GPU buffer 的视图，支持 `merge` 重新组织跨子场景数据，写代码不用手工索引 buffer。
- **渲染与光线追踪**：`render_mode="rgb_array"`、`"human"`、`"sensors"`、`"raytraced"`、`"rt_sensors"`；`obs_mode` 支持 `state`、`state_dict`、`rgb`、`rgbd`、`depth`、`pointcloud`、`sensor_data`；支持 `parallel_in_single_scene` 在一个场景里并行 GUI 渲染多个环境。

## 数据流

### 任务构建与训练/评测

```text
@register_env("PickCube-v1", max_episode_steps=50)
class PickCubeEnv(BaseEnv):
  _load_scene()        # TableSceneBuilder 放桌子 + 机器人 + 物体 + 灯光 + 相机
  _load_agent()        # Panda（或 robot_uids="fetch" 等），加载控制器（pd_joint_pos 等）
  _initialize_episode()# 随机化初始位姿（seeded）
  evaluate() / _get_obs_extra() / _get_reward()
        │
        ▼
gym.make("PickCube-v1", num_envs=64, obs_mode="rgbd", control_mode="pd_ee_delta_pose",
         render_mode="sensors", sim_backend="gpu")
  reset(seed=0) → step(action) → batched torch tensors
        │
        ├─ RL：examples/baselines/ppo、sac、tdmpc2 等
        ├─ IL：motionplanning 生成示范（MPLib 规划器）或 teleop 采集 → replay/BC/ACT/DP
        └─ VLA：real2sim 环境（Bridge/SO100）评测 Octo、RT-x，或参考 RDT-1B
```

### 数据采集与示范

- **运动规划**：`mani_skill` examples 中 `motionplanning/` 提供 MPLib（需 `mplib` + pinocchio/fcl）规划器和 `solution` 脚本；`mani_skill.examples.download_demo` 可下载官方示范（如 `motionplanning/pickcube`、`rl/ppo` 等），存到 `DEMO_DIR`（默认 `~/.maniskill/demos`）。
- **遥操作**：`examples/teleop/` 支持键盘、手柄、VR 等设备，并支持 `Sim2RealEnv` 在真机（SO100 等）采集数据。
- **记录/回放**：`RecordEpisode` wrapper 录 HDF5 数据（含 visuomotor 观测、动作、replay 所需信息）；`mani_skill.examples.replay_trajectory` 回放；`examples.baselines.*` 训练脚本可直接读官方示范。
- **域随机化**：`docs/user_guide/tutorials/domain_randomization.md` 展示用 `SceneBuilder` 和 shader/材质随机化生成视觉变体，配合 `sim_freq`/控制模式/相机参数随机化做 sim2real。

### Real2Sim 与 Sim2Real

- `docs/source/user_guide/tutorials/sim2real/`：`Sim2RealEnv` 把真实机器人（如 SO100）传感器接入 ManiSkill 环境，真实执行动作并读回状态/图像，可在真机上跑仿真里训练的策略。
- **real2sim 评测**：[SimplerEnv](simpler-env.md) 的 `maniskill3` 分支基于 ManiSkill3 复现 Google Robot / WidowX 场景，GPU 并行使评测比基于 ManiSkill2 的 CPU 版本快 10–15 倍；ManiSkill3 的 `digital_twins/bridge_dataset_eval`、`digital_twins/so100_arm` 也提供类似环境。

## 怎么跑起来

### Linux + NVIDIA GPU（完整功能）

```bash
# 安装：需要 Python >= 3.10、CUDA 驱动和 Vulkan 支持
pip install --upgrade mani_skill
pip install torch
# 按文档安装 Vulkan 驱动/运行时（Ubuntu 通常装 libvulkan1、vulkan-tools 和对应 ICD）
```

- 从源码：`git clone https://github.com/mani-skill/ManiSkill.git && pip install -e .`（读源码推荐）。
- 无 GPU 或不想配环境可以用 Colab 快速体验（官方提供 `examples/tutorials/1_quickstart.ipynb`，免费版可跑 GPU 并行仿真）；另有 `docker/` 和文档 `getting_started/docker.md`。

### macOS（CPU 仿真 + 渲染）

```bash
uv venv -p python3.11   # 或 conda create -n ms3 python=3.11
uv pip install mani_skill-nightly   # 或 pip install mani_skill
# 按文档安装 Vulkan SDK（macOS 版），并设置：
export VULKAN_SDK=~/VulkanSDK/1.3.290.0/macOS
export PATH=$VULKAN_SDK/bin:$PATH
export VK_ICD_FILENAMES=$VULKAN_SDK/share/vulkan/icd.d/MoltenVK_icd.json
export VK_LAYER_PATH=$VULKAN_SDK/share/vulkan/explicit_layer.d
export DYLD_LIBRARY_PATH=$VULKAN_SDK/lib:$DYLD_LIBRARY_PATH
```

- 验证：`python -m sapien.example.hello_world`（弹出红方块窗口；文档说首次运行可能 segmentation fault，再跑一次即可）；`python -m mani_skill.examples.demo_random_action -e PushT-v1 --render-mode="human"`。
- macOS 上渲染复杂场景时 GUI 可能很卡，建议缩小窗口/暂停查看；CPU 仿真 `num_envs` 建议 1 或少量。

### 快速开始（Python）

```python
import gymnasium as gym
import mani_skill.envs  # 注册所有任务

env = gym.make(
    "PickCube-v1",
    num_envs=1,                # >1 自动启用 GPU 并行（仅 Linux NVIDIA）
    obs_mode="state",         # 也可 "rgbd"、"pointcloud"、"state_dict" ...
    control_mode="pd_ee_delta_pos",
    render_mode="human",      # "rgb_array"、"sensors"、"raytraced" 等
)
print(env.observation_space, env.action_space)
obs, _ = env.reset(seed=0)
while True:
    action = env.action_space.sample()
    obs, reward, terminated, truncated, info = env.step(action)
    env.render()  # GUI 或离屏
    if terminated or truncated:
        break
env.close()
```

GPU 并行示例：`num_envs=16` 后 `obs`/`action`/`reward` 变为带 batch 维的 torch tensor；`env.single_observation_space`、`env.single_action_space` 提供单环境空间。`robot_uids="fetch"` 可切换不同机器人，`obs_mode="rgbd"`、`control_mode` 按任务支持的选择。

### 常用命令

```bash
python -m mani_skill.examples.demo_random_action -e PickCube-v1 --render-mode="human"
python -m mani_skill.examples.benchmarking.gpu_sim --num-envs=64 --obs-mode="rgbd"
python -m mani_skill.examples.download_demo motionplanning PickCube-v1
python -m mani_skill.examples.replay_trajectory <trajectory.h5> -e PickCube-v1
# 基线（各自目录有 README/setup.sh）
bash examples/baselines/ppo/baselines.sh
```

### 踩坑记录

- **必须 `import mani_skill.envs`**：否则 `gym.make("PickCube-v1")` 报未注册；`gymnasium` 与旧 `gym` 的 API 差异（`reset` 返回 `(obs, info)`）也要注意。
- **`num_envs>1` 才走 GPU 仿真**：但 GPU 并行仅在 Linux + NVIDIA GPU 可用；Windows 只有 CPU 仿真（但可渲染），WSL 连渲染都不行，macOS 只能 CPU 仿真 + 渲染。
- **Vulkan 是渲染前提**：没配 Vulkan 时 `sapien` 初始化或渲染会失败；macOS 需要额外设置 4 个环境变量，并注意 `sapien` 首次运行可能 segfault（再跑）。
- **资产下载与路径**：首次使用某些任务/机器人会下载资产到 `~/.maniskill/data`；磁盘紧张或多人共享时用 `MS_ASSET_DIR` 重定向；YCB/PartNet 等资产是 CC BY-NC 4.0，**不能商用**。
- **GPU buffer 上的数据布局不直观**：同一子场景的 actor/articulation 数据可能分散在 padding 后的 buffer 里，直接操作原始 buffer 容易错位，优先用 `env.scene` 里的 `Actor`/`Articulation` 封装或 `merge` 视图。
- **渲染模式不要乱选**：`render_mode="human"` 强依赖显示环境，无头服务器要用 `"sensors"`/`"rgb_array"`；光线追踪（`raytraced`/`rt_sensors`）需要 RT 能力较好的 NVIDIA GPU，A100/T4 之类较慢，AMD/Apple 不支持光追。
- **二维/三维观测格式**：`rgbd`/`pointcloud` 的相机键、`sensor_data` 和 `state_dict` 的结构因任务而异，写视觉基线前先 `print(env.observation_space)` 或用 `obs_mode="sensors"` 看原始相机数据。
- **旧版 ManiSkill2 不要混淆**：ManiSkill2 是 `mani_skill<=0.5.3`（`v0.5.3` tag），SimplerEnv 的 `ManiSkill2_real2sim` 是它的 fork；ManiSkill3 的 API（`BaseEnv`、`SceneBuilder`、`@register_env`）与 ManiSkill2 不兼容。
- **文档里 MPLib / 遥操作依赖额外包**：motion planning 需要 `mplib`、`pinocchio`、`fcl`；遥操作设备（SpaceMouse、VR、键盘）各有依赖，按对应 README 安装。
- **`v3.0.1` 之后 main 仍有新特性**：最近提交包括 PushCube 的 actor builder API 示例；roadmap 提到计划把 PhysX 后端换成 Newton/MuJoCo Warp、整理资产管理和清理 API，长期使用需关注变更。

## 值得借鉴的实现

- **Batched-everything 的 API 设计**：从 `gym.make(num_envs=N)` 到 `obs/reward/done` 全按 batch 维组织，`num_envs=1` 只是 CPU 特例；配合 `Actor.merge`、`Articulation.merge` 的"视图"抽象，让用户无需了解底层 GPU buffer 布局就能写并行任务。这是大规模并行仿真的优秀接口设计。
- **任务即场景构建函数**：`_load_scene`/`_load_agent`/`_initialize_episode`/`evaluate` 分离，`SceneBuilder` 负责物体摆放，物体随机化靠 builder 的 `rand_pose` 等参数；`@register_env` 注册任务名，新增任务代码短。
- **GPU 并行异构子场景**：每个子环境可以有不同物体/机器人/场景，`padding` + buffer 统一管理；相比"同构并行"更适合 sim-to-real 的域随机化和跨任务泛化训练。
- **渲染与观测模式高度可配置**：`render_mode`（human/rgb_array/sensors/raytraced）+ `obs_mode`（state/state_dict/rgb/rgbd/depth/pointcloud/sensor_data）+ shader 修改，把"数据长什么样"和"物理怎么跑"解耦，做数据生成时不用改任务代码。
- **Real2Sim 评测和 Sim2RealEnv**：数字孪生场景（Bridge、SO100）直接复用于评测真机训练的 VLA；`Sim2RealEnv` 把真机作为特殊"环境"接入，使"仿真训练→真机微调/部署"共用一套观测/动作接口。
- **自带整套基线和基线脚本**：PPO/SAC/TD-MPC2/BC/ACT/DP/RLPD/RFCL 均有独立目录、README 和 `.sh`，且 `ppo_fast`/`sac_rgbd` 等展示 GPU 并行训练的最优实践；对新人选型非常省事。
- **文档与工程化**：ReadTheDocs 文档覆盖安装（Linux/Windows/macOS/Docker）、概念、tutorial（自定义任务、可复用场景、自定义机器人、域随机化、sim2real）、数据集和 wrappers；文档里还坦诚列出 roadmap（替换 PhysX 后端、治理资产膨胀），工程透明度高。
- **局限**：资产 CC BY-NC 4.0 限制商用；GPU 仿真仅在 Linux+NVIDIA 可用，macOS/Windows 体验有限；仓库和资产体积大（文档承认"too many assets in this package"）；GPU 模式下直接操作原始 buffer 门槛高；PhysX 后端后续计划替换为 Newton/MuJoCo Warp，长期 API 仍可能变化。

## 相关笔记

- 代码：[SimplerEnv](simpler-env.md)（基于 ManiSkill2/ManiSkill3 的 real2sim 评测）、[Robosuite](robosuite.md)、[Isaac Lab](isaac-lab.md)、[MuJoCo](mujoco.md)、[RDT-1B](rdt.md)、[Octo](octo.md)、[ACT / act-plus-plus](act.md)、[LeRobot](lerobot.md)、[Isaac-GR00T](isaac-groot.md)
- 模型：[π0.5](../models/pi05.md)、[GR00T N1.7](../models/groot-n17.md)、[SmolVLA](../models/smolvla.md)
- 数据集：[LIBERO](../datasets/libero.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 专题：[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)

## 来源

- [mani-skill/ManiSkill（main，commit `62ff3a5`，2026-08-01）](https://github.com/mani-skill/ManiSkill)
- [README.md](https://github.com/mani-skill/ManiSkill/blob/main/README.md)、[docs/source/user_guide/concepts/gpu_simulation.md](https://github.com/mani-skill/ManiSkill/blob/main/docs/source/user_guide/concepts/gpu_simulation.md)、[docs/source/user_guide/getting_started/macos_install.md](https://github.com/mani-skill/ManiSkill/blob/main/docs/source/user_guide/getting_started/macos_install.md)、[docs/source/user_guide/getting_started/quickstart.md](https://github.com/mani-skill/ManiSkill/blob/main/docs/source/user_guide/getting_started/quickstart.md)、[docs/source/user_guide/vision_language_action_models/index.md](https://github.com/mani-skill/ManiSkill/blob/main/docs/source/user_guide/vision_language_action_models/index.md)
- [文档站（ReadTheDocs）](https://maniskill.readthedocs.io/en/latest/)、[论文：ManiSkill3（arXiv:2410.00425）](https://arxiv.org/abs/2410.00425)
- [Releases（v3.0.1 等）](https://github.com/mani-skill/ManiSkill/releases)、[PyPI: mani_skill](https://pypi.org/project/mani-skill/)
- [SAPIEN](https://sapien.ucsd.edu/)、[SimplerEnv（maniskill3 分支）](https://github.com/simpler-env/SimplerEnv/tree/maniskill3)
