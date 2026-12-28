---
type: code
repo: "allenai/vla-evaluation-harness"
commit: "6d76f0e68201686ed8d88b9d8892b77a3e3827e4"
tags: [code, evaluation, benchmark, vla, harness, docker, websocket, ai2, libero, simpler-env]
created: 2026-12-25
updated: 2026-12-28
---

# vla-evaluation-harness（allenai/vla-evaluation-harness）

AllenAI 开源的 VLA 评测框架，目标是一句话：**"One framework to evaluate any VLA model on any robot simulation benchmark."** 模型服务器和基准环境通过 WebSocket 协议解耦，基准跑在独立 Docker 容器里，支持 episode 分片 + GPU 批量推理、SQLite 记录与导出、训练中在线评测，并给出复现报告和按论文报告汇总的 leaderboard。

本笔记依据 2026-12-25 的 `main` 分支（commit `6d76f0e`，2026-12-21）、最新 tag `v0.9.0`（2026-11-03）和 README / 架构文档 / 源码整理。

- 仓库：<https://github.com/allenai/vla-evaluation-harness>
- PyPI 包名：`vla-eval`（命令行也是 `vla-eval`）
- Leaderboard：<https://allenai.github.io/vla-evaluation-harness/leaderboard/>
- 许可证：Apache-2.0
- 要求：Python ≥ 3.11，SQLite ≥ 3.24 且带 JSON 支持（uv 管理的 Python 自带合适版本）
- 近期版本：v0.1.0（2026-04）→ v0.4.0（2026-07，记录默认开启、LeRobot 桥接）→ v0.5.0（2026-08，RoboDojo、CPU 渲染）→ v0.6.0（2026-09，Python API、Charliecloud）→ v0.9.0（2026-11）

## 解决什么问题

VLA 论文各自维护私有评测脚本，基准依赖冲突、观测格式和动作约定不统一、结果无法复现：

- **模型 × 基准的笛卡尔积**：以前每换一个模型/基准都要重写胶水代码；harness 把模型接入一次、基准接入一次，矩阵自动填满。
- **依赖地狱**：每个 benchmark 的依赖（MuJoCo、SAPIEN、Isaac Lab、PyBullet、OmniGibson、JAX 等）放进独立 Docker 镜像，模型端则是单文件 `uv` 脚本，互不污染。
- **评测太慢**：episode 分片（环境并行）+ 模型服务器 `predict_batch`（GPU 批量推理）两层并行。README 给的数据：DB-CogACT 7B 在 LIBERO Spatial 上从约 14 小时降到约 18 分钟（50 shards、B=16、1×H100），**2000 个 episode 约 47 倍加速**。
- **缺少可信的复现基准**：`docs/reproductions/` 逐代码库记录复现结果（OpenVLA 76.2 vs 76.5、π0.5 97.7 vs 96.9、OpenVLA-OFT 96.7 vs 97.1、X-VLA 97.4 vs 98.1、π0.5 via LeRobot 100%、GR00T N1.7 99% 等）和踩坑分类；leaderboard 汇总各论文报告值的中位数和分歧。
- **训练中评测**：`vla_eval.evaluate(MyModelServer(model), "config.yaml")` 一行 API 即可在训练循环里跑基准。

## 目录结构和核心模块

