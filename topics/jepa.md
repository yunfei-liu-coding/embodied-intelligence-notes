---
type: topic
tags: [world-model, self-supervised, overview, representation-learning]
created: 2026-12-25
updated: 2026-12-25
---

# JEPA（联合嵌入预测架构）概述

联合嵌入预测架构（Joint-Embedding Predictive Architecture，JEPA）是一种自监督学习方法和世界模型的构建方式，由 Yann LeCun 在 2022 年提出。核心做法是：把观测编码成特征表示，在表示空间里预测“下一个状态的特征”，而不是生成下一帧画面。

本笔记是方向概述，依据论文摘要、项目主页和媒体报道写成。

## 定义

JEPA 由三部分组成：

- **编码器**：把观测 `o` 映射成一个低维的特征表示 `z`。
- **预测器**：根据当前的特征 `z` 和动作 `a`，预测下一个观测的特征。
- **目标编码器**：提供下一帧的特征，作为预测的目标。

训练的目标是让预测的特征和目标特征接近。

| 做法 | 预测的内容 | 问题 |
|---|---|---|
| 生成式模型 | 下一帧的每个像素 | 要花大量算力还原难以预测的细节，例如树叶的晃动、光影的变化 |
| JEPA | 下一帧的特征表示 | 可能出现表征坍缩，训练不够稳定 |

JEPA 的出发点是：智能体需要知道的是“接下来会发生什么重要的事”，而不是每个像素的样子。例如，看一场足球比赛时，重要的是球的位置和运动方向，不是观众衣服的纹理。

**表征坍缩**是指模型把所有输入都映射成相同的表示，这样预测误差恒为零，但表示失去了区分能力。这是 JEPA 训练中最核心的难题。

## 发展脉络

### 提出和早期验证（2022–2025）

- **2022**：LeCun 在论文 *A Path Towards Autonomous Machine Intelligence* 中提出 JEPA，把它作为认知架构中世界模型的核心。同年 Meta 发表了 JEPA 的技术论文。
- **I-JEPA**（2023，Meta）：在图像上验证，从原始像素训练。
- **V-JEPA**（2024，Meta）：把方法扩展到视频。
- **V-JEPA 2**（2025-06，Meta）：12 亿参数，用超过 100 万小时的视频预训练，再用机器人交互数据训练。官方演示了在陌生环境中零样本控制机器人抓取和放置，方法是在表示空间搜索动作序列。
- **VL-JEPA**：加入语言条件，论文发表在 ICLR 2026。
- **LeJEPA**：用一个让特征分布接近高斯分布的正则项来防止坍缩，实现了从原始像素端到端的训练。

### 用于机器人规划（2025–2026）

- **DINO-WM**：用冻结的 DINOv2 特征作为表示，在特征空间规划。因为特征是预先训练好的，不会坍缩。
- **LeWorldModel（LeWM）**：第一个只用两项损失（预测损失和高斯正则项）就能稳定地端到端训练的 JEPA。约 1500 万参数，单张显卡几小时可以训完。
- **INTACT**（2026-07-28）：让模型根据当前观测和目标直接输出动作，不再在运行时搜索。

### 针对具体问题的改进（2026 年下半年）

- **SCALE**（arXiv:2608.16287）：发现潜在空间里的距离不一定反映任务上的远近，加入让特征距离与任务状态距离对应的约束。
- **TEMPO**（arXiv:2610.04988，2026-10-04）：学习一个“时间距离”，表示两个状态之间相隔多少步，用它替代“看起来像不像”来评价候选动作。
- **JEPA4R**（arXiv:2611.19771，2026-11-15）：用单个深度相机的点云代替图像作为输入。
- **SADL**（2026-11-16）：把坍缩解释为特征“供给”和“需求”的失衡，在供给不足时直接约束编码器。
- **INTACT-zero**（2026-12-24）：约 1800 万参数，每项任务只用 500 到 1000 条仿真轨迹训练，不用真机数据，直接部署到真实机器人。

### 一场争议（2026-12）

2026-12-13，浙江大学博士生孙俊涵在社交平台上称“已经彻底解决了 JEPA”。LeCun 回复表示关注，等待结果。截至 12 月中旬，没有公开与这一说法对应的论文或代码。媒体的分析是：INTACT 和 SADL 分别解决了动作生成和坍缩两个具体问题，不等于整条路线被解决。

## 主要设计选择

### 防止坍缩的方法

| 方法 | 做法 | 代表 |
|---|---|---|
| 使用预训练特征 | 特征固定不变，不会坍缩 | DINO-WM |
| 结构上的不对称 | 编码器和目标编码器更新方式不同，例如其中一个用滑动平均 | V-JEPA |
| 正则项 | 约束特征的分布，例如接近高斯分布 | LeJEPA、LeWM |
| 约束编码器 | 检测编码器内部特征的退化并直接抑制 | SADL |

### 规划方法

| 方法 | 做法 | 特点 |
|---|---|---|
| 搜索 | 用交叉熵方法（CEM）等算法生成大量候选动作，在模型里预测结果，选最接近目标的 | 不需要训练策略，但要评估成千上万个候选动作 |
| 直接输出动作 | 训练一个模块，根据观测和目标直接给出动作序列 | 运行快，但需要额外训练 |

