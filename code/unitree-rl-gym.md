---
type: code
repo: "unitreerobotics/unitree_rl_gym"
commit: "276801e46c5d433564f24658bac64f254b7d2d4b"
tags: [code, rl, locomotion, humanoid, unitree, isaac-gym, sim2real, legged-gym]
created: 2026-12-25
updated: 2026-12-25
---

# unitree_rl_gym（unitreerobotics/unitree_rl_gym）

宇树科技官方的足式/人形机器人强化学习训练与部署仓库，在 [legged_gym](legged-gym.md) 基础上适配了 Unitree 的 **Go2、H1、H1_2、G1**。核心价值是给出从 **Train → Play → Sim2Sim（MuJoCo）→ Sim2Real（真机）** 的完整闭环：Isaac Gym 并行训练、导出策略、MuJoCo 二次验证、通过 `unitree_sdk2_python` 部署到真机，另附 G1 的 C++ 部署示例和预训练模型。

本笔记依据 2026-12-25 的 `main` 分支（commit `276801e`，2025-07-25）和 README / 文档 / 配置整理。仓库没有 GitHub Release/tag，最新提交合并了 G1 C++ 部署示例。

- 仓库：<https://github.com/unitreerobotics/unitree_rl_gym>
- 中文文档：仓库内 [README_zh.md](https://github.com/unitreerobotics/unitree_rl_gym/blob/main/README_zh.md)、[doc/setup_zh.md](https://github.com/unitreerobotics/unitree_rl_gym/blob/main/doc/setup_zh.md)
- 许可证：BSD-3-Clause
- 依赖项目：legged_gym、rsl_rl（v1.0.2）、Isaac Gym、MuJoCo、unitree_sdk2_python
- 同系列仓库：[unitree_rl_lab](unitree-rl-lab.md)（Isaac Lab 版）、`unitree_rl_mjlab`（MuJoCo Warp 版）

## 解决什么问题

- **把 legged_gym 的模板落到 Unitree 本体**：仓库自带 `legged_gym/` 代码副本（不是依赖安装），在 `envs/` 下新增 `go2/g1/h1/h1_2` 四个任务的环境与配置。由于 legged_gym 已停止迭代、Isaac Gym 停更，这个仓库是"想用 Unitree 机器人 + legged_gym 路线"最直接的起点。
- **提供可直接上机的部署闭环**：
  - `deploy/pre_train/{g1,h1,h1_2}/motion.pt` 预训练策略开箱即用；
  - `deploy/deploy_mujoco/` 用 MuJoCo 做 Sim2Sim，验证策略不依赖 Isaac Gym 物理特性；
  - `deploy/deploy_real/` 用 `unitree_sdk2_python` 在真机上跑策略（支持遥控器控制运动指令）；
  - `deploy/deploy_real/cpp_g1/` 是 LibTorch + CMake 的 C++ 部署示例。
- **教学和入门价值**：README 和 wiki 风格文档给出每一步命令，适合第一次跑通人形/四足 RL sim2real 的人调用。

## 目录结构和核心模块

```text
unitree_rl_gym/
├── legged_gym/                          # 从 ETH legged_gym 复制的框架代码（改动较小）
│   ├── envs/
│   │   ├── base/                        # legged_robot.py、legged_robot_config.py 等
│   │   ├── go2/                         # go2_config.py（四足）
│   │   ├── g1/g1_config.py、g1_env.py   # 人形 G1（23dof/29dof 关节子集）
│   │   ├── h1/h1_config.py、h1_env.py   # 人形 H1
│   │   └── h1_2/h1_2_config.py、h1_2_env.py（预览） + README.md
│   ├── scripts/train.py、play.py        # 训练/回放与策略导出
│   └── utils/task_registry.py、terrain.py、helpers.py、logger.py
├── resources/robots/                    # 机器人 URDF/MJCF/网格
│   ├── go2_description/、h1/、h1_2/、g1_description/（12/23/29dof 等 XML）
├── deploy/
│   ├── pre_train/{g1,h1,h1_2}/motion.pt # 预训练策略
│   ├── deploy_mujoco/
│   │   ├── deploy_mujoco.py             # Sim2Sim：读取 yaml 配置，加载策略在 MuJoCo 运行
│   │   └── configs/{g1,h1,h1_2}.yaml    # dt/decimation/kp/kd/default_angles/观测缩放/指令
│   └── deploy_real/
│       ├── deploy_real.py               # Sim2Real：连接真机、读遥控器、推策略、发低层指令
│       ├── config.py、common/           # 遥控器、旋转工具、指令发布/订阅辅助
│       ├── configs/{g1,h1,h1_2}.yaml    # 真机配置（含手臂/腰部关节 PD 参数、默认角度）
│       ├── cpp_g1/                      # C++ 部署示例（LibTorch + CMake）
│       └── README.md / README.zh.md
├── doc/setup_en.md、setup_zh.md         # 安装环境详细说明
├── README.md、README_zh.md、LICENSE
```

### 四个任务配置要点

| 任务 | `--task` | 动作维度 | 观测维度 | 说明 |
|---|---|---|---|---|
| Unitree Go2 | `go2` | 12 | 继承基类（235） | 四足，`experiment_name='rough_go2'`，stiffness 20 |
| Unitree G1 | `g1` | 12 | 47 | 人形，只控制 12 个腿部关节（腰/臂另由 `arm_waist` 固定或单独控制） |
| Unitree H1 | `h1` | 10 | 41 | 人形，10 关节；`stiffness` 按关节名设置，`action_scale=0.25` |
| Unitree H1_2 | `h1_2` | — | — | 预览版，README 注明奖励未调好；固定手/腕关节、只保留脚/膝/基座碰撞 |

- 环境与奖励结构沿用 legged_gym：`tracking_lin_vel=1.0`、`tracking_ang_vel=0.5`，配合姿态、能耗、关节限位等惩罚；`decimation=4`、`action_scale=0.25`、`max_iterations=10000`。
- `g1.yaml` 的 MuJoCo 配置：`simulation_dt=0.002`、`control_decimation=10`（50 Hz 控制），`ang_vel_scale=0.25`、`dof_vel_scale=0.05`、`dof_pos_scale=1.0`、`action_scale=0.25`、`cmd_scale=[2.0,2.0,0.25]`、`cmd_init=[0.5,0,0]`、12 个关节 kp/kd 和 `default_angles`。**训练、Sim2Sim、Sim2Real 三处的观测缩放/默认角度/PD 参数必须一致**，这些 yaml 就是从配置复制出来的。
- 真机配置额外包含 `arm_waist_joint2motor_idx`、`arm_waist_kps/kds/target` 等，用于把未参与训练的臂/腰关节固定在默认位置。

## 数据流

```text
train.py --task=g1（Isaac Gym，4096 个并行环境）
  obs(47 维：BaseAngVel×0.25、投影重力、指令×cmd_scale、dof_pos-default、dof_vel×0.05、last action)
  + 指令 lin_vel_x/y/yaw → PPO（rsl_rl v1.0.2）
  → action(12 维)：target = action*0.25 + default_dof_pos → PD（kp/kd）→ 力矩
        │
        ▼ logs/<experiment_name>/<time>_<run_name>/model_<iter>.pt
play.py --task=g1
  → 加载最新/指定 checkpoint，仿真可视化
  → 自动导出 Actor 到 logs/<experiment_name>/exported/policies/policy_{lstm_}1.pt
        │
        ▼ 修改 deploy/deploy_mujoco/configs/g1.yaml 的 policy_path
deploy_mujoco.py g1.yaml
  → MuJoCo 加载 resources/robots/g1_description/scene.xml
  → 50Hz 推理策略 → PD 控制；可用键盘/手柄给指令（Sim2Sim）
        │
        ▼ 修改 deploy/deploy_real/configs/g1.yaml 的 policy_path
deploy_real.py <网卡> g1.yaml
  → unitree_sdk2_python 订阅 rt/lowstate（关节、IMU、遥控器）
  → 策略推理 → 发布 rt/lowcmd（PD 增益、目标关节角）→ 真机运动
```

- **训练观测组成（人形）**：角速度、重力投影、加速度/指令、关节位置偏移、关节速度、上一帧动作等，具体顺序和缩放由 `legged_gym/envs/base/legged_robot.py` 与各任务 config 决定。
- **策略网络**：默认 MLP（也可选 LSTM，导出 `policy_lstm_1.pt`）；`play.py` 导出的是纯 Actor 网络，供部署脚本加载。
- **真机状态机**（`deploy_real`）：
  1. 吊起机器人，等其进入零力矩模式；
  2. 遥控器 `L2+R2` 进入调试模式（关节阻尼）；
  3. 网线连接电脑和机器人，改 IP 配置，用 `ifconfig` 查网卡名；
  4. 运行 `python deploy_real.py enp3s0 g1.yaml`，初始为零力矩；
  5. 按 `start` 让机器人移动到默认关节角，放到地面；
  6. 按 `A` 原地踏步，逐渐放吊绳，用左右摇杆控制 x/y/yaw 速度；
  7. 按 `select` 进阻尼模式并退出。

## 怎么跑起来

### 环境（Ubuntu + NVIDIA GPU）

官方 `doc/setup_en.md` 步骤（Ubuntu 18.04+、NVIDIA 驱动 525+）：

```bash
conda create -n unitree-rl python=3.8 && conda activate unitree-rl
conda install pytorch==2.3.1 torchvision==0.18.1 torchaudio==2.3.1 pytorch-cuda=12.1 -c pytorch -c nvidia
# 安装 Isaac Gym（预览版，从 NVIDIA 开发者页下载）
cd isaacgym/python && pip install -e .
# 安装 rsl_rl v1.0.2
git clone https://github.com/leggedrobotics/rsl_rl.git && cd rsl_rl
git checkout v1.0.2 && pip install -e .
# 安装本仓库
git clone https://github.com/unitreerobotics/unitree_rl_gym.git
cd unitree_rl_gym && pip install -e .
# 真机部署还需要 unitree_sdk2_python（按仓库说明安装并配置 DDS 环境）
# Sim2Sim 还需要 mujoco（pip install mujoco）
```

- **只能 Linux + NVIDIA GPU**：Isaac Gym 不支持 macOS/Apple Silicon；仅想跑 Sim2Sim 可以只装 MuJoCo + PyTorch（无 GPU 也能跑通预训练策略）。
- `setup.py` 声明依赖：`isaacgym`、`rsl-rl`、`mujoco==3.2.3`、`numpy==1.20`、`matplotlib`、`tensorboard`、`pyyaml`。`deploy_real.py` 额外使用 `unitree_sdk2py`（`unitree_sdk2_python` 安装后的模块名）、`scipy`；`deploy_mujoco.py` 只用 `mujoco`、`torch`、`yaml`、`numpy`。`unitree_sdk2py` 需要单独按官方文档安装并配置 CycloneDDS 环境。
- `LEGGED_GYM_ROOT_DIR` 环境变量由 `legged_gym/__init__.py` 自动设置为仓库路径，yaml 里的 `{LEGGED_GYM_ROOT_DIR}` 占位符依赖它；**在仓库外运行部署脚本时**要确认该变量或把 yaml 里的路径改成绝对路径。

### 训练、回放、Sim2Sim、Sim2Real

```bash
# 训练（需 Isaac Gym）
python legged_gym/scripts/train.py --task=g1 --headless --num_envs=4096 --max_iterations=10000
# 回放并导出策略
python legged_gym/scripts/play.py --task=g1
# 训练结果：logs/g1/<date_time>_/model_<iter>.pt
# 导出策略：logs/g1/exported/policies/policy_lstm_1.pt（或 policy_1.pt）

# Sim2Sim：把 yaml 的 policy_path 指向导出的 pt 或 deploy/pre_train/g1/motion.pt
python deploy/deploy_mujoco/deploy_mujoco.py g1.yaml

# Sim2Real（真机；先按 README 完成吊装、调试模式、网线连接）
python deploy/deploy_real/deploy_real.py enp3s0 g1.yaml

# C++ 部署示例（G1，LibTorch 2.7.1 CPU）
cd deploy/deploy_real/cpp_g1
wget https://download.pytorch.org/libtorch/cpu/libtorch-cxx11-abi-shared-with-deps-2.7.1%2Bcpu.zip && unzip ...
mkdir build && cd build && cmake .. && make -j4
./g1_deploy_run <net_interface>
```

- `--resume`、`--load_run`、`--checkpoint`、`--experiment_name`、`--run_name` 与 legged_gym 一致；`play.py` 默认加载最近一次 run 的最新模型。
- `deploy_mujoco.py` 需要显示器（MuJoCo viewer）；无头环境需改代码用无渲染模式或录制视频。

### 踩坑记录

- **版本必须按文档钉死**：Python 3.8、PyTorch 2.3.1 + CUDA 12.1、Isaac Gym（Preview 3/4 视下载页当前版本）、rsl_rl **v1.0.2**。rsl_rl 新版 API 与仓库内的 legged_gym 副本不兼容（见 [rsl_rl 笔记](rsl-rl.md)）。
- **Sim2Sim/Sim2Real 参数不一致**：最常见问题是训练 config 里的 `obs_scales`、`default_dof_pos`、`kp/kd`、`action_scale`、`cmd_scale`、控制频率与 yaml 对不上——机器人站不起来或抖动。改训练配置后三处 yaml 要同步改。
- **export 的 actor 输入维度**：`play.py` 导出的网络通常需要 `obs` 和可能存在的 `actions` 拼接（如 `play.py` 里 LSTM 策略的接口），自己写部署代码时按 `deploy_mujoco.py` 里的 obs 组装方式对齐，顺序不能乱。
- **真机安全流程不能省**：必须吊装、先零力矩、再 start/A、逐渐放绳；出现异常立即按 select 或 Ctrl+C。README 明确这是演示级控制程序，不是工业级安全控制器。
- **调试模式与网络**：机器人要先在零力矩下按 `L2+R2` 进调试模式；电脑网卡需配置成与机器人同一网段（README 给图），否则 `unitree_sdk2_python` 收不到 `rt/lowstate`、一直等不到状态。
- **G1 手臂/腰不归策略控制**：真机 yaml 里用 `arm_waist_*` 参数把其余关节固定在目标角度；如果手臂乱甩或触发保护，先检查这些 kp/kd/target。
- **预览版 H1_2 奖励未调好**：`legged_gym/envs/h1_2/README.md` 明确写了当前奖励不能产生满意步态；要 H1_2 效果可看 `unitree_rl_lab` 或自行调奖励。
- **仓库节奏变慢**：最后提交 2025-07；官方后续主推 `unitree_rl_lab`（Isaac Lab）和 `unitree_rl_mjlab`（MuJoCo Warp），新项目优先看新仓库，unitree_rl_gym 作为入门/sim2sim2real 模板仍很实用。
- **C++ 部署依赖 LibTorch ABI**：下载的 LibTorch 必须与 g++/CMake 版本匹配（`cxx11-abi` 或 pre-cxx11 ABI），并设置 `CMAKE_PREFIX_PATH` 指向解压目录。

## 值得借鉴的实现

- **Train / Play / Sim2Sim / Sim2Real 四段式工作流**：每一步都有明确的输入输出和行为验证（训练收敛 → 回放正确 → MuJoCo 一致 → 真机），把 sim2real 的风险逐级暴露；README 把参数、目录、命令和视频都整理得很清楚。这是机器人 RL 从训练到上机最值得照搬的工程流程。
- **一套参数，三份 YAML 对齐**：训练配置、MuJoCo 配置、真机配置采用完全相同的字段名（`ang_vel_scale`/`dof_vel_scale`/`dof_pos_scale`/`action_scale`/`cmd_scale`/`default_angles`/`kps`/`kds`/`control_decimation`），对照检查就能发现 mismatch，比藏在代码里的硬编码好维护。
- **预训练策略 + 可替换 policy_path**：`deploy/pre_train/*/motion.pt` 开箱能跑，让不训练的人也能先验证自己的 MuJoCo/真机环境；自定义策略只需替换 path。
- **`play.py` 导出纯 Actor**：把训练框架（rsl_rl 的 actor-critic + 观测归一化）和部署策略解耦，部署端只需按固定方式拼 obs 和调用推理，不用带整个训练库。
- **真机状态机 + 遥控器交互**：零力矩 → damping → 默认姿态 → 步态控制，每一步由遥控器按键触发，操作者可随时接管；`remote_controller.py` 和低层 DDS 订阅也同时是 `unitree_sdk2_python` 的使用示例。
- **把未参与训练的关节用固定 PD 目标做"软锁定"**：`arm_waist_*` 配置为人形全身控制提供简单可靠的 fallback，比忽略这些关节导致甩臂/摔倒更安全。
- **C++ 最小部署示例**：G1 的 `cpp_g1/` 演示了脱离 Python/SDK 封装后如何直接用 LibTorch + DDS 跑策略，适合作为嵌入式的模板。
- **局限**：依赖已停止维护的 Isaac Gym、legged_gym 旧代码和 Python 3.8；`setup.py`/依赖较老；奖励函数通用且调参体验差；H1_2 仅为预览；仿真到真机的参数对齐靠手工同步；缺少自动化测试和评测指标。

## 相关笔记

- 代码：[legged_gym](legged-gym.md)（框架基础）、[rsl_rl](rsl-rl.md)（PPO 实现）、[unitree_rl_lab](unitree-rl-lab.md)（官方继任者）、[MuJoCo](mujoco.md)、[Isaac Lab](isaac-lab.md)
- 公司：[宇树科技](../companies/unitree.md)、[NVIDIA](../companies/nvidia.md)
- 专题：[VLA 概述](../topics/vla.md)（操作类 VLA 之外的运动控制路线）

## 来源

- [unitreerobotics/unitree_rl_gym（main，commit `276801e`，2025-07-25）](https://github.com/unitreerobotics/unitree_rl_gym)
- [README.md](https://github.com/unitreerobotics/unitree_rl_gym/blob/main/README.md)、[doc/setup_en.md](https://github.com/unitreerobotics/unitree_rl_gym/blob/main/doc/setup_en.md)、[deploy/deploy_real/README.md](https://github.com/unitreerobotics/unitree_rl_gym/blob/main/deploy/deploy_real/README.md)
- 源码：[legged_gym/envs/g1/g1_config.py](https://github.com/unitreerobotics/unitree_rl_gym/blob/main/legged_gym/envs/g1/g1_config.py)、[deploy/deploy_mujoco/configs/g1.yaml](https://github.com/unitreerobotics/unitree_rl_gym/blob/main/deploy/deploy_mujoco/configs/g1.yaml)、[deploy/deploy_real/configs/g1.yaml](https://github.com/unitreerobotics/unitree_rl_gym/blob/main/deploy/deploy_real/configs/g1.yaml)、[deploy/deploy_mujoco/deploy_mujoco.py](https://github.com/unitreerobotics/unitree_rl_gym/blob/main/deploy/deploy_mujoco/deploy_mujoco.py)
- [legged_gym](https://github.com/leggedrobotics/legged_gym)、[rsl_rl](https://github.com/leggedrobotics/rsl_rl)、[unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python)