```text
vla-evaluation-harness/
├── src/vla_eval/
│   ├── api.py                  # Python API：evaluate(model_server, config)
│   ├── cli/main.py             # 命令行：run / serve / export / test 等
│   ├── orchestrator.py         # 读取配置、创建 benchmark、跑 episode、汇总
│   ├── connection.py           # benchmark ↔ model server 的 WebSocket 客户端
│   ├── protocol/               # WebSocket + msgpack 消息、numpy/image 编解码
│   ├── config.py、registry.py
│   ├── recording.py            # SQLite 记录（每步行、episode 结果、eval 元数据）
│   ├── benchmarks/             # 每个基准一个子包（环境逻辑、任务定义、观测/动作适配）
│   │   ├── base.py             # 异步 Benchmark、StepBenchmark、VectorStepBenchmark
│   │   ├── libero/ libero_plus/ libero_pro/ libero_mem/
│   │   ├── simpler/ calvin/ robocasa/ robocasa365/ robotwin/ robodojo/
│   │   ├── robomme/ molmospaces/ behavior1k/ duobench/ kinetix/ ladder/
│   │   ├── maniskill2/ mikasa/ vlabench/ robocerebra/ ocbench/
│   │   └── video.py            # 流式 mp4 录制
│   ├── model_servers/          # 模型服务端：base.py（predict / predict_batch）
│   │   ├── openvla.py pi0.py oft.py groot.py lerobot.py xvla.py vlanext.py
│   │   ├── cogact.py cosmos_policy.py molmobot.py rtc.py starvla.py dexbotic/
│   │   ├── robodojo_pi05.py robocasa365_groot.py mme_vla.py
│   │   ├── serve.py（HTTP /health、/config + WebSocket 服务）
│   │   └── daemons.py、predict.py、engine.py
│   └── columns.py、dirs.py、docker_resources.py
├── configs/
│   ├── benchmarks/<基准>/       # 评测 YAML（suite、episode 数、Docker 设置、参数）
│   └── model_servers/<模型>/    # 模型服务器 YAML（checkpoint、batch 参数等）
├── docker/                     # 各基准 Dockerfile / 构建脚本
├── docs/                       # architecture、benchmarks、design-philosophy、reproductions、tuning-guide、rfcs
├── examples/pusht_train_eval/  # 自包含训练 + 在线评测示例
├── experiments/                # bench_demand.py、bench_supply.py（并行度调优）
├── leaderboard/                # 汇总各论文报告分数的站点生成
├── skills/                     # add-benchmark / add-model-server / run-evaluation 的 Agent Skill
├── scripts/run_sharded.sh      # 一键启动多个 shard 并自动 export
├── tests/、AGENTS.md、CLAUDE.md、Makefile、pyproject.toml
```

### 支持的基准（按维护 tier）

| Tier | 基准 | 评测内容 | 仿真器 |
|---|---|---|---|
| 1（每次 release 发布镜像，优先复现） | LIBERO、LIBERO-Pro、LIBERO-Plus、RoboCasa、RoboCasa365、RoboTwin 2.0、RoboDojo（许可受限） | 桌面操作、鲁棒性扰动、厨房、双臂、双 ARX | MuJoCo / SAPIEN 3 / Isaac Lab |
| 2（过 smoke test 后发布） | SimplerEnv、CALVIN、RoboMME、MolmoSpaces-Bench | real-to-sim、长程任务链、记忆任务、多场景操作 | SAPIEN 2 / PyBullet / MuJoCo |
| Community（只提供 Dockerfile） | LIBERO-Mem、RoboCerebra、MIKASA-Robo、ManiSkill2、VLABench、DuoBench、Kinetix、LADDER、BEHAVIOR-1K（许可受限）、OCBench | 记忆、规划、通用技能、双臂、2D 控制、长程、家务、MuJoCo Warp 向量环境 | 多种 |

### 支持的模型服务器

OpenVLA、π0 / π0-FAST、GR00T N1.6、OpenVLA-OFT、X-VLA、CogACT、RTC、VLANeXt、MolmoBot（官方集成），以及 dexbotic 的 DB-CogACT、starVLA 的 QwenGR00T / QwenOFT / QwenPI / QwenFAST、LeRobot 桥接（π0.5、GR00T N1.7、MolmoAct2、VLA-JEPA、LingBot-VA、SmolVLA、FastWAM 等）。每个模型/基准目录都有 README 说明配置和镜像。

### 核心抽象

| 组件 | 职责 |
|---|---|
| `Benchmark` / `StepBenchmark` / `VectorStepBenchmark` | 环境逻辑；同步 step 或向量化多环境 |
| `Connection` | benchmark 侧客户端，WebSocket + msgpack 与模型服务器通信 |
| `ModelServer`（`predict` / `predict_batch`） | 模型推理，`__init__` 里完成权重加载 |
| `SyncEpisodeRunner` / `LiveEpisodeRunner` / `VectorEpisodeRunner` | 同步、实时（环境持续运行，等待动作时 hold）、向量化执行循环 |
| `Orchestrator` | 解析配置、创建 benchmark、管理 episode 和结果 |
| `ResultCollector` | episode → 任务 → 基准指标聚合、JSON 输出和摘要表 |
| `recording.py` | SQLite 记录每步数据和结果，配合 `vla-eval export` |
| `import resolution` | 配置里的 `"module:Class"` 字符串延迟解析 |

