---
type: model
tags: [wam, autoregressive, video-model, flow-matching, moe, open-source]
created: 2026-12-25
updated: 2026-12-28
---

# LingBot-VA

LingBot-VA 是 Robbyant（蚂蚁集团）发表的机器人基础模型，v1 在 2026-01-29 放到 arXiv（2601.21998v2 2026-03-22），标题 *Causal World Modeling for Robot Control*。作者是 Lin Li、Qihang Zhang（项目负责人）、Yiming Luo 等，通讯作者 Yinghao Xu，团队还包括 Yujun Shen、Nan Xue、Xing Zhu 等。

它把机器人控制写成**自回归的视频-动作世界建模**：在同一个因果序列里交替放视频隐 token 和动作 token，先用流匹配预测下一段未来画面，再用逆动力学从未来画面解码动作，并把真实观测反馈回上下文。和 [Cosmos Policy](cosmos-policy.md) 的"单次前向 + 隐帧注入"、[Fast-WAM](fast-wam.md) 的"训练协同、推理不想象"相比，LingBot-VA 属于"推理时真的想象未来，但是自回归、带历史 KV 缓存"的路线。

代码权重开源（Apache 2.0），权重、后训练数据和后训练代码都发布在 Hugging Face / ModelScope。本笔记依据论文 v2、项目页和仓库 README（commit `7c6ffa9`）写成，我没有运行过模型。

## 解决什么问题

作者把现有方案分成两类，指出各自的短板：

- **VLA 策略（π0.5 等）**：直接学 `π(a | o)`，把视觉理解、物理动力学和运动控制压在一个监督信号里，样本效率低、长程任务容易丢状态。
- **分块视频扩散 / 世界模型（imagine-then-execute）**：
  - 一次生成整段长视频，算不起，也没法把实时反馈接进来；
  - 按块生成时，每块独立，没有跨块记忆，长时间会漂移；
  - 块内双向注意力违反因果性，执行中新观测无法自然并入。
- **显式生成未来画面的 WAM**：视频去噪是推理瓶颈，控制频率上不去。

LingBot-VA 的回答是：用**因果自回归 + 分块并行**的世界模型做骨干，给视频和动作共享的隐空间，靠 KV 缓存保留历史，靠异步流水线掩盖推理延迟。

## 方法

### 两阶段建模

```text
阶段 1  视觉动力学：o_{t+1} ~ p_θ(· | o_≤t)
阶段 2  逆动力学：  a_t     ~ g_ψ(· | o_t, o_{t+1})
```

- 阶段 1 可以在大规模视频上学习物理先验，输入历史观测和动作历史。
- 阶段 2 只把视觉预测落到可执行动作上，训练时看真实动作，难的是保证动作与本体状态一致。
- 实际逆动力学条件不只当前和下一帧，而是 `g_ψ(a_{t:t+K-1} | 预测的画面 ẑ_{t+1:t+K}, 观测历史 z_≤t, 动作历史 a_<t)`：动作历史提供本体状态轨迹，观测历史提供抓取等长时上下文。

### 序列和架构

- **自回归分块**：每一步预测接下来 `K` 帧隐视频；块内 token 用双向注意力并行生成，块间用因果注意力。实验部署取 `K = 4`。
- **视频稀疏化**：视频帧按时间下采样 4 倍，每帧对应 4 个动作；序列形如 `[z_t, a_{t,1}, a_{t,2}, a_{t,3}, a_{t,4}, z_{t+1}, ...]`，预测 `K` 帧画面等于生成 `4K` 个动作，动作保持 50 Hz，视频降到 12.5 Hz。
- **因果视频 VAE**：用 Wan2.2 的因果 VAE 把观测压成隐 token，压缩比 4×16×16，再 patchify 一次空间降 2 倍；多视角沿宽度拼接，每帧 192 个空间 token。
- **双流 MoT**：视频流初始化自 Wan2.2-5B（隐藏维度 3072，30 层），动作流同为 30 层但隐藏维度只有 768，约 3.5 亿参数，总参数约 53 亿。两流各自算 QKV，通过共享注意力交互；动作 token 先投影到视频维度参加注意力，再残差投回动作维度。
- **动作流初始化**：从预训练视频权重按维度插值初始化动作流，并乘缩放因子 `√(d_v / d_a)` 保持输出方差。论文说随机初始化会训练不稳定、收敛慢。
- **动作编解码**：动作编码器和解码器都是单层 MLP，隐藏维度 256；动作按训练集分位数归一化。
- **文本条件**：冻结的 T5 编码器，通过交叉注意力注入所有 token。

