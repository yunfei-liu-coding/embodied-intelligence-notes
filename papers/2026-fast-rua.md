---
type: paper
title: "Fast-RUA: Post-Training a Real-Time Robot-Use Agent"
venue: "arXiv 2026"
year: 2026
url: "https://arxiv.org/abs/2612.06021"
tags: [rua, post-training, sft, grpo, rl, real-time, qwen, harness, 3d-perception, libero, robotlab, robotera]
created: 2026-12-26
updated: 2026-12-28
---

# Fast-RUA：用后训练把开源模型变成实时机器人使用智能体

Fast-RUA 来自 **RobotEra** 与清华大学、香港科技大学（广州）、北京大学、上海交通大学等（Yanjiang Guo、Haodong Yan、Zhide Zhong 等，导师 Jianyu Chen）。论文标题 *Fast-RUA: Post-Training a Real-Time Robot-Use Agent*，arXiv 2612.06021（v1 2026-12-03，v3 2026-12-09）。

它针对 RUA 落地的两个痛点：

1. **强能力只属于闭源前沿模型**（GPT-6 Astra、Claude Fable 5.2），API 贵且不能本地部署；
2. **推理太慢**：长思维链让一个桌面任务动辄十几分钟甚至更久，无法实时闭环；PEAR 用强化学习做 RUA 后训练（RURL），但需要约 2 万 GPU 小时、每轮仍要十几秒。

Fast-RUA 的答案是：**3D 感知工具 harness + 简短推理的 SFT + 模拟环境 RL（GRPO）**，把开源 Qwen 模型后训练成 **本地实时（单轮 <1 秒）** 的 RUA，训练成本降到约 650 GPU 小时（比 PEAR 少约 30 倍）。

