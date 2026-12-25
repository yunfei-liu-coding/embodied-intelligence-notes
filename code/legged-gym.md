---
type: code
repo: "leggedrobotics/legged_gym"
commit: "8fa29acc6fd1910c3d9659eef6310bdd301cde0a"
tags: [code, rl, locomotion, legged-robot, isaac-gym, ppo, sim-to-real, eth]
created: 2026-12-25
updated: 2026-12-25
---

# legged_gym（leggedrobotics/legged_gym）

ETH Zurich Robotic Systems Lab（RSL）的开源足式机器人强化学习训练框架，基于 NVIDIA Isaac Gym 的 GPU 并行仿真，配合 [rsl_rl](rsl-rl.md) 的 PPO 实现，在几分钟到几小时内训练 ANYmal、A1、Cassie 等机器人完成复杂地形行走，并包含完整的 sim-to-real 组件（执行器网络、摩擦与质量随机化、观测噪声、随机推力）。

论文：*Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning*（CoRL 2021，arXiv:2109.11978）。

本笔记依据 2026-12-25 的 `main` 分支（commit `8fa29ac`，2025-05-29）和 README / 源码 / 配置整理。仓库没有 GitHub Release 或 tag。

- 仓库：<https://github.com/leggedrobotics/legged_gym>
- 项目主页：<https://leggedrobotics.github.io/legged_gym/>
- 论文：<https://arxiv.org/abs/2109.11978>
- 许可证：BSD-3-Clause（ETH Zurich 与 NVIDIA；机器人资产另有各自许可，见 `licenses/`）
- 维护状态：README 2024-01-09 公告已把环境迁移到 [Isaac Lab](isaac-lab.md)，本仓库只做有限维护；最后提交 2025-05-29 是更新 README

## 解决什么问题

- **把足式机器人 RL 训练从"几小时/几天"压到"几分钟"**：在单张 GPU 上并行 4096 个 Isaac Gym 环境，用 PPO 和观测历史/特权信息训练 ANYmal 等机器人行走。
- **提供可复用的基础环境模板**：`LeggedRobot` 基类实现 terrain、commands、观测、奖励、域随机化、resets、课程学习等通用逻辑，新机器人主要通过继承 + 配置。
- **打通 sim-to-real**：论文和代码包含执行器网络（`resources/actuator_nets/anydrive_v3_lstm.pt`）、PD 参数、观测噪声、随机推力、摩擦/质量随机化等，是大量后续足式工作（包括 unitree_rl_gym 和人形 RL）的模板。

## 目录结构和核心模块

```text
legged_gym/
├── legged_gym/
│   ├── __init__.py                  # 路径常量
│   ├── envs/
│   │   ├── __init__.py              # task_registry.register(...) 注册所有任务
│   │   ├── base/
│   │   │   ├── base_task.py         # VecEnv 基类：step/reset，持有 sim 与 gym
│   │   │   ├── base_config.py       # 配置基类
│   │   │   ├── legged_robot.py      # 单机器人足式环境：观测、奖励、域随机化、地形、课程
│   │   │   └── legged_robot_config.py  # LeggedRobotCfg（环境/奖励/仿真）与 LeggedRobotCfgPPO
│   │   ├── anymal_c/                # anymal.py（继承 LeggedRobot）与 flat/rough 配置
│   │   ├── anymal_b/、a1/、cassie/   # 其他机器人任务
│   │   └── ...
│   ├── scripts/
│   │   ├── train.py                 # 训练入口：task_registry.make_env + make_alg_runner
│   │   └── play.py                  # 加载 checkpoint 回放/可视化
│   ├── utils/
│   │   ├── task_registry.py         # TaskRegistry：注册任务、包装 cfg、构建 env 与 runner
│   │   ├── terrain.py               # 地形生成与课程（trimesh + 高度采样）
│   │   ├── helpers.py               # 四元数/旋转/观测变换、规范化等
│   │   ├── math.py、logger.py
│   └── tests/test_env.py
├── resources/                       # 机器人 URDF/MJCF/网格、执行器网络
├── licenses/
├── setup.py
└── README.md
```