### 训练目标

- 视频分支：`L_dyn`，流匹配损失，条件里包含可能加噪的历史。
- 动作分支：`L_inv`，流匹配损失，条件包含加噪的历史和未来画面。
- 总损失：`L = L_dyn + λ · L_inv`，`λ = 1`。
- **Teacher forcing**：把交错视频-动作序列当一条长序列做因果下一 token 预测，但每个 token 预测的是流匹配速度场，不是离散 token；训练时用数据集里的真实 token 作为历史。作者认为机器人部署时本来就能拿到真实观测，这个假设比纯视频生成更合理。
- **噪声历史增强（Noisy History Augmentation）**：训练时 50% 概率对历史视频 token 加噪，加噪比例为 `s_aug ~ U[0.5, 1]`。这样推理时视频分支只需要去噪到 `s = 0.5` 或 `0.6`，动作分支仍从部分去噪的画面里解码动作，视频去噪步数减半。
- **变长 chunk 训练**：训练时 chunk 大小 `K` 在 [1, 4] 随机采样，部署时可自由选大块（少步数、省通信）或小块（更频繁闭环纠错）。
- **异步推理的前向动力学损失**：后训练时额外加一项 FDM 损失 `L_fdm`，让动作流/视频流学会在拿到真实反馈后重新预测当前帧，为异步执行提供锚点。

### 推理和异步部署

论文给出的推理设置：

| 项目 | 设置 |
|---|---|
| 视频去噪 | Euler 3 步，积分到 `s = 0.6` |
| 动作去噪 | Euler 10 步，积分到 `s = 1.0` |
| 视频 CFG | 5.0 |
| 动作 CFG | 1.0 |
| chunk 大小 | 部署用 `K = 4` |
| 加速 | KV 缓存复用历史 token |

**同步 vs 异步**：

- 同步：预测完视频和动作 → 执行 → 拿新观测 → 再预测，推理时机器人停着。
- 朴素异步：机器人执行当前动作块时，模型基于最近一次真实观测预测下一块。问题是视频生成模型倾向延续自己生成的视频隐变量，容易忽视新反馈，导致开环漂移；消融里朴素异步在 RoboTwin 上掉到 74.3%，长程任务掉到 32.9%。
- 论文的做法（FDM grounded async）：在执行当前动作块的同时，用最近的真实观测和刚执行的动作做一次**前向动力学预测**，算出"执行这个动作后世界应该长什么样"，用这次预测替换掉陈旧的预测缓存，再以它为条件预测下一块。这样既重叠了计算，又让模型回到真实反馈上。论文说异步和同步成功率相当，但任务完成时间是同步的约 2 倍快。

## 训练数据和训练配置

### 预训练语料

六类公开数据加内部示范，总计约 1.6 万小时机器人操作数据：

| 数据 | 说明 |
|---|---|
| AgiBot World | 移动操作机器人的多任务数据 |
| RoboMind | 多本体操作示范 |
| InternData-A1 | 大规模仿真数据 |
| OXE | 用 OpenVLA 选出的子集 |
| UMI Data | 手持夹爪采集的人类示范（不含 DexUMI），见 [UMI](../datasets/umi.md) |
| RoboCOIN | 跨本体双臂数据 |
| 内部数据 | 团队自采示范 |

