---
type: topic
tags: [vla, open-source, selection, memory, latency, finetuning, license, lerobot, overview]
created: 2026-12-28
updated: 2026-12-28
---

# 开源 VLA 选型对比：显存、延迟、微调成本与许可证

想动手微调或部署一个开源 VLA，最常卡在四个问题：**我的显卡够不够、推理跟不跟得上控制频率、微调要多少数据和算力、许可证能不能商用**。这篇专题基于本仓库的模型、代码和评测笔记，把主要开源 VLA 放在同一张表里对比。

先说口径：

- 所有数字来自各笔记标注的论文/模型卡/README（2026-12-25/26 前后版本）或笔记中记录的冒烟测试；**我没有系统复现这些模型**（唯一例外是 [SmolVLA](../models/smolvla.md) 里记录的 M4 Pro 200 步冒烟，见对应笔记）。
- 显存/延迟会随 batch、相机路数、分辨率、精度、动作块长度、去噪步数、是否 `torch.compile`/TensorRT 大幅变化；表里的数字只能当**下限参考**，正式选型一定要在自己的任务和卡上测。
- 「开源」要拆成代码、权重、数据、tokenizer 四件事；还要区分**代码许可证**与**权重许可证**（两者经常不同）。

## 一、先给结论：按预算和目的选

| 场景 | 优先看 | 理由 |
|---|---|---|
| **第一次跑通（个人/学习）** | [SmolVLA](../models/smolvla.md) + [LeRobot](../code/lerobot.md)，或 [openpi](../code/openpi.md) 的 `pi05_libero` | SmolVLA 450M、Apache-2.0、单卡可训；openpi 8 GB 推理、22.5 GB LoRA，LIBERO 配置现成 |
| **只有 8–16 GB 显存做推理** | π0.5（openpi，8 GB+）、GR00T N1.7（16 GB+）、OpenVLA-OFT（推理约 16–18 GB）、SmolVLA（消费级/CPU 宣称，实测待测） | 见「按显存预算」表；OpenVLA 原始仓库未给统一推理显存下限 |
| **24 GB 单卡微调** | π0.5 LoRA（22.5 GB+）；RDT-1B 用预计算 T5 嵌入或 RDT-170M；GR00T N1.5/1.6 非商用（若接受） | OpenVLA LoRA 最低约 27 GB 起、OFT batch1 约 25 GB，24 GB 风险高 |
| **40–80 GB 单卡/多卡微调** | GR00T N1.7（40 GB+）、OFT（batch 8 约 62 GB/GPU）、openpi 全量（70 GB+）、OpenVLA LoRA（27–72 GB） | 见各仓库微调章节 |
| **单臂、小数据（10–100 条演示）** | ACT / Diffusion Policy（非 VLA 基线）、SmolVLA、OFT | 小数据行为克隆往往比大 VLA 更省事；见 [ACT](../code/act.md)、[Diffusion Policy](../papers/2023-diffusion-policy.md) |
| **双臂/高动态任务** | OpenVLA-OFT（ALOHA 25/50 Hz 动作块）、RDT-1B（ALOHA 6K 数据微调）、π0.5（跨本体双臂数据） | 原始 OpenVLA 约 6 Hz 单步，做不了 50 Hz 双臂 |
| **要跨本体泛化/新本体迁移** | π0.5（9 种机器人配置归一化统计）、GR00T N1.7（本体标签 + 新本体 modality config）、OFT（多视角 + proprio） | 数据和接口成熟度更高 |
| **需要真正商用/闭源分发** | SmolVLA（Apache-2.0）、Octo/RDT（MIT）、GR00T N1.7（代码 Apache-2.0，权重 NVIDIA Open Model License，需确认仓库 LICENSE 文件）、MolmoAct 2（开源范围最全，但许可证以模型卡为准） | 务必逐项核对代码/权重/数据/底模许可；GR00T N1.5/N1.6 权重非商用；OpenVLA 权重受 Llama 2 许可约束；openpi 权重含 PaliGemma/Gemma 条款 |
| **不做本地部署、只调用能力** | π0.6/π0.7/π1、Gemini Robotics 等闭源模型（API/合作） | 不能下载权重，和「开源选型」是两条路 |

