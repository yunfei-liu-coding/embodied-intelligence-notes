---
type: dataset
tags: [dataset, pretraining, cross-embodiment, oxe, rlds, vla]
created: 2026-12-25
updated: 2026-12-25
---

# Open X-Embodiment（OXE）

Open X-Embodiment 是 2023 年由 21 家机构合作发布的机器人数据集合，把 34 个实验室的 60 个已有机器人数据集统一成 RLDS 格式，包含 **100 万条以上真实机器人轨迹、22 种机器人本体、527 种技能（160,266 个任务）**。它是规模最大的开源真实机器人数据集合之一，也是 OpenVLA、Octo、RT-1-X / RT-2-X、π0 系列等 VLA 模型预训练数据的共同来源。

严格来说 OXE 不是“一个数据集”，而是一个**数据集合 + 统一格式规范**：每个子数据集保留原始机器人、相机、动作空间和语言标注，OXE 只负责把它们组织成同一种 RLDS episode 结构。

- 论文：[Open X-Embodiment: Robotic Learning Datasets and RT-X Models](https://arxiv.org/abs/2310.08864)，2023-10
- 项目主页：<https://robotics-transformer-x.github.io/>
- 代码与数据说明：<https://github.com/google-deepmind/open_x_embodiment>
- 数据浏览 notebook：<https://colab.research.google.com/github/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb>
- 数据集清单与元数据表格：见仓库 README 中的 dataset spreadsheet 链接

## 概况

- **规模**：100 万条以上真实机器人轨迹；由 60 个已有数据集汇总而成，来自 34 个机器人实验室、21 家合作机构。
- **本体**：22 种机器人，包括单臂（Franka、UR5、xArm、WidowX、Google Robot、Sawyer、Kinova 等）、双臂（ALOHA 等）、移动操作平台（Hello Stretch 等）；各家控制频率、相机数量和安装方式都不同。
- **任务与技能**：527 种技能、160,266 个任务描述，涵盖抓取、放置、开关门、推拉、叠衣服等。
- **采集方式**：人工遥操作示范为主，也有少量自主采集数据集；每个子数据集由原团队采集和标注。
- **数据格式**：RLDS（Reinforcement Learning Datasets），基于 TFDS 的 episode/step 结构，存放在 Google Cloud Storage 上。
- **许可证**：仓库代码 Apache-2.0，仓库内其他材料 CC BY 4.0；**各子数据集保留各自的原始许可证和引用要求**，清单表格中逐条列明。商用或再分发前需要按子数据集逐个核对。
- **官方模型**：论文同时发布 RT-1-X（35M）和 RT-2-X（55B），用于验证在 OXE 上联合训练能带来跨本体迁移；仓库提供 RT-1-X 的 TensorFlow / JAX checkpoint 下载，RT-2-X 没有开放权重（项目主页只有 API 申请入口）。

## OXE 与常见下游子集

不同模型不会直接拿全部 OXE 训练，而是按自己的约束筛选子集：

| 用法 | 规模 | 筛选条件 / 说明 |
|---|---|---|
| RT-1-X / RT-2-X（论文） | OXE 全集 | 按本体和技能混合采样，先用 7 维统一动作空间对齐 |
| Octo | 约 80 万条轨迹 | 从 OXE 中筛选单臂、有语言标注、动作可对齐的数据集 |
| OpenVLA | 约 97 万条轨迹，27 个数据集 | 只要单臂、7 维末端执行器动作、有第三人称相机和语言指令的数据集；统一到 256×256，按附录表 3 的权重混合 |
| π0 / π0.5 | OXE 的子集 + 各家自采数据 | 配合自有数据做预训练，动作空间按各自流程重新映射 |

对工程师的实际含义：**“在 OXE 上预训练”不是直接读 100 万条数据就行**，要做四件事：挑子数据集、把动作空间映射成统一 7 维表示、做归一化和混合权重、处理缺失语言或只有腕部相机的样本。OpenVLA 的 27 个数据集和混合权重是公开配方里记录最完整的一份，见 [OpenVLA 论文笔记](../papers/2024-openvla.md)。

## 数据格式（RLDS）

每个子数据集是一个 RLDS builder，一个 episode 由若干 step 组成：

```text
episode
├── steps
│   ├── observation
│   │   ├── image                         # 主视角 RGB（uint8，分辨率随数据集不同）
│   │   ├── state                         # 本体状态，维度随机器人不同
│   │   ├── natural_language_instruction  # 部分数据集提供（字符串）
│   │   └── natural_language_embedding    # 部分数据集提供（如 512 维向量）
│   ├── action
│   │   ├── world_vector                  # 末端平移增量（3 维）
│   │   ├── rotation_delta                # 末端旋转增量（3 维）
│   │   ├── gripper_closedness_action     # 夹爪开合（1 维）
│   │   └── terminate_episode             # 是否结束（部分数据集有）
│   ├── reward                            # 多数为 0/1 或稀疏
│   ├── is_first / is_last / is_terminal
│   └── discount
```

几点说明：

- **动作字段不完全统一**：上面是 OXE 里最常见的动作键，有的子数据集还会出现 `base_displacement_vector`、`base_displacement_vertical_rotation`、`force_torque` 等移动底盘或力控字段，有的只有部分键；下游训练通常只取 `world_vector`、`rotation_delta`、`gripper_closedness_action` 拼成 7 维，并剔除非 7 维或双臂数据。
- **动作语义不统一**：论文与仓库说明指出，7 个维度里的每个变量在不同数据集中可能表示绝对值、增量或速度；跨数据集混训前必须确认每个子数据集的语义（很多流程按数据集分别归一化后拼接）。
- **图像分辨率不统一**：各子数据集原始分辨率不同，常见做法是训练时统一 resize（如 OpenVLA 256×256、SmolVLA 512×512）。
- **语言标注不统一**：有的数据集是人工任务描述，有的只有简单名词，有的缺失；下游通常会筛选或重写指令。
- **元数据**：episode 级还带有 `metadata`（如相机参数、场景、操作者信息等，视数据集而定）。

## 怎么使用

### 1. 下载

官方 README 给出的方式是从 GCS 复制单个子数据集的 TFDS 目录到本地：

```bash
gsutil -m cp -r gs://gdm-robotics-open-x-embodiment/<dataset_name> ~/tensorflow_datasets/
```

也可以直接通过 `tfds.load("<dataset_name>")` 读取（需要安装 `tensorflow_datasets`、`tensorflow` 和 `rlds` 相关依赖；部分较新数据集在 TFDS 社区目录 `gs://gresearch/robotics` 下）。

### 2. 本地读取（RLDS / TFDS）

```python
import tensorflow_datasets as tfds

builder = tfds.builder_from_directory("~/tensorflow_datasets/<dataset_name>/<version>")
ds = builder.as_dataset(split="train")
episode = next(iter(ds))
steps = list(episode["steps"])

step = steps[0]
print(step["observation"]["image"].shape)
print(step["observation"].keys())
print(step["action"].keys())
print(step["observation"].get("natural_language_instruction"))
```

### 3. 浏览数据

官方 Colab 提供了逐数据集可视化 episode 和构造训练 batch 的示例；数据集清单、原始论文、许可证和引用方式都在仓库 README 链接的 spreadsheet 里，使用前先查表。

### 4. 走下游 VLA 训练

- **OpenVLA 配方**：取 27 个筛选后的数据集，转成统一的 7 维连续动作和 256×256 图像，按论文附录权重混合；训练目标是把动作离散成 256 格 token。流程与代码入口见 [2024-openvla.md](../papers/2024-openvla.md)。
- **π0 / π0.5 / SmolVLA**：需要把 OXE 子集和自有数据一起转成各自框架的训练格式（例如 LeRobot 数据集或 openpi 的 RLDS 衍生格式），动作归一化、相机命名和语言处理按框架要求适配。
- **快速复现 / 学习**：先用一个小子数据集（如 BridgeData V2 或 Fractal）跑通加载和可视化，再考虑全量筛选。

## 已知问题

- **异构性极强**：22 种本体、不同相机、不同控制频率、不同动作语义，直接混在一起训练效果很差，筛选规则和混合权重几乎决定了预训练质量。
- **动作空间不统一**：绝对值 / 增量 / 速度混用；双臂、移动底盘、力控维度需要额外处理；很多下游方法直接丢弃非 7 维数据。
- **语言标注质量参差**：部分数据集指令缺失或过于简单，需要筛选、补写或统一改写。
- **原始示范未过滤失败**：和 [LIBERO](libero.md) 一样，遥操作数据里包含失败或低质量轨迹，OXE 并没有统一做成功过滤，下游通常按子数据集处理或自行清洗。
- **许可证按子数据集区分**：OXE 封装本身是 Apache-2.0 / CC BY 4.0，但每个来源数据集有自己的许可和引用要求；拿 OXE 做商用或二次分发前需要逐个子数据集确认。
- **没有标准评测集**：OXE 只是训练数据集合，不能直接报“OXE 分数”；评测要在各子数据集、真机或 LIBERO / SimplerEnv 等独立基准上做，跨论文结果不可直接横比。
- **加载链路重**：依赖 TFDS/RLDS/TensorFlow 生态，下载体积大、步骤多；很多复现会用社区转换好的 RLDS/LeRobot 子集，注意版本和预处理是否与论文一致。
- **数据快照可能演进**：TFDS builder 版本和 GCS 目录会更新，复现实验时要记录子集名称、版本和下载时间。

## 相关笔记

- 数据集：[LIBERO](libero.md)
- 论文：[OpenVLA](../papers/2024-openvla.md)
- 模型：[π0.5](../models/pi05.md)、[SmolVLA](../models/smolvla.md)、[GR00T N1.7](../models/groot-n17.md)
- 专题：[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)
- 代码：[openpi](../code/openpi.md)、[LeRobot](../code/lerobot.md)

## 来源

- [Open X-Embodiment 论文（arXiv:2310.08864）](https://arxiv.org/abs/2310.08864)
- [Open X-Embodiment 项目主页](https://robotics-transformer-x.github.io/)
- [google-deepmind/open_x_embodiment 仓库](https://github.com/google-deepmind/open_x_embodiment)
- [官方数据浏览 Colab](https://colab.research.google.com/github/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb)
- [OpenVLA 论文附录：27 个数据集与混合权重](https://arxiv.org/abs/2406.09246)
