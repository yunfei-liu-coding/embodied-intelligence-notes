---
type: code
repo: "unitreerobotics/unitree_rl_lab"
commit: "4960b84732b0c2ec593dccbfe963fda1bcd7b1e3"
tags: [code, rl, locomotion, humanoid, mimic, unitree, isaac-lab, onnxruntime, sim2real]
created: 2026-12-25
updated: 2026-12-25
---

# unitree_rl_lab（unitreerobotics/unitree_rl_lab）

宇树科技基于 [Isaac Lab](isaac-lab.md) 的官方新一代 RL 训练与部署框架，是 [unitree_rl_gym](unitree-rl-gym.md)（Isaac Gym 版）的继任者。用 Isaac Lab 的 manager-based 配置搭建 Unitree 机器人任务，提供 **Go2、H1、G1-29dof** 的速度跟踪（Velocity）和 G1 的动捕模仿（Mimic）任务，以及一套 **C++ FSM + ONNX Runtime** 的机器人控制器，覆盖 Isaac Lab 训练 → unitree_mujoco 验证 → 真机部署。

本笔记依据 2026-12-25 的 `main` 分支（commit `4960b84`，2025-11-19）、最新 tag `1.0.1`（指向 2025-09-08 的提交）和 README / 源码整理。

- 仓库：<https://github.com/unitreerobotics/unitree_rl_lab>
- 兼容版本：Isaac Sim 5.1.0、Isaac Lab 2.3.0
- 许可证：Apache-2.0
- tag：`0.2.0`、`0.2.1`、`1.0.1`
- 相关仓库：[unitree_rl_gym](unitree-rl-gym.md)（旧版 Isaac Gym）、`unitree_rl_mjlab`（MuJoCo Warp 版）、[unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco)（Sim2Sim 仿真器）、[unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2)

## 解决什么问题

- **把 Unitree 机器人迁移到 Isaac Lab 生态**：Isaac Gym 停止维护后，宇树官方用 Isaac Lab 2.x 重写了训练环境，享受 Newton/多后端、Manager-based 配置、新 rsl_rl 等能力。
- **用配置而非子类定义任务**：速度跟踪环境由 `ManagerBasedRLEnvCfg` 的 dataclass 组成（场景、事件、指令、动作、观测、奖励、终止、课程），新增任务大多改配置；rsl_rl PPO 配置也是 `@configclass`。
- **新增动捕模仿（Mimic）任务**：包含动捕数据（G1 跳舞 CSV）、`csv_to_npz` 转换、motion tracking 环境与奖励（参考 HybridRobotics 的 whole_body_tracking），支持 G1-29dof 跳舞策略训练和部署。
- **一套 C++ 部署控制器**：`deploy/robots/<robot>` 用 C++ + ONNX Runtime + unitree_sdk2 实现状态机（Passive / FixStand / RLBase / Mimic），通过 YAML 配置关节 PD、默认姿态和 FSM 按键切换；G1-29dof 自带 velocity 和 mimic 的已导出 ONNX 策略，开箱即可在 MuJoCo 和真机上测。

## 目录结构和核心模块