**一句话建议**：学习和小任务从 SmolVLA/LeRobot 或 openpi π0.5 开始；需要语言泛化和生态选 π0.5/GR00T N1.7/OFT；双臂高精度看 OFT 的 ALOHA 配置、RDT-1B 或 π0.5；研究动作头/离散 token 看 OpenVLA/OFT/Octo；商用前先算许可证，再算显存。

## 二、候选清单总表

| 模型 / 仓库 | 参数与结构 | 推理显存（参考） | 速度 / 延迟（参考） | 微调显存与成本 | 代码 / 权重许可证 | 适合与注意 |
|---|---|---|---|---|---|---|
| [SmolVLA](../models/smolvla.md)（LeRobot 内置） | 450M（VLM 冻结 + ~100M 流匹配动作专家） | 论文未给下限；称可消费级 GPU/CPU；笔记 M4 Pro 冒烟 MPS 内存约 1.3 GB | 输出 50 步动作块；M4 Pro MPS 冒烟 50 步块约 0.20 秒；论文未给标准延迟 | 默认只训动作专家 + 状态投影；2 万步单卡 A100（batch 64）约 4 小时；LIBERO 论文用 10 万步 | 代码与 `lerobot/smolvla_base` 权重 Apache-2.0；底座 SmolVLM2-500M Apache-2.0 | 首次动手、SO100/SO101 小机器人；只来自单一本体 SO100 社区数据，跨本体泛化弱；无官方延迟/显存基准 |
| [OpenVLA](../papers/2024-openvla.md) / [code/openvla](../code/openvla.md) | 7B（Llama 2 7B + DINOv2/SigLIP + MLP），离散动作 token | 仓库未给统一推理下限（7B 级，需按配置自测） | 单步自回归 7 token，RTX 4090 约 6 Hz | LoRA 1.4% 参数，A100 10–15 小时；b=16 约 72 GB，降 batch/梯度累积最低约 27 GB | 代码 MIT；权重基于 Llama 2，受 Llama 2 Community License 约束 | 读论文/理解离散 token 基线；仓库 2025-03 后基本停更、无动作块，不建议做新项目起点（官方推荐 OFT） |
| [OpenVLA-OFT](../code/openvla-oft.md) | 基于 OpenVLA 7B：连续动作头（L1 回归/扩散）+ 并行解码动作块 + proprio/FiLM | 推理约 16 GB（LIBERO）/ 18 GB（ALOHA） | 官方称相对 OpenVLA 约 25–50×；ALOHA 25 Hz 块长 25、50 Hz 块长 50（约每秒一次推理） | 训练 27–80 GB（b=8/GPU 约 62 GB，b=1 约 25 GB）；LIBERO 默认 20 万步、LoRA r=32；需作者 fork 的 transformers | 仓库标注 MIT；基于 OpenVLA 权重，底模仍受 Llama 2 许可约束 | 从 OpenVLA 升级的首选；支持多视角、proprio、FiLM（OFT+）；注意同卡训练同卡评测、平台常量按脚本名猜、LIBERO 用 `no_noops` 数据 |
| [openpi](../code/openpi.md)（π0 / π0-FAST / π0.5） | π0.5 约 3.3B（PaliGemma 主干 + 300M 动作专家，流匹配） | 推理 8 GB+（官方 README，RTX 4090 参考） | 真机控制 50 Hz；论文未报告推理延迟；KV cache 缓存图像/语言前缀 | LoRA 22.5 GB+（`gemma_2b_lora`）；全量 70 GB+；`pi05_libero` 3 万步（batch 256）；对比：π0-FAST DROID 微调 8×H100 约 2 天（batch 256，10 万步） | 代码 Apache-2.0；权重可下载 π0/π0-FAST/π0.5，但使用 PaliGemma/Gemma 权重需守 Gemma 许可（仓库有 `LICENSE_GEMMA.txt`） | 跨本体语言泛化、有 JAX/PyTorch 两套实现和 WebSocket 部署；π0.6 起闭源；不支持 π0-FAST 微调的某些特性（如 FSDP/EMA，以 README 为准）；需 p0.5 的 norm_stats 匹配目标动作空间 |
| [GR00T N1.7](../models/groot-n17.md) / [Isaac-GR00T](../code/isaac-groot.md) | 3B：Cosmos-Reason2-2B VLM + 流匹配 DiT 动作头，相对动作，最多 40 步（常用 8–16） | 推理 16 GB+ | 4 步去噪、1 相机：H100 85.8 ms/11.7 Hz（PyTorch）→48.6 ms/20.6 Hz（compile）→27.9 ms/35.9 Hz（TensorRT）；L40 128.3/69.0/38.4 ms；Jetson Thor 144.9/128.4/93.8 ms | 微调 40 GB+（推荐 H100/L40）；b=1 每步 H100 115.5 ms、L40 190.5 ms、RTX PRO 6000 119.3 ms；最大本地 batch 409/213/502 | 代码 Apache-2.0；权重 NVIDIA Open Model License（N1.7 允许商用），但 HF 仓库 `LICENSE` 文件仍是旧非商用版，商用前需向 NVIDIA 确认；N1.5/N1.6 权重非商用 | 新本体迁移有 `NEW_EMBODIMENT`/`modality.json`/LeRobot 格式；TensorRT 支持 Jetson；微调和推理版本/依赖变动快；无公开成功率，模型卡只列评测场景 |
| GR00T 2（对比，截至 2026-12-25 未发布代码权重） | 14B（Lightning 2B） | 未公布 | Lightning：RTX 5090 约 38 ms、Jetson Thor 约 124 ms | 项目页称 LoRA 单张 RTX 5090、每任务 3 分钟数据 + 30 分钟微调 | 截至 2026-12-25 项目页写「代码 12 月可用」，无仓库/权重/许可证 | 先观望，不要把其项目页数字当作现在能复现的基线 |
| [MolmoAct 2](../models/molmoact2.md) | 未在笔记中记录总参数；Molmo 2-ER 骨干 + flow-matching 动作专家，KV-cache 逐层条件 | 未记录显存下限；LeRobot 集成 | LIBERO 环境 1×H100：base 约 180 ms/次，Think 约 790 ms；前作约 6,700 ms | 论文/博客称权重、代码、训练数据、tokenizer 全开（含 OpenFAST 动作 tokenizer、720 小时双臂 YAM 数据）；训练成本未公开 | 开源范围最全，但笔记未抄录具体许可证，商用前查 HF 模型卡/仓库 | 双臂、需要开源数据资产（BimanualYAM）与动作分词器；180 ms 仍需注意不是闭环连续控制；论文对比口径混合，数据不能简单跨表比 |
| [Octo](../code/octo.md) | 93M（Octo-Base）/ 27M（Small），Transformer + 扩散动作头，输出 4 步动作块 | 未记录；推理模型很小 | RTX 4090：Base 13 it/s、Small 17 it/s（4 步块） | 预训练约 1.2 TB OXE + TPU pod，个人复现不现实；仓库提供新观测/新动作空间模块化微调示例 | 代码 MIT；权重 MIT | 研究模块化策略/动作头实验田；2024-07 后停更、能力弱于新一代 VLA，适合当基线或学习材料 |
| [RDT-1B](../code/rdt.md) | 1B（另有 170M 小版），Diffusion Transformer，统一状态/动作向量，输出 64 步 | 未直接给；<24 GB 卡需预计算 T5 语言嵌入，否则加载 T5-XXL 易 OOM | 训练 1000 步扩散、推理只需 5 步；未给标准延迟 | 6K 条 ALOHA 自采数据可微调到新本体；建议至少 15 万步；预训练要 ≥400 GB 磁盘 buffer；170M/ZeRO-3/8-bit Adam/量化/梯度累积可降显存 | 代码、权重、数据均 MIT | 双臂（ALOHA）、单机可微调的 1B 扩散策略；非严格意义上的语言条件 VLA（随机位姿条件）；RoboTwin 2.0 上曾排第二（不含 DP3）；T5 是主要显存瓶颈 |
| [LingBot-VA](../models/lingbot-va.md)（WAM，不是纯 VLA） | 约 5.3B（Wan2.2-5B 视频流 + ~350M 动作流），自回归视频-动作世界模型 | 未给 | 推理仍生成视频（去噪到 s=0.6，3 步），部署压力大；论文未给实时延迟 | 后训练示例 8 GPU；权重/数据/代码开放 | Apache-2.0（代码、权重、数据、后训练代码） | 想尝试开源世界动作模型/带记忆的长程任务；作为实时 VLA 替代要谨慎测延迟 |
| [ACT](../code/act.md) / [Diffusion Policy](../papers/2023-diffusion-policy.md)（非 VLA 基线） | ACT 为 CVAE+Transformer 动作块；DP 为扩散策略 | 很轻量，消费级 GPU 可跑 | ACT 默认 50 Hz 控制（ALOHA 配置）；无语言泛化 | 50 条级别演示即可出结果；MIT | ACT 仓库 MIT | 小数据单任务基线；不理解语言；研究 VLA 前的对照 |

