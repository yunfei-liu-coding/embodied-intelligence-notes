---
type: code
repo: "google-deepmind/mujoco"
commit: "f282b94579a3818c7aa13b42f30fad1e9f0b97ef"
tags: [code, simulation, physics, mujoco, physics-engine]
created: 2026-12-25
updated: 2026-12-25
---

# MuJoCo（google-deepmind/mujoco）

MuJoCo 全称 **Mu**lti-**Jo**int dynamics with **Co**ntact，是 Google DeepMind 维护的通用物理引擎，面向机器人、生物力学、图形学和机器学习，擅长带接触的关节体仿真。它是 robosuite、LIBERO、dm_control、MetaWorld、MuJoCo Playground 等大量操作与强化学习环境背后的物理引擎。

本笔记依据 2026-12-25 的 `main` 分支（commit `f282b94`）、最新 release `4.2.0`（2026-12-16）和官方 README / 文档整理。

- 仓库：<https://github.com/google-deepmind/mujoco>
- 官网：<https://mujoco.org>
- 文档：<https://mujoco.readthedocs.io/>
- 许可证：Apache-2.0
- 最新 release：`4.2.0`（2026-12-16）；官方目标约每月发布一次

## 概况

- **定位**：低层 C 物理引擎 + Python/JavaScript/C#/Unity 绑定 + 可视化工具 + 模型生态，不是完整的机器人学习框架。
- **核心对象**：`mjModel`（编译后的静态模型）、`mjData`（运行时状态和缓存）；C API 面向预分配内存，`mj_step` 是单步仿真入口。
- **平台**：预编译二进制覆盖 Linux x86-64 / AArch64、Windows x86-64、macOS arm64；Python 版本要求 ≥ 3.11。**macOS arm64 原生可用**，本仓库使用的 M4 Pro 是受支持平台。
- **渲染**：经典 viewer、MuJoCo Studio（新版可视化与编辑应用）、离线 `Renderer`（支持 EGL / OSMesa / Filament 等后端，视平台而定），以及 WebAssembly 的 Web 版本。
- **扩展**：C 插件机制、MJCF 模型格式、`MjSpec` 程序化模型编辑、OpenUSD 支持、`.mjz` 归档格式。
- **原论文**：Todorov, Erez, Tassa, *MuJoCo: A physics engine for model-based control*, IROS 2012。

### 4.x 的近期变化

| 版本 | 时间 | 主要内容 |
|---|---|---|
| `4.2.0` | 2026-12-16 | 空间肌腱（spatial tendon）支持绞盘摩擦；新增 `primalnoslip` 求解选项；flex 的 IPC 接触离开实验特性；可变形体约 2 倍加速、普通模型 CPU 约 1.09 倍加速 |
| `4.1.0` | 2026-12-01 | CPU 步进性能平均约 1.4 倍提升（x86-64）；空间肌腱支持多导向件；新增 `mju_QP` 凸二次规划求解器 |
| `4.0.0` | 2026-11-06 | 投机接触（speculative contacts）、弹塑性变形；**Python 发行包拆分**为 `mujoco` / `mujoco-core` / `mujoco-studio` |

还有一个较新的 `mujoco.rollout` 多线程批量 rollout 模块、`mujoco.sysid` 系统辨识、`mujoco.minimize` 非线性最小二乘求解器，以及 3.17 加入的 C 侧批量 API（`mjbatch.h`，Python 中对应 `mujoco.batch`）。

## 目录结构和核心模块

```text
mujoco/
├── src/                 # C/C++ 引擎实现（物理、碰撞、约束求解、编译器、渲染接口等）
├── include/mujoco/      # 公共 C 头文件（mjModel、mjData、API 函数声明）
├── plugin/              # 引擎插件（如 SDF、传感器/执行器扩展）
├── python/mujoco/       # Python 绑定
│   ├── _structs.py/_specs.py 等  # mjModel/mjData/MjSpec 的 Python 封装
│   ├── rollout.py       # 多线程批量 rollout
│   ├── sysid/           # 系统辨识
│   ├── minimize.py      # 非线性最小二乘
│   ├── renderer.py / rendering/  # 离线渲染
│   ├── viewer.py        # 交互式查看器
│   ├── studio/          # 集成 MuJoCo Studio 的入口
│   ├── usd/             # OpenUSD 支持
│   └── batch.py         # 批量 API
├── mjx/                 # JAX 版 MuJoCo（MJX），支持用 vmap/jit 做批量仿真
├── studio/              # MuJoCo Studio（新版图形应用）
├── simulate/            # 经典 simulate 查看器
├── unity/               # Unity 插件
├── wasm/                # WebAssembly / JavaScript 支持
├── model/               # 官方示例模型（人形、肌腱、柔性体等）
├── sample/              # C 示例代码
├── test/                # 测试
└── doc/                 # 文档源文件
```