```text
unitree_rl_lab/
├── source/unitree_rl_lab/
│   ├── unitree_rl_lab/
│   │   ├── assets/robots/
│   │   │   ├── unitree.py            # 机器人资产配置（USD / URDF 路径、执行器、关节名）
│   │   │   └── unitree_actuators.py  # 执行器模型（PD/力矩/速度限制）
│   │   ├── tasks/
│   │   │   ├── locomotion/
│   │   │   │   ├── agents/rsl_rl_ppo_cfg.py
│   │   │   │   ├── mdp/               # velocity_command、rewards、observations、curriculums
│   │   │   │   └── robots/
│   │   │   │       ├── go2/velocity_env_cfg.py     # Unitree-Go2-Velocity
│   │   │   │       ├── h1/velocity_env_cfg.py      # Unitree-H1-Velocity
│   │   │   │       └── g1/29dof/velocity_env_cfg.py # Unitree-G1-29dof-Velocity
│   │   │   └── mimic/
│   │   │       ├── agents/rsl_rl_ppo_cfg.py
│   │   │       ├── mdp/               # motion commands、追踪奖励、观测、终止
│   │   │       └── robots/g1_29dof/
│   │   │           ├── dance_102/      # 跳舞 1：tracking_env_cfg + CSV
│   │   │           └── gangnanm_style/ # 跳舞 2：Gangnam Style
│   │   └── utils/export_deploy_cfg.py  # 把训练环境的关节 PD/默认角/指令范围/观测缩放导出为 deploy.yaml
│   ├── config/extension.toml
│   └── setup.py、pyproject.toml
├── scripts/
│   ├── rsl_rl/train.py、play.py、cli_args.py   # 训练/回放脚本（带 argcomplete 任务补全）
│   ├── list_envs.py
│   └── mimic/csv_to_npz.py、replay_npz.py      # 动捕 CSV → NPZ、回放校验
├── deploy/
│   ├── include/
│   │   ├── FSM/                      # BaseState、CtrlFSM、State_Passive/FixStand/RLBase
│   │   ├── isaaclab/                 # C++ 版观测/动作管理器、articulation、键盘设备
│   │   ├── unitree_articulation.h、unitree_joystick_dsl.hpp
│   │   └── param.h、LinearInterpolator.h
│   ├── robots/
│   │   ├── go2/、go2w/、b2/、h1/、h1_2/、g1_23dof/、g1_29dof/
│   │   │   每个含 main.cpp、Types.h、State_RLBase.cpp、CMakeLists.txt、config/config.yaml
│   │   └── g1_29dof/config/policy/
│   │       ├── velocity/v0/exported/policy.onnx + params/deploy.yaml
│   │       └── mimic/{dance_102,gangnam_style}/exported/policy.onnx + params/
│   └── thirdparty/onnxruntime-linux-x64-1.22.0/   # 预置 ONNX Runtime C++ 库
├── docker/                            # Dockerfile、docker-compose（训练环境）
├── unitree_rl_lab.sh                  # -i 安装 / -l 列任务 / -t 训练 / -p 回放（带补全）
└── README.md、LICENCE、.pre-commit-config.yaml
```

### Locomotion 环境（以 `Unitree-G1-29dof-Velocity` 为例）

- **场景**：`InteractiveSceneCfg(num_envs=4096, env_spacing=2.5)`，可选生成的鹅卵石/粗糙地形（`COBBLESTONE_ROAD_CFG`）、高度扫描 RayCaster、机器人资产。
- **指令**：`UniformVelocityCommandCfg`，站立环境比例 `rel_standing_envs=0.02`、`heading_command=False`；初始范围 `lin_vel_x=(-0.1,0.1)`、`lin_vel_y=(-0.1,0.1)`、`ang_vel_z=(-0.1,0.1)`，训练范围 `lin_vel_x=(-0.5,1.0)`、`lin_vel_y=(-0.3,0.3)`、`ang_vel_z=(-0.2,0.2)`，并配 `lin_vel_cmd_levels` 课程。
- **动作**：关节目标偏移（position target），由 `unitree_actuators.py` 的 PD 参数和 `ActionCfg` 配置；`decimation * sim.dt` 决定控制周期。
- **观测**（policy 组）：`base_ang_vel`（scale 0.2 + 噪声）、`velocity_commands`、`joint_pos_rel`、`joint_vel_rel`、`last_action`；critic 组另有 `base_lin_vel`、`height_scanner` 等特权观测（非对称 actor-critic）。
- **奖励**：`track_lin_vel_xy_yaw_frame_exp`（权重 1.0）、`track_ang_vel_z_exp`（0.5）、`alive`（0.15）、`lin_vel_z_l2`（-2.0）、`ang_vel_xy_l2`（-0.05）、`action_rate_l2`（-0.05）、`joint_pos_limits`（-5.0）、`base_height_l2`（-10，目标 0.78）、`feet_gait`、`feet_slide`、`feet_clearance`（目标 0.1）等。
- **终止**：`root_height_below_minimum`（0.2）等。
- **课程**：地形难度 `terrain_levels_vel`、指令速度等级 `lin_vel_cmd_levels`。
- **任务名**：`Unitree-Go2-Velocity`、`Unitree-H1-Velocity`、`Unitree-G1-29dof-Velocity`。

