# 未来计划

这里跟踪准备读、准备写笔记的论文、模型、代码、数据集与工具。清单来自 [DravenALG/awesome-rua-vla-wam](https://github.com/DravenALG/awesome-rua-vla-wam) 中带 **⭐️** 标记的全部条目，抓取自 2026-12-25 的 `main` 分支 README。

- 上游 README 共有 108 条星标记录，跨分类重复的合并后为 **98 项**。
- 分类沿用上游 README；跨分类条目只列在第一个分类下，并标注"另见"。
- 标记：`[ ]` 待读/待写；`[x]` 本仓库已有相关笔记，链接指向现有笔记。
- 进度：**2026-12-25 已全部完成（98/98）**，笔记均未运行代码或复现实验。
- 学习优先级和动手计划见 [roadmap.md](roadmap.md)。

| 分类 | 条目数 | 已有笔记 | 待办 |
|---|---:|---:|---:|
| 机器人智能体（RUA） | 9 | 9 | 0 |
| VLA 模型 | 17 | 17 | 0 |
| 世界动作模型（WAM） | 20 | 20 | 0 |
| 世界模型（World Models） | 6 | 6 | 0 |
| 策略（Policies） | 10 | 10 | 0 |
| 运动控制（Locomotion） | 3 | 3 | 0 |
| 潜在动作模型（LAM） | 5 | 5 | 0 |
| 人类动作预训练（HAP） | 3 | 3 | 0 |
| 机器人数据集 | 4 | 4 | 0 |
| 第一人称人类数据 | 4 | 4 | 0 |
| 评测基准与仿真环境 | 11 | 11 | 0 |
| 物理引擎 | 3 | 3 | 0 |
| 软件与硬件 | 3 | 3 | 0 |
| **合计** | **98** | **98** | **0** |

## 建议优先（结合现有路线）

- [x] **π0**（2024）：已完成（模型笔记）：[models/pi0.md](models/pi0.md)。
- [x] **RT-2**（2023）：阶段 1 基础节点，VLA 概念来源。已完成（论文笔记）：[papers/2023-rt2.md](papers/2023-rt2.md)。
- [x] **Diffusion Policy**（2023）：阶段 1 基础节点，扩散动作头起点。已完成（论文笔记）：[papers/2023-diffusion-policy.md](papers/2023-diffusion-policy.md)。
- [x] **π*0.6 / π0.7**：阶段 2 闭源主线后续，已完成：[models/pistar06.md](models/pistar06.md)、[models/pi07.md](models/pi07.md)。
- [x] **FAST**（2025）：π0 系列动作 tokenizer，已完成（论文笔记）：[papers/2025-fast.md](papers/2025-fast.md)。
- [x] **SimpleVLA-RL**（2025）：VLA 强化学习后训练的代表开源实现，已完成（论文 + 代码笔记）：[papers/2025-simplevla-rl.md](papers/2025-simplevla-rl.md)。
- [x] **Cosmos Policy / Fast-WAM / Lingbot-VA**（2026）：WAM 新分支，均已完成：[models/cosmos-policy.md](models/cosmos-policy.md)、[models/fast-wam.md](models/fast-wam.md)、[models/lingbot-va.md](models/lingbot-va.md)。
- [x] **RoboTwin 2.0 / LIBERO-Plus / RoboCasa**：评测基准，均已完成：[datasets/robotwin-2.md](datasets/robotwin-2.md)、[datasets/libero-plus.md](datasets/libero-plus.md)、[datasets/robocasa.md](datasets/robocasa.md)。
- [x] **DROID / AgiBot World**：数据集专题缺的两块，均已完成：[datasets/droid.md](datasets/droid.md)、[datasets/agibot-world.md](datasets/agibot-world.md)。
- [x] **SONiC**（2025）：GR00T-WholeBodyControl，人形整身控制。已完成（模型笔记）：[models/sonic.md](models/sonic.md)。
- [x] **UMI**（2024）：手持夹爪与数据采集硬件路线。已完成：[datasets/umi.md](datasets/umi.md)。

## 全部条目

### 机器人智能体（RUA）（9）

- [x] **Code as Policies**（2022）：已完成（论文笔记）：[papers/2022-code-as-policies.md](papers/2022-code-as-policies.md) · [论文](https://arxiv.org/abs/2209.07753) · [项目页](https://code-as-policies.github.io) · [代码](https://github.com/google-research/google-research/tree/master/code_as_policies)
- [x] **X-Harness**（2026）：已完成（论文笔记）：[papers/2026-x-harness.md](papers/2026-x-harness.md) · [论文](https://arxiv.org/abs/2611.34778) · [项目页](https://google-research.github.io/x-as-policies/) · [代码](https://github.com/google-research/x-as-policies)
- [x] **PEAR**（2026）：已完成（论文笔记）：[papers/2026-pear.md](papers/2026-pear.md) · [论文](https://arxiv.org/abs/2611.18562) · [项目页](https://mit-han-lab.github.io/pear-blog/) · [代码](https://github.com/mit-han-lab/pear)
- [x] **ReKep**（2024）：已完成（论文笔记）：[papers/2024-rekep.md](papers/2024-rekep.md) · [论文](https://arxiv.org/abs/2409.01652) · [项目页](https://rekep-robot.github.io) · [代码](https://github.com/huangwl18/ReKep)
- [x] **VoxPoser**（2023）：已完成（论文笔记）：[papers/2023-voxposer.md](papers/2023-voxposer.md) · [论文](https://arxiv.org/abs/2307.05973) · [项目页](https://voxposer.github.io) · [代码](https://github.com/huangwl18/VoxPoser)
- [x] **ProgPrompt**（2022）：已完成（论文笔记）：[papers/2022-progprompt.md](papers/2022-progprompt.md) · [论文](https://arxiv.org/abs/2209.11302) · [项目页](https://progprompt.github.io/) · [代码](https://github.com/NVlabs/progprompt-vh)
- [x] **Inner Monologue**（2022）：已完成（论文笔记）：[papers/2022-innermonologue.md](papers/2022-innermonologue.md) · [论文](https://arxiv.org/abs/2207.05608) · [项目页](https://innermonologue.github.io/)
- [x] **SayCan**（2022）：已完成（论文笔记）：[papers/2022-saycan.md](papers/2022-saycan.md) · [论文](https://arxiv.org/abs/2204.01691) · [项目页](https://say-can.github.io/) · [代码](https://github.com/google-research/google-research/tree/master/saycan)
- [x] **Zero-Shot Planner**（2022）：已完成（论文笔记）：[papers/2022-zero-shot-planner.md](papers/2022-zero-shot-planner.md) · [论文](https://arxiv.org/abs/2201.07207) · [项目页](https://wenlonghuang.com/language-planner/) · [代码](https://github.com/huangwl18/language-planner)

### VLA 模型（17）

- [x] **RT-2**（2023）：已完成（论文笔记）：[papers/2023-rt2.md](papers/2023-rt2.md) · [论文](https://arxiv.org/abs/2307.15818) · [项目页](https://robotics-transformer2.github.io)
- [x] **π1**：已完成（模型笔记）：[models/pi1.md](models/pi1.md)
- [x] **Xiaomi-Robotics-1**（2026）：已完成（模型笔记）：[models/xiaomi-robotics-1.md](models/xiaomi-robotics-1.md) · [论文](https://arxiv.org/abs/2607.15330) · [项目页](https://robotics.xiaomi.com/xiaomi-robotics-1.html) · [代码](https://github.com/XiaomiRobotics/Xiaomi-Robotics-1)（另见：人类动作预训练）
- [x] **MolmoAct2**（2026）：已完成（模型笔记）：[models/molmoact2.md](models/molmoact2.md) · [论文](https://arxiv.org/abs/2605.02881) · [项目页](https://allenai.org/blog/molmoact2) · [代码](https://github.com/allenai/molmoact2)
- [x] **π0.7**（2026）：已完成（模型笔记）：[models/pi07.md](models/pi07.md) · [论文](https://arxiv.org/abs/2604.15483) · [项目页](https://www.pi.website/blog/pi07)
- [x] **VLANeXt**（2026）：已完成（模型笔记）：[models/vlanext.md](models/vlanext.md) · [论文](https://arxiv.org/abs/2602.18532v2) · [项目页](https://dravenalg.github.io/projects/VLANeXt/#icml-title) · [代码](https://github.com/DravenALG/VLANeXt)
- [x] **π*0.6**（2025）：已完成（模型笔记）：[models/pistar06.md](models/pistar06.md) · [论文](https://arxiv.org/abs/2511.14759) · [项目页](https://www.pi.website/blog/pistar06)
- [x] **SimpleVLA-RL**（2025）：已完成（论文 + 代码笔记）：[papers/2025-simplevla-rl.md](papers/2025-simplevla-rl.md) · [论文](https://arxiv.org/abs/2509.09674) · [代码](https://github.com/PRIME-RL/SimpleVLA-RL)
- [x] **SmolVLA**（2025）：已完成（模型笔记）：[models/smolvla.md](models/smolvla.md)
- [x] **π0.5**（2025）：已完成（模型笔记）：[models/pi05.md](models/pi05.md)
- [x] **Gemini Robotics**（2025）：已完成（论文笔记）：[papers/2025-gemini-robotics.md](papers/2025-gemini-robotics.md) · [论文](https://arxiv.org/abs/2503.20020) · [项目页](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/)
- [x] **OpenVLA-OFT**（2025）：已完成（代码笔记）：[code/openvla-oft.md](code/openvla-oft.md)
- [x] **FAST**（2025）：已完成（论文笔记）：[papers/2025-fast.md](papers/2025-fast.md) · [论文](https://arxiv.org/abs/2501.09747) · [项目页](https://www.pi.website/research/fast) · [代码](https://huggingface.co/physical-intelligence/fast/blob/main/processing_action_tokenizer.py)
- [x] **π0**（2024）：已完成（模型笔记；openpi 实现见 [code/openpi.md](code/openpi.md)）：[models/pi0.md](models/pi0.md) · [论文](https://arxiv.org/abs/2410.24164) · [项目页](https://www.pi.website/blog/pi0) · [代码](https://github.com/Physical-Intelligence/openpi)
- [x] **TinyVLA**（2024）：已完成（论文笔记）：[papers/2024-tinyvla.md](papers/2024-tinyvla.md) · [论文](https://arxiv.org/abs/2409.12514) · [项目页](https://tiny-vla.github.io) · [代码](https://github.com/liyaxuanliyaxuan/TinyVLA)
- [x] **OpenVLA**（2024）：已完成（代码笔记；论文见 [papers/2024-openvla.md](papers/2024-openvla.md)）：[code/openvla.md](code/openvla.md)
- [x] **3D-VLA**（2024）：已完成（论文笔记）：[papers/2024-3d-vla.md](papers/2024-3d-vla.md) · [论文](https://arxiv.org/abs/2403.09631) · [代码](https://github.com/UMass-Embodied-AGI/3D-VLA)

### 世界动作模型（WAM）（20）

- [x] **DreamZero**（2026）：已完成（模型笔记）：[models/dreamzero.md](models/dreamzero.md)
- [x] **Cosmos 3**（2026）：已完成（模型笔记）：[models/cosmos3.md](models/cosmos3.md) · [论文](https://arxiv.org/abs/2606.02800) · [项目页](https://research.nvidia.com/labs/cosmos-lab/cosmos3/) · [代码](https://github.com/nvidia/cosmos)（另见：世界模型）
- [x] **GR00T 2**：已完成（模型笔记）：[models/groot2.md](models/groot2.md)
- [x] **Kairos**（2026）：已完成（模型笔记）：[models/kairos.md](models/kairos.md) · [论文](https://arxiv.org/abs/2606.16533v1) · [代码](https://github.com/DAXIAORobotics/kairos)
- [x] **Fast-WAM**（2026）：已完成（模型笔记）：[models/fast-wam.md](models/fast-wam.md) · [论文](https://arxiv.org/abs/2603.16666) · [项目页](https://yuantianyuan01.github.io/FastWAM/) · [代码](https://github.com/yuantianyuan01/FastWAM)
- [x] **Cosmos Policy**（2026）：已完成（模型笔记）：[models/cosmos-policy.md](models/cosmos-policy.md) · [论文](https://arxiv.org/abs/2601.16163) · [项目页](https://research.nvidia.com/labs/cosmos-lab/cosmos-policy/) · [代码](https://github.com/NVlabs/cosmos-policy)
- [x] **Lingbot-VA**（2026）：已完成（模型笔记）：[models/lingbot-va.md](models/lingbot-va.md) · [论文](https://arxiv.org/abs/2601.21998) · [项目页](https://technology.robbyant.com/lingbot-va) · [代码](https://github.com/robbyant/lingbot-va)
- [x] **UWM**（2025）：已完成（模型笔记）：[models/uwm.md](models/uwm.md) · [论文](https://arxiv.org/abs/2504.02792) · [项目页](https://weirdlabuw.github.io/uwm/) · [代码](https://github.com/WEIRDLabUW/unified-world-model)
- [x] **UVAM**（2025）：已完成（模型笔记，论文题名 Unified Video Action Model）：[models/uvam.md](models/uvam.md) · [论文](https://arxiv.org/abs/2503.00200) · [项目页](https://unified-video-action-model.github.io) · [代码](https://github.com/ShuangLI59/unified_video_action)
- [x] **GR-1**（2023）：已完成（模型笔记）：[models/gr1.md](models/gr1.md) · [论文](https://arxiv.org/abs/2312.13139) · [项目页](https://gr1-manipulation.github.io) · [代码](https://github.com/bytedance/GR-1)
- [x] **UniPi**（2023）：已完成（模型笔记）：[models/unipi.md](models/unipi.md) · [论文](https://arxiv.org/abs/2302.00111) · [项目页](https://universal-policy.github.io/unipi/)
- [x] **DreamerV3**（2023）：已完成（论文笔记）：[papers/2023-dreamerv3.md](papers/2023-dreamerv3.md) · [论文](https://arxiv.org/abs/2301.04104) · [项目页](https://danijar.com/project/dreamerv3/) · [代码](https://github.com/danijar/dreamerv3)
- [x] **DayDreamer**（2022）：已完成（论文笔记）：[papers/2022-daydreamer.md](papers/2022-daydreamer.md) · [论文](https://arxiv.org/abs/2206.14176) · [项目页](https://danijar.com/project/daydreamer/) · [代码](https://github.com/danijar/daydreamer)
- [x] **Diffusers**（2022）：已完成（论文笔记，Diffuser/Planning with Diffusion）：[papers/2022-diffuser.md](papers/2022-diffuser.md) · [论文](https://arxiv.org/abs/2205.09991) · [项目页](https://diffusion-planning.github.io) · [代码](https://github.com/jannerm/diffuser)
- [x] **DreamerV2**（2020）：已完成（论文笔记）：[papers/2021-dreamerv2.md](papers/2021-dreamerv2.md) · [论文](https://arxiv.org/abs/2010.02193) · [项目页](https://danijar.com/project/dreamerv2/) · [代码](https://github.com/danijar/dreamerv2)
- [x] **SimPLe**（2019）：已完成（论文笔记）：[papers/2019-simple.md](papers/2019-simple.md) · [论文](https://arxiv.org/abs/1903.00374) · [项目页](https://sites.google.com/view/modelbasedrlatari/home) · [代码](https://github.com/tensorflow/tensor2tensor/tree/master/tensor2tensor/rl)
- [x] **Dreamer**（2019）：已完成（论文笔记）：[papers/2020-dreamer.md](papers/2020-dreamer.md) · [论文](https://arxiv.org/abs/1912.01603) · [项目页](https://danijar.com/project/dreamer/) · [代码](https://github.com/google-research/dreamer)
- [x] **PlaNet**（2018）：已完成（论文笔记）：[papers/2019-planet.md](papers/2019-planet.md) · [论文](https://arxiv.org/abs/1811.04551) · [项目页](https://danijar.com/project/planet/) · [代码](https://github.com/google-research/planet)
- [x] **World Models**（2018）：已完成（论文笔记）：[papers/2018-world-models.md](papers/2018-world-models.md) · [论文](https://arxiv.org/abs/1803.10122) · [项目页](https://worldmodels.github.io) · [代码](https://github.com/hardmaru/WorldModelsExperiments)
- [x] **Dyna**：已完成（论文笔记）：[papers/1991-dyna.md](papers/1991-dyna.md)

### 世界模型（World Models）（6）

- [x] **MUNDO**（2026）：已完成（模型笔记）：[models/mundo.md](models/mundo.md) · [论文](https://arxiv.org/abs/2611.37932) · [项目页](https://mundo-world-model.github.io/) · [代码](https://github.com/Luo-Yihang/Mundo)
- [x] **Puffin-World**（2026）：已完成（模型笔记）：[models/puffin-world.md](models/puffin-world.md) · [论文](https://arxiv.org/abs/2609.04196) · [项目页](https://kangliao929.github.io/projects/puffin-world/) · [代码](https://github.com/KangLiao929/Puffin/tree/main/Puffin-World)
- [x] **DreamDojo**（2026）：已完成（模型笔记）：[models/dreamdojo.md](models/dreamdojo.md) · [论文](https://arxiv.org/abs/2602.06949) · [项目页](https://dreamdojo-world.github.io) · [代码](https://github.com/NVIDIA/DreamDojo)（另见：潜在动作模型）
- [x] **Cosmos**（2025）：已完成（模型笔记）：[models/cosmos.md](models/cosmos.md) · [论文](https://arxiv.org/abs/2501.03575) · [项目页](https://research.nvidia.com/labs/cosmos-lab/cosmos-predict1/) · [代码](https://github.com/nvidia-cosmos/cosmos-predict1)
- [x] **Genie**（2024）：已完成（模型笔记）：[models/genie.md](models/genie.md) · [论文](https://arxiv.org/abs/2402.15391) · [项目页](https://sites.google.com/view/genie-2024/)（另见：潜在动作模型）
- [x] **ACVP**（2015）：已完成（论文笔记）：[papers/2015-acvp.md](papers/2015-acvp.md) · [论文](https://arxiv.org/abs/1507.08750) · [项目页](https://junhyuk.com/publication/2015_action_conditional/) · [代码](https://github.com/junhyukoh/nips2015-action-conditional-video-prediction)

### 策略（Policies）（10）

- [x] **Diffusion Policy**（2023）：已完成（论文笔记；act-plus-plus 分支见 [code/act.md](code/act.md)）：[papers/2023-diffusion-policy.md](papers/2023-diffusion-policy.md) · [论文](https://arxiv.org/abs/2303.04137) · [项目页](https://diffusion-policy.cs.columbia.edu) · [代码](https://github.com/real-stanford/diffusion_policy)
- [x] **Data Scaling Laws in Imitation Learning for Robotic Manipulation**（2024）：已完成（论文笔记）：[papers/2024-data-scaling-laws.md](papers/2024-data-scaling-laws.md) · [论文](https://arxiv.org/abs/2410.18647) · [项目页](https://data-scaling-laws.github.io/) · [代码](https://github.com/Fanqi-Lin/Data-Scaling-Laws)
- [x] **RDT-1B**（2024）：已完成（代码笔记）：[code/rdt.md](code/rdt.md)
- [x] **HPT**（2024）：已完成（论文笔记）：[papers/2024-hpt.md](papers/2024-hpt.md) · [论文](https://arxiv.org/abs/2409.20537) · [项目页](https://liruiw.github.io/hpt/) · [代码](https://github.com/liruiw/hpt)
- [x] **Octo**（2024）：已完成（代码笔记）：[code/octo.md](code/octo.md)
- [x] **DP3**（2024）：已完成（论文笔记）：[papers/2024-dp3.md](papers/2024-dp3.md) · [论文](https://arxiv.org/abs/2403.03954) · [项目页](https://3d-diffusion-policy.github.io) · [代码](https://github.com/YanjieZe/3D-Diffusion-Policy)
- [x] **ACT**（2023）：已完成（代码笔记）：[code/act.md](code/act.md)
- [x] **RT-1**（2022）：已完成（论文笔记）：[papers/2022-rt1.md](papers/2022-rt1.md) · [论文](https://arxiv.org/abs/2212.06817) · [项目页](https://robotics-transformer1.github.io) · [代码](https://github.com/google-research/robotics_transformer)
- [x] **PerAct**（2022）：已完成（论文笔记）：[papers/2022-peract.md](papers/2022-peract.md) · [论文](https://arxiv.org/abs/2209.05451) · [项目页](https://peract.github.io) · [代码](https://github.com/peract/peract)
- [x] **DAgger**（2010）：已完成（论文笔记）：[papers/2010-dagger.md](papers/2010-dagger.md) · [论文](https://arxiv.org/abs/1011.0686)

### 运动控制（Locomotion）（3）

- [x] **SuperMimic**（2026）：已完成（论文笔记）：[papers/2026-supermimic.md](papers/2026-supermimic.md) · [论文](https://arxiv.org/abs/2610.28480) · [项目页](https://supermimic.github.io/) · [代码](https://github.com/HybridRobotics/supermimic)
- [x] **SONIC**（2025）：已完成（模型笔记）：[models/sonic.md](models/sonic.md) · [论文](https://arxiv.org/abs/2511.07820) · [项目页](https://nvlabs.github.io/GEAR-SONIC/) · [代码](https://github.com/NVlabs/GR00T-WholeBodyControl)
- [x] **DeepMimic**（2018）：已完成（论文笔记）：[papers/2018-deepmimic.md](papers/2018-deepmimic.md) · [论文](https://arxiv.org/abs/1804.02717) · [项目页](https://xbpeng.github.io/projects/DeepMimic/index.html) · [代码](https://github.com/xbpeng/DeepMimic)

### 潜在动作模型（LAM）（5）

- [x] **LAPA**（2024）：已完成（模型笔记）：[models/lapa.md](models/lapa.md) · [论文](https://arxiv.org/abs/2410.11758) · [项目页](https://latentactionpretraining.github.io) · [代码](https://github.com/LatentActionPretraining/LAPA)
- [x] **LARA**（2026）：已完成（模型笔记）：[models/lara.md](models/lara.md) · [论文](https://arxiv.org/abs/2606.07100) · [项目页](https://lmy1001.github.io/ICML26_LARA/) · [代码](https://github.com/lmy1001/LARA)
- [x] **Learning Latent Action World Models In The Wild**（2026）：已完成（模型笔记）：[models/latent-action-worlds.md](models/latent-action-worlds.md) · [论文](https://arxiv.org/abs/2601.05230)
- [x] **GR00T N1**（2025）：已完成（模型笔记）：[models/gr00t-n1.md](models/gr00t-n1.md) · [Isaac-GR00T 代码笔记](code/isaac-groot.md)（仓库 main 为 N1.7） · [论文](https://arxiv.org/abs/2503.14734) · [项目页](https://research.nvidia.com/labs/lpr/publication/gr00tn1_2025/) · [代码](https://github.com/NVIDIA/Isaac-GR00T/tree/n1-release)
- [x] **LAPO**（2023）：已完成（模型笔记）：[models/lapo.md](models/lapo.md) · [论文](https://arxiv.org/abs/2312.10812) · [代码](https://github.com/schmidtdominik/LAPO)

### 人类动作预训练（HAP）（3）

- [x] **Egoscale**（2026）：已完成（模型笔记）：[models/egoscale.md](models/egoscale.md) · [论文](https://arxiv.org/abs/2602.16710) · [项目页](https://research.nvidia.com/labs/gear/egoscale/)
- [x] **Emergence of Human to Robot Transfer in Vision-Language-Action Models**（2025）：已完成（模型笔记）：[models/human-robot-transfer-vla.md](models/human-robot-transfer-vla.md) · [论文](https://arxiv.org/abs/2512.22414) · [项目页](https://www.pi.website/research/human_to_robot)
- [x] **EgoVLA**（2025）：已完成（模型笔记）：[models/egovla.md](models/egovla.md) · [论文](https://arxiv.org/abs/2507.12440) · [项目页](https://rchalyang.github.io/EgoVLA/) · [代码](https://github.com/RchalYang/EgoVLA_Release)

### 机器人数据集（4）

- [x] **ABC-130k**（2026）：已完成（数据集笔记）：[datasets/abc-130k.md](datasets/abc-130k.md) · [论文](https://arxiv.org/abs/2606.27375) · [项目页](https://abc.bot) · [代码](https://github.com/amazon-far/abc)
- [x] **AgiBot World**（2025）：已完成（数据集笔记）：[datasets/agibot-world.md](datasets/agibot-world.md) · [论文](https://arxiv.org/abs/2503.06669) · [项目页](https://agibot-world.com) · [代码](https://github.com/OpenDriveLab/AgiBot-World)
- [x] **DROID**（2024）：已完成（数据集笔记）：[datasets/droid.md](datasets/droid.md) · [论文](https://arxiv.org/abs/2403.12945) · [项目页](https://droid-dataset.github.io) · [代码](https://github.com/droid-dataset/droid)
- [x] **Open X-Embodiment**（2023）：已完成（数据集笔记）：[datasets/open-x-embodiment.md](datasets/open-x-embodiment.md)

### 第一人称人类数据（4）

- [x] **Open-AoE**（2026）：已完成（数据集笔记）：[datasets/open-aoe.md](datasets/open-aoe.md) · [论文](https://arxiv.org/abs/2607.14183) · [代码](https://github.com/ant-research/Open-AoE)
- [x] **EgoDex**（2025）：已完成（数据集笔记）：[datasets/egodex.md](datasets/egodex.md) · [论文](https://arxiv.org/abs/2505.11709) · [项目页](https://machinelearning.apple.com/research/egodex-learning-dexterous-manipulation) · [代码](https://github.com/apple-aiml-research/ml-egodex)
- [x] **Ego4D**（2021）：已完成（数据集笔记）：[datasets/ego4d.md](datasets/ego4d.md) · [论文](https://arxiv.org/abs/2110.07058) · [项目页](https://ego4d-data.org) · [代码](https://github.com/facebookresearch/Ego4d)
- [x] **Something-Something v2**（2017）：已完成（数据集笔记）：[datasets/something-something-v2.md](datasets/something-something-v2.md) · [论文](https://arxiv.org/abs/1706.04261) · [项目页](https://www.qualcomm.com/developer/software/something-something-v-2-dataset)

### 评测基准与仿真环境（11）

- [x] **RoboLab**（2026）：已完成（数据集笔记）：[datasets/robolab.md](datasets/robolab.md) · [论文](https://arxiv.org/abs/2604.09860) · [项目页](https://research.nvidia.com/labs/srl/projects/robolab/) · [代码](https://github.com/NVLabs/RoboLab)
- [x] **WorldArena**（2026）：已完成（数据集笔记）：[datasets/worldarena.md](datasets/worldarena.md) · [论文](https://arxiv.org/abs/2602.08971) · [项目页](https://worldarena.github.io/) · [代码](https://github.com/worldarena/WorldArena)
- [x] **LIBERO-Plus**（2025）：已完成（数据集笔记）：[datasets/libero-plus.md](datasets/libero-plus.md) · [论文](https://arxiv.org/abs/2510.13626) · [项目页](https://sylvestf.github.io/LIBERO-plus/) · [代码](https://github.com/sylvestf/LIBERO-plus)
- [x] **RoboArena**（2025）：已完成（数据集笔记）：[datasets/roboarena.md](datasets/roboarena.md) · [论文](https://arxiv.org/abs/2506.18123) · [项目页](https://robo-arena.github.io) · [代码](https://github.com/robo-arena/roboarena)
- [x] **RoboTwin 2.0**（2025）：已完成（数据集笔记）：[datasets/robotwin-2.md](datasets/robotwin-2.md) · [论文](https://arxiv.org/abs/2506.18088) · [项目页](https://robotwin-platform.github.io/) · [代码](https://github.com/robotwin-Platform/robotwin)
- [x] **RoboCasa**（2024）：已完成（数据集笔记）：[datasets/robocasa.md](datasets/robocasa.md) · [论文](https://arxiv.org/abs/2406.02523) · [项目页](https://robocasa.ai/docs/build/html/v0.2/introduction/overview.html) · [代码](https://github.com/robocasa/robocasa/tree/v0.2)
- [x] **SimplerEnv**（2024）：已完成（代码笔记）：[code/simpler-env.md](code/simpler-env.md)
- [x] **LIBERO**（2023）：已完成（数据集笔记）：[datasets/libero.md](datasets/libero.md)
- [x] **CALVIN**（2021）：已完成（数据集笔记）：[datasets/calvin.md](datasets/calvin.md) · [论文](https://arxiv.org/abs/2112.03227) · [项目页](http://calvin.cs.uni-freiburg.de) · [代码](https://github.com/mees/calvin)
- [x] **SAPIEN**（2020）：已完成（数据集笔记）：[datasets/sapien.md](datasets/sapien.md) · [论文](https://arxiv.org/abs/2003.08515) · [项目页](https://sapien.hillbot.ai/) · [代码](https://github.com/haosulab/SAPIEN)
- [x] **RLBench**（2019）：已完成（数据集笔记）：[datasets/rlbench.md](datasets/rlbench.md) · [论文](https://arxiv.org/abs/1909.12271) · [项目页](https://sites.google.com/view/rlbench) · [代码](https://github.com/stepjam/RLBench)

### 物理引擎（3）

- [x] **PhysX**：已完成（代码笔记）：[code/physx.md](code/physx.md) · 原链接：[项目页](https://developer.nvidia.com/physx-sdk) · [代码](https://github.com/NVIDIA-Omniverse/PhysX)
- [x] **MuJoCo**：已完成（代码笔记）：[code/mujoco.md](code/mujoco.md)
- [x] **PyBullet**：已完成（代码笔记）：[code/pybullet.md](code/pybullet.md) · 原链接：[项目页](https://pybullet.org/) · [代码](https://github.com/bulletphysics/bullet3)

### 软件与硬件（3）

- [x] **ROS**：已完成（代码笔记）：[code/ros.md](code/ros.md) · 原链接：[项目页](https://www.ros.org) · [代码](https://github.com/ros/ros_comm)
- [x] **UMI**（2024）：已完成（数据采集与硬件笔记）：[datasets/umi.md](datasets/umi.md) · [论文](https://arxiv.org/abs/2402.10329) · [项目页](https://umi-gripper.github.io) · [代码](https://github.com/real-stanford/universal_manipulation_interface)
- [x] **ALOHA**（2023）：已完成（相关：ACT / ALOHA 代码笔记）：[code/act.md](code/act.md)

## 来源

- [DravenALG/awesome-rua-vla-wam](https://github.com/DravenALG/awesome-rua-vla-wam)（README 抓取日期 2026-12-25）