> 说明：上表「推理约 16 GB」等为仓库/社区参考值，不是统一基准；OpenVLA 原始仓库 README 只明确 LoRA 训练显存（72 GB/最低 27 GB），没有给统一推理下限。

## 三、按显存预算看

| 显存 | 能做什么（按较保守的说法） |
|---|---|
| 8 GB | π0.5 推理（openpi README：8 GB+）；SmolVLA 推理（论文称消费级/CPU，具体需自测）；小模型/ACT |
| 12–16 GB | GR00T N1.7 推理（16 GB+）；OpenVLA-OFT 推理（约 16–18 GB，边缘）；SmolVLA 推理 |
| 24 GB | π0.5 LoRA（22.5 GB+）；RDT-1B 预计算 T5 或 170M；OFT 仅 batch 1 且约 25 GB 起（24 GB 不保证）；OpenVLA LoRA 最低 27 GB（24 GB 不够） |
| 32–48 GB | OpenVLA LoRA（27 GB 起，b=16 72 GB）；GR00T N1.7 微调 40 GB+；OFT 中等 batch；openpi LoRA 宽裕 |
| 80 GB | openpi 全量微调 70 GB+；OFT b=8/GPU 约 62 GB；GR00T N1.7 微调推荐 H100/L40 |

## 四、延迟：为什么不能只看一个 Hz 数字

