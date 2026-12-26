---
type: code
repo: https://github.com/huggingface/lerobot
commit: 9f4476652dc4371618fcbe1607620e2e3b9e46a2
tags: [imitation-learning, dataset, processor, inference, rtc, latency, framework]
created: 2026-12-26
updated: 2026-12-26
---

# LeRobot 深度阅读：数据集格式、processor 流水线、rollout 延迟补偿

这是 [LeRobot 总览](lerobot.md) 的深入篇，只读三个部分：**LeRobotDataset v3.0 格式、processor 流水线、`lerobot-rollout` 的推理与延迟补偿（sync / RTC）**。

阅读版本是 0.7.2，commit `9f4476652dc4371618fcbe1607620e2e3b9e46a2`。内容来自阅读源码和文档，**我没有运行这些推理后端或录制新数据**（总览里的 SmolVLA 冒烟记录在 [models/smolvla.md](../models/smolvla.md)）。

先给结论：

- **数据集**：v3 的核心是“文件式存储 + 元数据索引”——多 episode 合并进大的 Parquet/MP4，episode 边界靠 `meta/episodes/` 里的 offset 恢复；归一化统计在 `meta/stats.json`；可选 `scores/` 存逐帧分数。
- **processor**：所有数据变换统一走 `EnvTransition` 容器和 `ProcessorStep`；`RobotProcessorPipeline` 处理未批处理的硬件字典，`PolicyProcessorPipeline` 处理带 batch 的张量；归一化和相对动作都以“步骤”的形式组合，并且随 checkpoint 一起保存。
- **延迟补偿**：LeRobot 把“动作块执行”和“推理耗时”分开处理。`sync` 每个控制 tick 内联调一次策略；`rtc` 在后台线程预测下一块，用上一块剩余 prefix + 估计的 `inference_delay` 条件化新块，接受时按实测延迟裁掉过时动作，并检查观测年龄、超时、饥饿和任务切换等边界。

## 一、LeRobotDataset v3.0

### 1）设计：三根支柱

文档（`docs/source/lerobot-dataset-v3.mdx`）把 v3 分成三部分：

| 支柱 | 存什么 | 存储方式 | 说明 |
|---|---|---|---|
| 表格数据 | state、action、timestamp 等低维高频信号 | Apache Parquet，`data/` 下分片 | 多个 episode 合并进 `file-*.parquet`；按行 offset 切 episode |
| 视觉数据 | 各相机视频帧 | MP4，`videos/` 按相机分片 | 同一 episode 的帧连续；每相机一个分片序列 |
| 元数据 | schema、fps、归一化统计、episode 起止和 offset | JSON / Parquet | 公开 API 以 episode 为单位，存储以文件为单位 |

v2 是“一个 episode 一个 parquet/mp4 文件”，v3 改为“一个文件包含多个 episode”；episode 视图由元数据重建，不是靠文件名。

### 2）目录布局

| 路径 | 内容 |
|---|---|
| `meta/info.json` | 特征名、dtype、shape、FPS、codebase version、data/video 分片路径模板；`storage_format`（`"lerobot"` / `"lance"` / 自定义）也在这里 |
| `meta/stats.json` | 全局统计量（mean/std/min/max 等），加载后是 `dataset.meta.stats`，训练归一化用 |
| `meta/tasks.parquet` | 自然语言任务 → 整数 ID |
| `meta/episodes/` | 分块 Parquet：每个 episode 的 length、tasks、data/video offset |
| `data/` | 逐帧 Parquet 分片，通常含多个 episode |
| `videos/` | 每相机 MP4 分片，通常含多个 episode |
| `scores/<name>.parquet` | 可选的逐帧分数（如 `robometer.progress`、`robometer.success_probability`），不改 `data/` |

### 3）加载与训练期选项