### Mimic 环境（`Unitree-G1-29dof-Mimic-Dance-102` / `Unitree-G1-29dof-Mimic-Gangnanm-Style`，仓库拼作 Gangnanm）

- `MotionCommandCfg` 读取 NPZ 动作（如 `G1_Take_102.bvh_60hz.npz`），`anchor_body_name="torso_link"`。
- 奖励是运动追踪项：`motion_global_anchor_position_error_exp`（std 0.3）、`motion_global_anchor_orientation_error_exp`（std 0.4）、`motion_relative_body_position_error_exp`/`orientation`、`motion_global_body_linear_velocity_error_exp`/`angular_velocity`，再加常见正则项。
- 观测包括 `motion_command`、`motion_anchor_pos_b`、`motion_anchor_ori_b`、`body_pos`、`body_ori` 等；终止包括 `bad_anchor_pos_z_only`（阈值 0.25）、`bad_anchor_ori`（阈值 0.8）、`bad_motion_body_pos_z_only`。
- 数据准备：`python scripts/mimic/csv_to_npz.py -f <csv> --input_fps 60`（需要 Isaac Sim 启动来加载场景），`replay_npz.py` 回放检查；**训练 mimic 前必须先补生成 `.npz`**（仓库最新提交专门补了这条注释）。
- `deploy/robots/g1_29dof/config/config.yaml` 里 Mimic 状态默认注释掉，使用前取消注释。

### PPO 默认配置（`locomotion/agents/rsl_rl_ppo_cfg.py`）

`num_steps_per_env=24`、`max_iterations=50000`、`save_interval=100`、actor/critic 隐层 `[512, 256, 128]` + ELU、`init_noise_std=1.0`、`clip_param=0.2`、`entropy_coef=0.01`、`num_learning_epochs=5`、`num_mini_batches=4`、`learning_rate=1e-3`（`schedule="adaptive"`）、`gamma=0.99`、`lam=0.95`、`desired_kl=0.01`、`max_grad_norm=1.0`；`experiment_name` 默认与任务名一致。

## 数据流

### 训练

```text
./unitree_rl_lab.sh -t --task Unitree-G1-29dof-Velocity
  └─ scripts/rsl_rl/train.py（isaaclab AppLauncher + Hydra + gym 注册）
       ├─ gym 注册表里按任务名找到 env_cfg_entry_point（RobotEnvCfg）
       ├─ ManagerBasedRLEnv：场景/观测/动作/奖励/终止/事件/课程管理器
       ├─ RslRlOnPolicyRunnerCfg（BasePPORunnerCfg）
       └─ Isaac Lab + Isaac Sim 并行仿真 → rsl_rl PPO → logs/rsl_rl/<experiment>/model_*.pt
```

- `./unitree_rl_lab.sh -l` 可快速列出任务；`-t`/`-p` 通过 `argcomplete` 支持任务名补全。
- 训练/回放脚本支持 `--video`、`--num_envs`、`--seed`、`--max_iterations`、`--distributed` 等参数，其余用 Hydra 覆盖。
- `play.py` 加载训练好的模型可视化，并可导出策略 ONNX 到 `deploy/robots/<robot>/config/policy/.../exported/policy.onnx`，同时调用 `export_deploy_cfg()` 生成 `params/deploy.yaml`（关节映射、`step_dt`、stiffness/damping、default_joint_pos、指令范围、观测缩放等），保证部署端参数与训练一致。

### 部署（C++ FSM + ONNX Runtime）

```text
          ┌──────────┐  LT+up        ┌──────────┐  RB+X
          │ Passive  │ ────────────► │ FixStand │ ──────► Velocity / Mimic（RLBase）
          │ 阻尼/零力矩│ ◄──────────── │ 固定站立  │ ◄────── LT+B 回 Passive
          └──────────┘  LT+B         └──────────┘
   Velocity ⇄ Mimic：LT(长按2s)+方向键切换（见 config.yaml transitions）
```

