---
type: company
tags: [humanoid, vla, world-model, automotive, china]
created: 2026-12-26
updated: 2026-12-26
---

# 小鹏机器人（XPeng Robotics / IRON）

小鹏集团（XPeng Inc.，NYSE:XPEV、HKEX:9868）旗下机器人业务；2016 年起有鹏行智能/XPENG Robotics 的机器人探索，2026 年成为集团“物理 AI”战略核心。总部广州，产品是 IRON 人形机器人。官网 xiaopeng.com/airobot.html。

## 定位和产品

小鹏把机器人当作“物理 AI”的载体，复用自动驾驶的图灵芯片、VLA 模型、世界模型、数据工厂和供应链，目标是 2027 年量产上市。

| 版本/节点 | 时间 | 规格/要点 |
|---|---|---|
| IRON 首秀 | 2025-11 科技日 | 公司口径 82 自由度、单手 22 自由度，VLT + VLA + VLM 架构；因“猫步”太像人被质疑真人扮演，公司以一镜到底视频、剪开皮肤自证 |
| IRON 量产版 | 2026-11 科技日/官网 | 170 cm、62 kg、全身 76 自由度、单手 21 自由度、1,500+ 触觉点、核心区域触觉覆盖 >80%；3 颗图灵 AI 芯片、有效算力 2,250 TOPS；720° 视觉 + 9 麦克风；行业量产首发全固态电池（电芯能量密度 ≥300 Wh/kg），充电 20 分钟工作 1.5 小时 |
| 软件架构 | 2026-11 | 图灵具身智能架构 VLA 3.0，分 System 2 认知决策 / System 1 运动策略 / System 0 实时执行 |
| 产线 | 2026-09-08 | 首条人形机器人产线启用，核心自动化率 >80%，首台完成自动化总装并自主走下产线 |
| 数据工厂 | 2026 | 广州约 5 万㎡，250+ 场景、15 类岗位 |

量产与定价：原计划 2026 年底量产、2027 年上市；2026-11 后改为 **2027-01 硬件量产、2027 Q1 进门店实习、Q2 正式发布、下半年全球上市**；定价超 30 万元，目标利润率约 50%，约 98% 面向外部商业伙伴（公司口径）。

## 团队来源

- 机器人业务起源可追溯到 2016 年深圳鹏行智能（XPENG Robotics），2022-07 完成超 1 亿美元 A 轮（IDG 领投）。
- **2026-06 机器人业务负责人米良川离职**，何小鹏亲自兼任机器人中心及产品部负责人；2026-12 副总裁顾捷全职负责机器人硬件；两名核心人才加盟（南方财经 2026-12-25）；2027 年研发团队目标超千人。
- 2026-12-21 内部通报机器人团队个别员工疑似违规转移核心技术资料，已报案。
- 团队兼具车企自动驾驶/芯片工程背景和机器人硬件招聘，人员流动较频繁。

## 融资和客户

### 融资与估值

- 2022-07 XPENG Robotics A 轮超 1 亿美元（IDG 领投）。
- **2026-08-24 机器人业务完成首轮融资超 9 亿美元，投后估值超 63 亿美元（约 430 亿元）**，IDG 领投、高榕参投、腾讯和阿里战略投资；小鹏仍控股并并表，计划 18 个月内逐步独立。

### 营收与交付

- 2026Q2 集团营收 197.4 亿元、Q3 242.8 亿元，财报**未单独披露机器人收入或出货**。
- 2026 年机器人实际交付为零，2027 年量产后才有可比的出货/收入口径；未见第三方（Counterpoint 等）小鹏机器人出货排名。
- 客户预期：先进入小鹏门店做导购/实习，再对外销售给商业伙伴；具体客户名单未公布。

## 技术路线

- **数据怎么来**：自建广州 5 万㎡ 数据工厂，覆盖 250+ 场景、15 类岗位；另一部分来自自动驾驶积累的视觉/世界模型数据。具体真机轨迹规模未披露。
- **硬件是否自研**：本体、图灵 AI 芯片自研（单颗 750 TOPS，2025Q3 量产装车，已获大众定点），灵巧手 21 自由度、1,500+ 触觉点；**全固态电池电芯不自研**，供应商待定（一家海外、一家中国），小鹏自研 PACK/BMS/热管理，2026-10 固态电池小批量下线。公司称“行业量产首发”，实际量产上车/上机时间待验证。
- **模型和基座**：
  - 第二代 VLA（2025-11）：视觉到动作端到端；VLA 2.0 面向商业伙伴“开源”（大众首发、2027 全球交付），但未见公开权重或仓库。
  - 世界模型：X-World（技术报告 arXiv:2603.19979，2026-04）、X-Foresight、X-Cache、X-Mind（CVPR 2026 披露图谱）。
  - 图灵具身智能架构 VLA 3.0（2026-11）：S2/S1/S0 三层，IRON VLM。