### 关键配置（`legged_robot_config.py`）

| 类别 | 默认值/说明 |
|---|---|
| `env` | `num_envs=4096`、`num_observations=235`、`num_actions=12`（ANYmal） |
| `terrain` | rough 模式：`num_rows=10`（难度等级）、`num_cols=20`（地形类型），类型比例 `[0.1, 0.1, 0.35, 0.25, 0.2]` 对应平坡/斜坡/上台阶/下台阶/离散障碍；`max_init_terrain_level=5` |
| `commands` | `num_commands=4`：`lin_vel_x`、`lin_vel_y`、`ang_vel_yaw`、heading |
| `rewards.scales` | 各奖励项权重（跟踪线速度/角速度、torque/关节加速度/碰撞等惩罚）；`only_positive_rewards=True` 截断负总奖励 |
| `domain_rand` | 摩擦、质量、PD 增益、随机推力等 |
| `normalization` | `obs_scales`（线速度、角速度、dof_pos、dof_vel、height 等缩放） |
| `noise` | 观测噪声缩放 |
| `control` | 控制频率（decimation）、`stiffness`/`damping`、`action_scale` |
| `sim` | 仿真 dt、substeps、PhysX 参数 |
| `LeggedRobotCfgPPO` | `policy`（actor/critic MLP 隐层、激活）、`algorithm`（PPO 超参、`num_mini_batches=4`）、`runner`（`algorithm_class_name='PPO'`、`num_steps_per_env=24`、`save_interval=50`、`max_iterations`） |

### 任务注册

`envs/__init__.py` 里统一注册：

```python
task_registry.register("anymal_c_rough", Anymal, AnymalCRoughCfg(), AnymalCRoughCfgPPO())
task_registry.register("anymal_c_flat", Anymal, AnymalCFlatCfg(), AnymalCFlatCfgPPO())
task_registry.register("anymal_b", Anymal, AnymalBRoughCfg(), AnymalBRoughCfgPPO())
task_registry.register("a1", LeggedRobot, A1RoughCfg(), A1RoughCfgPPO())
task_registry.register("cassie", Cassie, CassieRoughCfg(), CassieRoughCfgPPO())
```

`TaskRegistry` 负责按名称取 `EnvClass / EnvConfig / TrainConfig`、包装配置、实例化环境（处理 GPU/CPU 设备、headless、渲染）和训练 runner。

## 数据流

```text
train.py --task=anymal_c_rough
   │
   ├─ task_registry.make_env(name, args)
   │    └─ 实例化 Anymal/legacy 类 → 创建 Isaac Gym sim、加载 URDF、
   │       导入地形、初始化 4096 个环境（带 domain randomization）
   │       读取任务配置：观测项缩放、指令范围、奖励权重、课程参数
   ├─ task_registry.make_alg_runner(env, ...)
   │    └─ 构建 rsl_rl OnPolicyRunner（PPO actor/critic MLP、obs history、privileged info）
   ▼
训练循环（迭代 = num_steps_per_env × 1 步环境）
  for env.step():
      action(12 维) → PD 目标/力矩 → 仿真 N 个子步 → 物理状态
      从状态拼观测（235 维：角速度、投影重力、指令、dof_pos/vel、上一动作、历史）
      计算奖励（各项加权和）与 done（base 高度/接触/超时）
      课程：根据行走距离升级/降级地形等级；重置超限环境
  PPO 更新（rsl_rl）：GAE + clip；记录日志、保存 checkpoint
```

- **观测**：235 维来自历史堆叠 + 特权信息（`include_history`/`privileged` 等由 cfg 控制），观测项（`obs_scales`、`clip_observations`、`noise`）都在配置里定义。
- **动作**：12 维关节位置偏移（`action_scale * action + default_dof_pos`），经 PD 控制器转成力矩，经 `decimation` 子步仿真。
- **奖励**：`rewards.scales` 里非零的字段自动对应 `legged_robot.py` 中的 `_reward_*` 方法并求和。
- **训练产物**：`<log_root>/<experiment_name>/<date_time>_<run_name>/model_<iteration>.pt`，另有 `config.json`、日志。

