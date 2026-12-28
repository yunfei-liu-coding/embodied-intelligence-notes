# Embodied Intelligence Notes

具身智能领域的工程师参考资料：公司、论文、模型、代码、数据集的学习与分析笔记。

## 目录

| 目录 | 内容 |
|---|---|
| `roadmap.md` | 学习路线和进度 |
| `future.md` | 未来计划：awesome-rua-vla-wam 星标论文/模型/工具待读清单 |
| `inbox.md` | 收件箱：随手记链接，每周清理 |
| `resources/` | 参考资源：具身智能、物理 AI、世界模型的知名 GitHub 仓库清单；[Embodied-AI-Guide 导读与社区资源](resources/embodied-ai-guide.md)；[具身智能/物理 AI 入门宣传参考资料清单](resources/embodied-ai-promo-references.md)（151 份，含 [Excel 表格](resources/embodied-ai-promo-references.xlsx) 与 [原文 Markdown 文件夹](resources/promo-originals/index.md)）；[芯片公司如何宣传具身智能/机器人/物理 AI](resources/chip-companies-physical-ai-messaging.md) |
| `companies/` | 公司分析 |
| `papers/` | 论文笔记 |
| `models/` | 模型分析 |
| `code/` | 代码仓库阅读笔记 |
| `datasets/` | 数据集和评测基准 |
| `topics/` | 专题：按技术问题组织的对比和综述 |
| `templates/` | 各类笔记的模板 |

## 命名约定

- 一篇笔记只写一个对象；论文、模型、代码仓库文件名用小写 kebab-case，公司和专题用中文名（专题可保留 VLA、WAM、JEPA 等通用缩写）。
- 论文：`papers/YYYY-short-name.md`，例如 `papers/2024-openvla.md`。
- 公司用中文通用名，例如 `companies/智元机器人.md`、`companies/英伟达.md`；专题用中文名，例如 `topics/公司技术路线对比.md`、`topics/VLA概述.md`。
- 模型、代码仓库用通用英文名，例如 `models/pi0.md`、`code/openpi.md`。
- 新建笔记时复制 `templates/` 里对应的模板。

## 链接约定

- 用标准 Markdown 相对链接，例如 `[π0](models/pi0.md)`。
- 每篇笔记至少链接到另外一两篇：模型页链接所属公司和对应论文，代码页链接它实现的模型。
- 引用源码时写明仓库、commit 和文件路径，不把第三方源码放进本仓库。

## 记录原则

- 事实和判断分开写。事实要带来源和日期，这个领域几个月就可能过时。
- 每次修改笔记后更新 front matter 里的 `updated`。

## 工作流

1. 看到论文、发布或仓库，先把链接记到 `inbox.md`。
2. 从收件箱取出一篇，按模板写笔记。
3. 给笔记加上到其他笔记的链接。
4. 每月写一篇对比或综述放进 `topics/`。

从 [roadmap.md](roadmap.md) 开始。