延迟由几部分组成：**前置编码（图像/语言）+ 动作去噪/解码 + 后处理 + 通信**。各模型公开口径不同：

- **OpenVLA**：7B + 自回归 7 个动作 token，RTX 4090 约 **6 Hz**（bf16，无编译/投机解码）；这是「单步、无动作块」的延迟。
- **OpenVLA-OFT**：连续动作头 + 并行解码，一次前向出一整块动作（LIBERO 块长 8，ALOHA 25/50），官方称相对 OpenVLA **快约 25–50 倍**；但实际控制频率仍取决于块长和推理时间。
- **π0.5**：真机控制 50 Hz，但论文没有报告推理延迟；openpi 用 KV cache 只算动作专家，延迟要按自己的 batch、去噪步数（默认 10）和硬件测。
- **GR00T N1.7**：数据最全的公开表（4 步去噪、1 路相机、batch 1）：H100 PyTorch **85.8 ms** → compile 48.6 ms → TensorRT **27.9 ms**；L40 128.3 → 69.0 → 38.4 ms；Jetson AGX Thor 144.9 → 128.4 → 93.8 ms；Jetson Orin 342.8 → 217.0 → 216.5 ms（Orin 仅动作头用 TensorRT）。说明**编译/TensorRT**和**设备**能把延迟差 3–4 倍。
- **GR00T 2 Lightning**（未发布）：项目页称 RTX 5090 **38 ms**、Jetson Thor 124 ms，每次生成约 1.6 秒动作由 SONIC 50 Hz 执行——待代码/权重发布后再验证。
- **MolmoAct 2**：LIBERO、1×H100，base **180 ms/次**、Think **790 ms/次**；比前作 6.7 秒快 8.5–37 倍，但仍不是连续闭环控制。
- **Octo**：4090 上 Base 13 it/s、Small 17 it/s（每次输出 4 步动作块）。
- **SmolVLA**：一次输出 50 步块；M4 Pro MPS 冒烟约 0.20 秒/块（非标准基准）；论文同步 78.3% / 异步 73.3%，60 秒内抓放 9 次 → 19 次，说明异步刷新动作块能显著提吞吐，但可能掉成功率。
- **RDT-1B**：1000 步训练、5 步推理；延迟取决于 batch、是否预计算 T5 和采样步数。
- **LingBot-VA**：推理仍要生成视频帧（3 步去噪到 s=0.6，5B 视频流 + 350M 动作流），论文未给实时延迟数字，部署前需要实测。

**动作块 + 异步/延迟补偿**是让 VLA 真正跑到控制频率的关键：见 [LeRobot 深度阅读](../code/lerobot-deep.md) 的 sync / RTC 机制（后台线程预测下一块、按实测延迟裁剪/续接，处理观测年龄/动作饥饿）。只看模型单次推理延迟不够，还要看「每秒能闭环多少次」和「块内开环误差」。

