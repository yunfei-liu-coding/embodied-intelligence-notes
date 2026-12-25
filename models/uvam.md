---
type: model
title: "Unified Video Action Model (UVA)"
venue: "RSS 2025"
year: 2025
url: "https://arxiv.org/abs/2503.00200"
tags: [uvam, wam, video-generation, action-prediction, diffusion, latent-representation, forward-dynamics, inverse-dynamics, umi]
created: 2026-12-25
updated: 2026-12-25
---

# UVAM / UVA（Unified Video Action Model）

> 未来清单里这条写作 **UVAM**（Unified Video-Action Model），论文实际标题是 **Unified Video Action Model（UVA）**。

UVA 是斯坦福大学 Shuran Song 组（Shuang Li、Yihuai Gao、Dorsa Sadigh、Shuran Song）的工作，2025-02-28 首次放到 arXiv（2503.00200，v3 2025-04-24），发表在 RSS 2025。项目页：[unified-video-action-model.github.io](https://unified-video-action-model.github.io/)。代码：[ShuangLI59/unified_video_action](https://github.com/ShuangLI59/unified_video_action)。

论文标题虽然叫"Unified Video Action Model"，但它解决的问题非常具体：**怎么让基于视频生成的策略既能利用视频生成的监督提升动作精度，又在推理时不生成视频、保持接近 Diffusion Policy 的速度**。答案是三个设计：

1. **联合视频-动作隐表示**：学一个共享 latent token 空间同时建模视频和动作序列；
2. **解耦的视频/动作解码**：两个轻量 diffusion head 分别解码视频 token 和动作，策略推理时跳过视频 head；
3. **Masked input training**：训练时随机 mask 掉动作或视频，使一个模型同时支持策略、前向动力学、逆向动力学和视频生成。

项目页称之为"第一个把视频生成和实时策略推理结合起来的模型"（the first model to integrate video generation with Real-Time policy inference）。

本笔记依据论文摘要、HTML v3 的前向/实验设置、项目页和 Q&A 写成，我没有运行代码；论文表格里的精确成功率数字没有逐项提取。

## 解决什么问题

- **视频生成能帮助策略**：未来观测包含场景动态信息，可作为动作预测的额外监督；
- **但基于视频生成的策略慢且不准**：之前的方法（如 UniPi）先生成未来视频，再从视频里推动作，像素级视频生成带来巨大的推理开销，动作精度也不如直接策略学习；
- **分开训练视频模型和策略模型**，又不能共享视觉-动作的相互作用知识。

UVA 的观察：视频生成对策略的增益主要来自**训练时学习联合表示**，而不是推理时必须真的生成视频。所以只要把视频和动作放在同一个 latent 空间里联合优化，但解码器分开，就能**训练时用视频监督提升策略、推理时只跑轻量动作头**。

## 方法

### 联合 video-action latent representation

- 模型 backbone 对观测、动作序列和未来视频统一编码，得到一组**联合视频-动作 latent tokens `Z`**。
- 这些 token 同时作为视频解码和动作解码的条件，使视觉域和动作域在隐空间里对齐，建模"视频变化 ↔ 动作"的对应关系。
- 论文报告联合视频-动作优化比单纯策略训练（UVA-action 消融）显著提升动作预测。

### 解耦的双 diffusion head

- 两个轻量 diffusion decoder：
  - 动作头：从噪声动作块去噪，预测动作；
  - 视频头：从噪声视觉 token 去噪，预测未来帧。
- 损失：

```text
L = L_action + L_video
L_action = E[ || ε − ε_θ(A^(k) | k, Z) ||² ]   # 噪声动作块条件于联合 latent Z
L_video  = E[ Σ_i || ε_i − ε_φ(O_i^(k) | k, z_i) ||² ]  # 每个视觉 token 条件于 z_i
```

- 推理策略时**只跑动作 diffusion head，不生成视频**，而且去噪只在轻量头里做，不需要整个大模型反复前向——所以速度与 Diffusion Policy 接近。
- 视频生成时才运行视频 head。

### Masked input training

- 训练时随机 mask 掉动作或未来视频（作为输入条件的一部分）：
  - 给观测和动作，预测未来视频 → **前向动力学**；
  - 给观测和未来视频，预测动作 → **逆向动力学**；
  - 只给观测和语言/任务，预测动作 → **策略**；
  - 只给观测，预测未来视频 → **视频生成**。
- 一个模型覆盖多种功能，同时也起到数据增强/正则化作用，减少过拟合（项目页说 masked training "enables a single model to handle diverse tasks while reducing overfitting"）。

### 训练实践

项目页 Q&A 提到：

- **两阶段训练比同时训练视频和动作任务效果更好**：第一阶段训练视频生成，第二阶段在视频和动作任务上联合微调。
- 训练 UMI 任务：三个数据集各采 500 条轨迹，用 **8 张 H100**；视频生成阶段 2 天，联合视频+动作训练再加 2 天。
- 未来工作：用 flow matching 替换 diffusion head、用更多无动作视频预训练、加入声音/力等其他模态、扩大模型规模。

## 实验

### 1. 作为策略（Policy Learning）

#### 仿真：PushT / Toolhang / PushT-M / Libero10

- 单任务：PushT、Toolhang，各 50 次 rollout，取最佳 checkpoint 成功率。
- 多任务：PushT-M（PushT 扩展，目标 T 位置变化，通过图像观测指定目标）、Libero10（10 个任务，语言指令，每任务 50 个不同随机种子环境，报平均 reward）。
- 基线：Diffusion Policy（CNN 版 DP-C、Transformer 版 DP-T）、OpenVLA（7B，每任务微调）、π0 / π0-FAST（官方 checkpoint 在 LIBERO 上微调）、UniPi（先视频后动作）。
- 结果：**UVA 在大部分设置上成功率高于基线**，多任务场景尤其强；推理速度与 Diffusion Policy 相近（单条 16 步动作轨迹，执行 8 步；OpenVLA 是 1 步动作跑 8 次匹配时间）。
- 消融：UVA-action（去掉视频生成、只训策略）对比 UVA，说明**联合视频-动作训练本身提升策略性能**，并非只是推理时生成视频。

#### 真实机器人（UMI 数据，ARX X5 机械臂）

- 数据：两个公开 UMI 数据集（[UMI](../datasets/umi.md) 作者发布），任务：Cup Arrangement、Towel Folding、Mouse Arrangement；**不采集任何新数据**，在 ARX X5 上测试。
- 单任务：Cup 任务，UVA vs 作者提供的 Diffusion Policy（DP-UMI），各 20 次 rollout。
- 多任务：三任务混在一起，每个数据集随机采 500 条轨迹（共约 1500 条）训练 UVA 和 DP；每任务 20 次 rollout，共 60 次。
- 评测显著 OOD：未见环境、未见物体、未见机器人、未见夹爪颜色（绿色）、背景纹理、干扰物。
- 结果：
  - **单任务**：UVA 略差于 DP-UMI（UMI 作者为 UMI 数据专门设计的 Diffusion Policy）；
  - **多任务 OOD**：UVA 优于 DP-UMI，说明联合视频-动作表示对多任务和分布外变化更鲁棒；
  - 两者都使用 16 步去噪，速度按 16 动作轨迹推理计。
- 项目页还展示了"视频生成作为额外监督能显著提升策略性能，且不拖慢推理"的对比图。

### 2. 作为视频生成模型

- 在 LIBERO 验证集上对比 UniPi：UVA 生成的视频和 ground truth 很接近；UniPi 偶尔模糊、物体匹配错误或漏物体（例如 Libero10 里的第二个 moka pot）。
- 当前实验中 UVA 预测 4 帧未来视频；框架可扩展到更长视频，但需要更多计算资源。

### 3. 作为前向动力学模型

- 任务：训练时机器人随机把两个方块推向目标；测试时用 UVA 生成"如果我执行某候选动作，未来观测会是什么"，再用生成的未来观测选择执行哪个动作。
- 结果：单独 Diffusion Policy 平均成功率 **38%**；接入 UVA 前向动力学做轨迹选择后升到 **60%**；用真值模拟器作上界是 **75%**。
- 说明预测未来观测能帮助规划和动作选择，且 UVA 的预测质量足以带来实质提升（虽然离完美模拟器还有 15 个点）。

### 4. 作为逆向动力学模型

- 在未见数据上，给定当前观测和未来观测，预测导致视觉变化的动作。
- 和 UMI 使用的 **ORB-SLAM3** 对比：SLAM 精度最好，但需要仔细标定和建图；UVA 的逆向动力学可以直接从视觉变化预测动作，不需要标定/建图（项目页没有给出具体误差数字，图示对比）。
- 潜在用途：从无动作视频/人类视频恢复动作、为模仿学习生成动作标签。

### 失败案例

- 在测试中引入**组合式的、从未见过的新任务**时，模型有时会困惑，出现"奇怪的任务泛化"，比如把鼠标放到茶碟上、把杯子放到毛巾上（物体和位置被交叉组合）。
- 作者认为需要更多样化的语言输入、更好地把语言和当前框架融合。

## 局限

- **真实世界单任务不如定制 DP-UMI**。在 Cup 单任务上 DP-UMI 更好；UVA 的优势在多任务/OOD，但不是全场景 SOTA。
- **组合泛化差**。未见过的"物体-目标"新组合会出错（mouse on saucer、cup on towel）；语言 grounding 不够强，指令和物体绑定靠模式匹配。
- **前向动力学仍与真值有差距**。38% → 60% vs 75% 上界说明预测质量还有空间，且在更复杂任务上可能不足以指导精细操作。
- **模型规模/数据规模小**。实验用 LIBERO/PushT/UMI 子集（每数据集 500 条轨迹）、8 H100 4 天；没有大规模互联网视频预训练（作者列为 future work）；和 [Xiaomi-Robotics-1](xiaomi-robotics-1.md)（10 万小时）、[Cosmos 3](cosmos3.md) 的规模差很多。
- **推理速度是相对 DP 而言**。没给出绝对延迟（ms）和真机控制频率；"接近 Diffusion Policy"意味着它继承了 DP 的 16 步/8 执行步动作块延迟；相比 VLA 高频策略（π0 73 ms、TinyVLA 14 ms）是否够快未知。
- **视频生成只用 4 帧**。长视频预测没有验证；LIBERO 上对比 UniPi 是定性/验证集生成质量，不是下游决策成功率。
- **逆向动力学只有定性对比**。和 ORB-SLAM3 的比较没有给出定量误差（平移/旋转精度）；SLAM 在无纹理/动态场景会失败，UVA 在无标定条件下可用，但精度和鲁棒性没有数字。
- **训练数据来自 UMI 手持采集**。虽然测试在 ARX X5 上，但动作空间/相机配置仍与 UMI 相关；不同机器人、不同夹爪泛化只展示了绿色夹爪，不足以证明通用跨本体。

## 我的分析

- **UVA 和 [UWM](uwm.md) 是同期同类的论文，但设计哲学不同**：
  - UWM（2025-04，UW + TRI）：**单塔全扩散**，动作和视频共享同一个 DiT，通过独立 diffusion timesteps 切换模式；视频和动作在同一个输出空间。
  - UVA（2025-02，Stanford）：**联合 latent + 解耦双轻量头**；backbone 学共享表示，视频和动作各自 diffusion decoder；策略推理时只跑动作头，跳过视频生成。
  - 两者都支持 policy / forward dynamics / inverse dynamics / video generation，都强调视频生成作为训练监督能提升策略，但 UVA 更强调推理速度（绕过视频生成），UWM 更强调"缺失动作 = action timestep T"的统一训练。
- **"训练时用视频监督，推理时跳过视频生成"是这篇最实用的贡献**：这解决了 video-based policy 一直以来的两难（生成视频有用但太慢）。代价是视频生成分支和动作分支共享 latent，需要两阶段训练、模型较大；但比"真正生成视频再决策"（UniPi）实用得多。
- **前向动力学用于动作选择 38→60（上界 75）** 是很有意思的实验：它证明世界模型不需要完美，只要能对候选动作做相对排序就能提升策略；这和 [Cosmos Policy](cosmos-policy.md) 的 best-of-N 规划、[Kairos](kairos.md) 的"想象→评估→选择"、以及 [PEAR](../papers/2026-pear.md) 的 RL 后训练不同——UVA 是**用世界模型做推理时规划**的早期实证。
- **逆向动力学 vs SLAM**：UVA 不需要相机标定/建图，直接从观测-未来预测动作；和 [UMI](../datasets/umi.md) 的 SLAM 路线形成对比。SLAM 是几何精确、可解释、但工程脆弱；UVA 是学出来的、端到端、但只有定性展示。后来的 LAM 路线（Latent Action Pretraining，如 LAPA/LAPO）用 VQ-VAE 学隐动作，和 UVA 的逆向动力学目标类似。
- **和 [Cosmos 3](cosmos3.md) 的对照**：Cosmos 3 把 forward/inverse dynamics 和 policy 做成同模型不同 token 配置，UVA 是解耦双头 + masked training；思路同源，规模差一个数量级。UVA 是 2025 年学术界的干净代表，适合读代码和复现。
- **失败案例值得注意**：mouse on saucer / cup on towel 是典型的"语言-对象组合泛化失败"，说明 masked training 和 latent 共享教会了模型"动作-视觉"关系，但没有真正教会它理解语言组合。和 [VLANeXt](vlanext.md)、[MolmoAct 2](molmoact2.md) 等用 VLM 做语言 grounding 的工作比，UVA 的语言接口较弱。
- **复现**：开源仓库 `ShuangLI59/unified_video_action`；训练需要多卡 H100 和公开 UMI 数据，但比大 VLA 便宜。项目页对 Q&A 和训练技巧写得很清楚（两阶段训练、flow matching 改进方向），适合想尝试 WAM 的小团队。

## 相关笔记

- 模型：[UWM](uwm.md)、[Cosmos Policy](cosmos-policy.md)、[Cosmos 3](cosmos3.md)、[Kairos](kairos.md)、[Fast-WAM](fast-wam.md)、[LingBot-VA](lingbot-va.md)、[π0](pi0.md)
- 论文：[Diffusion Policy](../papers/2023-diffusion-policy.md)
- 数据/硬件：[UMI](../datasets/umi.md)、[DROID](../datasets/droid.md)、[LIBERO](../datasets/libero.md)
- 专题：[WAM 概述](../topics/wam.md)、[VLA 概述](../topics/vla.md)、[动作输出方式](../topics/action-output.md)
- 基线：[Diffusion Policy](../papers/2023-diffusion-policy.md)（DP/DP-UMI 对比）

## 来源

- 论文：[Unified Video Action Model](https://arxiv.org/abs/2503.00200)，v1 2025-02-28，v3 2025-04-24；[HTML v3](https://arxiv.org/html/2503.00200v3)；RSS 2025
- 项目页：[unified-video-action-model.github.io](https://unified-video-action-model.github.io/)（含 Policy/Forward/Inverse/Video 结果、Q&A）
- 代码：[ShuangLI59/unified_video_action](https://github.com/ShuangLI59/unified_video_action)
