---
type: code
repo: "leggedrobotics/rsl_rl"
commit: "026172b0812488f79a937e567e883195624e36ff"
tags: [code, rl, ppo, sac, distillation, robotics, pytorch, eth, tensordict]
created: 2026-12-25
updated: 2026-12-25
---

# RSL-RL（leggedrobotics/rsl_rl）

ETH Zurich Robotic Systems Lab（RSL）维护的轻量级机器人强化学习库，名字来自"RSL" + 强化学习。定位是 GPU 加速、代码量小、便于研究扩展：核心提供 **PPO、SAC、Student-Teacher Distillation**，支持多 GPU、观测分组（actor/critic/student/teacher）、MLP/RNN/CNN 模型和 ONNX 导出。它是 [Isaac Lab](isaac-lab.md)、[legged_gym](legged-gym.md)、mjlab、MuJoCo Playground 的常用训练后端，也是足式/人形机器人 locomotion 事实上的默认 RL 库。

论文：*RSL-RL: A Learning Library for Robotics Research*（arXiv:2509.10771，2025）。

本笔记依据 2026-12-25 的 `main` 分支（commit `026172b`，2026-12-14 提交 "Capture PPO updates in a CUDA graph"）、最新 tag `v6.1.0`（2026-12-07）和 README / 文档 / 源码整理。

- 仓库：<https://github.com/leggedrobotics/rsl_rl>
- 文档：<https://leggedrobotics.github.io/rsl_rl/>
- PyPI 包名：`rsl-rl-lib`（`pip install rsl-rl-lib`）
- 论文：<https://arxiv.org/abs/2509.10771>
- 许可证：BSD-3-Clause（ETH Zurich 与 NVIDIA）
- 要求：Python ≥ 3.9，`torch>=2.6.0`，`tensordict>=0.7.0`，onnx/onnxscript、tensorboard、GitPython
- 版本：`v6.1.0`（`pyproject.toml` 版本 6.1.0）；tag 从早期 `v1.x` 演进到 `v6.x`

## 解决什么问题

- **给并行机器人仿真提供开箱即用的 RL**：万亿级并行环境需要"一步采大量样本 + 多轮 mini-batch 更新 + 多 GPU 同步"的高吞吐实现；RSL-RL 提供 PPO/SAC/Distillation 的 GPU 版实现，并针对 CUDA graph 优化更新过程。
- **最小可读、易扩展**：README 强调核心库保持精简，社区新增算法/模型放 `extras` 分支；用户可以通过配置传自定义类而不改库代码。
- **统一观测分组接口**：用 `TensorDict` 承载多组观测（如策略观测、特权观测、高度图、图像），用 `obs_groups` 配置把不同组映射给 actor/critic/student/teacher，天然支持非对称 actor-critic 和师生蒸馏。
- **多环境兼容**：定义 `VecEnv` 抽象，让 Isaac Lab、legged_gym、mjlab、MuJoCo Playground 等不同仿真后端都能接入同一套训练库。
- **训练到部署**：`get_inference_policy()`、`export_policy_to_jit()`、`export_policy_to_onnx()` 直接导出可部署策略。

## 目录结构和核心模块

```text
rsl_rl/
├── rsl_rl/
│   ├── algorithms/
│   │   ├── ppo.py                # PPO：GAE、clip surrogate、自适应 KL 学习率、多 GPU broadcast/reduce、可选 CUDA graph
│   │   ├── sac.py                # SAC：replay buffer、critic 集成、类似 FlashSAC 的分类 critic / 奖励归一化
│   │   └── distillation.py       # 学生-老师行为克隆蒸馏
│   ├── env/vec_env.py            # VecEnv 抽象基类：get_observations()/step() 返回 TensorDict
│   ├── models/
│   │   ├── mlp_model.py          # MLPModel、QMLPModel
│   │   ├── rnn_model.py          # RNNModel（LSTM/GRU）
│   │   └── cnn_model.py          # CNNModel、QCNNModel：1D 观测 + 多个 2D 图像编码器
│   ├── modules/
│   │   ├── mlp.py、cnn.py、rnn.py
│   │   ├── normalization.py      # 观测归一化层
│   │   └── distribution.py       # Gaussian / HeteroscedasticGaussian / SquashedGaussian
│   ├── runners/
│   │   ├── on_policy_runner.py   # OnPolicyRunner：采样、日志、checkpoint、评估、导出
│   │   ├── off_policy_runner.py  # OffPolicyRunner（SAC）
│   │   └── distillation_runner.py
│   ├── storage/                  # rollout_storage.py、replay_buffer.py
│   ├── extensions/               # rnd.py（随机网络蒸馏探索）、symmetry.py（对称性数据增强/对称策略）
│   ├── utils/                    # logger、log_writer（tensorboard/wandb/neptune）、utils、轨迹工具
│   └── __init__.py
├── docs/                         # Sphinx 文档：guide/{overview,installation,configuration}、api/
├── tests/                        # 算法/模型/模块/runner/storage 单元测试
├── CITATION.cff、pyproject.toml、setup.py、ruff.toml
└── AGENTS.md、CONTRIBUTING.md
```

