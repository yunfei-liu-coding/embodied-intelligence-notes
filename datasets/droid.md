---
type: dataset
tags: [dataset, manipulation, real-world, diversity, franka, in-the-wild]
created: 2026-12-25
updated: 2026-12-25
---

# DROID

DROID（Distributed Robot Interaction Dataset）是斯坦福、UC Berkeley、丰田研究院等 13 家机构合作采集的大规模真实机器人操作数据集，v1 在 2024-03-19 放到 arXiv（2403.12945，v2 2025-04-22），发表在 RSS 2024。共同一作是 Alexander Khazatsky、Karl Pertsch、Suraj Nair。

它要解决的问题是：之前的机器人数据大多在一个实验室、一张桌子上采，场景和任务多样性有限。DROID 用**统一硬件 + 分布式采集**的方式，在北美、亚洲、欧洲的实验室、办公室、住宅里，用一年时间采了 7.6 万条示范、350 小时交互数据、564 个场景、86 个任务。

- 主页：[droid-dataset.github.io](https://droid-dataset.github.io/)
- 论文：[DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset](https://arxiv.org/abs/2403.12945)
- 硬件和采集代码：[droid-dataset/droid](https://github.com/droid-dataset/droid)
- 策略学习代码：[droid-dataset/droid_policy_learning](https://github.com/droid-dataset/droid_policy_learning)
- 数据：TensorFlow Datasets 的 `droid`（`gs://gresearch/robotics`）

本笔记依据论文 v2、主页和仓库 README 写成，我没有使用过数据集训练。

## 规模

| 项目 | 数字 |
|---|---:|
| 示范轨迹 | 7.6 万条 |
| 交互时长 | 350 小时 |
| 场景数 | 564 个（52 栋建筑） |
| 任务/动词数 | 86 个动词 |
| 采集者 | 50 人 |
| 采集机构 | 13 家（论文 affiliation 列了 16 个单位） |
| 机器人平台 | 18 套 |
| 采集周期 | 12 个月 |
| 第三人称相机视角数 | 1417 个（每个 episode 带标定参数） |

和其他数据集的对比（论文表 1）：比 OXE 的 140 万条小很多，但**场景数 564 比 OXE 的 311 多**，且相机标定齐全，本体统一。它的差异点在"场景和视角的多样性"而不是"轨迹数量"。

## 采集平台和协议

### 统一硬件

为了把分布在不同地点的采集结果对齐，所有 18 套平台用同一套硬件：

- **机械臂**：Franka Emika Panda 7 自由度，配 Robotiq 2F-85 平行夹爪。
- **相机**：3 路同步立体相机——2 个 Zed 2 第三人称相机（架在可调三脚架上，跟着场景布局调位置）、1 个腕部 Zed-Mini。
- **遥操作**：Meta Quest 2 手柄控制 6D 末端位姿和连续夹爪开合。
- **控制**：Polymetis 控制器；动作同时记录关节空间和末端空间两种表示，控制频率 **15 Hz**。
- **移动性**：整套设备装在一张带轮子的可升降桌子上，一台 NUC 跑 Polymetis 服务，一台 Alienware 笔记本跑采集 GUI，单一电源供电，方便在房间、楼层、建筑之间搬。

### 采集流程

- 采集者先把机器人搬到新场景，选择有多个可操作物体和适度杂物的位置。
- 调好两个第三人称视角，用棋盘格和 OpenCV 做外参标定；GUI 里输入当前场景的所有潜在任务，每个新 episode 随机抽一个任务，避免偏向容易任务。
- 采集过程中 GUI 会随机要求"场景扰动"：推一下移动底座、移动并重新标定相机、改变房间灯光、增加或移除物体。
- 论文说采集时大约每 20 分钟换一次场景；场景类型分布见图 2（150 多类场景，最大类是整理、取放、开合、清理、烹饪、倒、摆放、擦拭、扫、舀、切、打蛋等）。
- 后处理：用众包平台 tasq.ai 给每条 episode 标语言指令，最多 3 条独立标注。2024-12 更新了一版语言标注，95% 的成功 episode（约 7.5 万条）有 3 条自然语言指令。
- 2025-04 更新相机标定：给出约 3.6 万个场景的相机到基座标定、所有场景的相机间标定，以及 2.4 万个同时带两种基座标定的子集，放在 HuggingFace `KarlP/droid`。

### episode 包含什么

- 3 路 RGB（2 外置 + 1 腕部），以及深度信息。
- 机器人状态、动作（关节空间和末端空间都有）。
- 相机内参、外参（含更新后的自动标定版本）。
- 语言指令（通常 3 条）。
- 采集者 ID 和场景元数据。

## 数据特征

论文用 5 个维度衡量多样性：

- **任务多样性**：86 个动词，长尾分布；只有 BridgeData V2 有相近的长尾，但场景更少。
- **物体多样性**：日常物体类别分布广，道具、食品、厨具、衣物、工具都有。
- **场景多样性**：564 个场景、52 栋建筑、16 类场景，比之前的数据集高一个数量级。
- **视角多样性**：1417 个第三人称相机视角，并且带内参和外参。
- **交互位置多样性**：夹爪首次闭合的 3D 位置分布覆盖了机器人工作空间的大片区域（机器人换场景时位置变化，不是固定桌面）。

这些多样性来自采集协议：允许多个采集者在不同建筑里自由选场景、频繁换场景、每 20 分钟换一次、随机抽任务、随机做场景扰动。

## 论文实验和结论

作者用一套统一的扩散策略（[Diffusion Policy](../papers/2023-diffusion-policy.md)）做行为克隆，比较三种训练方式：

- **No Co-training**：只用目标任务示范。
- **DROID Co-training**：50/50 混合目标任务示范和 DROID 的随机子集。
- **Open-X Co-training**：50/50 混合目标任务示范和 Open X-Embodiment 的随机子集。

6 个任务、4 个地点（实验室、办公室、真实住宅），每个任务 50 条示范，评测分布内（ID）和分布外（OOD：加干扰物、移动相机等）：

| 结论 | 数字 |
|---|---|
| DROID 相对次优方法 | 分布内绝对成功率高 22 个百分点，分布外高 17 个百分点 |
| 整体平均 | 论文摘要/正文说平均提升约 20% |
| 场景多样性消融 | 用 DROID 的 7.3k 条多样场景样本，OOD 表现好于同样 7.3k 但只来自 20 个场景的子集 |
| 定性观察 | 混合 DROID 训练的策略动作更平滑、更精确，对干扰物和新物体更稳 |

场景多样性消融说明 DROID 的提升不只是"多了几千条数据"，场景本身的多样性是主要因素。

## 后续使用和更新

- **被主流模型采用**：openpi 提供 `pi0_droid` 权重（在 DROID 上微调），见 [openpi 笔记](../code/openpi.md)；[π0 论文](../models/pi0.md) 和 [π0.5](../models/pi05.md) 把 DROID 作为开源数据之一混进预训练；[FAST](../papers/2025-fast.md) 和 π0-FAST 在 DROID 上训练了通用策略，能在三个大学校园新环境零样本做桌面操作；RDT 等模型也在 DROID 上做过微调。
- **数据格式**：原始数据是 RLDS / TFDS；[Open X-Embodiment](open-x-embodiment.md) 收录了其中的 `droid_100` 子集（100 条 episode），用于和其他数据统一混合。也有社区转成 LeRobot 格式的版本。
- **更新**：
  - 2024-12：新语言标注（3 条/95% 成功 episode）。
  - 2025-04：36k episode 改进相机标定（arXiv v2）。
- **已知标注噪声**：语言指令来自众包，存在不准确和歧义；3 条标注也有覆盖不到的位置。

## 已知问题

- **场景多样，动作分布偏单一**：所有数据都是 Franka + Robotiq + Quest 2 遥操作，动作风格、夹爪、控制频率（15 Hz）统一。跨本体泛化需要其他本体数据补充。
- **每个任务轨迹少**：86 个动词平均每个约 900 条，但长尾任务可能只有几条；稀有动词的样本很少。
- **15 Hz 的控制频率偏低**：对动态任务或高频灵巧手偏慢；很多模型会做上采样或动作块。
- **相机标定仍可能误差**：论文自己说初始棋盘格标定有误差，需要自动后处理标定；不同 episode 之间的标定质量不一。
- **语言标注依赖众包**：不是所有 episode 都有语言，指令质量和一致性不如人工精心写。
- **数据许可**：论文明确数据集采用 CC-BY 4.0；代码仓库没有统一 LICENSE 文件，使用代码前需查看仓库说明。
- **下载体积大**：350 小时三路 RGB + 深度，完整数据是 TB 级；用 RLDS 流式读取或只下子集比较现实。

## 怎么用

### 读取数据

最简单的入口是 TensorFlow Datasets：

```python
import tensorflow_datasets as tfds

ds = tfds.load("droid", data_dir="gs://gresearch/robotics", split="train")

for episode in ds.take(5):
    for step in episode["steps"]:
        image = step["observation"]["exterior_image_1_left"]
        wrist_image = step["observation"]["wrist_image_left"]
        action = step["action"]
        instruction = step["language_instruction"]
```

### 复现机器人平台

- 硬件、软件安装、相机标定、数据采集工作流全部在 [droid-dataset.github.io/droid](https://droid-dataset.github.io/droid) 的文档里，18 套平台的搭建都按这份指南执行。
- 仓库 [droid-dataset/droid](https://github.com/droid-dataset/droid) 包含采集代码和配置，读码时 commit `33ae6a6`。

### 训练策略

- [droid-dataset/droid_policy_learning](https://github.com/droid-dataset/droid_policy_learning) 提供把 DROID 转 RLDS、混合目标域数据、训练 Diffusion Policy 的脚本。
- 想省事可以直接用 openpi 的 `pi0_droid` 权重微调或推理，见 [openpi 笔记](../code/openpi.md)。
- 下游评估协议：6 个任务 × 4 个地点，每个任务 50 条示范，ID 和 OOD 两个设置；完整细节在论文附录 E。

## 相关笔记

- 数据集：[Open X-Embodiment](open-x-embodiment.md)（包含 DROID 的 `droid_100` 子集）、[LIBERO](libero.md)、[RoboTwin 2.0](robotwin-2.md)
- 论文：[Diffusion Policy](../papers/2023-diffusion-policy.md)、[FAST](../papers/2025-fast.md)
- 模型：[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[π0.7](../models/pi07.md)
- 代码：[openpi](../code/openpi.md)、[OpenVLA-OFT](../code/openvla-oft.md)
- 公司：[Physical Intelligence](../companies/physical-intelligence.md)

## 来源

- 论文：[DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset](https://arxiv.org/abs/2403.12945)，v1 2024-03-19，v2 2025-04-22；[HTML v2](https://arxiv.org/html/2403.12945v2)
- 项目页：[droid-dataset.github.io](https://droid-dataset.github.io/)
- 硬件与采集代码：[droid-dataset/droid](https://github.com/droid-dataset/droid)，commit `33ae6a6`
- 策略学习代码：[droid-dataset/droid_policy_learning](https://github.com/droid-dataset/droid_policy_learning)
- 语言标注与相机标定更新：[KarlP/droid](https://huggingface.co/KarlP/droid)