## 怎么跑起来

### 环境（较老，依赖 Isaac Gym）

```bash
# 1. Python 3.6–3.8（推荐 3.8）虚拟环境
# 2. PyTorch 1.10 + CUDA 11.3
pip3 install torch==1.10.0+cu113 torchvision==0.11.1+cu113 torchaudio==0.10.0+cu113 \
  -f https://download.pytorch.org/whl/cu113/torch_stable.html
# 3. 安装 NVIDIA Isaac Gym Preview 3（Preview 2 不行；需从 NVIDIA 开发者页下载）
cd isaacgym/python && pip install -e .
# 4. 安装 rsl_rl v1.0.2
git clone https://github.com/leggedrobotics/rsl_rl && cd rsl_rl
git checkout v1.0.2 && pip install -e .
# 5. 安装 legged_gym
git clone https://github.com/leggedrobotics/legged_gym && cd legged_gym
pip install -e .
```

- **平台限制**：Isaac Gym 只支持 Linux + NVIDIA GPU（需要 CUDA 11.x 和较老的驱动/GLIBC），macOS 无法运行；Apple Silicon 上只能用 [MuJoCo](mujoco.md)/Isaac Lab 之外的选择，阅读源码为主。
- 若报 `libpython3.8m.so.1.0` 找不到：`sudo apt install libpython3.8`，或把 conda 环境 `lib` 加入 `LD_LIBRARY_PATH`。

### 训练与回放

```bash
# 平坦地形训练 ANYmal C
python legged_gym/scripts/train.py --task=anymal_c_flat
# 复杂地形
python legged_gym/scripts/train.py --task=anymal_c_rough
# CPU 训练（sim 与 rl 可分开指定）与无头
python legged_gym/scripts/train.py --task=anymal_c_flat --sim_device=cpu --rl_device=cpu --headless

# 回放/可视化训练好的策略（默认加载最近一次 run 的最后一个模型）
python legged_gym/scripts/play.py --task=anymal_c_flat
```

常用命令行覆盖参数：`--task`、`--resume`、`--experiment_name`、`--run_name`、`--load_run`、`--checkpoint`、`--num_envs`、`--seed`、`--max_iterations`。训练时按 `v` 可关闭渲染提升速度。

### 新增机器人/任务

1. 在 `envs/<name>/` 新建 `<name>_config.py`，继承已有 `LeggedRobotCfg`/`LeggedRobotCfgPPO`；
2. 把 URDF/MJCF 放到 `resources/robots/`，在 cfg 里设置 `asset.file`、body/feet/joint 名称、`default_joint_angles`、`stiffness/damping`、`train_cfg` 的 `experiment_name`/`run_name`；
3. 需要新逻辑时写环境类继承 `LeggedRobot`，覆盖/增加 `_reward_*`、`_prepare_reward_function`、`_reset_idx` 等；
4. 在 `envs/__init__.py` 里 `task_registry.register(...)` 注册。

### 踩坑记录

- **Isaac Gym Preview 3 是硬前提**：Preview 2 不支持，且 Isaac Gym 已停止公开更新、只支持旧版 CUDA/驱动；新项目直接迁移到 Isaac Lab 或 unitree_rl_gym（MuJoCo）更现实。
- **依赖要钉版本**：PyTorch 1.10 + rsl_rl `v1.0.2`（新 rsl_rl 接口已变），不改版本很容易 `ImportError`/API 不匹配。
- **已知接触力问题**：GPU 上三角网格地形时 `net_contact_force_tensor` 不可靠；workaround 是给足端建 force sensor，并设置 `enable_forward_dynamics_forces=False` 排除重力（README 有示例代码）。
- **GPU 渲染拖慢训练**：早期默认开 viewer，训练开始时按 `v` 关渲染可显著提速。
- **奖励尺度敏感**：`rewards.scales` 里非零项都会生成对应 `_reward_*` 函数，改权重/新增项名字必须与函数名匹配，否则报错或静默不计入。
- **配置继承**：每个任务配置继承基类，不要直接改其他任务的参数；`only_positive_rewards` 会影响负奖励任务的早期终止行为。
- **项目生命周期**：README 明确说已迁移 Isaac Lab，开源社区大多数新足式/人形 RL 项目基于 Isaac Lab 或 Unitree 的 MuJoCo 框架，legged_gym 主要作为经典参考。

