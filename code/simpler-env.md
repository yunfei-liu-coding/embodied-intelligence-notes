---
type: code
repo: "simpler-env/SimplerEnv"
commit: "eddb5690749a1e34267807c0f7b5eede323918d7"
tags: [code, evaluation, simulation, real-to-sim, sapien, maniskill, google-robot, widowx, benchmark]
created: 2026-12-25
updated: 2026-12-25
---

# SimplerEnv（simpler-env/SimplerEnv）

基于 SAPIEN + ManiSkill2 的 **real-to-sim 策略评测环境**：把真实机器人场景（Google Robot 和 WidowX/Bridge）复现到仿真里，用仿真批量评估在真实数据上训练的操作策略。论文为 *Evaluating Real-World Robot Manipulation Policies in Simulation*（CoRL 2024，arXiv:2405.05941）。

本笔记依据 2026-12-25 的 `main` 分支（commit `eddb569`，2026-09-30）和 README / 代码整理。

- 仓库：<https://github.com/simpler-env/SimplerEnv>
- 项目主页：<https://simpler-env.github.io/>
- 论文：<https://arxiv.org/abs/2405.05941>
- 许可证：MIT
- 版本：没有 GitHub Release/tag，以 `main` commit 为准
- 配套环境子模块：[simpler-env/ManiSkill2_real2sim](https://github.com/simpler-env/ManiSkill2_real2sim)

## 解决什么问题

- **真机评测太贵**：真实机器人逐任务评估成本高、难复现，需要便宜、稳定、有参考价值的离线评测。
- **仿真域差太大**：直接把真机策略拉到普通仿真里成功率会掉很多。SIMPLER 用两种 real-to-sim 设置缩小视觉和布局差异：
  - **Visual Matching**：把真实世界图像叠加（inpainting）到仿真背景，并匹配前景物体和机器人的纹理，让评测画面尽量像真机。
  - **Variant Aggregation**：不追求完全一致，而是生成大量环境变体（背景、光照、桌面纹理、干扰物、机器人和物体初始位姿），对多次评测结果取平均。
- **可比较的评测协议**：给出 Google Robot 和 WidowX 共 10 类任务，支持子任务和初始位姿 sweep；论文用 MMRV（Mean Maximum Rank Violation）和 Pearson 相关系数衡量"仿真评测排名与真机排名的一致性"。

它因此成为 VLA 论文里最常见的仿真对照之一：RT-1、RT-1-X、Octo、OpenVLA、OpenVLA-OFT、π0/π0.5、GR00T N1.7 等都报告 SimplerEnv 分数。

## 目录结构和核心模块

```text
SimplerEnv/
├── ManiSkill2_real2sim/          # 独立子模块：真机到仿真的环境代码库
│   ├── data/                     # 自定义物体资产、室内场景资产、real_inpainting 真实背景图
│   └── mani_skill2_real2sim/
│       ├── agents/               # 机器人 agent、配置、控制器（Google Robot、WidowX 等）
│       ├── assets/               # URDF / 网格
│       ├── envs/                 # 任务环境（抓 Coke can、放胡萝卜到盘子等）
│       └── examples/demo_manual_control_custom_envs.py
├── simpler_env/
│   ├── main_inference.py         # 主入口：解析参数，调用 evaluator
│   ├── simple_inference_visual_matching_prepackaged_envs.py  # 最小推理示例
│   ├── evaluation/
│   │   ├── argparse.py           # 环境构建与评测参数（sweep、视频、日志）
│   │   └── maniskill2_evaluator.py  # 单回合/多环境变体评测、子任务推进、日志与视频
│   ├── policies/
│   │   ├── rt1/rt1_model.py      # RT-1 / RT-1-X（TensorFlow）策略
│   │   └── octo/                 # Octo 策略（含 server 版本）
│   └── utils/
│       ├── action/action_ensemble.py  # 动作集成（指数加权）
│       ├── env/                  # 环境构建、观测转图像
│       ├── debug/                # 用真实视频帧喂策略排查、按真机轨迹在仿真回放
│       └── metrics.py            # MMRV、Pearson 相关、REAL_PERF 真机参考成绩
├── scripts/                      # rt1*/octo* 的复现脚本（visual matching / variant agg）
├── tools/
│   ├── calc_metrics.py           # 复现论文的评测质量指标
│   ├── sysid/                    # 系统辨识工具（新增机器人时校准动力学）
│   ├── coacd_process_mesh.py     # 凸碰撞网格生成
│   └── robot_object_visualization/、merge_videos.py
├── ADDING_NEW_ENVS_ROBOTS.md     # 新增环境和机器人的指南
├── example.ipynb                 # Colab 示例
└── setup.py、requirements_full_install.txt
```

### 支持的任务

| SimplerEnv 任务名 | ManiSkill2 环境 | 说明 |
|---|---|---|
| `google_robot_pick_coke_can` | `GraspSingleOpenedCokeCanInScene-v0` | 抓横放/竖放/立着的可乐罐（有子变体） |
| `google_robot_pick_object` | `GraspSingleRandomObjectInScene-v0` | 抓随机物体 |
| `google_robot_move_near` | `MoveNearGoogleBakedTexInScene-v1` | 把物体移到目标物体附近 |
| `google_robot_open_drawer` | `OpenDrawerCustomInScene-v0` | 开上/中/下抽屉 |
| `google_robot_close_drawer` | `CloseDrawerCustomInScene-v0` | 关上/中/下抽屉 |
| `google_robot_place_in_closed_drawer` | `PlaceIntoClosedDrawerCustomInScene-v0` | 把苹果放进关着的上层抽屉 |
| `widowx_spoon_on_towel` | `PutSpoonOnTableClothInScene-v0` | 把勺子放毛巾上 |
| `widowx_carrot_on_plate` | `PutCarrotOnPlateInScene-v0` | 把胡萝卜放盘子 |
| `widowx_stack_cube` | `StackGreenCubeOnYellowCubeBakedTexInScene-v0` | 方块叠放 |
| `widowx_put_eggplant_in_basket` | `PutEggplantInBasketScene-v0` | 把茄子放篮子 |

- Google Robot 默认控制频率 3 Hz，Bridge/WidowX 默认 5 Hz，仿真频率约 500 Hz（参数 `--sim-freq` 默认 513）。
- 长任务由子任务组成：环境提供 `get_language_instruction()` 和 `advance_to_next_subtask()`，指令变化时策略切换子任务。
- 另有 ManiSkill3 分支（`maniskill3`）：GPU 并行、比 ManiSkill2 版本快 10–15 倍，适合大规模评测。

## 数据流

```text
查询 simpler_env.ENVIRONMENTS → simpler_env.make("google_robot_pick_coke_can")
        │
        ▼
ManiSkill2_real2sim 环境
  ├─ 场景：可选 --rgb-overlay-path（视觉匹配的真实背景叠加）、物体/机器人位姿随机化
  ├─ 机器人：google_robot_static、widowx 等，URDF + 控制器
  └─ 观测：RGB（obs 默认相机名由 --obs-camera-name 指定）、proprio、语言指令
        │
        ▼
策略（simpler_env/policies 或自己的 VLA）
  ├─ RT-1 / RT-1-X / Octo 官方实现，或通过 main_inference.py 接入新策略
  └─ 动作：Δxyz + Δ旋转(axis-angle) + 夹爪，或按策略接口经 action_ensemble 平滑
        │
        ▼
env.step(action)（控制 3/5 Hz，仿真内部 ~500 Hz）
  ├─ success / done 判定；长任务自动推进子任务
  └─ info["episode_stats"]，视频与日志写入 logging-dir
        │
        ▼
多次 sweep（物体/机器人初始位姿、变体）→ 平均成功率
  → 用 utils/metrics.py 的 MMRV / Pearson 与真机成绩对比
```

- **评测脚本** `scripts/rt1x_bridge.sh`、`scripts/octo_pick_coke_can_visual_matching.sh` 等给出一整套参数模板：`--policy-model rt1 --ckpt-path ... --robot widowx --policy-setup widowx_bridge --control-freq 5 --max-episode-steps 60 --env-name ... --scene-name bridge_table_1_v1 --rgb-overlay-path ... --robot-init-x ... --obj-variation-mode episode --obj-episode-range 0 24 ...`。
- **动作集成**（`utils/action/action_ensemble.py`）：维护一个动作历史 deque，对当前位姿用指数权重平均多个历史预测，是时间集成在评测端的简化实现。
- **调试**：`simpler_env/utils/debug/rt1_inference_real_video.py` 把真实评测视频逐帧喂给策略，对比真机动作判断是策略问题还是"动作映射到仿真"的 bug；`*_test_dataset_inference_rollout_gt_traj_in_sim.py` 用真机轨迹在仿真里回放验证环境。

## 怎么跑起来

### 环境要求

- **必须 NVIDIA GPU**：SAPIEN（2.2）渲染依赖 Vulkan，TPU 不支持；非 RTX 卡开光线追踪会很慢。
- CUDA ≥ 11.8 且 < 13（完整安装 / RT-1 的 TensorFlow GPU 推理需要）；Python 3.10 或 3.11。
- `numpy==1.24.4`：numpy 2.x 会让 pinocchio IK 报错。
- 克隆必须带子模块：`git clone --recurse-submodules`。

```bash
git clone https://github.com/simpler-env/SimplerEnv --recurse-submodules
cd SimplerEnv
conda create -n simpler_env python=3.10 && conda activate simpler_env
pip install numpy==1.24.4
cd ManiSkill2_real2sim && pip install -e .
cd .. && pip install -e .
```

完整安装（跑 RT-1 / Octo、添加新环境）：

```bash
sudo apt install ffmpeg
pip install tensorflow==2.15.0
pip install -r requirements_full_install.txt
pip install "tensorflow[and-cuda]==2.15.1"
pip install git+https://github.com/nathanrooy/simulated-annealing   # sysid 用
```

### 最小推理

```python
import simpler_env
from simpler_env.utils.env.observation_utils import get_image_from_maniskill2_obs_dict

env = simpler_env.make("google_robot_pick_coke_can")
obs, reset_info = env.reset()
instruction = env.get_language_instruction()

done, truncated = False, False
while not (done or truncated):
    image = get_image_from_maniskill2_obs_dict(env, obs)
    action = env.action_space.sample()          # 换成你的策略输出
    obs, reward, done, truncated, info = env.step(action)
    new_instruction = env.get_language_instruction()
    if new_instruction != instruction:
        instruction = new_instruction
```

交互式手动控制：`ManiSkill2_real2sim/mani_skill2_real2sim/examples/demo_manual_control_custom_envs.py`。

### 用官方脚本评测 RT-1 / Octo

```bash
# RT-1-X 在 WidowX Bridge 上的一个任务（节选自 scripts/rt1x_bridge.sh）
CUDA_VISIBLE_DEVICES=0 python simpler_env/main_inference.py \
  --policy-model rt1 --ckpt-path checkpoints/rt_1_x_tf_trained_for_002272480_step/ \
  --robot widowx --policy-setup widowx_bridge \
  --control-freq 5 --sim-freq 500 --max-episode-steps 60 \
  --env-name PutCarrotOnPlateInScene-v0 --scene-name bridge_table_1_v1 \
  --rgb-overlay-path ManiSkill2_real2sim/data/real_inpainting/bridge_real_eval_1.png \
  --robot-init-x 0.147 0.147 1 --robot-init-y 0.028 0.028 1 \
  --obj-variation-mode episode --obj-episode-range 0 24 \
  --robot-init-rot-quat-center 0 0 0 1
```

- RT-1-X 权重从 GCS 下载（`gs://gdm-robotics-open-x-embodiment/...`），Octo 权重走 Hugging Face 自动下载。
- 论文指标复现：`python3 tools/calc_metrics.py`。

### 接入自己的 VLA

两条路：

1. 在 `simpler_env/policies/<你的策略>/` 写推理封装，让 `main_inference.py` 能调用（可参考 `policies/rt1`、`policies/octo`）；
2. 只把 SimplerEnv 当环境库，自己写评测循环（很多 VLA 仓库例如 GR00T 就是这样：`gr00t/eval/sim/SimplerEnv/` 里自建适配器）。

注意动作空间约定（GUI 动作约定：Δxyz、axis-angle 旋转增量、夹爪，具体 open/close 方向随机器人 URDF 而变），动作顺序错了成功率会接近 0；建议先用调试脚本把动作顺序对齐。

### 踩坑记录

- **Vulkan 报错**：`vk::Instance::enumeratePhysicalDevices: ErrorInitializationFailed` 或段错误——按 ManiSkill 安装文档装 Vulkan 驱动（该排查说明同样适用于 SAPIEN 2.2 / ManiSkill2）。
- **numpy 2.x 会弄坏 IK**：一定先装 `numpy==1.24.4` 再装子模块，避免被其他包拉高。
- **CUDA 版本窗口窄**：≥11.8 且 <13；新版 RTX 50 系 / CUDA 13 环境可能需要改依赖或换容器。
- **必须在 RTX GPU 上开光线追踪**：`--enable-raytracing` 在 A100/1080Ti 上很慢，视觉匹配效果还依赖 ray tracing 渲染质量。
- **TensorFlow "NoneType is not subscriptable"**：README 说若是 TF 内部报错可忽略（常见于推理/调试脚本）。
- **子模块别漏 `--recurse-submodules`**：`ManiSkill2_real2sim` 是独立仓库，缺了会 import 失败。
- **首步动作/观测对齐**：真机策略常见 256×256 或 224×224 输入、特定相机名；`--obs-camera-name`、图像 resize/crop 要和策略训练时一致。
- **评测成本**：CPU SAPIEN 仿真慢，几百个 episode 就要不少时间；大规模评测考虑 `maniskill3` 分支或自己用 Isaac Lab/并行方案。
- **真机成功率与仿真不完全一致**：论文本身用 MMRV/相关性说明"排名一致性"，不要期待单个任务的仿真分数等于真机分数。

## 值得借鉴的实现

- **Visual Matching 的实机图像 inpainting 叠加**：把真机评测画面作为仿真背景（`--rgb-overlay-path`），再匹配前景纹理和光照，用很低成本把仿真画布拉近真机分布，是 real-to-sim 评测里抓视觉效果的关键技巧。
- **Variant Aggregation 的评测思想**：与其调一个"完美"场景，不如对背景/光照/干扰物/位姿做随机 sweep 取平均，同时衡量均值和方差，评测结论更稳。
- **用真实视频帧调试策略**：`debug/*_inference_real_video.py` 是排错利器——先用真机录像验证策略输出是否正常，再查环境映射；很多"仿真成功率低"的问题其实是动作空间/旋转表示/camera 对齐错了。
- **把评测指标和真机参考成绩内置进仓库**：`utils/metrics.py` 存了 `REAL_PERF` 并直接计算 MMRV/Pearson，任何新评测方法都能与 SIMPLER 公平对比。做离线评测基准时值得照抄这个设计。
- **系统辨识工具**：`tools/sysid/`（模拟退火拟合动力学参数）和 CoACD 凸碰撞网格生成，说明新增机器人/物体不是"写个 URDF 就跑"，而是有一套校准流程。
- **任务子步骤 + 语言指令切换**：长任务按 sub-task 组织，环境负责推进和返回当前指令，评测更细粒度，也方便定位失败在哪一步。
- **局限**：CPU 仿真慢、只覆盖 Google Robot 和 WidowX 两类本体、绑定 TensorFlow 的旧 RT-1/Octo 栈、对 CUDA/numpy/Vulkan 版本敏感；新项目往往只复用环境或参考其评测协议，而不是整套框架。

## 相关笔记

- 代码：[Robosuite](robosuite.md)、[ManiSkill](maniskill.md)（同源 SAPIEN 生态的 GPU 并行仿真器）、[Isaac Lab](isaac-lab.md)、[OpenVLA](openvla.md)、[OpenVLA-OFT](openvla-oft.md)、[Isaac-GR00T](isaac-groot.md)
- 数据集：[Open X-Embodiment](../datasets/open-x-embodiment.md)、[LIBERO](../datasets/libero.md)
- 模型：[π0.5](../models/pi05.md)、[GR00T N1.7](../models/groot-n17.md)
- 专题：[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)

## 来源

- [simpler-env/SimplerEnv（main，commit `eddb569`，2026-09-30）](https://github.com/simpler-env/SimplerEnv)
- [README.md](https://github.com/simpler-env/SimplerEnv/blob/main/README.md)、[ADDING_NEW_ENVS_ROBOTS.md](https://github.com/simpler-env/SimplerEnv/blob/main/ADDING_NEW_ENVS_ROBOTS.md)
- 源码：[simpler_env/evaluation/argparse.py](https://github.com/simpler-env/SimplerEnv/blob/main/simpler_env/evaluation/argparse.py)、[simpler_env/evaluation/maniskill2_evaluator.py](https://github.com/simpler-env/SimplerEnv/blob/main/simpler_env/evaluation/maniskill2_evaluator.py)、[simpler_env/utils/action/action_ensemble.py](https://github.com/simpler-env/SimplerEnv/blob/main/simpler_env/utils/action/action_ensemble.py)、[scripts/rt1x_bridge.sh](https://github.com/simpler-env/SimplerEnv/blob/main/scripts/rt1x_bridge.sh)
- [ManiSkill2_real2sim 子仓库](https://github.com/simpler-env/ManiSkill2_real2sim)、[ManiSkill3 分支](https://github.com/simpler-env/SimplerEnv/tree/maniskill3)
- [论文：Evaluating Real-World Robot Manipulation Policies in Simulation（arXiv:2405.05941）](https://arxiv.org/abs/2405.05941)、[项目主页](https://simpler-env.github.io/)
