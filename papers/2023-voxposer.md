---
type: paper
title: "VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models"
venue: "CoRL 2023"
year: 2023
url: "https://arxiv.org/abs/2307.05973"
tags: [rua, llm, vlm, value-map, motion-planning, zero-shot, mpc]
created: 2026-12-25
updated: 2026-12-25
---

# VoxPoser：LLM 写代码拼 3D 值地图，运动规划生成轨迹

VoxPoser 是斯坦福大学（Wenlong Huang、Chen Wang、Ruohan Zhang、Yunzhu Li、Jiajun Wu、Li Fei-Fei）的工作，2023-07-12 放到 arXiv（2307.05973，v2 2023-11-02），发表在 CoRL 2023。项目页：[voxposer.github.io](https://voxposer.github.io/)。

它把 [Code as Policies](2022-code-as-policies.md) 的"LLM 写代码"推进到**连续 6-DoF 轨迹生成**：LLM 根据指令写代码调用 VLM，在 RGB-D 观测空间里合成 3D 值地图（affordance、避障、速度、旋转、夹爪动作），再交给模型预测控制（MPC）运动规划器实时合成末端轨迹。整个过程不做任何额外训练，属于 zero-shot。

本笔记依据论文 HTML v2 和项目页写成，我没有运行过代码或复现实验。

## 解决什么问题

之前 LLM 做操作方法大多是**调用预定义运动原语**：LLM 选技能或参数（`move_to_pose`、`open_gripper`），底层规划器执行。问题有三个：

- **原语库是瓶颈**：换一个新任务就要写新原语，开放指令和开放物体覆盖不了。
- **空间组合能力弱**：一个任务往往要同时满足"靠近目标""避开障碍""以某个姿态""慢速通过某区域"等约束，按顺序调用原语很难联合优化。
- **没有闭环**：原语一旦开始执行，环境变化（目标被挪走、抽屉被人打开）不会触发重规划。

论文的观察是：LLM 擅长从自由语言推断 **affordance（哪里能做什么动作）和 constraints（哪里不能碰、该怎么转）**；VLM 擅长把物体定位到图像里。如果 LLM 能写代码调用 VLM，把 affordance 和 constraint 变成**机器人观测空间里的 3D 值地图**，那剩下的就交给运动规划，不需要定义原语。

## 方法

### 总体 pipeline

```text
语言指令 + RGB-D 观测
  → LLM（GPT-4）生成分层代码（planner / composer / value map LMP）
  → 代码调用 VLM 和检测模型获取物体点云
  → 合成 3D value maps（affordance、avoidance、速度、旋转、夹爪）
  → 运动规划（MPC，5 Hz 重规划）
  → 执行第一步，观测更新后重复
```

### 分层代码生成

沿用 CaP 的分层语言模型程序（LMP）结构，每个 LMP 负责一个功能，提示里带 5 到 20 个示例（完整提示在论文附录）：

- **planner**：把用户指令（如 "open drawer"）拆成若干子任务。
- **composer**：给定一个子任务，调用对应的值地图 LMP，用自然语言参数描述细节。
- **值地图 LMP**：每类值地图一个，生成返回体素地图的代码。

代码可以在运行时调用感知函数，也可以直接用 NumPy 等库做数学和几何计算。

### 感知

- 给定 LLM 的物体或部位查询，先用开放词表检测器 **OWL-ViT** 得到 bounding box；
- 再用 **SAM（Segment Anything）** 分割得到 mask；
- 用视频跟踪器 **XMEM** 在连续帧里跟踪 mask；
- 结合 RGB-D 观测，把 mask 反投影成物体/部位的三维点云。

跟踪的作用是让同一个物体在闭环重规划时保持一致的身份，即使它被移动了。

### 3D 值地图

每类值地图是一个体素网格，形状 `(100, 100, 100, k)`，`k` 因地图类型而异：

| 地图类型 | k | 含义 |
|---|---:|---|
| affordance（可取性/可操作区） | 1 | 目标、抓取区、推动方向上的高价值区域 |
| avoidance（避障） | 1 | 障碍、不应碰撞区域、需要远离的物体 |
| end-effector velocity | 3 | 末端速度偏好（比如在某个物体附近要更慢） |
| end-effector rotation | 4 | 姿态偏好（四元数/旋转方向） |
| gripper action | 1 | 开/合夹爪的时机和位置 |

- affordance 地图用**欧氏距离变换**平滑，avoidance 地图用高斯滤波平滑。
- LLM 写的 composer 可以把多个地图按指令组合起来，例如"把纸垃圾扔进蓝托盘"需要同时考虑纸团、蓝托盘、其他托盘和机器人自身。

### 运动规划

1. 只把 affordance 和 avoidance 地图交给规划器：代价地图 = `-（2 × 归一化 affordance + 1 × 归一化 avoidance）`，用贪心搜索找无碰撞的末端位置序列 `p_{1:N}`。
2. 对每个位置，用剩余的值地图确定旋转、速度和夹爪动作，得到完整的 6-DoF 末端轨迹。
3. 执行轨迹第一步，然后以 **5 Hz** 重新观测、重新规划（MPC 风格）。
4. **LLM 输出可缓存**：任务过程中指令不变，代码不变，只需要重新执行生成的程序、用最新的 RGB-D 重新求值值地图，所以重规划很快，能应对动态干扰。

### 可选：在线学习动力学

对于开门、开冰箱、开窗这类**接触丰富**任务，VoxPoser 还可以利用在线经验学习动力学：

- 先由 VoxPoser zero-shot 合成几条轨迹作为**探索先验**（比如"开门前要先压下把手"）；
- 在每条轨迹周围加高斯噪声 `ε ~ N(0, σ²)` 做局部探索，收集转移数据；
- 交替数据收集和 MLP 动力学模型训练，再用 MPC 规划执行。

论文报告：只用 zero-shot 轨迹通常不够，但把它当先验后，**不到 3 分钟在线交互**就能学到有效动力学模型；没有先验的探索全部超过 12 小时上限。

## 实验

### 真实机器人

- 5 个代表性桌面操作任务做定量评测，平均成功率较高；任务涵盖开抽屉、把物体放到目标位置、整理垃圾、盖盖子等。
- 与 [Code as Policies](2022-code-as-policies.md) 变体（LLM 调预定义原语 `move_to_pose`、`open_gripper`）对比：VoxPoser 的优势在于**空间组合并联合优化多个约束**，而且 5 Hz 重规划能抵抗外部干扰（移动目标、突然拉走抽屉等）。
- 定性展示的功能包括：行为常识（用户说 "I am left-handed"，机器人把叉子从碗右边移到左边）、细粒度语言修正（"you're off by 1cm" 后调整动作）、多步视觉程序（没有抽屉模型，要求"把抽屉精确打开一半"：VoxPoser 先全部拉开并记录把手位移，再关回中点）。

### 模拟环境

- **block world**：13 个高度可随机化的任务，共 **2766 条指令**；任务是模板化的，如 "push [obj] to [pos]"，属性从预定义列表随机。
- 任务分两类：Object Interactions（需要和物体交互）和 Spatial Composition（带空间约束，如"靠近某物体时移动更慢"）。
- 指标区分 Seen/Unseen Instruction（SI/UI）和 Seen/Unseen Attribute（SA/UA），每任务 20 个 episode 取平均。
- 对比：LLM + 原语（CaP 变体）和 U-Net 学代价地图 + 运动规划。VoxPoser 在四类设置上都更好，尤其在未见指令和未见属性上保持较高成功率；论文归因于 LLM 显式推理 affordance/constraint，以及用值地图（而不是直接给原语参数）做 grounding 的灵活性。

### 误差分析

在模拟环境里用真值感知和真值动力学做分解，误差分为：

- **specification error**：LLM 指定值地图或参数出错。VoxPoser 这一项最低。
- **perception error**：检测器对物体初始姿态敏感，检测物体部位时更不稳定；真实实验中大部分错误来自感知。
- **dynamics error**：接触动力学的建模误差。

## 局限

- **感知是主要瓶颈**。OWL-ViT + SAM + XMEM 的组合对初始位姿、遮挡、物体部位检测较敏感；真实环境错误大多来自感知。VLM 检测不到就生成不了正确值地图。
- **依赖 GPT-4 级模型**。提示长（每个 LMP 5 到 20 个示例）、调用次数多，成本和推理延迟高；论文没有系统报告一次任务的 token 花费。重规划时虽然可缓存 LLM 输出，但首次生成仍然慢。
- **接触动力学不解决**。主体流程假设场景静态、值地图每帧重算；推、开门这类接触任务需要额外在线学动力学模型，且只在模拟环境验证。
- **值地图是手工设计的中间表示**。5 类地图、100×100×100 体素的分辨率和权重（affordance 2、avoidance 1、5 Hz 重规划）都是人工选择；任务空间大时体素网格的精度、内存和速度都是问题。
- **开环的空间泛化**：block world 的指令是模板生成的，属性组合有限；真实世界只定量评了 5 个任务，长程、多阶段任务主要靠定性演示。
- **依赖 RGB-D 和物体点云**：透明、反光、可变形物体在点云和检测上都很困难。
- **安全与验证**：生成的轨迹没有形式化安全保证；实际使用需要限速、碰撞检测等底层保护。

## 我的分析

- **核心创新是"不要把 LLM 的输出落在原语参数上，而落在空间值函数上"**。原语参数是离散、脆弱的接口；3D 值地图是稠密、可微（在规划器里）的接口，LLM 可以表达 "慢速通过" "避开某物体" "旋转到某姿态" 这类连续约束，规划器负责联合优化。这个设计比 CaP 的"调 `move_to_pose`"更通用。
- **zero-shot 的边界很清楚**：对"物体/末端作为兴趣实体"的准静态任务，值地图 + MPC 很有效；对接触丰富的任务，zero-shot 只是先验，必须在线学动力学（<3 分钟对比 >12 小时，这个对比很能说明先验的价值）。
- **5 Hz 闭环重规划 + 缓存 LLM 输出**是很实用的工程选择：让语言模型只做一次"程序合成"，实时性由数值优化保证；环境变化时重算地图即可，不用重新问 LLM。
- **和 VLA 的关系**：VoxPoser 与 VLA（如 [RT-2](2023-rt2.md)、[Diffusion Policy](2023-diffusion-policy.md)）是两条路：VoxPoser 靠 LLM 常识和空间值地图 zero-shot 泛化，不从数据学低层控制；VLA 直接学图像到动作，对感知误差更鲁棒但没有显式空间约束。今天很多系统把两者结合：VLM/LLM 做空间约束或子任务，VLA/扩散策略做低层动作，"值地图"的思想也常见于 3D 场景表示的工作（如 3D-VLA、ReKep 的约束函数）。
- **值得借鉴的工程细节**：把 LLM 输出当可执行程序、运行时访问感知；用 video tracker 保持物体身份；affordance 和 avoidance 作代价函数而不是硬约束，这样规划器能处理冲突；分层 LMP 的 planner/composer/value-map 拆分。
- **复现门槛**：官方开源了 VoxPoser 代码和模拟环境，需要 GPT-4 API、RGB-D 相机和机械臂；依赖的检测/分割模型（OWL-ViT、SAM、XMEM）都可以替换成后期更好的模型。但论文的真实环境搭建和工作点较细，直接复现真实实验有难度。

## 相关笔记

- 专题：[RUA 概述](../topics/rua.md)、[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)
- 论文：[Code as Policies](2022-code-as-policies.md)、[SayCan](2022-saycan.md)、[Inner Monologue](2022-innermonologue.md)、[ProgPrompt](2022-progprompt.md)、[ReKep](2024-rekep.md)、[RT-2](2023-rt2.md)、[Diffusion Policy](2023-diffusion-policy.md)
- 代码：[OpenVLA](../code/openvla.md)（VLA 路线对照）

## 来源

- 论文：[VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models](https://arxiv.org/abs/2307.05973)，v1 2023-07-12，v2 2023-11-02；[HTML v2](https://arxiv.org/html/2307.05973v2)；CoRL 2023
- 项目页：[voxposer.github.io](https://voxposer.github.io/)
- 代码：[huangwl18/VoxPoser](https://github.com/huangwl18/VoxPoser)