```python
from lerobot.datasets import LeRobotDataset

dataset = LeRobotDataset("lerobot/pusht", episodes=[0])
sample = dataset[100]  # observation.state、action、observation.image、timestamp ...

# delta_timestamps 单位是秒，相对于当前帧
dataset = LeRobotDataset(
    "lerobot/pusht",
    episodes=[0],
    delta_timestamps={"observation.image": [-0.2, -0.1, 0.0]},
)
sample = dataset[100]["observation.image"]  # [T, C, H, W]，T=3
```

几个容易踩的点：

- **`delta_timestamps` 按秒，不是帧**；返回多一维时间栈 `[T, ...]`。时间戳越界时由 `tolerance_s` 等参数控制容差。
- **`image_transforms` 只在训练时应用**：录制时存原始帧；可以传 `ImageTransforms(ImageTransformsConfig(...))` 或直接传 torchvision v2 transform。新增 `backend="gpu"`：worker 只解码，在策略设备上批量做增强（`gpu_compile`、`gpu_chunk_size` 可调），评估/rollout/保存的 checkpoint 不受影响；CPU 或自定义 callable 会被拒绝。
- **视频解码**：优先 TorchCodec（能加载 FFmpeg 时），否则 PyAV（自带 FFmpeg）；可 `video_backend="pyav"` 强制。
- **`subfolder`**：一个 Hub 仓库可以放多个 LeRobot 数据集，用 `subfolder` 选其中一个；本地 `root` 是仓库副本，数据集在 `root/subfolder`。
- **`StreamingLeRobotDataset`**：`--dataset.streaming=true` 时不用先下载 Parquet/视频，按 episode 拉进有界内存池，每 epoch 每个选中帧访问一次；也支持 HF Storage Bucket。
- **`scores/`**：用 `score_dataset` + Robometer 等奖励模型给每帧打分，写到 `scores/<name>.parquet`；`list_scores`/`load_scores` 读取。适合存 progress、成功概率等，不改原始数据。
- **`finalize()` 必须调用**：v3 增量写 Parquet，录制完要 `dataset.finalize()` 关闭 writer、写 footer 和元数据缓冲，否则文件损坏；然后再 `push_to_hub()`。
- **存储后端**：`storage_format` 决定 reader。LanceDB 后端（`"lance"`，需 `lerobot[lancedb]`）保留 `meta/` 不变，把帧存 `frames` 表和 `videos` 表（MP4 blob），适合对象存储上直接随机读和加索引；只读，用 `lerobot-lance-convert` 转换（DROID 称 34 分钟）。自定义后端发布 `lerobot_dataset_*` 包，导出 `DATASET_READER`（实现 `BaseDatasetReader`）和 `localize_root`，用 `register_dataset_reader` 注册；两个包声明同一 format 会冲突并报错，可显式注册覆盖。
- **版本迁移**：v2.1→v3.0 用 `python -m lerobot.scripts.convert_dataset_v21_to_v30 --repo-id=...`，把 `episode_*.parquet/mp4` 聚合成 `file-*.parquet/mp4` 并更新 `meta/episodes/`。
- **兼容性**：v3 需要 `lerobot>=0.4.0`；读旧数据时注意 `meta/info.json` 的 `codebase_version` 和路径模板。

### 4）工程含义

- **想省磁盘/加快初始化**：v3 的大文件 + 元数据索引比 v2 的海量小文件更适合大规模数据集；但也意味着**不能靠文件列表直接找 episode**，必须读 `meta/episodes/`。
- **训练前检查 stats**：`dataset.meta.stats` 是归一化的依据；用自己数据集微调预训练模型时，要么用数据集 stats 覆盖（见下一节 `stats` override），要么确认和 checkpoint 保存的 stats 一致。
- **视频和状态对齐**：`delta_timestamps` 决定历史窗口；state/action 和视频都必须按同一时间轴取，避免“图像是 0.2 秒前、状态是当前帧”的隐性错位（除非这是有意设计）。
- **不要忘记 `finalize()`**：这是 v3 录数据最常见的坑之一。

## 二、Processor 流水线

### 1）EnvTransition：统一数据容器

所有 processor 的输入/输出都是 `EnvTransition`，主要 key：