Python 侧的常用入口：

| 入口 | 作用 |
|---|---|
| `mujoco.MjModel.from_xml_path(...)` | 读取 MJCF/XML 或 `.mjz` 模型 |
| `mujoco.MjData(model)` | 分配运行时状态 |
| `mujoco.mj_step(model, data)` | 推进一个物理步 |
| `mujoco.mj_forward(model, data)` | 只做正向计算（不积分），常用于 IK/可视化 |
| `mujoco.MjSpec` | 用代码构建或修改模型，再编译成 `MjModel` |
| `mujoco.Renderer` | 离线渲染 RGB / 深度 / 分割图 |
| `mujoco.viewer.launch_passive(...)` | 非阻塞交互式查看器 |
| `mujoco.rollout` | 线程级并行执行多条轨迹 |
| `mujoco.sysid` / `mujoco.minimize` | 参数辨识与优化 |
| `mujoco.usd` | USD 场景/模型的导出与导入 |

> 4.0 起 Python 包拆成三个：`mujoco-core`（核心绑定和 C 库）、`mujoco`（完整包）、`mujoco-studio`（Studio 应用）。三者版本必须一致，`import mujoco` 会检查版本，不一致会直接报错并提示一起升级或重装。

## 数据流

```text
MJCF XML / URDF（需转换）/ .mjz 归档 + 网格与纹理
        │
        ▼  mj_loadXML / MjModel.from_xml_path（编译器）
mjModel（静态：关节、几何、质量、执行器、传感器、肌腱等）
        │  MjData(model)
        ▼
mjData（动态：qpos、qvel、act、ctrl、接触、传感器值、时间）
        │
        ▼  每步：
  写入 ctrl / qfrc_applied
  → mj_step(model, data)
      前向运动学 → 碰撞检测 → 约束求解 → 积分 → 传感器更新
  → 读取 data.qpos、data.sensordata、data.contact 等
        │
        ├── 交互查看：mujoco.viewer / simulate / MuJoCo Studio
        ├── 离线渲染：mujoco.Renderer（RGB、深度、分割）
        ├── 批量仿真：mujoco.rollout（多线程）或 MJX / MuJoCo Warp（GPU）
        └── 上层环境：robosuite、LIBERO、dm_control、MetaWorld、MuJoCo Playground 等
```

### 加速路径：MJX 与 MuJoCo Warp

- **MJX（MuJoCo XLA）**：仓库内 `mjx/` 目录，用 JAX 重写 MuJoCo 的物理计算，可以 `jit`、`vmap`、`pmap`，在 GPU/TPU 上批量仿真；适合 JAX 生态的 RL 和研究。功能覆盖度和原生 C 引擎不完全一致，部分新特性会先在原生引擎实现再同步。
- **MuJoCo Warp**：独立仓库 `google-deepmind/mujoco_warp`，基于 NVIDIA Warp 的 GPU 优化版，面向 NVIDIA 硬件的大规模并行仿真；MuJoCo Playground 和 Isaac Lab 的 Newton 后端（MJWarp 求解器）都会用到它。
- **原生 MuJoCo（C）**：单条轨迹、高精度、功能最全，适合模型验证、控制器开发和小规模仿真；macOS 上直接用它即可。

## 怎么跑起来

### 1. 安装

```bash
# 完整 Python 包（含核心绑定与 Studio 入口，版本以 PyPI 为准）
pip install mujoco

# 也可以按需分段安装（三者版本需一致）
pip install mujoco mujoco-core mujoco-studio

# JAX 版
pip install mujoco-mjx
```

要求 Python ≥ 3.11；macOS 需要 arm64 原生 Python（在 Apple Silicon 上用 Rosetta 的 x86_64 Python 会直接导入报错）。推荐使用官方 release 的 wheel，不要从 `main` 源码构建做实验。

### 2. 最小示例（Python）

```python
import mujoco
import mujoco.viewer

model = mujoco.MjModel.from_xml_path("model/humanoid/humanoid.xml")
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:
    while viewer.is_running():
        mujoco.mj_step(model, data)
        viewer.sync()
```

离线前向/控制循环：

```python
for _ in range(1000):
    data.ctrl[:] = 0.0          # 写入执行器控制
    mujoco.mj_step(model, data)

print(data.qpos[:5], data.time)
```

离线渲染（无窗口）：

```python
import mujoco

model = mujoco.MjModel.from_xml_path("model/...")
data = mujoco.MjData(model)
mujoco.mj_forward(model, data)

renderer = mujoco.Renderer(model, height=256, width=256)
renderer.update_scene(data, camera="...")   # 省略 camera 时用默认视角
rgb = renderer.render()
renderer.close()
```

无头服务器的渲染后端通过 `MUJOCO_GL` 选择（Linux 常用 `egl`，没有 GPU 时用 `osmesa`）；macOS 上一般用本地窗口/默认 GLFW，具体支持情况以当前版本文档为准。若渲染报 GL 上下文错误，先检查 `MUJOCO_GL`、显示环境和 Python 是否是 arm64。