**统一动作表示**：双臂、每臂 7 维末端位姿（位置 + 四元数）+ 7 维关节 + 1 维夹爪 = 15 维，双臂共 30 维；单臂本体关节不足 7 维补零。

### 预训练

- 1.4 万亿 token；AdamW，峰值学习率 1e-4，权重衰减 0.01，余弦退火带线性 warmup。
- bfloat16 mixed precision，梯度裁剪 2.0，CFG 文本 dropout 0.1。
- 序列最长打包到 1 万 token，用注意力掩码隔开不同 episode。
- 各数据源均匀采样；视频和动作都用 uniform SNR 采样器。

### 后训练

- **新平台适配**：最少 50 条示范就够。推荐学习率 1e-5 训 3K 步；算力紧张时 1e-4 训 1K 步也能用，稍差。
- **真实世界六个任务**：每个任务 50 条真机示范，1e-4 训 500 步，序列长度 15 万。
- **RoboTwin 2.0**：多任务设置，2500 条干净场景示范（每任务 50）+ 25000 条强随机化示范，训 50K 步，学习率 1e-5。
- **LIBERO**：每个套件 500 条示范，过滤失败回合，训 4K 步，学习率 1e-5。

## 评测结果

### 真实世界（六个任务，每个任务 50 条示范）

分三类：

- 长程：做早餐（Make Breakfast）、捡螺丝（Pick Screws）
- 精确：插管（Insert Tubes）、拆快递（Unpack Delivery）
- 可变形 / 关节物体：叠衣服（Fold Clothes）、叠裤子（Fold Pants）

论文用成功率和任务进度两个指标，六个任务都处于最好水平，明显超过 π0.5。作者给的解释：长程任务靠 KV 缓存保持记忆；精确任务靠共享隐空间的视觉-动作对齐；可变形物体靠视频预测提供物体动态的隐式引导。

论文没有在正文给出六个任务的逐项数字表格，只有曲线图。

### RoboTwin 2.0（50 个双臂任务）

| 方法 | Easy Horizon=1 | Hard Horizon=1 | Easy Horizon=2 | Hard Horizon=2 | Easy Horizon=3 | Hard Horizon=3 | Easy 平均 | Hard 平均 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| X-VLA | 81.6 | 82.5 | 59.3 | 55.9 | 61.2 | 66.0 | 72.9 | 72.8 |
| π0 | 66.5 | 61.6 | 66.1 | 54.7 | 61.6 | 50.2 | 65.9 | 58.4 |
| π0.5 | 85.1 | 80.2 | 79.3 | 73.0 | 78.6 | 67.4 | 82.7 | 76.8 |
| Motus | 91.0 | 90.6 | 85.2 | 80.9 | 85.0 | 84.2 | 88.7 | 87.0 |
| **LingBot-VA** | 94.18 | 93.56 | 90.35 | 86.95 | 93.22 | 93.28 | **92.93** | **91.55** |

任务步数越多，优势越大：Horizon=3 时比第二名高 8.2（Easy）和 9.1（Hard）个百分点。

### LIBERO（每个套件 1500 次试验）

| 方法 | Spatial | Object | Goal | Long | 平均 |
|---|---:|---:|---:|---:|---:|
| π0 | 96.8 | 98.8 | 95.8 | 85.2 | 94.1 |
| OpenVLA-OFT | 97.6 | 98.4 | 97.9 | 94.5 | 97.1 |
| X-VLA | 98.2 | 98.6 | 97.8 | 97.6 | 98.1 |
| **LingBot-VA** | 98.5 ± 0.3 | 99.6 ± 0.3 | 97.2 ± 0.2 | 98.5 ± 0.5 | **98.5** |

### 消融和记忆能力