### 算法与默认 PPO 参数

| 参数 | 默认值 |
|---|---|
| `num_learning_epochs` | 5 |
| `num_mini_batches` | 4 |
| `clip_param` | 0.2 |
| `gamma` / `lam` | 0.99 / 0.95 |
| `value_loss_coef` | 1.0 |
| `entropy_coef` | 0.01 |
| `desired_kl` | 0.01（根据实际 KL 自适应调学习率） |

- `PPO.act(obs)` 采样动作；`process_env_step` 处理奖励与 timeout 引导；`compute_returns` 做 GAE；`update()` 跑学习轮次和 mini-batch；`broadcast_parameters` / `reduce_parameters` 做多 GPU 同步。
- `SAC`（`OffPolicyRunner` + `ReplayBuffer`）：连续控制离线策略，包含 critic 集成、奖励归一化等改进。
- `Distillation`（`DistillationRunner`）：学生执行动作、老师提供监督目标，把训练时的特权观测策略蒸馏到部署可用的观测策略（例如 Isaac Lab 里 common-locomotion 的 privileged teacher → student 流程）。
- `extensions/rnd.py` 提供随机网络蒸馏奖励（探索），`symmetry.py` 做镜像对称增强/对称约束。

### 模型与观测分组

- `VecEnv.get_observations()` / `step()` 返回 **TensorDict**，里面可以有多个观测组，例如 `"policy"`、`"critic"`、`"height_scan"`、`"images"`。
- runner 配置的 `obs_groups`（如 `{"actor": ["policy"], "critic": ["critic"], "student": ["policy"], "teacher": ["priv"]}`）决定每组观测喂给哪个网络；它是非对称 actor-critic 和师生蒸馏的关键。
- `MLPModel`：`hidden_dims=(256,256,256)`、`activation="elu"`、可选 `obs_normalization`、可选 `distribution_cfg`（随机策略输出分布）。
- `RNNModel`：LSTM/GRU 处理部分可观测历史；`CNNModel` 支持 1D + 多路 2D 图像观测，PPO 下 actor/critic 可共享 CNN 编码器。
- 分布：`GaussianDistribution`（状态无关 std）、`HeteroscedasticGaussianDistribution`（状态相关 std）、`SquashedGaussianDistribution`（SAC 用）。
- `OnPolicyRunner` 配置：`num_steps_per_env`、`save_interval`、`log_dir`、`experiment_name`、`resume`、`run_name` 等；训练循环里按迭代采样、更新、记录日志（tensorboard / wandb / neptune）、保存 `model_<iter>.pt`，并提供 `export_policy_to_jit/onnx`。

## 数据流

```text
外部仿真/环境库（Isaac Lab、legged_gym、mjlab、MuJoCo Playground）
  实现 VecEnv 接口：num_envs、num_actions、get_observations()、step(actions)
        │ 返回 TensorDict（多组 obs）、rewards、dones、extras
        ▼
OnPolicyRunner(env, train_cfg, log_dir, device)
  ├─ 构建 actor/critic MLPModel（按 obs_groups 拼接观测、可选归一化、Gaussian 分布）
  ├─ 构建 RolloutStorage：存 obs/actions/log_probs/values/rewards/dones
  ▼
for iteration:
   for step in range(num_steps_per_env):
      actions = ppo.act(obs)                  # 采样动作（eval 模式输出确定性均值）
      obs, rewards, dones, extras = env.step(actions)
      ppo.process_env_step(rewards, dones, extras)   # 处理 timeout 引导
   ppo.compute_returns(obs)                   # GAE 优势与回报
   for epoch in num_learning_epochs:
      for mini_batch in num_mini_batches:
          PPO clip 损失 + value 损失 + entropy → 反向传播 → 梯度裁剪
          按 desired_kl 自适应调整学习率（可选）
   多 GPU：broadcast_parameters / reduce_parameters（DDP 风格）
   日志、定期 save model_<it>.pt → get_inference_policy() / ONNX/JIT 导出
```