- **开源仓库和工程博客**：公开代码以研究项目为主，如 [groundingpi/GroundingPI](https://github.com/groundingpi/GroundingPI)（2026-11-04，视觉感知模型）；IRON SDK 计划开放但尚未公开。VLA 2.0“开源”是面向商业伙伴的授权模式，不等同于社区开源。

## 我的判断

- 小鹏是“车企做机器人”的最强样本：芯片（图灵 750 TOPS×3）、端到端 VLA、世界模型、数据工厂、产线和资金都可从汽车业务复用，IRON 的 76 自由度、固态电池、触觉覆盖在量产机型里参数激进。
- 但 2026 年节奏明显后移：原定 2026 年底量产改为 2027-01 硬件量产、Q1 门店实习、Q2 发布；负责人米良川离职、核心资料外泄报案，说明团队与交付仍在磨合。50% 利润率、30 万元定价、98% 外部销售都是公司口径。
- 与创业公司相比，小鹏优势是量产工程和渠道，弱点是机器人业务历史多次调整（鹏行 → 集团机器人中心 → 独立融资），软件开源程度低，“VLA 2.0 开源”对象是大众等商业伙伴而非社区。
- 对工程师：值得读的是 X-World 技术报告和 GroundingPI；IRON 的 S0/S1/S2 分层可与 Figure Helix 02、[SONIC](../models/sonic.md) 对照，见 [System 0/1/2](../topics/system-0-1-2.md)。量产版本参数以官网为准。
- 对比：[智元](agibot.md)、[宇树](unitree.md) 已经规模化出货，小鹏还在 0 台；[众擎](engineai.md) 的多位高管来自小鹏体系（李力耘、陈永海），可见小鹏在自动驾驶和机器人人才上的外溢。

## 相关笔记

- 专题：[人形机器人与全身控制](../topics/humanoid.md)、[System 0/1/2 三层架构](../topics/system-0-1-2.md)、[世界模型与 WAM](../topics/world-model-wam.md)、[VLA](../topics/vla.md)
- 模型：[SONIC](../models/sonic.md)
- 同类公司：[Physical Intelligence](physical-intelligence.md)、[NVIDIA](nvidia.md)、[智元机器人](agibot.md)、[宇树科技](unitree.md)、[众擎机器人](engineai.md)

## 来源

- 小鹏官网：[小鹏机器人业务首轮融资超 9 亿美元](https://www.xiaopeng.com/news/company_news/5585.html)，2026-08-25
- 小鹏官网：[小鹏 IRON 产品页](https://www.xiaopeng.com/airobot.html)，2026-12-26 查看
- 小鹏官网：[小鹏机器人生产线正式启用](https://www.xiaopeng.com/news/company_news/5592.html)，2026-09-09
- XPENG：[XPENG UNVEILS TURING PHYSICAL AI ARCHITECTURE, AND DEBUTS IRON](https://www.xpeng.com/news/01a212b0d830a1e838d68a02a2110174)，2026-11-25
- 华尔街见闻：[小鹏机器人拟定价超 30 万元，何小鹏称 3-5 年利润超汽车业务](https://wallstreetcn.com/articles/3787370)，2026-12-04
- 中国证券报：[小鹏集团二季度营收 197.4 亿元 机器人业务完成超 9 亿美元首轮融资](https://www.cs.com.cn/ssgs/07/2026/12/04/detail_2026120410056636.html)，2026-12-04
- 经济参考报：[小鹏集团第三季度交出高质量答卷](http://www.jjckb.cn/20261117/51e94304beed4af985d402f2b2fde0b3/c.html)，2026-11-17
- 证券日报：[定位面向全球的具身智能公司 小鹏科技日公布物理 AI 涌现成果](http://www.zqrb.cn/auto/qichedongtai/2025-11-06/A1762412540630.html)，2025-11-06
- XPENG：[GroundingPI, an Open-Source Visual Perception Model for Physical AI](https://www.xpeng.com/news/01a1e8c0d4e7a1e838d68a02a2110051)，2026-11-04
- BusinessWire：[XPENG Robotics Completes US$100 Million Series A Fund Raising](https://www.businesswire.com/news/home/20220712005559/en/XPENG-Robotics-Completes-US-100-Million-Series-A-Fund-Raising)，2022-07-12
- 同花顺/21 财经：[小鹏机器人业务负责人米良川已于近期离职](https://stock.10jqka.com.cn/20260630/c677842873.shtml)，2026-06-30
- 南方财经/21 世纪经济报道：[小鹏机器人冲刺量产：副总裁 All in，两名核心人才加盟](https://www.sfccn.com/2026/12-25/wOMDE1MThfMjM1MTIwOQ.html)，2026-12-25
- 小鹏官网：[VLA 2.0 面向全球商业伙伴开源](https://www.xiaopeng.com/news/company_news/5575.html)，2026-06-24；[CVPR 世界模型图谱](https://www.xiaopeng.com/tech_research/5615.html)，2026-06-04