- 论文：[arXiv:2612.06021](https://arxiv.org/abs/2612.06021)（[HTML v3](https://arxiv.org/html/2612.06021v3)）
- 项目页：[roboterax.github.io/Fast-RUA](https://roboterax.github.io/Fast-RUA/)
- 代码：[github.com/roboterax/Fast-RUA](https://github.com/roboterax/Fast-RUA)
- 模型权重：[Haodong082399/Fast-RUA-27B-RL](https://huggingface.co/Haodong082399/Fast-RUA-27B-RL) 等（Hugging Face / ModelScope；27B-SFT/RL、9B/4B-SFT 系列）
- SFT 数据：[Fast-RUA-SFT-Action](https://www.modelscope.cn/api/v1/datasets/haodong123/Fast-RUA-SFT-Action)（ModelScope，33,932 训练轮次、255 验证轮次）

本笔记依据论文 HTML v3、模型卡和项目页写成；**我没有运行代码、训练或复现实验。**

## 解决什么问题

| 路线 | 问题 |
|---|---|
| 直接调用 GPT-6 Astra / Claude Fable 5.2 等闭源模型 | 单任务几十分钟；API 成本高；权重不可得，无法继续训练 |
| 代码即策略，让前沿模型生成控制程序（OpenRUA 等） | 代码生成本身可能要数小时，成本高；生成的代码任务特化，新任务要重写 |
| PEAR 的 robot-use RL（RURL） | 用强化学习提升开源模型，但计算开销巨大（约 2 万 GPU 小时），每轮 ~14.6 秒，长 CoT 拉高 rollout 成本 |
| VLA/WAM 专用策略 | 在训练分布内快而平滑，但开集泛化、长程推理、失败恢复弱，且依赖大量机器人数据 |

Fast-RUA 选择“用开源模型 + 轻量 harness + SFT/RL”的组合：**把几何计算交给工具，把推理长度压短，把泛化交给模拟 RL**。

## 方法

### 3.1 工具 harness：持久 Python 会话 + 3D 感知工具

- 交互方式类似 **CodeAct**：模型每个回合写一段可执行 Python（可以包含多个工具调用），harness 在**持久的 Python 会话**里顺序执行，下一回合把输出、报错、请求的相机画面回填到上下文。
- 每局开始时开启一个新会话，提供任务指令和初始相机视图；Python 变量跨回合保留（例如上一轮测出的物体位姿，下一轮运动命令直接引用）。
- 工具不是固定 `pick/place`，而是通用感知/运动原语：
  - `robot.find`：按描述或图像位置返回候选掩码；
  - `robot.measure`：由深度点云估计目标中心/尺寸；RGB-only 环境用轮廓 + 相机几何；
  - `goto` / `look` / 抓取与夹爪控制等运动和观测工具。
- 感知工具负责深度、 双相机三角化、射线-平面求交等几何计算，**把相机内参/外参和空间算术从模型 token 里卸载出去**。模型只写简短代码组合这些工具，并在移动后重新 `measure` 修正抓取点。
- 同一套 Python 工具接口在仿真和真机（Franka Research 3，DROID 设置，外部 + 腕部 RGB-D 相机）间复用；上下文里旧图像超过预算后替换成文本占位符。

### 3.2 监督微调：简短推理 + VQA 共同训练

- **专家数据**：让 GPT-6 Astra 在同一个 harness 下，于 RoboDojo、LIBERO-PRO、RoboTwin 2.0、RoboCasa 四个公开模拟器里采集成功轨迹（成功与否由模拟器终局判定，且不进入模型历史）。
- 得到 **2,793 条轨迹、306 个任务设置、33,932 个监督决策步**；每条示范是“简短推理 + 可执行 Python 调用”。
- **非思考模式（non-thinking）**：只监督空 thinking 块之后的 token；目标响应为 100–300 token 的简短推理加代码，以压低延迟。
- **VQA 共同训练（50:50）**：混入 FineVision 和 LLaVA-OneVision-1.5 的视觉问答数据，目标是基座模型在 thinking 模式下的完整回答（含推理和答案）；两个来源分别对 token 做均值归一化，等权相加（`L = -1/2 * (avg_logp_robot + avg_logp_vqa)`）。
- 论文称 SFT 后通用多模态能力下降不到 3%：MMMU 与基座差距在 0.1 个百分点内，RealWorldQA -2.27 分，ERQA -4.25 分（SFT checkpoint，Table 1）。

### 3.3 在线强化学习：LIBERO 上的 GRPO

- 从 SFT checkpoint 出发，在 **LIBERO 四个套件**上用 agent 自己的 rollout 做 RL；环境只给终局二值奖励（成功 1 / 失败 0）。
- **GRPO**：每个采样任务/初始状态采一组 8 条 rollout；保留“有成功也有失败”的组提供相对奖励信号；全成功组后续少采样；组内用 `(R_i - mean)/std` 做 advantage；一个 episode 的 Python 调用和文本共享同一 advantage；thinking 关闭。
- 30 次 RL 更新达到 88.76%，总开销约 **650 GPU 小时**（约 10 小时），比 PEAR 少约 30 倍；简短推理让每次 rollout 的 token 和墙钟时间大幅下降，从而 RL 也变便宜。

## 实验和结论

### 主要结果

| 评测 | Fast-RUA | 对比 |
|---|---|---|
| **LIBERO**（四个标准套件） | **88.76%**（30 次 RL 更新，约 10 小时 / 650 GPU 小时） | GPT-6 Astra 参考 80.6%（max reasoning effort）；PEAR 直接 RL 74.4% |
| **RoboDojo General Pickup**（同分布新布局） | SFT 后 **90.0%**（45/50）；SFT 未见过的布局 **36/40 = 90.0%** | PEAR 在 RoboDojo 任务上 RL 后 71.2% |
| **RoboLab-120**（未见模拟基准） | 基座 + harness 20.0%；SFT **42.1%**；再加 LIBERO RL **50.8%** | 基座无 harness 5.4%（论文称 PEAR 报告 1.6% 起点）；π0.5 28.0%；Cosmos3-Policy 36.8%；PEAR 37.3% |
| **真机 Franka Research 3**（5 个未见任务 × 10 trial，零样本） | **70%**（35/50） | 同 harness 未训练基座 18%（9/50） |
| 模型规模（SFT，RoboLab-120 零样本） | Qwen3.5-4B 18.3%；Qwen3.5-9B 30.8%；Qwen3.8-27B 42.1% | 9B 已超过 π0.5（28.0%）和只在 LIBERO 上 RL 的 PEAR（22.1%） |

### 真机细节

- 五个任务：按颜色把积木放进对应抽屉、按盖子颜色给试管分类、把马克笔放进杯子、递送迷你圣诞树、用数字/运算符积木拼算式。30% 的 gap 来自多步抽屉整理（50% vs 0%）和试管分类（80% vs 30%）。
- **更长程/推理型**任务（定性展示）：读手写方程 `√x + 1 = 3`，自己算出 `x = 4`，在等于号旁建立局部书写坐标系，用记号笔连续画出“4”（3 轮决策）；河内塔 7 步递归移动，在三个细柱上严格保持大小顺序，持续 3.5 分钟，全程非思考模式。
- **可引导性**：抽屉任务中模型一直以水平方向接近把手导致 IK 失败，人类给一句“以 60° 俯仰接近”的提示后即完成。
- 单轮延迟：从提交观测到收到完整工具调用 **<1 秒**；模型可在本地 vLLM 部署（27B-RL 模型卡示例 `TP=2`，可选 DFlash2 投机解码；4B-SFT `TP=1`）。

### 消融

| 消融 | 结果 |
|---|---|
| harness 本身 | 未训练基座在 RoboLab-120 从 5.4% 提到 20.0%；在 LIBERO 第 0 步从 1.6% 提到约 20% |
| 有/无 harness 的 RL | 同样的 PEAR（xhigh）在 LIBERO 第 30 步：用 Fast-RUA harness 约 65%，用原接口不到 20% |
| SFT 是否必要 | 不用 SFT、直接在 LIBERO 上 RL 可到 45.0%，低于 SFT + RL 的 50.8%；直接 RL 的推理长度迅速涨到 PEAR 水平；加 CoT 长度惩罚虽能压短，但收敛要更多步 |
| 通用能力保持 | SFT + VQA 共同训练保住大部分多模态能力；论文称 RL 后基本恢复到基座水平 |

## 局限

- **简短推理 vs 难任务**：Fast-RUA 用非思考模式和简短推理换速度；复杂规划、失败恢复可能需要更多思考。作者提出的下一步是**按轮自适应推理**（只在需要时分配 thinking token）。
- **不适合高频反应/灵巧力控**：离散的 Python 工具调用不适合连续力控制、动态或灵巧操作（如可变形物体）；需要把学到的低层视觉运动策略作为可调用技能接进来。
- **依赖 3D 感知工具**：对 RGB-D 噪声、严重遮挡、反光表面、标定漂移敏感；需要更鲁棒的视觉验证和主动选视角。
- **真机零样本只覆盖长程质量的定性展示**：5 个任务、每任务 10 trial，样本小；河内塔、手写方程是定性的单次成功，不是统计结果。
- **仍依赖闭源教师**：SFT 示范来自 GPT-6 Astra；只是把能力蒸馏到开源模型，再靠 RL 泛化。
- **发布模型与论文数字的差异**：论文写 30 次 RL 更新达到 88.76%；Hugging Face 上 `Fast-RUA-27B-RL` 模型卡写的是 44 次 RL 更新（可能是后续延长训练）。使用时需核对具体 checkpoint 对应的训练轮数。
- **多模态能力有小幅损失**：SFT 阶段 RealWorldQA -2.27、ERQA -4.25，靠 RL 部分恢复；不是零代价。

## 对我的启发

1. **“harness + 少量后训练”是开源 RUA 的务实路线**：[uni-robot-agent](2026-uni-robot-agent.md) 证明 harness 能让开源模型零样本有竞争力，Fast-RUA 进一步用 3.4 万步专家数据和 650 GPU 小时把 27B 模型拉到超过 GPT-6 Astra 参考值，并能在本地实时运行——这是“可负担的 robot-use RL”。
2. **把空间计算卸载给工具，而不是让模型在 token 里算相机矩阵**：`robot.find` / `robot.measure` 这类 3D 感知工具既降低错误率，也大幅缩短推理；[X-Harness](2026-x-harness.md) 的独立研究也得出“给 VLM 注册 3D 工具”有效的结论。
3. **SFT 先教格式和简短推理，RL 再提泛化**：直接 RL 也能学（45.0%），但 SFT 冷启动后的 SFT+RL（50.8%）更好且更快；VQA 共同训练是防止遗忘的关键小技巧。
4. **非思考模式 + 精简 CoT 是实时 RUA 的关键**：30 次更新、每轮 <1 s、单轮token大幅减少；但要承认它在难题上的上限。
5. **工具抽象和领域分工**：RUA 做高层几何/规划/失败恢复，连续控制和接触-rich 技能交给 VLA/WAM 或传统控制器（作者在局限里也明确提到）。

## 相关笔记

- 方向：[RUA 概述](../topics/RUA概述.md)、[VLA 概述](../topics/VLA概述.md)、[WAM 概述](../topics/WAM概述.md)、[System 0/1/2](../topics/System-0-1-2三层架构.md)
- 同期工作：[OpenRUA](2026-openrua.md)、[uni-robot-agent](2026-uni-robot-agent.md)、[PEAR](2026-pear.md)、[X-Harness](2026-x-harness.md)
- 基准：[LIBERO](../datasets/libero.md)、[RoboDojo](../datasets/robodojo.md)、[RoboWild](../datasets/robowild.md)、[RoboCasa](../datasets/robocasa.md)、[RoboTwin 2.0](../datasets/robotwin-2.md)
- 模型：[π0.5](../models/pi05.md)、[GR00T N1.7](../models/groot-n17.md)
- 代码：[github.com/roboterax/Fast-RUA](https://github.com/roboterax/Fast-RUA)（暂未单写代码笔记）

## 来源

- 论文：[Fast-RUA: Post-Training a Real-Time Robot-Use Agent](https://arxiv.org/abs/2612.06021)，arXiv:2612.06021，v1 2026-12-03，v3 2026-12-09
- 论文 HTML：[arxiv.org/html/2612.06021v3](https://arxiv.org/html/2612.06021v3)
- 项目页：[roboterax.github.io/Fast-RUA](https://roboterax.github.io/Fast-RUA/)
- 代码：[github.com/roboterax/Fast-RUA](https://github.com/roboterax/Fast-RUA)
- 模型卡：[Haodong082399/Fast-RUA-27B-RL](https://huggingface.co/Haodong082399/Fast-RUA-27B-RL)（Hugging Face）；[Fast-RUA-4B-SFT](https://www.modelscope.cn/api/v1/models/haodong123/Fast-RUA-4B-SFT)（ModelScope）
- SFT 数据：[Fast-RUA-SFT-Action](https://www.modelscope.cn/api/v1/datasets/haodong123/Fast-RUA-SFT-Action)（ModelScope）
- 媒体报道/解读：CSDN：[GPT-6 当老师，27B 学会用机器人：RUA 走到哪一步了](https://blog.csdn.net/Fx_demon/article/details/172794317)，2026-12-20