INTACT 采用第二种方法，官方称规划延迟比搜索方法降低约 300 倍。

### 评价动作好坏的距离

搜索时需要判断“预测的结果离目标有多远”。直接用特征空间的距离，在目标离得较远时会失效。SCALE 和 TEMPO 分别从状态距离和时间距离两个角度改进。

### 输入是图像还是点云

大多数 JEPA 世界模型用二维图像，物体的精确位置和外观混在一起。JEPA4R 改用深度相机的点云，直接得到物体的三维位置。

## 近期进展

| 工作 | 自报结果 |
|---|---|
| LeWM | 在 4 个仿真任务上和 DINO-WM 表现接近；规划约 1 秒，DINO-WM 约 47 秒 |
| TEMPO | TwoRoom 任务中目标距离为三步时，LeWM 从 36% 提高到 99% |
| INTACT | 4 项仿真任务平均成功率 95.61% |
| SADL | 在特定设置下，10 组随机种子的坍缩比例从 50% 降到 0% |
| JEPA4R | 预测的点云在 200 步内的平均误差小于 1.1 厘米；只在仿真中训练，可以直接用到真实机械臂 |
| INTACT-zero | 4 项真机任务，包括双臂排列字母、旋转魔方、把笔插入杯子；在 RTX 5060 上推理延迟约 5 毫秒 |

第三方测试：InSpatio 团队在 2026-12-14 发布的技术报告测试了 INTACT，常规环境中成功率 80.7%，光照变化时 43.2%，未见过的物体 50%。同一测试中 π0.5 的成绩分别是 92% 和 88.6%。

## 主要问题

- **训练稳定性**。坍缩问题有多种缓解方法，但没有一种统一、稳定的方案。
- **特征距离和任务目标的偏差**。不坍缩不等于特征空间适合规划。
- **真机上的鲁棒性**。光照变化和未见过的物体会让成功率明显下降。
- **任务复杂度有限**。成功的案例多是小模型、少量仿真数据、4 项左右的任务，还没有在灵巧操作上超过 VLA 的证据。
- **难以解释**。模型的预测结果是特征，不是画面，不容易检查模型“想象”的内容。JEPA4R 用解码器把特征还原成点云来解决这个问题。

## 和其他方向的关系

| 方向 | 和 JEPA 的关系 |
|---|---|
| [WAM](wam.md) | 两者都是世界模型。WAM 联合预测未来的视觉表示和动作，起点是视频生成模型；JEPA 不生成像素，重点是学到的表示 |
| [VLA](vla.md) | JEPA 可以作为 VLA 的视觉编码器预训练方法，也可以单独作为规划用的世界模型 |
| [RUA](rua.md) | 目前没有直接关系 |

## 延伸阅读

- LeCun 的讲座：[How Could Machines Reach Human-Level Intelligence?](https://www.youtube.com/live/pjqKHOeykpK)（IIT Madras，2024-10-22）；[World Models: Enabling the Next AI Revolution](https://www.youtube.com/watch?v=LYZCbAyssgw)（NTU，2026-11）
- 综述报道：[孙俊涵真搞成了 JEPA？18M 参数 0 真机数据 INTACT-zero 亮出实验结果](http://news.qq.com/rain/a/20261224A000RD00)（2026-12-24）
- 分析：[不生成像素，只预测世界：JEPA 想把物理理解塞进端侧设备](http://m.toutiao.com/group/7719344531807683107/)（2026-12）
- 项目页：[LeWorldModel](https://le-wm.github.io/)
- Science 报道：[As better chatbots get harder to build, AI turns to simulated worlds](https://www.science.org/content/article/better-chatbots-get-harder-build-ai-turns-simulated-worlds)，2026-06-25

## 待写的单篇笔记

- [ ] V-JEPA 2
- [ ] LeJEPA / LeWorldModel
- [ ] INTACT、SADL、INTACT-zero
- [ ] DINO-WM

## 来源

- IIT Madras 新闻稿：[Meta Chief AI Scientist Dr. Yann LeCun delivers IIT Madras' Subra Suresh Distinguished Lecture](https://www.iitm.ac.in/happenings/press-releases-and-coverages/meta-chief-ai-scientist-dr-yann-lecun-delivers-iit-madras)，2024-10-22
- LeWorldModel 项目页：[LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels](https://le-wm.github.io/)
- arXiv:2608.16287（SCALE），2026-08-17
- arXiv:2610.04988（TEMPO），2026-10-04
- arXiv:2611.19771（JEPA4R），2026-11-15
- 腾讯新闻：[孙俊涵真搞成了 JEPA？](http://news.qq.com/rain/a/20261224A000RD00)，2026-12-24
- 新浪财经：[浙大博士生宣称攻克 JEPA，杨立昆押注多年的 AI 路线迎来突破？](https://cj.sina.com.cn/articles/view/5953740931/162dee083067047uls)，2026-12-16
- NTU 新闻稿：[Helping artificial intelligence become truly intelligent](https://www.ntu.edu.sg/research/research-hub/news/detail/helping-artificial-intelligence-become-truly-intelligent)，2026-11-26
- Science，2026-06-25
