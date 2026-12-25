---
type: dataset
tags: [umi, data-collection, hardware, gripper, slam, diffusion-policy, imitation-learning]
created: 2026-12-25
updated: 2026-12-25
---

# UMI（Universal Manipulation Interface）

UMI 是斯坦福大学、哥伦比亚大学、丰田研究院（TRI）合作的数据采集与策略学习框架，v1 在 2024-02-15 放到 arXiv（2402.10329，v3 2024-03-06），发表在 RSS 2024，获得 Best Systems Paper Award Finalist。作者是 Cheng Chi*、Zhenjia Xu*、Chuer Pan、Eric Cousineau、Benjamin Burchfiel、Siyuan Feng、Russ Tedrake、Shuran Song。

它的核心主张是"**in-the-wild robot teaching without in-the-wild robots**"：人拿着一个装了 GoPro 的手持夹爪，在任何环境里直接做演示，数据经视觉惯性 SLAM 恢复出夹爪的 6D 位姿和夹爪宽度，再训练视觉运动策略部署到机械臂上。硬件、软件和数据集全部开源（MIT）。

- 论文：[Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots](https://arxiv.org/abs/2402.10329)
- 项目页：[umi-gripper.github.io](https://umi-gripper.github.io/)
- 代码：[real-stanford/universal_manipulation_interface](https://github.com/real-stanford/universal_manipulation_interface)（MIT，读码时 commit `d095ba9`）
- 数据：[示例采集](https://real.stanford.edu/umi/data/example_demo_session/)、[in-the-wild 杯子整理 Zarr 数据集](https://real.stanford.edu/umi/data/zarr_datasets/cup_in_the_wild.zarr.zip)、[预训练权重](https://real.stanford.edu/umi/data/pretrained_models/)

本笔记依据论文 v3 和仓库 README 写成，我没有复现过整套硬件和训练流程。

## 解决什么问题

模仿学习的数据来自两个方向，各有明显短板：

- **真机遥操作**：硬件贵、需要专业操作者，采集场地固定在实验室；VR/SpaceMouse 遥操作很难做动态、精细和长时间任务。
- **野生人类视频**：不需要遥操作，但视觉和动作空间与机器人差距大（embodiment gap），很难直接转成可执行的机器人策略。

之前的折中方案（手持夹爪采集数据）动作空间不连续、精度差、需要外部相机或机器人标定。UMI 的目标是把"手持夹爪"做成真正的机器人接口：**采集设备轻便便宜、观测和动作空间与部署机器人尽量一致、策略不依赖具体硬件和标定**。

## 硬件设计

### 手持夹爪

- 扳机驱动的 3D 打印平行夹爪，带软指垫；单只重 780 g，外廓 310 mm × 175 mm × 210 mm，手指行程约 80 mm。
- 夹爪上的唯一传感器和记录设备是 GoPro 相机：录像、IMU 数据、时间戳都写进一个标准 MP4 文件，数据可像普通视频一样在互联网上分发。
- 硬件清单成本：3D 打印夹爪约 73 美元，GoPro 加配件约 298 美元；软件是开源 SLAM 和策略训练代码。
- 夹爪的两个手指上有 fiducial markers（基准标记），相机持续看到标记，从而**连续估计夹爪开合宽度**。相比只记录开/合二值状态，连续宽度可以控制抓取力（类似串联弹性末端：手指软垫变形对应抓取力），也让抛掷释放时机可控。
- 双臂只需再拿一只夹爪，两只夹爪在同一 SLAM 地图里定位，自动得到夹爪间相对位姿。

### 视觉观测：腕部鱼眼 + 侧视镜

- GoPro 加 155° 鱼眼镜头，直接使用原始鱼眼图像做策略输入，不做去畸变：鱼眼保留中心分辨率、压缩边缘信息；校正成针孔模型后边缘会被严重拉伸（论文做了对比）。
- 相机两侧装有物理**侧视镜**，镜中对应沿镜面对称的虚拟相机，形成隐式立体视角；训练时把镜中区域数字翻转后作为额外观测。好处是不增加相机数量和重量，能拍到主视角被遮挡的区域（比如盘子上的番茄酱）。
- 部署时把 GoPro 装在机器人夹爪的**同一相对位置**，观测几乎和手持时一样，因此不需要相机-机器人-世界标定，抗机械冲击，换机器人只要装同款夹爪即可。
- 只用腕部相机会带来非稳态、部分观测和运动模糊问题，作者说训练时相机在动反而迫使策略关注任务相关物体，起到了类似随机裁剪的多样性作用，对背景干扰更鲁棒。

### 动作恢复：IMU + 视觉惯性 SLAM

- 基于 ORB-SLAM3 改的视觉惯性 SLAM，联合优化视觉特征和 GoPro IMU 约束：视觉跟踪因运动模糊或看空白桌面失效时，惯性可以维持短时跟踪，支持抛掷这类快速动作。
- 联合视觉惯性优化能直接恢复**真实米制尺度**，这对动作精度和双臂夹爪相对位姿（proprioception）很关键。
- 精度（7 个单夹爪任务 + 7 个双臂任务，MoCap 真值）：平均绝对轨迹误差 ATE 6.1 mm / 3.5°；两夹爪间相对位姿误差 RPE 10.1 mm / 0.8°。

### 运动学过滤

采集时不知道下游机器人的运动学限制，所以先用机器人底座位置和运动学模型，对 SLAM 恢复的绝对末端位姿做运动学和动力学可行性过滤，只保留机器人能执行的轨迹训练策略。

## 策略接口

采集和部署都只用一个稀疏的统一接口：

- **观测**：腕部 RGB 图像、末端相对位姿（6D）、夹爪宽度。
- **动作**：未来一段末端位姿轨迹（相对当前末端坐标系的 SE(3) 序列）和夹爪宽度。
- **策略**：论文所有实验用 [Diffusion Policy](../papers/2023-diffusion-policy.md)（16 步动作块），也可以用 ACT 等方法替换。

三个关键设计：

**1. 推理时的延迟匹配**。手持采集时观测和动作零延迟；真实机器人上相机流、机器人状态、夹爪控制各有几十到几百毫秒延迟，如果不处理，快速动作会看到过时观测、发出不同步的动作。

- 观测侧：分别测量各流延迟，把 RGB 降采样到 10 到 20 Hz，再用图像时间戳线性插值夹爪和机器人本体状态；双臂用最近邻帧对齐相机，最大偏差 1/60 秒。
- 动作侧：策略输出从最后一次观测时刻开始的轨迹；由于观测延迟、推理延迟、执行延迟，开头的动作已经过期，直接丢弃，只执行时间戳匹配的动作，并提前发送命令补偿执行延迟。

**2. 相对末端轨迹作为动作**。每一步推理时，输出的轨迹都是相对于当前末端位姿的 SE(3) 序列，而不是相对于上一步的增量（delta）或全局绝对位姿。

- 相比增量动作：不累积误差。
- 相比绝对动作：不需要定义全局坐标系，适合野生环境采集和相机位置变化。
- 历史末端位姿也用相对轨迹表示；当观测时域为 2 时，它等价于给策略提供速度信息。
- 结合腕部相机，整套系统**无需标定**：执行时移动机器人底座也不影响任务（只要物体还在工作空间内），因此适用于移动操作。

**3. 相对夹爪间位姿**。双臂的协调靠两只夹爪的相对位姿做本体感知。去掉这个信息后，叠衣服任务成功率从 70% 掉到 30%。

## 评测结果

### 四个能力实验（真机）

| 任务 | 数据 | 结果 | 关键消融 |
|---|---|---|---:|
| 杯子整理（窄域） | 305 条，2 人 | 20/20 = 100% | 不用鱼眼、去掉侧视镜、用绝对 pose 等设计都会掉 |
| 动态抛掷分类 | 280 条，混合单/多物体 | 105/120 = 87.5%（按物体计） | 不做延迟匹配动作明显抖动；SpaceMouse 遥操作 15 分钟一条成功都采不出来 |
| 双臂叠毛衣 | 250 条，2 人，随机初始状态 | 14/20 = 70% | 去掉夹爪间相对位姿 6/20 = 30% |
| 洗碗（7 步长程） | 258 条，1 人，随机番茄酱、盘子、海绵、水龙头角 | 14/20 = 70% | ResNet-34 从零训练 0/10 = 0%，CLIP 预训练 ViT-B/16 微调 70% |

洗碗任务包括开水龙头、拿盘子、拿海绵、擦到番茄酱消失、放盘子、放海绵、关水龙头；测试中加入芥末、巧克力糖浆、焦糖糖浆和额外番茄酱干扰，策略能恢复清洗动作。

### 野外泛化实验

杯子整理任务扩到 1400 条演示：3 个采集者用 12 人时在 30 个不同地点（住宅、办公室、餐厅、户外）采集，覆盖 15 种杯子（不同颜色、形状、陶瓷/玻璃/金属），视觉编码器升级为 CLIP 预训练 ViT-L/14。

在两个训练时没见过的环境评测：

- 咖啡馆户外金属桌，行人当干扰物：共 35 次试验。
- 黑色饮水机，表面有一层流动的水，所有训练数据都没见过黑色桌面和流水动力学：共 25 次试验。

结果：训练集杯子 28/40 = 70%，未见杯子（异色深蓝、未见棕色环纹）15/20 = 75%，合计 **43/60 = 71.7%**。作为对照，只用实验室窄域数据、同样 ViT-L 编码器的策略在同样环境下成功率 0%，机器人连杯子都不靠近。结论是预训练视觉模型加少量窄域数据不够，**野外多样数据才是泛化来源**。

### 采集效率和 SLAM 精度

15 分钟采集吞吐（含重置环境、随机化物体、处理机器人故障的时间）：

| 任务 | 人手 | UMI 夹爪 | SpaceMouse 遥操作 |
|---|---:|---:|---:|
| 杯子整理 | 231 条/小时（基准） | 111 条/小时，约人手 48%，SpaceMouse 的 3 倍以上 | 35 条/小时 |
| 动态抛掷 | 基准 | 约人手 64% | 15 分钟 0 条成功 |

平均每条演示约 30 秒。SLAM 成功率和数据可用率在示例会话里约 99%，但作者说 ORB-SLAM3 仍是整条管线最脆弱的部分。

## 开源和怎么用

仓库提供 SLAM 处理、数据转换、Diffusion Policy 训练、真机部署的完整流程（Ubuntu 22.04 测试过），依赖 Docker、Miniforge 和 RTX 3090 24GB 训练。

```bash
# 1. 环境
mamba env create -f conda_environment.yaml
conda activate umi

# 2. 下载示例采集数据并跑 SLAM 管线
wget --recursive --no-parent --no-host-directories --cut-dirs=2 \ 
  --relative --reject="index.html*" \
  https://real.stanford.edu/umi/data/example_demo_session/
python run_slam_pipeline.py example_demo_session

# 3. 生成训练数据集（zarr）
python scripts_slam_pipeline/07_generate_replay_buffer.py \
  -o example_demo_session/dataset.zarr.zip example_demo_session

# 4. 单卡训练 Diffusion Policy（RTX 3090 24GB 验证）
python train.py --config-name=train_diffusion_unet_timm_umi_workspace \
  task.dataset_path=example_demo_session/dataset.zarr.zip

# 5. 下载野外杯子数据集和预训练 checkpoint
wget https://real.stanford.edu/umi/data/zarr_datasets/cup_in_the_wild.zarr.zip
wget https://real.stanford.edu/umi/data/pretrained_models/cup_wild_vit_l_1img.ckpt

# 6. 真机部署（UR5e + WSG50 夹爪）
python eval_real.py --robot_config=example/eval_robots_config.yaml \
  -i cup_wild_vit_l.ckpt -o data/eval_cup_wild_example
```

部署要点：

- 支持单臂/双臂和多个相机；硬件指南和采集教程在项目页。
- UR5e 需要在示教器设置负载质量 1.81 kg、重心 (2, -6, 37) mm、切到远程控制模式；Franka 按仓库的 `franka_instruction.md`。
- WSG50 夹爪关闭文本接口、启用 CRC，上传 `umi/real_world/cmd_measure.lua` 并设开机启动脚本；GoPro 刷 GoPro Labs 固件、扫二维码开干净 HDMI 输出。
- 部署也支持 ARX X5（`umi-on-legs` 做硬件改装、`umi-arx` 做策略部署）。
- 已知问题：预训练杯子策略在直射阳光下效果不好（训练数据是斯坦福雨天采集的）。

## 后续工作

- **UMI-on-Legs**：把 UMI 夹爪装到移动底盘上，用于移动操作数据采集。
- **UMI-Arx**：ARX X5 双臂上的部署方案。
- 社区基于 UMI 做了很多变体；[LingBot-VA](../models/lingbot-va.md) 的预训练数据明确包含 UMI Data（不含 DexUMI 这类灵巧手变体）。

## 已知问题

论文明确列出的：

- **运动学可行性靠事后过滤**：采集时不知道下游机器人限制，只能过滤掉不可行的轨迹；不能自己从"人可行动作"生成"机器人可行动作"。
- **SLAM 依赖纹理**：基于视觉 SLAM，在纯白墙、无纹理环境里容易丢跟踪；作者建议未来加第三人称相机或额外标记。
- **比人手慢**：夹爪重、体积大、自由度比人手少，采集吞吐约人手的 48% 到 64%。
- **标定和硬件维护麻烦**：GoPro 鱼眼、IMU、相机-IMU 外参需要标定；SLAM 是整条管线最脆弱的一步。

从工程角度补充：

- **单夹爪、准静态为主**：抛掷是少数动态任务，大多数任务还是桌面操作；更复杂的接触、灵巧手操作不在论文范围内。
- **相机视角依赖**：腕部鱼眼加侧视镜的成像方式与 UMI 硬件强绑定；换成别的相机或夹爪，观测分布会变，需要重新采数据。
- **没有力反馈**：软指和连续宽度只能粗略估计抓取力，没有真正的力/触觉传感器。
- **部署需要机械臂和工业夹爪**：UR5e + WSG50 成本不低，ARX X5 方案更便宜但要自己改装。
- **数据格式非标准**：原始是自定义 MP4 + SLAM 输出，训练要转 zarr；和 LeRobot 格式不同，需要额外转换。

## 我为什么值得看

- **它解决的核心是"embodiment gap + 硬件无关 + 采集成本"三件事同时成立**。只靠一个 GoPro 和 3D 打印夹爪，把采集从"在实验室用机器人"变成"上手拿起来做"，这是 2024 年后手持数据热潮的源头。
- **相对轨迹这个动作表示比想象中重要**。绝对动作需要全局坐标和标定，增量动作会累积误差；相对当前末端坐标系的 SE(3) 轨迹同时避免了两个问题，还顺便给了速度信息，让底座移动也不影响策略。做任何需要跨本体/跨标定的采集时都值得借鉴。
- **延迟匹配是动态任务的硬需求**。不做延迟匹配动作会抖，做了就能抛掷分类；延迟校准本身不复杂（测量各流延迟、时间戳插值、丢掉过期动作），但很多人实现时漏掉。
- **"数据多样性 > 预训练大模型"的实验结论**。同一 ViT-L 编码器，窄域数据在野外 0%，野外 1400 条数据 71.7%；这对数据预算有限的团队很有启发：与其堆一个高质量采集场，不如多跑几个场景。
- **夹爪宽度连续控制 + 软指**：不用力传感器就实现了粗略力控和释放时机控制，是把机械设计、控制、学习协同起来的例子。
- **开源成熟度**：MIT、SLAM、训练、部署、预训练权重、示例数据都给全了，是手持夹爪路线里最适合动手复现的项目；不过完整复现需要 3D 打印、GoPro、UR5/Franka 或 ARX 等硬件。

## 相关笔记

- 论文：[Diffusion Policy](../papers/2023-diffusion-policy.md)（UMI 用的策略）、[ACT](../code/act.md)
- 数据集：[DROID](droid.md)、[AgiBot World](agibot-world.md)、[Open X-Embodiment](open-x-embodiment.md)
- 模型：[LingBot-VA](../models/lingbot-va.md)（预训练用了 UMI 数据）、[π0](../models/pi0.md)
- 专题：[VLA 的动作输出方式](../topics/action-output.md)、[VLA 概述](../topics/vla.md)
- 路线：[roadmap.md](../roadmap.md)

## 来源

- 论文：[Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots](https://arxiv.org/abs/2402.10329)，v1 2024-02-15，v3 2024-03-06；[HTML v3](https://arxiv.org/html/2402.10329v3)；RSS 2024
- 项目页：[umi-gripper.github.io](https://umi-gripper.github.io/)
- 代码：[real-stanford/universal_manipulation_interface](https://github.com/real-stanford/universal_manipulation_interface)，commit `d095ba9`，MIT
- 数据与权重：[示例会话](https://real.stanford.edu/umi/data/example_demo_session/)、[cup_in_the_wild.zarr.zip](https://real.stanford.edu/umi/data/zarr_datasets/cup_in_the_wild.zarr.zip)、[预训练模型目录](https://real.stanford.edu/umi/data/pretrained_models/)
- 后续项目：[umi-on-legs](https://github.com/real-stanford/umi-on-legs)、[umi-arx](https://github.com/real-stanford/umi-arx)