## 数据流

```text
评测端（可能在本机 Docker 容器里）              模型端（GPU 主机）
┌──────────────────────────────┐             ┌────────────────────────────┐
│ vla-eval run -c benchmark.yaml│             │ vla-eval serve -c model.yaml│
│  Orchestrator                 │             │  ModelServer.__init__ 加载权重│
│    └─ Benchmark（LIBERO…）     │  WebSocket  │  /health、/config          │
│       obs → Connection ───────┼── msgpack ─►│  predict(obs) / predict_batch│
│       action ← Connection ◄───┼─────────────│  on_episode_start 等回调    │
│       step / reward / done    │             └────────────────────────────┘
│    └─ Recording（SQLite）      │
└──────────────────────────────┘
        │ 单 shard/单实例自动 export
        ▼
results/recording-<eval_id>.sqlite → vla-eval export → 每 episode JSONL + 汇总 JSON
        │
        ▼
wandb / trackio（可选，按 eval_id 关联）+ 摘要表
```

- **同步 episode 流程**：runner 发 `EPISODE_START` → 服务器 `on_episode_start` 后回 `EPISODE_READY` → 发首帧观测 → 服务器回动作 → 环境 step → 循环到 done；`timeout` 和错误通过 `ERROR` 消息返回。
- **分片（episode sharding）**：多个进程用同一 `--eval-id`、不同 `--shard-id/--num-shards`，从共享 SQLite 队列认领 `(task, episode)` 工作项；某个 shard 连续 3 个 episode 报错会以退出码 3 退出，`--requeue-unhealthy` 把未完成项交还队列；全部结束后 `vla-eval export` 合并。`scripts/run_sharded.sh` 封装了启动和失败重启（最多 10 次）。
- **批量推理**：模型服务器覆盖 `predict_batch(obs, rows)`，配置 `max_batch_size > 1`、`max_wait_time`（默认 0.01s）把多个 episode 的观测合成一次前向。
- **实时评测（live）**：基准时钟持续推进，首个动作到达前环境保持 hold action，用来测真实推理延迟对策略表现的影响。

## 怎么跑起来

### 安装

```bash
pip install vla-eval
```

或从源码（README 示例钉在稳定分支）：

```bash
git clone --branch v0.7.0 https://github.com/allenai/vla-evaluation-harness.git
cd vla-evaluation-harness
uv sync --python 3.11 --all-extras --dev --group leaderboard
```

`pyproject.toml` 里设了 `exclude-newer = "2026-11-02"`，避免新克隆解析到未审计的新版本依赖；建议按 README 版本或 tag 使用。

### 快速开始（两个终端）

```bash
# 终端 1：模型服务器（GPU 主机）
vla-eval serve --config configs/model_servers/db_cogact/libero.yaml
curl -fsS http://host:port/health   # 返回 HTTP 200 表示就绪

# 终端 2：评测（基准默认跑在 Docker 容器里）
vla-eval run --config configs/benchmarks/libero/smoke_test.yaml
# 完整评测：10 任务 × 50 episode
vla-eval run --config configs/benchmarks/libero/spatial.yaml
```

- 结果保存在 `results/`（JSON / SQLite 导出）。
- 没有 Docker 时可用 `--no-docker` 本地运行；没有 root 权限可用 `--runtime charliecloud` 跑同样镜像。
- 其他组合：SimplerEnv + X-VLA（`configs/model_servers/xvla/simpler_widowx.yaml` + `configs/benchmarks/simpler/widowx_vm.yaml`）、CALVIN + DB-CogACT、LIBERO + LeRobot π0.5（`configs/model_servers/lerobot/pi05_libero.yaml`）。

### Python API（训练时评测）