- `OBSERVATION`：图像、状态、本体感知等
- `ACTION`：要执行或已执行的动作
- `REWARD`、`DONE`、`TRUNCATED`、`INFO`
- `COMPLEMENTARY_DATA`：任务描述、索引、padding 标记、步间数据

batch 转换器会把 `index`、`episode_index`、`frame_index` 等索引元数据放到 `COMPLEMENTARY_DATA`；`batch_to_transition` / `transition_to_batch` 往返时，`frame_index` 保持原来的标量或张量形式；输入没有 `frame_index` 时不会主动添加。

### 2）ProcessorStep 与两类 Pipeline

```python
from lerobot.processor import ProcessorStep, EnvTransition

class MyStep(ProcessorStep):
    def __call__(self, transition: EnvTransition) -> EnvTransition:
        ...
        return transition

    def transform_features(self, features):
        # 声明该步骤如何改变特征 shape/type；多数步骤原样返回
        return features
```

- `DataProcessorPipeline[TInput, TOutput]`：把多个 step 串起来。
- `RobotProcessorPipeline`：面向机器人硬件，输入/输出是未批处理的 `dict[str, Any]`（`{"joint_1": 0.5}`）。
- `PolicyProcessorPipeline`：面向训练/推理，输入/输出是带 batch 的张量字典（`{"observation.state": tensor([[0.5]])}`），输出动作是 `torch.Tensor`。

| 对比项 | RobotProcessorPipeline | PolicyProcessorPipeline |
|---|---|---|
| 输入 | 未批处理字典，逐关节/逐相机 | 带 batch 的张量字典 |
| 输出 | 机器人命令字典 | 策略动作张量 |
| 场景 | 真实机器人控制 | 训练和推理 |
| 数据形态 | 异构、无 batch 维 | 同构、有 batch 维 |

转换由 `lerobot.processor.converters` 提供：

| 类别 | 函数 | 作用 |
|---|---|---|
| 机器人硬件 | `robot_action_to_transition`、`observation_to_transition`、`transition_to_robot_action` | 机器人字典 ↔ `EnvTransition` |
| 策略/训练 | `batch_to_transition`、`transition_to_batch`、`policy_action_to_transition`、`transition_to_policy_action` | batch 字典 / 策略张量 ↔ `EnvTransition` |
| 工具 | `create_transition`、`identity_transition` | 构造默认 transition / 透传 |

### 3）典型顺序

```python
# 训练前处理：先重命名，再加 batch 维、分词、搬到 GPU，最后在 GPU 上归一化
training_preprocessor = PolicyProcessorPipeline(
    steps=[
        RenameObservationsProcessorStep(rename_map={}),
        AddBatchDimensionProcessorStep(),
        TokenizerProcessorStep(tokenizer_name="..."),
        DeviceProcessorStep(device="cuda"),
        NormalizerProcessorStep(features=..., stats=...),
    ]
)

# 后处理：搬回 CPU，反归一化
training_postprocessor = PolicyProcessorPipeline(
    steps=[
        DeviceProcessorStep(device="cpu"),
        UnnormalizerProcessorStep(features=..., stats=...),
    ],
    to_transition=policy_action_to_transition,
    to_output=transition_to_policy_action,
)
```

`make_pre_post_processors(model.config, pretrained_path=..., dataset_stats=...)` 从策略配置/checkpoint 创建前/后处理；部署链路通常是：`robot.get_observation()` → 前处理 → `policy.select_action()` → 后处理 → `robot.send_action()`。

### 4）归一化和相对动作的细节

**归一化**（`processor/normalize_processor.py`）：