### 3. 通过上层框架间接使用

- **LIBERO / robosuite**：只用 `pip install libero` 即可，MuJoCo 由 robosuite 依赖带入。注意它们通常锁定较旧版本的 MuJoCo/robosuite，和 4.2 放同一个环境容易冲突，**建议单独建 venv**，不要把 4.2 强装进旧项目。
- **dm_control**：DeepMind 的控制环境栈，基于 MuJoCo，提供 `dm_control.suite` 等任务。
- **MetaWorld**：基于 MuJoCo 的元学习/多任务操作基准。
- **MuJoCo Playground / reaf-sim**：MuJoCo 团队维护的 sim-to-real 工作流（RL、遥操作、系统辨识、VLM 引导操作），支持 PyTorch（MuJoCo Warp + reaf-sim）与 JAX/MJX 两条路径。
- **MuJoCo Menagerie**：高质量开源机器人模型集合，多数 MJCF 模型可以直接在这里加载。
- **Isaac Lab**：3.0 起默认 Newton 物理后端里的 **MJWarp** 求解器就是基于 MuJoCo Warp，可在 Isaac Lab 的资产/任务 API 下使用。

### 4. 常见坑

- **版本对齐**：`mujoco`、`mujoco-core`、`mujoco-studio` 版本不一致会直接报版本不匹配，升级时三个一起升级；与上层库（robosuite、dm_control、LIBERO）的兼容性也要一起检查。
- **MJCF 编译警告/错误**：惯性参数不足、接触参数不合理、网格路径错误会在 `from_xml_path` 阶段暴露，先修模型再谈调参。
- **URDF 转换限制**：URDF 转 MJCF 不总能保留全部语义（尤其是 mimic、传动、传感器），复杂模型优先直接使用或编写 MJCF。
- **MJX / MuJoCo Warp 与原生引擎不完全等价**：新特性（如部分柔体、肌腱摩擦、接触模型）在加速后端上的支持可能滞后，跨后端复现要核对特性支持表。
- **文档版本**：readthedocs 默认显示 stable，查 4.x 新特性时注意切到对应版本；本笔记对应 4.2.0。

## 值得借鉴的实现

- **编译期模型 + 运行时数据分离**：`mjModel` 只读、`mjData` 预分配，步进过程几乎不分配内存；Python 绑定直接映射 C 结构体，适合高性能仿真接口设计。
- **MJCF 与 `MjSpec`**：XML 声明式建模配合代码化 spec 编辑，模型可以程序化生成和修改；`model/` 和 Menagerie 形成了可复用的模型生态。
- **求解器与约束建模**：接触、摩擦锥、肌腱（4.2 的绞盘摩擦）、柔性体、执行器都有独立的物理建模选项，数值质量是它成为研究标准的原因之一。
- **多级加速而不分裂 API**：原生 C、MJX、MuJoCo Warp、rollout 多线程分别覆盖精度、JAX 训练和 NVIDIA GPU 并行；上层环境只封装 `mjModel/mjData`，迁移路径清楚。
- **文档和测试密度**：`test/`、`model/`、Colab 教程、release notes 和版本化文档齐全，是研究基础设施的工程范例。
- **局限**：MuJoCo 本身不提供任务环境、训练循环和评测协议，需要配合 dm_control、robosuite、Playground 等上层框架；大规模 GPU 并行要转向 MJX 或 MuJoCo Warp。

## 相关笔记

- 代码：[Isaac Lab](isaac-lab.md)、[LeRobot](lerobot.md)、[openpi](openpi.md)
- 数据集：[LIBERO](../datasets/libero.md)（基于 robosuite + MuJoCo）、[Open X-Embodiment](../datasets/open-x-embodiment.md)
- 公司：[NVIDIA](../companies/nvidia.md)
- 模型：[SmolVLA](../models/smolvla.md)、[π0.5](../models/pi05.md)
- 专题：[动作输出方式](../topics/action-output.md)、[VLA 概述](../topics/vla.md)

## 来源

- [google-deepmind/mujoco 仓库（main，commit `f282b94`）](https://github.com/google-deepmind/mujoco)
- [MuJoCo 官方文档](https://mujoco.readthedocs.io/)
- [MuJoCo 官网](https://mujoco.org/)
- [GitHub Releases：4.2.0 / 4.1.0 / 4.0.0](https://github.com/google-deepmind/mujoco/releases)
- [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie)
- [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground)
- [MuJoCo Warp](https://github.com/google-deepmind/mujoco_warp)
- [reaf-sim](https://github.com/google-deepmind/reaf-sim)
- [Isaac Lab 文档：Physics Backends](https://isaac-sim.github.io/IsaacLab/main/)