`export_policy_to_onnx` 导出带归一化和分布确定性输出的推理图，便于部署到 C++/TensorRT/Jetson 或做 TensorRT 加速。

## 怎么跑起来

### 安装

```bash
pip install rsl-rl-lib
# 或开发安装
git clone https://github.com/leggedrobotics/rsl_rl
cd rsl_rl && pip install -e .
```

- 通常是环境库（如 Isaac Lab）先创建好 venv，再在其中安装 RSL-RL；注意 Python ≥ 3.9 和 PyTorch ≥ 2.6。
- **老项目版本不兼容**：legged_gym 需要 `rsl_rl` 的 `v1.0.2`（老 API：`OnPolicyRunner(env, train_cfg, log_dir, device)` 的 dict 配置风格 + `LeggedRobotCfgPPO`）；v6 做了大量 API 重构，两者不能混用，必须按环境库要求钉版本（见 [legged_gym 笔记](legged-gym.md)）。
- 单元测试：`pytest tests/`，覆盖 PPO/SAC/Distillation、MLP/RNN/CNN 模型、分布、归一化、存储和 runner。

### 最小接入示例（概念）

```python
from tensordict import TensorDict
from rsl_rl.runners import OnPolicyRunner
from rsl_rl.env import VecEnv


class MyVecEnv(VecEnv):
    num_envs = 4096
    num_actions = 12
    # 实现 get_observations() -> TensorDict、step(actions) -> (obs, rewards, dones, extras)

env = MyVecEnv()
train_cfg = {
    "num_steps_per_env": 24,
    "save_interval": 50,
    "obs_groups": {"actor": ["policy"], "critic": ["critic"]},
    "algorithm": {"class_name": "PPO", "num_learning_epochs": 5, "desired_kl": 0.01},
    "policy": {"class_name": "MLPModel", "hidden_dims": [256, 256, 256], "activation": "elu"},
}
runner = OnPolicyRunner(env, train_cfg, log_dir="logs", device="cuda")
runner.learn(num_learning_iterations=3000, init_at_random_ep_len=True)
policy = runner.get_inference_policy(device="cuda")
runner.export_policy_to_onnx("exports", "policy.onnx")
```

具体 `train_cfg` 键以你所用环境库（Isaac Lab/legged_gym/mjlab）的模板为准。

### 踩坑记录

- **v1.x → v6.x 变化大**：环境接口从旧的 `obs/reward/done/info` 元组建制变成 `VecEnv` + `TensorDict` 观测组；`OnPolicyRunner` 配置从 Isaac Gym 风格对象变成字典 + `class_name` 解析；网上很多 v1.0.2 教程直接照抄会报错。先 `pip show rsl-rl-lib` 看版本，再对照对应文档。
- **legged_gym 锁 v1.0.2**：该仓库最后维护时只兼容旧版；新项目用 Isaac Lab / mjlab 对应的新版本。
- **PyTorch ≥ 2.6 / TensorDict ≥ 0.7**：旧 CUDA 环境（如 PyTorch 1.10）装不上 v6，需要为环境库单独建环境或装旧版 rsl_rl。
- **观测组配置错误是最常见问题**：`obs_groups` 里写了环境中不存在的组名会 KeyError；actor/critic 维度不匹配多半是组配错或 `obs_normalization` 状态没随模型保存/加载。
- **checkpoint 兼容性**：`resume=True` / `load()` 对模型结构、归一化、算法配置敏感，改配置后建议重新训练；用 `save_interval` 定期存避免训练中断丢失。
- **多 GPU**：需要按 runner 的 multi-GPU 路径启动（如每卡一个进程），不是简单 `DataParallel`；`broadcast_parameters`/`reduce_parameters` 依赖 `torch.distributed` 初始化。
- **导出策略缺归一化**：ONNX/JIT 导出包含模型内归一化层；如果自己重写了推理代码，别漏掉 obs normalization 和确定性输出模式（训练用随机采样，部署应用均值）。
- **SAC/蒸馏仍不如 PPO 生态成熟**：足式/人形 locomotion 社区默认仍是 PPO；SAC 多用于操作/低维任务；蒸馏用于特权信息到可部署策略。
- **`extras` 分支**：算法/模型扩展在另一分支，不是 `main` 的一部分，按文档安装。