- `_NormalizationMixin` 负责把 `stats` 转成目标 device/dtype 的张量；视觉统计若是一维 `(C,)` 会 reshape 成 `(C, 1, 1)` 广播。
- 归一化模式（`NormalizationMode`）：`MEAN_STD`、`MIN_MAX`、`QUANTILES`（q01/q99 映射到 [-1, 1]）、`QUANTILE10`（q10/q90）、`IDENTITY`；按 `FeatureType` 查 `norm_map`，可用 `normalize_observation_keys` 限定只归一化部分观测键。
- `state_dict()` 把 stats 展平成 `feature.stat_name` 存到 CPU，`load_state_dict()` 恢复；**如果构造时显式传了 `stats`，`load_state_dict()` 会保留显式 stats 不被 checkpoint 覆盖**——这就是“用新数据集 stats 微调旧 checkpoint”的机制，也解释了为什么 `make_pre_post_processors(..., dataset_stats=...)` 能覆盖。
- `hotswap_stats` 支持在运行时替换 stats（例如换数据集/热更新）。

**相对动作**（`processor/relative_action_processor.py`）：

- `to_relative_actions(actions, state, mask)`：对 mask 为 True 的维度做 `action -= state`；支持 `(B,T,action_dim)` 和 `(B,action_dim)`；state 若是 `(B,T_obs,state_dim)`（时间堆叠观测，如 VLA-JEPA、LingBot-VA）会先取当前帧 `state[:, 0]` 再广播。
- `to_absolute_actions(actions, state, mask)`：反向 `action += state`。
- `RelativeActionsProcessorStep`（注册名 `relative_actions_processor`）：在前处理把动作转成相对偏移，并缓存 `_last_state`；`exclude_joints` / `action_names` 用来构造 mask。
  - **锚点保持**：如果 policy 还有排队中的动作（`_count_queued_actions() > 0`），它不会更新缓存的 state，避免新观测把旧 chunk 的参考系换掉。`bind_relative_anchor(policy, pipeline)` 把 policy 的 `count_queued_actions` 绑上去。
  - `get_cached_state()` 给后处理和 RTC 的相对动作重锚提供当前参考 state。
- `AbsoluteActionsProcessorStep`（注册名 `absolute_actions_processor`）：在后处理读取配对 `RelativeActionsProcessorStep` 缓存的 state，把相对动作加回去；没有配对或没有缓存会报错。
- 这套设计与 openpi 的 `DeltaActions` / `AbsoluteActions` 对应；思路上都是“模型预测相对偏移，执行前用当前状态还原”。

### 5）feature 契约和其他步骤

- **feature 契约**：processor 不只是改数据，还能改 schema。`transform_features()` 声明每个 step 如何改变字段 shape/type；`create_initial_features()`（从机器人硬件规格出发）和 `aggregate_pipeline_dataset_features()`（模拟整条流水线）一起用，在录制前算出最终特征字典，传给 `LeRobotDataset.create()`，避免“processor 输出和数据集 schema 不一致”。
- **机器人-策略桥**（`processor/policy_robot_bridge.py`）：`RobotActionToPolicyActionProcessorStep`（注册名 `robot_action_to_policy_action_processor`）把 `{"joint_1.pos": ...}` 字典转成策略张量；`PolicyActionToRobotActionProcessorStep`（`policy_action_to_robot_action_processor`）反向转回 `{"<motor>.pos": ...}`；两边要求 `motor_names` 数量匹配。
- **其他注册步骤**（30+）：设备搬运、分词、批量、重命名、delta action、观测处理、hold joints、图像增强、关节仿射/重排、env processor、HIL/gamepad/keyboard 遥操作、render messages、策略归一化迁移等；都在 `src/lerobot/processor/` 下。

### 6）工程含义

- **配置随 checkpoint 走**：processor pipeline 和模型一起保存，加载时一起恢复；训练/推理不一致的风险因此降低。但如果自己换数据集 stats 或改归一化模式，要显式覆盖并记录。
- **相对动作和异步执行要一起考虑**：`RelativeActionsProcessorStep` 的锚点缓存 + 排队动作检查，是为了避免“新观测改了 state，旧 chunk 的相对偏移被错误还原”。RTC 下相对动作还需要 `reanchor_relative_rtc_prefix` 重新锚定 prefix（见下一节）。
- **自定义 step 要写 `transform_features`**：尤其是新增观测键/改 shape 的步骤，否则录制出的数据集 schema 不对。