## 五、微调成本与数据

| 模型 | 数据格式 / 数据要求 | 微调方式与时间参考 | 关键坑 |
|---|---|---|---|
| OpenVLA | RLDS / OXE 风格；新数据集要改 `configs.py`/`transforms.py` 或自定义 PyTorch Dataset | LoRA 1.4% 参数，单 A100 10–15 h；全量微调多卡 FSDP | `unnorm_key` 必须匹配；`openvla-7b` 预训练已覆盖 LIBERO，需开 `--image_aug True`；锁死 transformers/timm/tokenizers 版本 |
| OpenVLA-OFT | 同上；LIBERO 用 `no_noops` 数据；ALOHA 需预处理 + 设置 `NUM_ACTIONS_CHUNK` | 默认 LoRA r=32、batch 8、20 万步；可合并 LoRA 保存 | 同卡训练同卡评测；`constants.py` 靠脚本名猜平台；换 GPU 可能掉点 |
| openpi（π0.5） | LeRobot 格式；图像固定三个键（base/left_wrist/right_wrist），224×224 | 支持 LoRA（`gemma_2b_lora`）；`pi05_libero` 3 万步 batch 256；π0-FAST DROID 8×H100 约 2 天 | 动作空间定义需与预训练一致才能复用 9 种统计量；Docker/GPU 环境（JAX 或 PyTorch）；π0-FAST 部分训练特性不支持 |
| GR00T N1.7 | LeRobot 格式 + `modality.json`；新本体用 `NEW_EMBODIMENT` / `register_modality_config` | 微调 40 GB+；H100 b=1 115.5 ms/step；数据加载 `fast_sharded_dataset` 声称比旧 loader 快约 5 倍（8×H100 BridgeV2） | `--execution-horizon` 不是预测长度；GB300/Triton 冲突；VLM/DiT 导出 TensorRT 分块；版本变化快 |
| SmolVLA | LeRobot 数据集，SO100/SO101 社区数据 | 默认仅训动作专家；2 万步单 A100 batch64 约 4 小时；LIBERO 论文 10 万步 | 冻结 VLM 导致跨本体/新知识适配有限；归一化 stats 要跟数据集对齐；无官方延迟基准 |
| MolmoAct 2 | LeRobot 集成；BimanualYAM/DROID 子集/SO100-101 数据 | 开源数据/代码/权重/OpenFAST；训练成本未公开 | 全开但规模/算力大；Think 版延迟 790 ms；评测口径混合 |
| RDT-1B | HDF5 自采数据，64 步动作，T5 语言编码 | 6K ALOHA 演示微调；建议 ≥15 万步；400 GB 磁盘仅预训练需要 | T5-XXL 显存大（<24 GB 预计算嵌入）；`base.yaml` 结构不能改；数据预处理脚本多 |
| Octo | OXE 轨迹；新本体替换 tokenizer/动作头 | 微调示例现成，预训练需 1.2 TB 数据 + TPU pod | 仓库停更；模型仅 93M，语言能力有限 |

**数据复用**：
- openpi 的 `docs/norm_stats.md` 给出 9 种机器人配置（ALOHA、DROID 版 Franka、UR5e、ARX 等），动作空间定义一致时可复用预训练统计量；自己数据则应使用自己的 stats，别混用。
- OpenVLA/OFT 的 `unnorm_key` 与数据统计量存在 checkpoint 里，换数据集会直接导致动作尺度错误。
- 微调数据量：小任务通常 **10–100 条演示**即可（ACT/DP/SmolVLA/OFT 的 LIBERO/ALOHA 流程），但跨本体/长程/多语言泛化需要大规模预训练（π0.5 1 万小时级、GR00T N1.7 2,160 万数据点/13 数据集）；数据规模与多样性关系见 [数据专题](data.md)。

## 六、许可证：代码 ≠ 权重，商用前逐项核对