## 值得借鉴的实现

- **用 TensorDict + 观测组做接口**：把"多个观测来源给不同网络"抽象成 `obs_groups` 映射，而不是在模型里硬编码拼接。非对称 actor-critic（特权 critic）、RNN 历史、图像+向量混合、师生蒸馏共用同一套模型和 runner，是机器人 RL 工程里很干净的抽象。
- **可配置的 `class_name` 类解析**：算法、模型、分布都通过配置里的 `class_name` 动态解析，用户可以在不改库代码的情况下传自定义类，配合 `extras` 分支让核心库保持精简。
- **多 GPU 训练内置**：参数广播/梯度归约直接集成到 PPO，而不是依赖外部包装，适合"单机多卡 + 大规模并行环境"的机器人训练常态。
- **自适应 KL 学习率**：`desired_kl=0.01` 根据观测 KL 调学习率，是足式 RL 调参稳定性的关键细节之一。
- **性能优化**：用 CUDA graph 捕获 PPO 更新（最新提交）、`torch.compile`、推理策略导出 ONNX/JIT；对动辄亿级样本的并行 RL 很重要。
- **对称性和探索扩展**：`symmetry.py`（镜像对称）和 `rnd.py`（随机网络蒸馏奖励）直接以 extension 形式提供，不强迫所有用户使用。
- **工程规范**：BSD-3 许可、文档站（Sphinx + API 文档 + 配置指南）、完整单元测试、ruff/pre-commit、许可证清单、AGENTS.md，属于研究库中工程化程度较高的。
- **局限**：只提供算法/训练库，不含仿真环境、数据格式、评估协议；版本 API 变动频繁导致老项目（legged_gym）和新项目（Isaac Lab 3.x）无法共用同一个环境；`main` 的算法种类有限（更多在 extras）；checkpoint 默认是 `.pt` + 配置分离，跨版本加载需要小心。

## 相关笔记

- 代码：[legged_gym](legged-gym.md)（经典使用方，锁 v1.0.2）、[Isaac Lab](isaac-lab.md)（新版主要使用方）、[unitree_rl_gym](unitree-rl-gym.md)、[unitree_rl_lab](unitree-rl-lab.md)、[MuJoCo](mujoco.md)
- 公司：[NVIDIA](../companies/nvidia.md)、[宇树科技](../companies/unitree.md)
- 专题：[VLA 概述](../topics/vla.md)（VLA 之外的传统 RL 路线）

## 来源

- [leggedrobotics/rsl_rl（main，commit `026172b`，2026-12-14）](https://github.com/leggedrobotics/rsl_rl)
- [README.md](https://github.com/leggedrobotics/rsl_rl/blob/main/README.md)、[docs/guide/overview.rst](https://github.com/leggedrobotics/rsl_rl/blob/main/docs/guide/overview.rst)、[docs/guide/configuration.rst](https://github.com/leggedrobotics/rsl_rl/blob/main/docs/guide/configuration.rst)
- 源码：[rsl_rl/algorithms/ppo.py](https://github.com/leggedrobotics/rsl_rl/blob/main/rsl_rl/algorithms/ppo.py)、[rsl_rl/runners/on_policy_runner.py](https://github.com/leggedrobotics/rsl_rl/blob/main/rsl_rl/runners/on_policy_runner.py)、[rsl_rl/models/mlp_model.py](https://github.com/leggedrobotics/rsl_rl/blob/main/rsl_rl/models/mlp_model.py)、[rsl_rl/env/vec_env.py](https://github.com/leggedrobotics/rsl_rl/blob/main/rsl_rl/env/vec_env.py)
- [论文：RSL-RL: A Learning Library for Robotics Research（arXiv:2509.10771）](https://arxiv.org/abs/2509.10771)、[文档站](https://leggedrobotics.github.io/rsl_rl/)
- [PyPI: rsl-rl-lib](https://pypi.org/project/rsl-rl-lib/)、[Releases（v6.1.0）](https://github.com/leggedrobotics/rsl_rl/releases)