## 三、Rollout 与延迟补偿

### 1）`lerobot-rollout` 的结构

`src/lerobot/scripts/lerobot_rollout.py` 是统一真机部署 CLI：

- **策略**（`--strategy.type`）：`base`（自主 rollout，不录制）、`sentry`（连续录制并周期上传）、`highlight`（环形缓冲 + 按键保存）、`dagger`（人工介入/Dagger/RaC）、`episodic`（带 reset 阶段的逐 episode 录制）；也支持第三方 `lerobot_strategy_*` 插件。
- **推理后端**（`--inference.type`）：`sync`（默认，每控制 tick 调一次策略）、`rtc`（Real-Time Chunking，面向 Pi0/Pi0.5/SmolVLA 等慢 VLA）、`remote`（策略由 `lerobot-policy-server` 提供）。
- 交互模式 `--interactive=true` 支持 `/start`、`/subtask`、`/vqa`、`/autosteer`、`/reset`、`/stop`。

示例：

```bash
lerobot-rollout \
  --strategy.type=base \
  --policy.path=lerobot/pi0_base \
  --inference.type=rtc \
  --inference.rtc.execution_horizon=10 \
  --inference.rtc.max_guidance_weight=10.0 \
  --robot.type=so100_follower \
  --robot.port=/dev/ttyACM0 \
  --task="pick up cube" --duration=60
```

### 2）两种本地引擎

| 引擎 | 文件 | 行为 |
|---|---|---|
| `SyncInferenceEngine` | `inference/sync.py` | 在控制线程内联执行：`obs_frame` → 浅拷贝 → `prepare_observation_for_inference` → preprocessor → `policy.select_action` → 后处理 → 返回 CPU 动作张量；没有后台线程和队列。任务变化时丢弃旧 chunk、重置后处理，但不重置观测历史。 |
| `RTCInferenceEngine` | `inference/rtc.py` | 后台线程独占策略和 processor；控制线程发布观测快照、从 `ActionQueue` 取动作；`ChunkRuntime`（`execution.py`）负责调度、continuation、延迟估计、接受/裁剪、故障和 hold。 |

`RTCInferenceEngine` 启动前会调用 `validate_local_chunk_policy(policy)`：要求 `policy.chunk_inference_spec().current_observation_only == True`（实现时间观测采样，否则只能用 sync）；RTC 模式还要求 `policy.supports_rtc()` 且 `predict_action_chunk` 接受 `inference_delay` 和 `prev_chunk_left_over` 两个参数。

### 3）时间线：一次 RTC 请求发生了什么

```text
控制线程（主循环，每个电机 tick）              后台 RTC 线程（独占 policy / processor）
────────────────────────────────────────      ────────────────────────────────────────────
robot.get_observation()
  └─ notify_observation(obs) 发布深拷贝 + capture_time

dispatch_allowed() / acknowledge_hold()
pop() 取队列动作，带 provenance 与观测年龄检查
  └─ 发给机器人/插值

                                               _rtc_loop():
                                                 should_request() 判断队列是否低于 refill 阈值
                                                 begin(observation)：
                                                   - 检查 age、generation、task、anchor
                                                   - 抓队列 snapshot（上一块剩余动作/游标）
                                                   - estimate_delay() 得到 inference_delay
                                                 preprocessor(batch)
                                                 predict_chunk(...)：
                                                   - CHUNK: 直接 predict_action_chunk
                                                   - RTC: 准备 continuation prefix，带
                                                     inference_delay / prev_chunk_left_over
                                                   - postprocessor 得到 canonical 动作
                                                 accept(request, chunk)：
                                                   - 计算 elapsed、measured=ceil(elapsed/interval)
                                                   - 计算 progress=queue.cursor - snapshot.cursor
                                                   - RTC_TRAINED 校验 overlap
                                                   - trim = min(measured, progress)
                                                   - append: ActionQueue.merge(...)
                                                   - aligned: replace_future + 可选 blend
```