| 模型 / 仓库 | 代码 | 权重 | 商用提醒 |
|---|---|---|---|
| SmolVLA / LeRobot | Apache-2.0 | Apache-2.0 | 三者（代码、权重、底模 SmolVLM2）均 Apache-2.0，最省心；但数据来自社区，第三方数据许可需单独看 |
| OpenVLA | MIT | Llama 2 Community License（底模） | Llama 2 许可有用户数与用途条款，不等于 MIT；衍生权重同受约束 |
| OpenVLA-OFT | MIT | 基于 OpenVLA 7B（Llama 2 许可） | 仓库标 MIT，但底模许可仍需确认；企业分发前核对 HF checkpoint 模型卡 |
| openpi（π0/π0-FAST/π0.5） | Apache-2.0 | 可下载；含 PaliGemma/Gemma 权重 | 需遵守 Gemma 许可（仓库 `LICENSE_GEMMA.txt`）；π0.6 起闭源/API |
| GR00T N1.7 | Apache-2.0 | NVIDIA Open Model License（允许商用） | 模型卡与开发者页称允许商用，但 HF 仓库 `LICENSE` 仍是旧非商用版本，商用前向 NVIDIA 确认；N1.5/N1.6 权重非商用 |
| GR00T 2 | 未发布 | 未发布 | 2026-12-25 项目页仅称代码 12 月可用，无许可证 |
| MolmoAct 2 | 开源（许可证以仓库为准） | 开源（许可证以模型卡为准） | 论文/博客称权重/代码/数据/tokenizer 全开；商用前查 HF 模型卡具体条款 |
| Octo | MIT | MIT | 可商用，但注意 2024-07 后未更新 |
| RDT-1B | MIT | MIT | 代码/权重/数据均 MIT，商用友好 |
| LingBot-VA | Apache-2.0 | Apache-2.0 | 权重/数据/后训练代码开放；是 WAM，不是传统 VLA |
| ACT / Diffusion Policy | MIT（ACT 仓库） | 同仓库训练产物 | 轻量基线，无语言能力 |
| π0.6 / π0.7 / π1、Gemini Robotics | 未开放 | 未开放 | 只能通过 API/合作获取；不能本地微调部署 |
| 数据集（如 Fourier ActionNet） | 工具链 Apache-2.0 | 数据 CC BY-NC-SA 4.0 | 非商用数据，商用需另找许可或自采；各数据集许可见对应笔记 |

## 七、怎么选：五步决策清单

1. **先确定硬约束**：目标本体（单臂夹爪 / 双臂 / 人形 / 灵巧手）、控制频率（通常 10–50 Hz，动态任务更高）、推理延迟预算、显卡显存、是否必须商用闭源分发。
2. **数据量与格式**：少于 100 条演示的单任务 → ACT/DP/SmolVLA/OFT 小数据微调；已有 LeRobot 数据集 → SmolVLA/GR00T/openpi/MolmoAct 2/π0.5；HDF5 自采 → RDT-1B 或 ACT；需要跨本体泛化 → π0.5/GR00T N1.7/OFT（多本体数据预训练）。
3. **任务结构**：单臂桌面 → π0.5/OFT/OpenVLA（理解结构）；双臂 → OFT ALOHA、RDT-1B、π0.5、MolmoAct 2；带记忆/世界模型 → 另看 [WAM 专题](world-model-wam.md)（LingBot-VA 等），别把 WAM 当普通 VLA 的性能/延迟口径比较。
4. **算力账**：算推理下限、LoRA 训练显存、全量训练显存；留 20–30% 余量；考虑 TensorRT/torch.compile、动作块长度、异步/延迟补偿（LeRobot RTC）。
5. **许可与可复现性**：查代码 + 权重 + 数据 + 底模四层许可；确认论文/仓库版本、commit、依赖；看有没有第三方复现或统一评测结果，别只看论文表。

## 八、复现和评测注意事项

- **固定环境**：OpenVLA 明确依赖 Python 3.10.13 / PyTorch 2.2.0 / flash-attn 2.5.5 等；OFT 提醒同卡训练同卡评测；这些仓库的版本锁死很重要。
- **动作/归一化/预处理**：动作范围、通道顺序、图像旋转（LIBERO 第三人称图可能上下翻转）、相机命名、`unnorm_key`、数据集 stats 是最高频的报错来源；参见 [评测专题](eval.md) 的 8 条「基准分数不能直接对应真机」。
- **延迟测量要写清**：batch、相机数、分辨率、去噪步数、是否编译/TensorRT、是否包含通信与前后处理、块长、是否异步/RTC；不然数字没有可比性。
- **小模型冒烟再上大模型**：先用 SmolVLA + LeRobot 的 SO100 任务或 openpi 的 LIBERO 配置跑通环境，再换自己的机器人；节省踩依赖坑的时间。
- **检查训练数据泄漏**：`openvla-7b` 预训练数据已包含 LIBERO，LIBERO 微调/评测要开图像增强并谨慎解读高分。

