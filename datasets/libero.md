---
type: dataset
tags: [dataset, benchmark, simulation, manipulation, libero, vla-eval]
created: 2026-12-25
updated: 2026-12-25
---

# LIBERO

LIBERO（Lifelong Robot Learning）是 2023 年发布的机器人操作基准，包含 130 个语言条件操作任务和人工遥操作示范，用来研究多任务与终身学习中的知识迁移。虽然原设计目标是终身学习，但现在它已经是 **VLA 论文最常用的仿真评测集**：OpenVLA、π0.5、SmolVLA、OpenVLA-OFT、GR00T 等都在 LIBERO 的四个任务套件上微调并报成功率。

- 项目主页：<https://libero-project.github.io/>
- 论文：[LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning](https://arxiv.org/abs/2306.03310)，2023-06（v2 2023-10）
- 代码：<https://github.com/Lifelong-Robot-Learning/LIBERO>
- 官方数据：<https://huggingface.co/datasets/yifengzhu-hf/LIBERO-datasets>

## 概况

- **规模**：130 个任务，分属 4 个任务套件；每个任务 50 条人工示范，共 6,500 条示范轨迹。具体见下方套件表。
- **机器人本体**：Franka Emika Panda 七自由度单臂 + 平行夹爪，仿真环境基于 [robosuite](../code/robosuite.md) + [MuJoCo](../code/mujoco.md)。
- **观测**：第三人称视角 `agentview` + 腕部 `eye_in_hand` 两路 RGB 图像；状态 8 维（7 个关节 + 1 个夹爪）；动作 7 维（6 维 OSC 增量位姿 + 1 维夹爪）。
- **语言**：每个任务带一句自然语言指令，例如“把指定碗放到盘子上”“把汤罐头放进篮子”“打开某个抽屉”。
- **采集方式**：人类用 3Dconnexion SpaceMouse 遥操作采集示范；任务由程序化生成管线（BDDL 任务定义）产生，可扩展生成新任务。
- **奖励**：稀疏奖励，任务完成时给 +1，其余为 0。
- **许可证**：代码 MIT；数据集 CC BY 4.0（使用时需署名）。

### 任务套件

| 套件 | 任务数 | 考察什么 | 说明 |
|---|---|---|---|
| LIBERO-Spatial | 10 | 空间关系 | 相同物体、不同摆放布局，例如按左右/前后/中间关系选目标 |
| LIBERO-Object | 10 | 物体类别 | 相同场景布局、不同物体，需要识别操作对象 |
| LIBERO-Goal | 10 | 任务目标 | 相同物体和布局、不同指令目标，测试语言条件理解 |
| LIBERO-Long（LIBERO-10） | 10 | 长时程组合任务 | 长序列、多阶段，通常要连续完成多个子目标 |
| LIBERO-90 | 90 | 预训练用短任务 | 原始终身学习设定中用于预训练，之后迁移到 LIBERO-10 |
| 合计 | 130 | — | LIBERO-100 = LIBERO-90 + LIBERO-10 |

说明：现在 VLA 论文说的“LIBERO 平均分”，通常指前四个套件（Spatial、Object、Goal、Long 各 10 个任务）微调后的平均成功率，一般不再使用 LIBERO-90 的终身学习设定。

每个任务提供固定的初始状态集合（50 个），评测时从固定初始状态出发，保证可复现。

## 评测协议

**训练**

- 原论文设定是行为克隆（BC）：每个任务先在该任务的 50 条示范上训练，再按终身学习协议依次学 10 个任务。
- VLA 论文的常见设定是**多任务微调**：把一个 VLM/VLA 主干在某个套件的 10 个任务（共 500 条示范）上一起微调，四个套件分别得到一个模型，最后报四个套件的平均成功率；也有工作把四个套件合并训练或只报其中几个套件，比较时要注意。
- 示范数据有原始 HDF5、RLDS、LeRobot 三种常见版本，见“怎么使用”。

**评测**

- 成功率：从每个任务的固定初始状态出发，执行策略直到成功或达到最大步数；成功的回合占比就是该任务成功率。
- 原论文：每个任务 20 次测试 rollout，最大步数 600。
- OpenVLA 起的常见做法：每个任务套件 500 次 rollout（10 个任务 × 50 个初始状态），重复 3 个随机种子，共 1,500 次试验取平均；各篇论文实际用的试验次数不同（10、20、50 次/任务都有），分数会有几个百分点的方差，对比时要核对评测次数和步数上限。
- 模型输入需要按各自训练时的预处理：分辨率、相机命名、第三人称图像是否旋转、是否包含状态、动作归一化统计量。

## 已知问题

- **基准已接近饱和**：2026 年头部方法在 LIBERO 四套件平均分已经到 97%–98%（例如 OpenVLA-OFT 97.1%、Next-WAM 98.4%），继续卷分数的区分度很低。社区出现了加扰动、换评测协议的变体（LIBERO-PRO、LIBERO-Plus 等），原版 LIBERO 的分数不能与这些变体的分数直接横比。
- **原始示范包含失败轨迹**：OpenVLA 团队在对应仿真环境中回放了 4 个套件各 500 条示范，发现分别有 68、46、72、121 条没有完成任务，过滤后保留 432、454、428、379 条，合计 **1,693 条**。所以常见数据版本（RLDS、LeRobot）是过滤后的 1,693 条，而不是原始 2,000 条。
- **第三人称图像上下颠倒**：OpenVLA 在训练和评测时都把第三人称图像旋转 180°，因为他们在自己的硬件上发现 LIBERO 返回的图像是倒的。不同仓库的旋转约定不一致，容易踩坑；换实现时要先核对画面方向。
- **分辨率与相机命名不统一**：官方示例渲染常用 128×128；RLDS 和 LeRobot 版本是 256×256；SmolVLA 等在训练时又 resize 到 512×512；相机字段在不同版本里叫 `agentview_image` / `image`、`robot0_eye_in_hand_image` / `wrist_image`。
- **动作空间是仿真专用的**：7 维 OSC 增量位姿 + 夹爪，和真机通常用的关节目标或末端位姿要单独映射；数据统计量（均值、方差、分位数）也必须和模型匹配。
- **仿真到真机有域差**：LIBERO 分数高不代表真机能做，接触、相机、光照、摩擦都不同。评测结论应配合真机或 SimplerEnv 等交叉验证。
- **长时程分数方差大**：LIBERO-Long 任务多、步数长，早期模型得分普遍低；小样本评测时长时程套件的方差最明显。
- **LeRobot 版本只包含 4 个套件**：40 个任务、1,693 集、273,465 帧、10 fps、256×256，没有 LIBERO-90。

## 怎么使用

### 1. 官方环境与数据

按官方 README 安装（官方示例使用较老的 Python 3.8 / torch 1.11；整合到新项目时通常只需 `pip install -e .` 并配好 MuJoCo 渲染）：

```bash
git clone https://github.com/Lifelong-Robot-Learning/LIBERO.git
cd LIBERO
pip install -e .
# 从 HuggingFace 下载四个套件的数据
python benchmark_scripts/download_libero_datasets.py --use-huggingface
# 只下载某个套件
python benchmark_scripts/download_libero_datasets.py --datasets libero_spatial --use-huggingface
```

可选套件名：`libero_spatial`、`libero_object`、`libero_goal`、`libero_100`。

> 说明：`--use-huggingface` 从 yifengzhu-hf/LIBERO-datasets 下载；默认脚本会从原始托管地址下载。

### 2. 读取任务、初始状态和仿真环境（官方示例）

```python
import os
from libero.libero import benchmark, get_libero_path
from libero.libero.envs import OffScreenRenderEnv

benchmark_dict = benchmark.get_benchmark_dict()
task_suite = benchmark_dict["libero_10"]()  # 也可选 libero_spatial / libero_object / libero_goal
task = task_suite.get_task(0)
print(task.name, task.language)
task_bddl_file = os.path.join(get_libero_path("bddl_files"), task.problem_folder, task.bddl_file)

env_args = {
    "bddl_file_name": task_bddl_file,
    "camera_heights": 128,
    "camera_widths": 128,
}
env = OffScreenRenderEnv(**env_args)
env.seed(0)
env.reset()

init_states = task_suite.get_task_init_states(0)  # 评测用固定初始状态
env.set_init_state(init_states[0])
for _ in range(10):
    obs, reward, done, info = env.step([0.0] * 7)
env.close()
```

### 3. RLDS 版本（OpenVLA / openpi 路线）

[openvla/modified_libero_rlds](https://huggingface.co/datasets/openvla/modified_libero_rlds) 是 VLA 社区事实上的标准版本：由 OpenVLA 整理，过滤了失败示范，四个套件合计 1,693 条，分辨率 256×256。OpenVLA 微调脚本和 openpi 的 LIBERO 配置默认都读取这个格式；评估时仍然调用上面的 LIBERO 仿真器（不是数据文件）。

### 4. LeRobot 版本

[physical-intelligence/libero](https://huggingface.co/datasets/physical-intelligence/libero) 把上述 RLDS 版转成了 LeRobot 格式，字段包含：

| 字段 | 形状 / 类型 | 说明 |
|---|---|---|
| `image` | 256×256×3 | 第三人称视角 |
| `wrist_image` | 256×256×3 | 腕部视角 |
| `state` | float32 × 8 | 关节 + 夹爪 |
| `actions` | float32 × 7 | OSC 增量位姿 + 夹爪 |
| 标量 | `timestamp`、`frame_index`、`episode_index`、`index`、`task_index` | LeRobot 标准字段 |

其中 `total_episodes=1693`、`total_tasks=40`、`total_frames=273465`、`fps=10`。用 LeRobot 的 SmolVLA 做快速实验时可以直接加载。

### 5. 工程注意事项

- 固定 `LIBERO` 仓库 commit 和 MuJoCo/robosuite 版本，不同版本的任务定义和渲染可能有差异。
- 无头服务器上跑仿真需要配置 EGL（`MUJOCO_EGL_DEVICE_ID`），否则 `OffScreenRenderEnv` 容易报渲染错误。
- 训练和评测要用同一套图像预处理、动作归一化和步数上限；实验记录里写明评测次数、随机种子、模型 commit。
- 只比较“LIBERO 平均分”时，注明是哪四个套件、每个任务多少次 rollout，否则分数没有可比性。

## 相关笔记

- 模型：[π0.5](../models/pi05.md)（`pi05_libero`）、[SmolVLA](../models/smolvla.md)、[GR00T N1.7](../models/groot-n17.md)（GR00T-N1.7-LIBERO）
- 论文：[OpenVLA](../papers/2024-openvla.md)（附录 E 记录了 LIBERO 实验设置和失败示范过滤）
- 专题：[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)
- 代码：[openpi](../code/openpi.md)、[LeRobot](../code/lerobot.md)
- 数据：[Open X-Embodiment](open-x-embodiment.md)、[RoboTwin 2.0](robotwin-2.md)（双臂评测基准对照）、[LIBERO-Plus](libero-plus.md)（鲁棒性扰动基准）

## 来源

- [LIBERO 论文（arXiv:2306.03310）](https://arxiv.org/abs/2306.03310)
- [LIBERO 代码仓库与 README](https://github.com/Lifelong-Robot-Learning/LIBERO)
- [LIBERO 项目主页](https://libero-project.github.io/)
- [官方 HuggingFace 数据集 yifengzhu-hf/LIBERO-datasets](https://huggingface.co/datasets/yifengzhu-hf/LIBERO-datasets)
- [openvla/modified_libero_rlds](https://huggingface.co/datasets/openvla/modified_libero_rlds)
- [physical-intelligence/libero（LeRobot 格式）](https://huggingface.co/datasets/physical-intelligence/libero)
- [OpenVLA 论文附录 E：LIBERO 实验设置](https://arxiv.org/abs/2406.09246)（过滤失败示范、500 次 rollout × 3 种子、图像旋转 180°）