控制线程**从不因等待 policy 而阻塞**：`pop()` 取不到动作时进入 starvation 逻辑（若有 hold）；RTC 线程在后台按 `_RTC_IDLE_SLEEP_S = 0.01` 轮询。

### 4）模式：CHUNK / RTC_GUIDED / RTC_TRAINED

`ExecutionMode`：

- **`CHUNK`**：`RTCConfig.enabled=False`。行为接近“动作块 + 异步预取下一块”，但不做 RTC 条件化；`predict_chunk` 直接调 `policy.predict_action_chunk(prepared)`。`should_request` 里额外限制：append 模式下队列里最多只有一个来源的 successor，避免旧观测预测在队列里堆叠。
- **`RTC_GUIDED`**：引导式 RTC（训练无关，policy 侧可通过 correction graph 做引导）；`chunk_inference_context(RTC_GUIDED)` 用 `torch.inference_mode(False)`，因为引导 RTC 需要建立修正图。
- **`RTC_TRAINED`**：checkpoint 本身用 RTC overlap 训练过；`inference_delay` 必须落在 `min(training_max_delay, available, rtc_horizon)` 内，接受时用 `trained_overlap_valid` 校验实测 overlap；连续丢弃 ≥5 次会抛 `_TrainedRTCDelayExceededError`。

### 5）延迟补偿的关键机制

**① 估计延迟（`estimate_delay`）**

- `turnaround` 取最近 100 次完整请求耗时（`deque(maxlen=100)`）的最大值；冷启动用 `_initial_turnaround`（第一次完整请求的 elapsed）。
- `estimate_delay = ceil(turnaround / interval)`；`RTC_TRAINED` 时再夹到 `min(delay or training_max_delay, training_max_delay, available)`；如果当前没有可用的 continuation（`available=0`）则返回 0。
- `effective_refill = max(refill_seconds, turnaround + interval)`，其中 `refill_seconds` 由 `rtc_queue_threshold`（默认 30）/fps 得到；也就是队列播放时长低于阈值或不足以覆盖实测 turnaround 时才发起新请求。

**② 准备 continuation（`prediction.py::_prepare_continuation`）**

- 校验 `model_continuation` 的 shape、dtype、有限性；`RTC_GUIDED/TRAINED` 必须有真实的 continuation prefix，`inference_delay > 0` 而没有 prefix 会报错。
- 长度不足 `rtc_horizon` 时**用最后一个动作重复补齐**；代码注释明确写出原因：归一化坐标里的 0 反解码是数据集均值，不是“保持”，所以不能补零。
- **相对动作重锚**：若 preprocessor 中有启用的 `RelativeActionsProcessorStep`，调用 `reanchor_relative_rtc_prefix(canonical, cached_state, relative_step, normalizer_step, device)` 把上一块 canonical 动作重新锚到当前 state；还要求 canonical 和 model continuation shape 一致。
- 然后调用 `policy.predict_action_chunk(prepared, inference_delay=delay, prev_chunk_left_over=prefix)`；`CHUNK` 只用 `spec.execution_steps`，RTC 用 `spec.prediction_steps`。

**③ 接受和裁剪（`execution.py::accept`）**

- `elapsed = now - submitted_at`；`measured = ceil(elapsed / interval)`（换算成“推理期间已经过去了多少个控制步”）。
- 记录 `LatencyWindow`（默认禁用，可配置窗口）和 `turnarounds`；第一笔单独作为初始估计。
- 观测太旧（`now - capture_time > max_age`）→ 故障 `"Action result source observation is too old"`。
- `progress = queue.snapshot().cursor - request.continuation.cursor`：请求发出后队列实际消费了多少步；`trim = min(measured, progress)`，即从新 chunk 里裁掉已经过时的动作；如果 `trim >= len(actions)` → 故障 `"Inference completed beyond its usable continuation horizon"`。
- **append 合并**（默认 `chunk_merge="append"`）：`ActionQueue.merge(model, actions, measured, task, provenance, snapshot)`，把新动作接在旧队列后，同时保留每段的来源 `ActionProvenance`。
- **aligned 合并**（`chunk_merge="aligned"`）：
  - `trim = snapshot.cursor - anchor`（以观测发布时承诺的游标为锚），取 `future = actions[trim:]`；
  - 旧队列和新 future 重叠 `overlap = min(len(previous), len(future))`；对前 `min(overlap, blend_steps)` 步、在 `blend_indices` 指定的连续维度上做 `(1 - blend_weight) * old + blend_weight * new`（默认 `blend_weight=0.5`），并把 provenance 的 `capture_time` 取两者较早值；
  - 用 `queue.replace_future(future, sources, snapshot)` 原子替换未来部分。
  - 混合只在 `chunk_merge="aligned"` 且 `blend_steps > 0`、`blend_indices` 非空时启用；参数校验不满足会直接报错。