- 每个机器人编译为独立可执行文件（如 `g1_ctrl`）：`main.cpp` 初始化 unitree_sdk2 通信、解析 `config/config.yaml`、创建 `CtrlFSM`。
- FSM 状态类：`State_Passive`（阻尼保护）、`State_FixStand`（插值到默认姿态，`ts:[0,3]`、`qs` 两段关键帧）、`State_RLBase`（读 ONNX 策略，按 `deploy.yaml` 组装观测、执行动作、输出 PD 目标）、G1-29dof 额外有 `State_Mimic`。
- ONNX Runtime C++ 库预置在 `deploy/thirdparty/onnxruntime-linux-x64-1.22.0/`，CMake 直接链接；策略输入观测顺序与缩放、动作缩放和默认关节角都从 `params/deploy.yaml` 读。
- 真机运行前要关闭机器人自带的高层控制程序；Sim2Sim 用 `unitree_mujoco`，在其窗口里按 8 放脚、按 9 关闭弹性带。

## 怎么跑起来

### 环境与安装

要求 Linux + NVIDIA GPU（Isaac Lab 2.3 不支持 macOS），Python 由 Isaac Lab 的 conda 环境提供。

```bash
# 1. 先按 Isaac Lab 官方文档安装 Isaac Lab 2.3.0（对应 Isaac Sim 5.1.0）
#    conda activate env_isaaclab

# 2. 把本仓库克隆到 IsaacLab 目录之外
git clone https://github.com/unitreerobotics/unitree_rl_lab.git
cd unitree_rl_lab
./unitree_rl_lab.sh -i      # pip install -e source/unitree_rl_lab + 写入 conda activate.d + 安装 argcomplete
# 重新打开 shell 使环境变量生效

# 3. 下载机器人描述文件（二选一）
#   方法 A：USD（从 Hugging Face 下载）
git clone https://huggingface.co/datasets/unitreerobotics/unitree_model
#   然后修改 source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py:
#   UNITREE_MODEL_DIR = "/path/to/unitree_model"
#   方法 B：URDF（推荐，Isaac Sim >= 5.0 适用）
git clone https://github.com/unitreerobotics/unitree_ros.git
#   UNITREE_ROS_DIR = "/path/to/unitree_ros/unitree_ros"
#   可选：修改 robot_cfg.spawn 使用 urdf
```

- 也可用仓库里的 `docker/`（Dockerfile + docker-compose）构建训练环境。

### 列任务、训练、回放

```bash
./unitree_rl_lab.sh -l
./unitree_rl_lab.sh -t --task Unitree-G1-29dof-Velocity
./unitree_rl_lab.sh -p --task Unitree-G1-29dof-Velocity
# 等价于
python scripts/rsl_rl/train.py --headless --task Unitree-G1-29dof-Velocity
python scripts/rsl_rl/play.py --task Unitree-G1-29dof-Velocity
```

### Mimic 任务

```bash
# 把动捕 CSV 转 NPZ（先确保 Isaac Sim 能启动）
python scripts/mimic/csv_to_npz.py -f source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/G1_Take_102.bvh_60hz.csv --input_fps 60
# 可选：回放 NPZ 检查
python scripts/mimic/replay_npz.py ...
# 训练
./unitree_rl_lab.sh -t --task Unitree-G1-29dof-Mimic-Dance-102
```

### 部署：Sim2Sim 与 Sim2Real