- **异步 vs 同步**（RoboTwin Easy 平均）：FDM 锚定的异步 90.4，朴素异步 74.3，说明异步可以不掉点，但不加 FDM 锚定会严重开环漂移。
- **预训练 vs 直接用 Wan2.2 微调**（每任务 50 条示范、3K 步）：LingBot-VA 预训练模型 92.10（Easy）/ 91.12（Hard）；只用 Wan2.2 微调 Easy 平均 80.6。说明联合视频-动作预训练有作用。
- **动作流初始化**：论文有对比，插值初始化比随机初始化稳定（正文未给完整数字表）。
- **记忆专项**（项目页）：
  - 反复状态：先开右盒再关右盒、再开左盒。右盒开关前后外观一样，π0.5 无记忆无法区分而陷入循环，LingBot-VA 能靠历史完成。
  - 计数：盘子的来回擦拭 3 轮，每一步画面相似，π0.5 不会数数，LingBot-VA 靠历史记住做了几轮。

## 开源和运行

- 许可证 Apache 2.0。
- 发布节奏（README 新闻）：2026-01-29 代码和共享骨干权重；2026-02-17 后训练代码和数据集；2026-04-08 LIBERO 后训练与推理代码；2026-04-24 LIBERO-Long 权重。
- 权重：`robbyant/lingbot-va-base`、`robbyant/lingbot-va-posttrain-robotwin`、`robbyant/lingbot-va-posttrain-libero-long`；数据集：`robbyant/robotwin-clean-and-aug-lerobot`、`robbyant/libero-long-lerobot`。
- 环境：Python 3.10.16、PyTorch 2.9.0、CUDA 12.6；依赖 `diffusers==0.36.0`、`transformers==4.55.2`、flash-attn 等。
- 一个容易踩的坑：`attn_mode` 要手动改模型目录下的 `transformer/config.json`。训练用 `"flex"`，推理用 `"torch"` 或 `"flashattn"`；用错会直接报错。
- 推理支持单机（`evaluation/robotwin/launch_server.sh`）和多卡 server-client（`launch_server_multigpus.sh` + `launch_client.sh`），把模型进程和仿真环境进程分开，避免依赖冲突。
- 训练：`NGPU=8 CONFIG_NAME='robotwin_train' bash script/run_va_posttrain.sh`；LIBERO 改成 `CONFIG_NAME='libero_train'`。README 建议大 global batch（32 或 64），显存不够用梯度累积。
- 自定义数据需要先转成 LeRobot 格式，写 `meta/episodes.jsonl`（带动作分段文本描述），再用 Wan2.2 VAE 提取视频隐变量放到 `latents/` 目录。

## 局限

论文没有单列局限，从方法和实验能看到：

- **推理仍然生成视频**。虽然只去噪到 `s = 0.6`（3 步），每块仍然要过 5B 视频流和 350M 动作流，部署和延迟压力不小；论文没有在正文给出实时推理延迟的具体数字。
- **上下文和 KV 缓存会增长**。长轨迹下缓存和注意力开销增加；异步模式下论文主动丢弃 `t-1` 之前的历史，长时间记忆靠 FDM 锚定和预测内容维持，可能仍会随时间衰减。
- **动作维度写死为双臂 30 维**，单臂靠补零；非双臂、灵巧手、移动底盘需要另外改造。
- **预训练数据以已有机器人数据为主**，没有开源网页视频/人类视频的大规模视频预训练（论文强调的是视频扩散基座的先验，不是从视频数据学动力学）；"视频世界建模作为独立基础"的主张还需要更多数据源验证。
- **评估受限**：真实世界只有六个任务、每任务 50 条示范，平台单一；RoboTwin 消融主要在 Easy 设置；LIBERO 是单臂标准基准，和双臂真实任务之间存在域差距。
- **过拟合/漂移风险**：作者自己指出朴素异步会开环漂移，说明视频生成的时序平滑先验可能压过真实反馈，FDM 锚定是工程补丁而不是根治。
- **内部数据未公开**，1.6 万小时中的内部部分无法复现。