**④ 安全、超时和 hold**

- `ChunkRuntime` 默认参数：`max_observation_age_s=5.0`、`action_timeout_s=10.0`、`startup_timeout_s=120.0`、`action_starvation_grace_s=1.0`；`RTCInferenceEngine` 还有 `language_timeout_s=120.0`、`rtc_queue_threshold=30`。`torch.compile` 开启时 `action_timeout` 用 startup 预算，冷编译不计入普通动作延迟。
- **动作饥饿**：如果队列耗尽、机器人支持 hold，`pop()` 发 hold 并给 `starvation_grace` 秒宽限；机器人不支持 hold 时 `starvation_grace` 强制为 0，耗尽即故障。
- **观测和请求 deadline**：`check_deadlines()` 会在 active 状态下检查 `pending` 的请求超时、startup 超时、starvation 超时；故障会 latch，`invalidate()` 不会清除它。
- **任务切换**：`set_task` 让旧任务结果失效，并（支持 hold 时）请求 hold 后切换；`reset` 清空队列、丢弃观测并递增 `_reset_epoch`，在途 chunk 即使完成也会被丢弃。
- **语言查询/autosteer**：RTC 下文本查询需要机器人支持 position hold；查询期间请求 hold，避免模型在后台生成文本时机器人继续执行旧动作。
- **预热**：`torch.compile` 时至少 3 次预热（RTC 开启）或 1 次（未开）；预热会走 previous chunk 和非零 delay 分支，然后用 `policy.reset/preprocessor.reset/postprocessor.reset` 清理，不留下动作或 processor 状态。

### 6）`LatencyWindow`

`inference/latency.py` 记录完成请求的 `elapsed`（秒），按单调时钟可配置窗口统计；默认禁用，需 `configure(interval_s)` 后 `record(elapsed, completed_at)`、`recent(now)` 查询。主要给诊断和日志用，不直接参与调度（调度用 `turnarounds` 的 deque 最大值）。

### 7）工程含义

- **RTC 不是“猜延迟”**：它同时做了 continuation conditioning（把上一块剩余动作作为 prefix 喂给策略）、按实测 elapsed 裁剪、aligned 模式混合、relative action 重锚、provenance/年龄检查、hold/deadline 保护。只实现其中一半，闭环稳定性会明显变差。
- **时间戳必须是单调时钟且尽量在采样时记录**：`capture_time` 来自 `robot.observation_time`（没有则取 `time.monotonic()`）；如果观测过了很久才进入 `notify_observation`，`max_age` 会直接拒绝。
- **机器人要有 hold 能力**：starvation grace 依赖 `supports_command_hold` / `supports_position_hold`（或 `supports_hold`）；没有 hold 时动作耗尽就是终端故障，适合高实时性但需要上层保证不“饿死”。
- **控制线程每 tick 都要 `dispatch_allowed()`**：即使某 tick 只是插值没有 pop，也要检查当前 action endpoint 的观测年龄；超过 `max_age` 会 latch 故障。
- **相对动作 + RTC 要同时检查**：相对动作的锚点缓存（`RelativeActionsProcessorStep`）和 RTC 的 `reanchor_relative_rtc_prefix` 是两套逻辑，前者保护同步/普通 chunk，后者保护 RTC prefix 的条件化坐标一致。
- **测试建议**：用注入的人工延迟（用 `latency` 或外部 stall）测 CHUNK/RTC_GUIDED/RTC_TRAINED 三种模式，观察 trimmed/overlap/blended 统计（`last_accept`）、starvation 和 deadline 故障；在没有 hold 的机器人上要明确知道 grace=0。