```bash
# 系统依赖与 unitree_sdk2（安装到 /usr/local）
sudo apt install -y libyaml-cpp-dev libboost-all-dev libeigen3-dev libspdlog-dev libfmt-dev
git clone git@github.com:unitreerobotics/unitree_sdk2.git
cd unitree_sdk2 && mkdir build && cd build && cmake .. -DBUILD_EXAMPLES=OFF && sudo make install

# 编译控制器
cd unitree_rl_lab/deploy/robots/g1_29dof && mkdir build && cd build && cmake .. && make

# Sim2Sim：先装 unitree_mujoco，在其 simulate/config.yaml 里设 robot: g1、domain_id: 0、
#   enable_elastic_hand: 1、use_joystck: 1，然后启动：
./unitree_mujoco
# 另开终端运行控制器（配好网络/域）
./g1_ctrl
#   1. 按 [L2 + Up] 站起
#   2. 点 MuJoCo 窗口后按 8，让脚着地
#   3. 按 [R1 + X] 运行策略（对应 config.yaml 里 FixStand → Velocity 的 RB + X）
#   4. 点 MuJoCo 窗口后按 9 关闭弹性带

# Sim2Real（确保机器人机载高层控制程序已关闭）
./g1_ctrl --network eth0
```

- 部署端可直接用仓库自带的 `config/policy/velocity/v0` 或 `mimic/{dance_102,gangnam_style}` 的 ONNX 策略；自定义策略按 `play.py` 导出后替换 `policy_dir`。
- `config.yaml` 的 `FSM` 段控制启用哪些状态、按键切换关系、各状态 kp/kd/默认姿态和 `policy_dir`；配置文件运行时加载，改完直接重新运行 `g1_ctrl`，不需要重新编译。

### 踩坑记录

- **Isaac Lab 版本必须对齐**：README 标注 Isaac Sim 5.1.0 + Isaac Lab 2.3.0；Isaac Lab 3.x 的 `isaaclab_rl.rsl_rl` 配置接口和依赖都变了，直接混用会导入失败（对照 [Isaac Lab 笔记](isaac-lab.md) 的版本表）。
- **本仓库必须克隆在 IsaacLab 目录之外**：README 明确要求，否则 `pip install -e` 和命名空间/路径会冲突。
- **`unitree_rl_lab.sh -i` 会改 conda 环境**：在 `${CONDA_PREFIX}/etc/conda/activate.d/setenv.sh` 写入 `ISAACLAB_PATH`、`RESOURCE_NAME` 和 source 本脚本；需要重新开 shell。
- **机器人模型路径要手改**：`assets/robots/unitree.py` 里 `UNITREE_MODEL_DIR`（USD）或 `UNITREE_ROS_DIR`（URDF）默认不是你的路径，不改会加载资产失败；Isaac Sim 5.0+ 推荐 URDF。
- **Mimic 必须先有 `.npz`**：tracking 配置里引用的是 `G1_Take_102.bvh_60hz.npz`，仓库只带 CSV；忘跑 `csv_to_npz.py` 会直接 FileNotFoundError。
- **Mimic 部署默认未启用**：`deploy/robots/g1_29dof/config/config.yaml` 里 `Mimic_*` 状态被注释；需要用的时候取消注释并确认 transition 按键（`LT(2s)+down/left`）不与其它状态冲突。
- **Sim2Sim 与真机按键不同**：MuJoCo 窗口的 8/9 控制弹性带，手柄按键走 `unitree_joystick_dsl.hpp` 解析；按 [R1+X]（部分文档写 RB+X）触发策略，实际取决于 config.yaml 的 transitions，先对着配置操作。
- **真机前关闭机载控制器**：README 注明 "make sure the onboard control program has been closed"，否则和 `g1_ctrl` 抢占底层控制。
- **C++ 依赖与 ONNX Runtime**：apt 缺 `libyaml-cpp-dev`/`spdlog`/`fmt` 会在 cmake 阶段失败；ONNX Runtime 已随仓库提供 Linux x64 1.22.0，换其他平台需自己编译或替换库并改 CMake。
- **仓库更新节奏**：最后提交 2025-11，任务和机器人覆盖仍在扩展（README 写支持 Go2/H1/G1-29dof，deploy 目录已含 go2w/b2/h1_2/g1_23dof 的控制器配置）；使用前看 README 和 CHANGELOG。

## 值得借鉴的实现