```python
import vla_eval

results = vla_eval.evaluate(MyModelServer(model), "configs/benchmarks/libero/smoke_test.yaml")
print(results[0]["mean_success"])
```

示例项目：`examples/pusht_train_eval/`（自包含训练 + 每 N 步评测，不需要 clone 仓库）。

### 批量并行

```bash
# 方式一：helper 脚本，自动分片 + export
./scripts/run_sharded.sh -c configs/benchmarks/libero/spatial.yaml -n 50

# 方式二：手动
EVAL_ID=$(uuidgen)
vla-eval run -c configs/benchmarks/libero/spatial.yaml --eval-id "$EVAL_ID" --shard-id 0 --num-shards 4 &
vla-eval run -c configs/benchmarks/libero/spatial.yaml --eval-id "$EVAL_ID" --shard-id 1 --num-shards 4 &
wait
vla-eval export "results/recording-$EVAL_ID.sqlite"
```

模型服务器配置开启 `max_batch_size`（如 16）和 `max_wait_time`（如 0.05）。并行度用 demand/supply 方法调：`experiments/bench_demand.py` 测环境吞吐 λ(N)，`experiments/bench_supply.py` 测模型吞吐 μ(B)，工作点取 `λ(N) < 0.8·μ(B*)`，详见 `docs/tuning-guide.md`。

### Docker 镜像

```bash
docker pull ghcr.io/allenai/vla-evaluation-harness/libero:latest
docker/build.sh                          # 构建全部（跳过许可受限镜像）
docker/build.sh libero                   # 单个
docker/build.sh behavior1k --accept-license behavior1k   # 许可受限（Isaac Sim EULA）
```

也可以在评测 YAML 里写 `docker.build: <context>` 从自己的 Dockerfile 现场构建（Push-T 示例就是这样）。

### 记录与导出

- `vla-eval run` 写 `results/recording-<eval_id>.sqlite`；`vla-eval export DB [-o DIR]` 导出 JSONL 和汇总 JSON；`--no-save` 关闭记录。
- W&B / trackio 可选：harness 注入 `id=<eval_id>` + `resume="allow"`，其余配置用对应后端的环境变量（`WANDB_*`、`TRACKIO_*`）。

### 踩坑记录

- **等 `/health` 返回 200 再跑评测**：模型权重在 `__init__` 加载，加载完成才开始监听；如果 `__init__` 抛错（OOM、checkpoint 路径错），进程直接退出。
- **`Permission denied`**：容器内默认以 root 运行，宿主 `output_dir` 变成 root 所有，`vla-eval export` 写不进；在评测 YAML 里设 `docker.user: host` 或显式 uid:gid。
- **SQLite 版本**：需要带 JSON 支持的 SQLite ≥ 3.24；系统 Python 可能太旧，用 uv 管理的 Python。
- **共享存储限制**：分片模式要求共享存储支持 SQLite 锁和同步，NFS 等可能出问题。
- **许可受限镜像**：RoboDojo、BEHAVIOR-1K、LADDER 部分套件涉及 Isaac Sim EULA，ghcr 不发布，需本地 `docker build.sh <name> --accept-license <name>`。
- **分片失败排查**：shard 因前 3 个 episode 全错而以退出码 3 终止时，看日志确认是环境依赖、模型服务地址还是配置问题；`--requeue-unhealthy` 会把未完成工作项放回队列。
- **不复现先查报告**：`docs/reproductions/common-pitfalls.md` 和逐代码库 md 记录了常见问题（动作范围、图像通道顺序、prompt 格式、种子、评测协议），动手前先读能省大量时间。
- **Sim 环境 GPU 需求**：LIBERO/MuJoCo 可 CPU 渲染，但 SAPIEN 系（SimplerEnv、RoboTwin）需要 Vulkan/GPU；容器需按 YAML 配置 GPU 访问。

## 值得借鉴的实现