## 四、值得借鉴的实现

- **“文件存储 + 元数据索引”**：v3 的 `meta/episodes/` 记录 offset，API 保持 episode 视图；这让底层可以换 LanceDB、对象存储或自定义 backend。做自己的机器人数据管线时，同样可以把“存储层”和“episode 语义”解耦。
- **数据/模型/硬件三层统一到 transition**：processor 的 `EnvTransition` 让归一化、相对动作、分词、设备搬运都可以独立测试、独立复用；`transform_features` 让 schema 可提前推导，避免录制后才发现特征不匹配。
- **归一化 stats 可覆盖**：`NormalizerProcessorStep` 保留显式传入的 stats，不被 checkpoint 覆盖；这个设计对“用新数据集微调旧模型”很实用，但要在实验记录里写清楚用了谁的 stats。
- **相对动作的锚点生命周期**：`RelativeActionsProcessorStep` 在还有排队动作时冻结 `_last_state`，把“动作块执行期间参考状态不变”这件事显式写成代码约束，而不是靠调用顺序。
- **把延迟处理拆成“estimator + continuation + accept + queue”**：`estimate_delay` 是纯函数（可单测）；`predict_chunk` 只管预测和校验；`accept` 只管合并和裁剪；`ChunkRuntime` 用 generation、provenance、deadline 把异步线程和主线程的竞态收敛到锁内。这是做实时策略部署时很好的结构参考。
- **故障可观测**：`last_accept`、`wait_events`、`LatencyWindow`、`failure_traceback` 和 `drop_queued_actions` 把“为什么停机/丢弃/等待”留给上层和日志，而不是只抛异常。

## 五、复现情况与未做

- [ ] 运行 `lerobot-rollout --inference.type=sync` 控制真实/仿真机器人
- [ ] 运行 `--inference.type=rtc`（RTC_GUIDED / RTC_TRAINED）并记录 `last_accept` 统计
- [ ] 录一个 v3 数据集并验证 `finalize()` 后的加载/推送
- [ ] 用 `scores/` 写入和读取逐帧分数

以上均未运行；本篇结论来自 0.7.2 源码和文档阅读。

## 相关笔记

- 总览：[LeRobot](lerobot.md)
- 模型：[SmolVLA](../models/smolvla.md)、[π0](../models/pi0.md)、[π0.5](../models/pi05.md)、[ACT](act.md)
- 数据集：[Open X-Embodiment](../datasets/open-x-embodiment.md)、[DROID](../datasets/droid.md)
- 代码：[DreamZero 代码笔记](dreamzero.md)
- 专题：[数据](../topics/data.md)、[评测](../topics/eval.md)、[System 0/1/2](../topics/system-0-1-2.md)

## 来源

- 源码和文档：`huggingface/lerobot`，commit `9f4476652dc4371618fcbe1607620e2e3b9e46a2`，版本 0.7.2
- 文档：`docs/source/lerobot-dataset-v3.mdx`、`docs/source/introduction_processors.mdx`
- 源码：`src/lerobot/scripts/lerobot_rollout.py`、`src/lerobot/inference/base.py`、`sync.py`、`rtc.py`、`execution.py`、`prediction.py`、`policy_runner.py`、`latency.py`
- 源码：`src/lerobot/processor/normalize_processor.py`、`relative_action_processor.py`、`pipeline.py`、`device_processor.py`、`tokenizer_processor.py`、`rename_processor.py`、`batch_processor.py`、`policy_robot_bridge.py`
- 源码：`src/lerobot/datasets/`（`LeRobotDataset`、`StreamingLeRobotDataset`、`dataset_reader.py`、`storage/`）
