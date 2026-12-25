---
type: dataset
tags: [benchmark, robustness, libero, vla-eval, perturbation]
created: 2026-12-25
updated: 2026-12-25
---

# LIBERO-Plus

LIBERO-Plus 是复旦大学、同济大学、上海创智学院、新加坡国立大学合作的工作，v1 在 2025-10-15 放到 arXiv（2510.13626，v3 2025-12-26），标题 *LIBERO-Plus: In-depth Robustness Analysis of Vision-Language-Action Models*。第一作者 Senyu Fei、Siyin Wang，通讯作者 Jingjing Gong、邱锡鹏（Xipeng Qiu）。

它先对现有 VLA 做了一次系统的**脆弱性分析**：在 LIBERO 基础上沿七个维度加可控扰动，看模型到底在哪些变化下崩。然后在分析结果上构建了一个新基准 LIBERO-Plus，包含 10,030 个任务和五个难度等级，用来给 VLA 的鲁棒性和泛化排名。

代码、数据、模型权重公开，安装方式几乎是无缝替换原版 [LIBERO](libero.md)。本笔记依据论文 v3、项目页和仓库 README（commit `4976dc3`）写成，我没有实际跑过评测。

## 概况

- **规模**：7 个扰动维度，10,030 个任务；另有超过 20,000 条在系统地变化的条件下采集的成功轨迹作为训练数据。
- **评测对象**：OpenVLA 及其变体（OFT、去腕部相机的 OFT_w、mix-SFT 的 OFT_m）、π0、π0-FAST、NORA、WorldVLA、UniVLA、RIPT-VLA 等（榜单持续更新）。
- **机器人本体**：沿用 LIBERO，单臂 Franka Emika Panda + 平行夹爪，基于 robosuite + MuJoCo。
- **资源**：[HuggingFace 数据集](https://huggingface.co/datasets/Sylvest/LIBERO-plus/tree/main) 包含新增物体、纹理和 `assets.zip`；另有 RLDS 和 LeRobot 两种格式的训练数据。
- **实现方式**：直接替换原版 LIBERO 仓库，评测接口不变。

## 七个扰动维度

| 维度 | 扰动内容 |
|---|---|
| Objects Layout | 增加杂物干扰物、移动目标物体位置 |
| Camera Viewpoints | 改变相机位置、朝向、视场角 |
| Robot Initial States | 改变机械臂初始位姿 |
| Language Instructions | 用 LLM 改写指令（同义替换、句式变化） |
| Light Conditions | 光照强度、方向、颜色、阴影变化 |
| Background Textures | 场景和桌面外观变化 |
| Sensor Noise | 光度失真、图像退化（噪声、压缩等） |

每个扰动不是简单随机加噪，论文做了任务筛选和类别平衡，最终把任务按模型准确率分布分成 Level-1 到 Level-5 五个难度等级，映射关系在 `libero/libero/benchmark/task_classification.json`。

## 论文的关键发现

### 1. 对相机视角和机器人初始状态极度敏感

单个维度的扰动里，相机视角和机器人初始位姿导致的掉分最大：模型在原版 LIBERO 上能到 95%，加入适中扰动后掉到 30% 以下。作者认为这说明模型没有真正的三维空间理解，依赖固定的视觉视角和初始姿态。

### 2. 模型基本无视语言指令

语言改写是七个维度里平均掉分最小的，但这并不是好消息：

- **空白指令测试**：把指令内容去掉，部分模型表现几乎不变，退化成"视觉-动作"（VA）模型。
- **目标替换测试**：把指令里的目标物体换成另一个，模型仍执行原来的任务，在修改后的任务上成功率接近零。
- 作者结论：VLA 没有强跨物体指令跟随能力，更多依赖固定的视觉-动作映射，而不是充分用语言做决策。

### 3. 对背景和光照看起来稳，靠的是腕部相机

背景纹理和光照扰动下的表现比预期好。作者分析是光照变化主要影响第三人称视角和全局外观，而腕部相机视角近、几何线索稳定；模型对背景不敏感也不是因为学到了鲁棒语义，而是前沿传感器提供了关键信息。没有腕部图像的 OpenVLA-OFT_w 在榜单里总分只有 55.8（正常 69.6），相机项掉到 10.4。

### 4. 物体注意力：能忽略干扰，但记位置

模型能忽略无关干扰物，但目标物体被挪动后泛化差，说明更依赖记住的位置线索，而不是学不变的对象语义。

### 5. 组合扰动有负交互（组合泛化差距）

定义组合差距（Compositionality Gap）：

```text
Δ_ij = P(D_i=1, D_j=1 | Y=1) − P(D_i=1 | Y=1) · P(D_j=1 | Y=1)
```

其中 `D_i`、`D_j` 是扰动指示变量，`Y` 是成功指示。成对扰动的热力图一致显示 `Δ_ij < 0`：两个扰动同时出现时退化是乘性的，不是加性的。作者说这说明模型的表示是纠缠的，无法处理现实环境中的多维扰动。

## 评测协议

- 任务编号、扰动类别、难度等级对照表：`libero/libero/benchmark/task_classification.json`。
- 评测流程和原版 LIBERO 基本一样，唯一必须改的是每个任务的试验次数：`num_trials_per_task` 从 50 改成 **1**（因为任务集是原版任务的系统扰动展开，不是固定 50 个初始状态）。
- 报表按七个维度分别给成功率，再给总分 Total。
- 榜单维护在仓库 README 和项目页，论文的实验覆盖约十个代表性模型。

### LIBERO-Plus 榜单（README，2026-12 抓取）

| 模型 | Camera | Robot | Language | Light | Background | Noise | Layout | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| OpenVLA | 0.8 | 3.5 | 23.0 | 8.1 | 34.8 | 15.2 | 28.5 | 15.6 |
| OpenVLA-OFT | 56.4 | 31.9 | 79.5 | 88.7 | 93.3 | 75.8 | 74.2 | 69.6 |
| OpenVLA-OFT_w（无腕部相机） | 10.4 | 38.7 | 70.5 | 76.8 | 93.6 | 49.9 | 69.9 | 55.8 |
| NORA | 2.2 | 37.0 | 65.1 | 45.7 | 58.6 | 12.8 | 62.1 | 39.0 |
| WorldVLA | 0.1 | 27.9 | 41.6 | 43.7 | 17.1 | 10.9 | 38.0 | 25.0 |
| UniVLA | 1.8 | 46.2 | 69.6 | 69.0 | 81.0 | 21.2 | 31.9 | 43.9 |
| π0 | 13.8 | 6.0 | 58.8 | 85.0 | 81.4 | 79.0 | 68.9 | 53.6 |
| π0-FAST | 65.1 | 21.6 | 61.0 | 73.2 | 73.2 | 74.4 | 68.8 | 61.6 |
| RIPT-VLA | 55.2 | 31.2 | 77.6 | 88.4 | 91.6 | 73.5 | 74.2 | 68.4 |
| OpenVLA-OFT_m（mix-SFT） | 55.6 | 21.7 | 81.0 | 92.7 | 91.0 | 78.6 | 68.7 | 67.9 |
| **OpenVLA-OFT+（LIBERO-Plus mix-SFT，作者基线）** | **92.8** | **30.3** | **85.8** | **94.9** | **93.9** | **89.3** | **77.6** | **79.6** |

几点观察：

- 原版 LIBERO 上分数很高的模型，到这里总分普遍只有 50 到 70。
- Robot（机器人初始状态）是最难的一类，最好的模型也只有 30% 左右；作者认为这是空间理解和运动学泛化的硬伤，换训练数据也补不回来。
- OpenVLA-OFT+ 用 LIBERO-Plus 的 mix 数据 SFT 后，相机维度从 56.4 提到 92.8（比第二名 RIPT-VLA 高 37.2 个百分点），噪声 89.3、布局 77.6 也明显改善，说明**训练数据多样化确实能买到鲁棒性**；但 Robot 维度只到 30.3，仍是瓶颈。
- 后面的工作开始把它当标准鲁棒性基准：仓库列表里记录了 AVA-VLA（平均 74.7）、MergeVLA（72.2）、SRPO（82.1）等。

## 怎么使用

1. 先卸载或移除原来的 LIBERO 环境，避免包名冲突。
2. 克隆并安装：

```bash
git clone https://github.com/sylvestf/LIBERO-plus.git
cd LIBERO-plus
pip install -e .
```

3. 安装额外依赖：`libexpat1`、`libfontconfig1-dev`、`libpython3-stdlib`、`libmagickwand-dev`，以及 `pip install -r extra_requirements.txt`。
4. 从 HuggingFace 下载 `assets.zip` 解压到 `LIBERO-plus/libero/libero/` 下，得到 `new_objects`、`textures`、`scenes` 等目录。
5. 检查 `~/.libero/config.yaml` 里的仓库路径是否指向新仓库（路径在 `libero/libero/__init__.py` 的 `libero_config_path`）。如果原版 LIBERO 已经初始化过配置，需要改路径。
6. 评测脚本按原版 LIBERO 的流程改 `num_trials_per_task=1`，并用 `task_classification.json` 按扰动类别、难度等级汇总结果。

训练数据：仓库提供 RLDS 格式（论文用的）、LeRobot 格式、按套件分开的数据；此外放了在 mix 数据上 SFT 的 OpenVLA-OFT 权重（`Sylvest/openvla-7b-oft-finetuned-libero-plus-mixdata`）作为参考基线。

## 已知问题

- **评测任务多、成本高**：10,030 个任务，每个任务 1 次试验，总 rollout 数相当于原版 LIBERO 的几十倍；用 π0 这类 3B 模型全量跑很费时。
- **扰动设计偏视觉和指令**：七个维度集中在输入观测和语言，不涉及物理参数（摩擦、质量）、任务结构变化、新本体、新技能；能测"同任务在扰动下稳不稳"，测不了"能否做新任务"。
- **和原版 LIBERO 的分数不可直接换算**：任务集、初始状态、试验次数都不同，LIBERO-Plus 的 Total 只能和同一榜单比。
- **难度等级来自四个代表性模型的分数分布**，换模型族（例如 WAM）可能分布不同，等级划分有模型偏差。
- **SFT 基线可能存在训练评测同源**：OpenVLA-OFT+ 用的 LIBERO-Plus mix 数据包含这些扰动场景，属于"专门为鲁棒性训练"的上界参考，不代表通用模型水平。
- **Robot 初始状态扰动在仿真里自由度有限**，真实机器人有标定误差、关节零位漂移、负载变化，这些不在扰动范围内。
- **许可证**：README 和仓库根目录没有 LICENSE 文件，使用前需自行确认代码和资产的使用条款（原版 LIBERO 是 MIT / CC BY 4.0，新增资源条款以 HuggingFace 页面为准）。

## 对我的启发

- **高 LIBERO 分数不等于可用**。原版 LIBERO 的 95% 到 98% 现在更像"拟合了 40 个固定场景"，加一点相机和初始姿态扰动就崩。做模型选型或写简历/汇报时，应同时看鲁棒性分数。
- **"忽略语言"的证据比想象的直接**。空白指令和目标替换两个测试是很好的诊断工具，评估任何 VLA 的语言能力时都值得加上，不需要新数据集，只要改指令文本。
- **腕部相机对鲁棒性的作用被低估**。去掉腕部相机的 OFT_w 总分 55.8 vs 69.6，尤其相机项 10.4 vs 56.4；这说明某些"视觉鲁棒性"实际来自近距视角。
- **数据多样性是最直接的鲁棒性来源**。在同样模型和少量数据下，混入 LIBERO-Plus 风格的扰动数据把总分从 69.6 提到 79.6；对自建数据的启发是：采集时故意换相机位姿、初始姿态、背景和光照，比堆同一场景的示范更值钱。
- **和原版 LIBERO 的分工**：原版看基本能力和任务分布吻合度，LIBERO-Plus 看扰动下的可靠性，RoboTwin 2.0 看双臂和 sim-to-real。三者一起看比单看一个分数全面。

## 相关笔记

- 数据集/基准：[LIBERO](libero.md)、[RoboTwin 2.0](robotwin-2.md)、[RoboCasa](robocasa.md)、[Open X-Embodiment](open-x-embodiment.md)
- 模型：[OpenVLA](../code/openvla.md)、[OpenVLA-OFT](../code/openvla-oft.md)、[π0](../models/pi0.md)、[π0.5](../models/pi05.md)
- 代码：[robosuite](../code/robosuite.md)、[vla-evaluation-harness](../code/vla-evaluation-harness.md)、[SimplerEnv](../code/simpler-env.md)
- 专题：[VLA 概述](../topics/vla.md)、[VLA 的动作输出方式](../topics/action-output.md)

## 来源

- 论文：[LIBERO-Plus: In-depth Robustness Analysis of Vision-Language-Action Models](https://arxiv.org/abs/2510.13626)，v1 2025-10-15，v3 2025-12-26；[HTML v3](https://arxiv.org/html/2510.13626v3)
- 项目页：[sylvestf.github.io/LIBERO-plus](https://sylvestf.github.io/LIBERO-plus/)
- 代码：[sylvestf/LIBERO-plus](https://github.com/sylvestf/LIBERO-plus)，commit `4976dc3`
- 数据与权重：[Sylvest/LIBERO-plus](https://huggingface.co/datasets/Sylvest/LIBERO-plus/tree/main)、[Sylvest/openvla-7b-oft-finetuned-libero-plus-mixdata](https://huggingface.co/Sylvest/openvla-7b-oft-finetuned-libero-plus-mixdata)
- 原版基准：[LIBERO](libero.md)，arXiv:2306.03310