- **Isaac Lab 配置化任务 + 静态注册表**：`gym.register` 把 env cfg、play cfg、rsl_rl cfg 用三个 entry point 收拢在 `__init__.py`，任务名支持补全；新增机器人/任务主要是写一个 `velocity_env_cfg.py` 并注册，符合 Isaac Lab 3.x 时代的最佳实践。
- **训练到部署的参数自动导出**：`export_deploy_cfg.py` 直接从训练环境的 `Articulation` 和 `env.cfg` 抽取 `joint_ids_map`、`step_dt`、stiffness/damping、default_joint_pos、指令范围、观测缩放，写入 `params/deploy.yaml`。这解决了 RL sim2real 最大痛点——手抄参数导致 mismatch。
- **C++ FSM 状态机**：把 Passive、FixStand、RLBase、Mimic 拆成 `FSMState`，YAML 描述状态切换条件（手柄组合键），每个状态独立维护 kp/kd、默认姿态、策略路径；既安全又方便扩展新动作。值得任何要做真机 RL 部署的团队参考。
- **可配置的按键转换表达式**：`unitree_joystick_dsl.hpp` 让 YAML 里写 `LT + up.on_pressed`、`LT(2s) + down.on_pressed` 这类组合键和长按条件，比硬编码 `if` 灵活。
- **用 ONNX Runtime 而非 LibTorch 做部署**：C++ 推理依赖轻、跨版本稳定；仓库直接内置预编译库和 `policy.onnx`，Sim2Sim/真机不需要 Python 环境。对比 unitree_rl_gym 的 Python `unitree_sdk2py` + LibTorch 示例是明显的工程升级。
- **运动模仿任务的完整链路**：CSV 动作数据 → `csv_to_npz` → MotionCommand 追踪环境 → `State_Mimic` 部署，再加上已导出的 dancing ONNX，提供了一套"训练一个跳舞人形"的端到端样例。
- **arXiv 之外的工具细节**：`unitree_rl_lab.sh` 集成安装、列任务、训练、回放和任务名补全；`unitree_mujoco` + 弹性带双阶段验证，体现了可操作的 sim2real 流程。
- **局限**：强依赖 Isaac Sim/Isaac Lab 版本（2.3/5.1）与 Linux NVIDIA 环境；仓库无自动化测试、文档较少（主要靠 README 和源码）；Mimic 奖励与部署 FSM 仍需按机器人调试；部署依赖 `unitree_sdk2` 源码编译。

## 相关笔记

- 代码：[unitree_rl_gym](unitree-rl-gym.md)（上一代）、[Isaac Lab](isaac-lab.md)（基础框架）、[rsl_rl](rsl-rl.md)（PPO 实现）、[MuJoCo](mujoco.md)、[Isaac-GR00T](isaac-groot.md)
- 公司：[宇树科技](../companies/unitree.md)、[NVIDIA](../companies/nvidia.md)
- 专题：[VLA 概述](../topics/vla.md)（与操作类 VLA 互补的运动控制路线）

## 来源

- [unitreerobotics/unitree_rl_lab（main，commit `4960b84`，2025-11-19）](https://github.com/unitreerobotics/unitree_rl_lab)
- [README.md](https://github.com/unitreerobotics/unitree_rl_lab/blob/main/README.md)
- 源码：[tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py](https://github.com/unitreerobotics/unitree_rl_lab/blob/main/source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py)、[tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py](https://github.com/unitreerobotics/unitree_rl_lab/blob/main/source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py)、[tasks/locomotion/agents/rsl_rl_ppo_cfg.py](https://github.com/unitreerobotics/unitree_rl_lab/blob/main/source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py)、[utils/export_deploy_cfg.py](https://github.com/unitreerobotics/unitree_rl_lab/blob/main/source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py)、[deploy/robots/g1_29dof/config/config.yaml](https://github.com/unitreerobotics/unitree_rl_lab/blob/main/deploy/robots/g1_29dof/config/config.yaml)
- [unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco)、[unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2)、[unitree_ros](https://github.com/unitreerobotics/unitree_ros)、[unitree_model（Hugging Face）](https://huggingface.co/datasets/unitreerobotics/unitree_model)
- [robot_lab](https://github.com/fan-ziqi/robot_lab)、[whole_body_tracking](https://github.com/HybridRobotics/whole_body_tracking)