## 九、局限与未解问题

- **没有统一基准**：各模型报告的任务、评测次数、微调数据、硬件都不同；本表的显存/延迟数字来自不同来源的 README/模型卡，不能当作同一测试协议下的排名。
- **信息时效**：仓库更新很快（GR00T 1.5→1.7→2 不到两年、π0→π1 一年）；许可证、权重开放情况、排名都会变；本笔记是 2026-12-28 快照，引用前核对官方仓库/模型卡。
- **许多数字未独立复现**：包括 GR00T N1.7 的速度表（官方模型卡）、MolmoAct 2 的 180 ms（论文）、OFT 的 25–50×（官方）、SmolVLA 的 MPS 0.20 秒（个人冒烟），缺少第三方统一测试。
- **显存/延迟受配置影响极大**：batch、分辨率、视频/多视角、去噪步数、动作块长度、精度、编译、硬件可让结果差几倍。
- **开源范围差异大**：有的全开（MolmoAct 2、RDT、LingBot-VA、SmolVLA），有的只开旧版本（π0.5 及以前）或代码开放但权重许可收紧（GR00T N1.5/1.6、OpenVLA 权重），还有只发演示的（GR00T 2、π0.7、π1、Gemini Robotics）。
- **数据许可容易被忽略**：模型权重可商用 ≠ 训练/微调数据可商用；使用公开数据集（如 ActionNet 的 CC BY-NC-SA 4.0）需逐项核对。

## 相关笔记

- 模型：[SmolVLA](../models/smolvla.md)、[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[π0.7](../models/pi07.md)、[π1](../models/pi1.md)、[GR00T N1.7](../models/groot-n17.md)、[GR00T 2](../models/groot2.md)、[MolmoAct 2](../models/molmoact2.md)、[LingBot-VA](../models/lingbot-va.md)、[OpenVLA 论文](../papers/2024-openvla.md)
- 代码：[openpi](../code/openpi.md)、[OpenVLA](../code/openvla.md)、[OpenVLA-OFT](../code/openvla-oft.md)、[Isaac-GR00T](../code/isaac-groot.md)、[Octo](../code/octo.md)、[RDT-1B](../code/rdt.md)、[ACT](../code/act.md)、[LeRobot](../code/lerobot.md)、[LeRobot 深度阅读](../code/lerobot-deep.md)
- 数据集与评测：[LIBERO](../datasets/libero.md)、[LIBERO-Plus](../datasets/libero-plus.md)、[SimplerEnv](../code/simpler-env.md)、[vla-evaluation-harness](../code/vla-evaluation-harness.md)、[评测专题](eval.md)
- 其他专题：[VLA 概述](vla.md)、[VLA 的动作输出方式](action-output.md)、[数据](data.md)、[世界模型与 WAM 的关系](world-model-wam.md)、[公司技术路线对比](company-routes.md)

## 来源

本笔记是仓库内模型/代码/评测笔记的横向整理，数字与条款均转引自：

- SmolVLA（arXiv 2506.01844，v1；LeRobot 0.7.2，commit `9f44766`）；OpenVLA（arXiv 2406.09246；`openvla/openvla` main `c8f03f4`）；OpenVLA-OFT（arXiv 2502.19645；`moojink/openvla-oft` main `e4287e9`）；openpi（`Physical-Intelligence/openpi` commit `215abfb`；π0 arXiv 2410.24164、π0.5 arXiv 2504.16054）；GR00T N1.7（`NVIDIA/Isaac-GR00T` commit `83485ee`，模型卡 `nvidia/gr00t-n17`）；GR00T 2（NVIDIA 项目页/官方博客，2026-11，尚未发布代码权重）；MolmoAct 2（arXiv 2605.02881）；Octo（`octo-models/octo` commit `241fb35`）；RDT-1B（arXiv 2410.07864；`thu-ml/RoboticsDiffusionTransformer` commit `cd79363`）；LingBot-VA（arXiv 2601.21998v2）；ACT（`tonyzhaozh/act` commit `742c753`）。
- 各模型/代码笔记的「来源」与「许可证和算力需求」小节保留了更细的日期、commit 和原始链接；本表为 2026-12-28 汇总，不是法律意见，商用许可以官方文件为准。