- **协议层解耦模型与基准**：WebSocket + msgpack + numpy codec，benchmark 容器和模型服务器只依赖这层协议；换模型不用改环境，换基准不用改模型服务。做评测平台或分布式 RL 时可以直接借鉴"协议 + 服务端 + 客户端"的分层。
- **Docker 做环境隔离、uv 做模型隔离**：基准镜像版本固定、每模型一个带内联依赖声明的单文件 uv 脚本，避免了一个巨型 venv 解决不了的所有依赖冲突；同时提供 `--no-docker` 和 Charliecloud 兼容无 root 环境。
- **分片 + 批量的两层并行和 demand/supply 调优**：不是简单堆进程，而是用实测吞吐曲线决定 shard 数和 batch 大小；`run_sharded.sh` 自动重启失败分片、`export` 保证"最后一次成功尝试"语义。
- **实时（live）评测**：显式建模"环境在推理期间继续运行"，用 hold action 保持环境状态，能暴露离线回放看不到的延迟问题，比传统同步评测更接近真机部署。
- **记录即真相源**：SQLite 记录每步观测/动作/奖励，支持断点续跑、分片合并、导出、可视化和联动 wandb；`eval_id` 贯穿记录和 tracker。
- **复现报告作为一等文档**：每个代码库一份复现记录（分数、置信区间、任务级差异、坑），`docs/benchmarks.md` 汇总 tier 和复现状态，leaderboard 汇总论文报告值；这比只给"我们跑了 X%" 更有工程价值。
- **用 Agent Skills 写集成指南**：`skills/add-benchmark`、`add-model-server`、`run-evaluation` 配合仓库根目录 `AGENTS.md`/`CLAUDE.md`，让 AI 编程助手按统一流程接入新模型/基准，是仓库文档的新形态。
- **工程细节**：pinned `exclude-newer`、hatch-vcs 动态版本、ruff/ty/pytest、Docker 镜像 tier 与 smoke test、GPU 资源声明、结构化错误类型（如 `EnvUnusableError`）、退出码规范（shard 不健康退出码 3）。
- **局限**：依赖 Docker/容器和外部模型服务，部署门槛高于单仓库脚本；并非所有基准都能 1-tier 维护；新模型或新基准接入仍需按协议实现 `predict_batch`/观察映射；许可受限基准不能开箱拉镜像。

## 相关笔记

- 代码：[SimplerEnv](simpler-env.md)、[OpenVLA](openvla.md)、[OpenVLA-OFT](openvla-oft.md)、[Isaac-GR00T](isaac-groot.md)、[openpi](openpi.md)、[LeRobot](lerobot.md)、[Isaac Lab](isaac-lab.md)、[Robosuite](robosuite.md)、[ManiSkill](maniskill.md)
- 数据集：[LIBERO](../datasets/libero.md)、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 模型：[π0.5](../models/pi05.md)、[GR00T N1.7](../models/groot-n17.md)、[SmolVLA](../models/smolvla.md)
- 专题：[VLA 概述](../topics/VLA概述.md)

## 来源

- [allenai/vla-evaluation-harness（main，commit `6d76f0e`，2026-12-21）](https://github.com/allenai/vla-evaluation-harness)
- [README.md](https://github.com/allenai/vla-evaluation-harness/blob/main/README.md)、[docs/architecture.md](https://github.com/allenai/vla-evaluation-harness/blob/main/docs/architecture.md)、[docs/benchmarks.md](https://github.com/allenai/vla-evaluation-harness/blob/main/docs/benchmarks.md)、[docs/reproductions/README.md](https://github.com/allenai/vla-evaluation-harness/blob/main/docs/reproductions/README.md)
- 源码：[src/vla_eval/cli/main.py](https://github.com/allenai/vla-evaluation-harness/blob/main/src/vla_eval/cli/main.py)、[src/vla_eval/orchestrator.py](https://github.com/allenai/vla-evaluation-harness/blob/main/src/vla_eval/orchestrator.py)、[src/vla_eval/recording.py](https://github.com/allenai/vla-evaluation-harness/blob/main/src/vla_eval/recording.py)、[pyproject.toml](https://github.com/allenai/vla-evaluation-harness/blob/main/pyproject.toml)
- [Releases（v0.9.0 等）](https://github.com/allenai/vla-evaluation-harness/releases)、[Leaderboard](https://allenai.github.io/vla-evaluation-harness/leaderboard/)
- [PyPI: vla-eval](https://pypi.org/project/vla-eval/)