## 值得借鉴的实现

- **"配置即任务"的组织方式**：环境逻辑集中在 `LeggedRobot`，每个机器人只需继承基类 + 配置（资产路径、关节/足端名、reward scales、PPO 超参）；`rewards.scales` 的键名自动映射到 `_reward_<name>` 方法，新增奖励零胶水。这是大规模并行 RL 里非常高效的设计。
- **地形课程**：`terrain.py` 按网格生成多难度等级，根据机器人前进距离动态升级/降级；`num_rows/num_cols/terrain_proportions` 把地形分布写成配置，复现实验很容易。
- **并行 PPO 的采样方式**：`num_steps_per_env=24` × 4096 环境，每次迭代收集大量短轨迹；结合 obs history 和特权信息（height scan 等），是 "minutes" 级别训练速度的来源。
- **sim-to-real 组件齐全**：执行器 LSTM 网络（`anydrive_v3_lstm.pt`）、PD 增益随机化、摩擦/质量随机化、观测噪声、随机推力都在同一套配置和环境中开关，训练出的策略直接上真机。
- **用 `task_registry` 解耦训练脚本和环境实现**：`train.py/play.py` 只按名字解析任务，外部项目（如各种 fork）可以注册自己的 env 而不用改框架代码——unitree_rl_gym、Isaac Lab 的注册机制都延续了这一思想。
- **日志与 checkpoint 目录规范**：`<experiment_name>/<date_time>_<run_name>/model_<iter>.pt` 便于对比实验；README 给出完整参数覆盖说明。
- **局限**：框架已迁移 Isaac Lab，本身停止活跃开发；Isaac Gym 闭源且对系统/驱动苛刻；缺少数值化/可视化工具链；文档较简，主要靠阅读代码和论文。

## 相关笔记

- 代码：[rsl_rl](rsl-rl.md)（配套 PPO 实现）、[Isaac Lab](isaac-lab.md)（官方继任者）、[unitree_rl_gym](unitree-rl-gym.md)（Unitree 版 legged_gym 风格框架）、[MuJoCo](mujoco.md)
- 公司：[宇树科技](../companies/unitree.md)、[NVIDIA](../companies/nvidia.md)
- 专题：[VLA 概述](../topics/vla.md)（VLA 之外的传统 locomotion RL 路线）

## 来源

- [leggedrobotics/legged_gym（main，commit `8fa29ac`，2025-05-29）](https://github.com/leggedrobotics/legged_gym)
- [README.md](https://github.com/leggedrobotics/legged_gym/blob/main/README.md)、[legged_gym/envs/base/legged_robot_config.py](https://github.com/leggedrobotics/legged_gym/blob/main/legged_gym/envs/base/legged_robot_config.py)、[legged_gym/envs/__init__.py](https://github.com/leggedrobotics/legged_gym/blob/main/legged_gym/envs/__init__.py)、[legged_gym/utils/task_registry.py](https://github.com/leggedrobotics/legged_gym/blob/main/legged_gym/utils/task_registry.py)
- [论文：Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning（arXiv:2109.11978）](https://arxiv.org/abs/2109.11978)、[项目主页](https://leggedrobotics.github.io/legged_gym/)
- [Isaac Lab 迁移说明](https://isaac-sim.github.io/IsaacLab/main/)