## 我的分析

- **核心架构贡献是把"块级自回归"用在视频-动作联合建模**。和 [Fast-WAM](fast-wam.md) 的掩码防泄漏、[Cosmos Policy](cosmos-policy.md) 的单次隐帧注入不同，LingBot-VA 选择完整走"预测未来再逆动力学"路线，并用因果注意力和 KV 缓存解决长程记忆。它证明了这种"慢"路线在长程任务上确实有收益：RoboTwin 步数越多领先越大。
- **三个工程技巧缺一不可**：
  - 噪声历史增强让视频只去噪一半，省一半视频步数；
  - FDM 锚定修正异步推理的陈旧预测，把朴素异步从 74.3 拉回 90.4；
  - 从视频权重插值初始化动作流，让 MoT 训练稳定。
  
  前两个直接对应部署痛点，第三个是训练细节里最容易被忽略但最影响收敛的。
- **统一动作空间是 30 维双臂，和 RDT-1B 的 128 维捷径不同**。动作频率 50 Hz、视频 12.5 Hz 的交错比例（1 帧 4 动作）是显式的时间对齐设计，比让模型自己学跨模态时间对应更稳定，也解释了它为什么适合双臂高频操作。
- **和 π0.5 的分工**：π0.5 是强 VLA 基线，靠海量多源数据预训练；LingBot-VA 靠视频扩散基座 + 自回归世界建模，在长程任务上超过 π0.5，但真实任务里 π0.5 在其他报告（如 Fast-WAM 真实叠毛巾）仍很强。两者路线的对比取决于任务是否长程、是否需要记忆。
- **开源复现门槛**：比 Cosmos Policy 低（不需要预测价值，不需要 best-of-N 规划），比 Fast-WAM 高（推理时要跑视频去噪）。8 卡训练、单卡推理可用，是 WAM 方向里比较适合动手的仓库。
- **值得验证的问题**：把 FDM 锚定换成显式滚动时域重编码、或者把视频去噪步数继续压到 1 步，会不会进一步拉低延迟；以及记忆是否真能跨百步以上不衰减。

## 相关笔记

- 论文：[LingBot-VA: Causal World Modeling for Robot Control](https://arxiv.org/abs/2601.21998)，2026-01-29
- 项目页：[technology.robbyant.com/lingbot-va](https://technology.robbyant.com/lingbot-va)
- 代码：[Robbyant/lingbot-va](https://github.com/Robbyant/lingbot-va)，Apache 2.0
- 模型：[Cosmos Policy](cosmos-policy.md)、[Fast-WAM](fast-wam.md)、[DreamZero](dreamzero.md)、[GR00T 2](groot2.md)、[π0.5](pi05.md)
- 专题：[WAM 概述](../topics/WAM概述.md)
- 数据集：[LIBERO](../datasets/libero.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)、[AgiBot World](../datasets/agibot-world.md)、[DROID](../datasets/droid.md)

## 来源

- 论文：[Causal World Modeling for Robot Control](https://arxiv.org/abs/2601.21998)，v1 2026-01-29，v2 2026-03-22；[HTML v2](https://arxiv.org/html/2601.21998v2)
- 项目页：[LingBot-VA](https://technology.robbyant.com/lingbot-va)
- 仓库：[Robbyant/lingbot-va](https://github.com/Robbyant/lingbot-va)，commit `7c6ffa9`，Apache 2.0
- 权重：[robbyant/lingbot-va-base](https://huggingface.co/robbyant/lingbot-va-base)；[lingbot-va-posttrain-robotwin](https://huggingface.co/robbyant/lingbot-va-posttrain-robotwin)；[lingbot-va-posttrain-libero-long](https://huggingface.co/robbyant/lingbot-va-posttrain-libero-long)
