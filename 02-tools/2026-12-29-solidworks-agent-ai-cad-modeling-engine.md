# SolidWorks Agent：面向 AI 代理（Claude Code / Codex / Cursor）的 SolidWorks 2024 自动建模引擎（songchengtie/solidworks-agent，仓库核对）

- 来源：公众号（机器/机械类推广稿，作者未署名），《疑似 AI 发展的最大受益者出现了！北邮大佬制作的 solidworks 自动建模神器震撼登场！》，2026-12-29
- 原文链接：https://mp.weixin.qq.com/s/2nOAstGVRMTznEv-1oNT-Q
- 仓库：[songchengtie/solidworks-agent](https://github.com/songchengtie/solidworks-agent)（v1.4.0）
- 收录日期：2026-12-29

---

## ⚠️ 先说清匹配情况

公众号正文**只有 598 字、无项目名、无仓库链接**（CTA 是「扫码领安装包+学习资料」），仅凭正文无法确定具体项目。本次按「功能 + 发布时间 + 作者画像」在 GitHub 上核对了 5 个同类项目，最匹配的是 `songchengtie/solidworks-agent`（**12-25 建仓、12-29 还在 push**，即发文当天）。但「北邮硕士」这一身份**无法从仓库核实**（仓库 owner 信息里没有学校），故标注为公众号单方说法。

同类项目对照（本次核对）：

| 仓库 | 定位 | 备注 |
|---|---|---|
| **songchengtie/solidworks-agent**（v1.4.0） | 千件级**大型装配体**自动化：离线索引、改型试装+干涉归因、全定义参数化建模、国标工程图+加工文件打包（CLI + MCP） | ✅ 最匹配（功能/发布时间/「面向 AI 代理」均吻合）；**3 star**、license `NOASSERTION`（非标准协议） |
| Ilaye-genai/solidworks-AI | 单件 3D 建模为主（text/voice/image → part） | 5.7k star，功能面更窄，不覆盖「大型装配体 + 国标出图」 |
| linxi27667/agent-solidworks-flow | 24 工具零依赖 MCP、No-Fake-Success 校验+回滚、STEP/DXF 双轨解析 | 覆盖面广，但定位偏「审图+批处理」 |
| delancy827/solidworks-skills | 技能包（03_drawing.py 工程图） | 轻量 |
| Ilaye-genai/autonomous-solidworks-agent | 自主 agent 建模 | 与 solidworks-AI 同作者 |

> 若公众号指的其实是上表某一条而非 `solidworks-agent`，本篇功能描述不适用，请以原文 CTA 领取的资料包为准。

---

## 仓库硬数据（⚠️ 均出自作者 README/文档，未独立核实）

- **离线索引性能**：ROBOCON 实车装配（**1,840 实例 / 3,994 条配合**），传统 `pywin32` 跨进程读 232 秒 → 进程内 C# 内核 **2.4 秒**；完整检查 342 秒 → 115 秒；索引后零件检索中位延迟 **1.7 ms**。
- **出图**：国标 A1 工程图出图耗时 **381.39 秒 → 52.87 秒**（同一总装）。
- **高教杯国赛真题盲测**：基于 5 页 PDF，**57 分 43 秒**完成 29 个原生 `.SLDPRT` + 33 个实例总装；独立进程复开核验草图全部完全定义、固定关系 0；有参考的 23 件体积偏差合计 **1.78%**（8 件单件 ≤1%）。
- **国赛 25 套参考装配采集**：SolidWorks 会话数 75 → 25，总耗时 72.06 分钟 → 30.61 分钟，节省 **57.52%**。
- **`fab-pack` 加工包**：4 种材料（铝件/钢件/碳板/3D 打印件/外购件）从建模到 A3 出图打包，单清单仅 **2 次 SolidWorks 启动、152 秒**。

## 定位差异（作者 README 自述）

- 主打**超大型装配体**（千件级）而非单件，这是与 `Ilaye-genai/solidworks-AI` 等单件路线的核心区别。
- 面向 **Claude Code / Codex / Cursor** 等 AI 代理，CLI + MCP 双通道。
- 强调「强约束建模 + 独立进程冷复开验收」——禁止用批量「固定」替代几何约束，每次写操作用独立进程重开核验草图定义完整度。

## 怎么看

- 这篇公众号是**典型推广稿**（正文短、无项目名、CTA 领资料），信息密度低；真正有价值的是 README 里的工程化数字（索引/出图/盲测的秒级计时、体积偏差百分比）。
- 「AI + 传统 CAD」这条线库里已有 [Codex + MiniMax H3 / Seedance 2.5：不会写分镜也能做 AI 视频](../02-tools/2026-09-07-codex-minimax-h3-seedance-video-workflow.md)（AI 视频），本篇是 **AI + 机械 CAD** 的对应面——同一套「AI 代理驱动传统专业软件」的思路。
- **`license: NOASSERTION`** 值得留意：3 star 的早期项目，协议未定，商用前需确认。

## 数据核实（2026-12-29）

| 说法 | 核实结果 |
|---|---|
| 项目名 / 仓库 | ✅ `songchengtie/solidworks-agent` v1.4.0（GitHub 直接核实） |
| 12-25 建仓、12-29 还在 push | ✅ GitHub API `created_at`/`pushed_at` |
| 「北邮硕士」 | ⚠️ 公众号单方说法，仓库 owner 无学校信息，未核 |
| 离线索引 342s→115s / 检索 1.7ms | ⚠️ 作者 README 自述，未独立复现 |
| 高教杯 57分43秒盲测 / 体积偏差 1.78% | ⚠️ 作者 README 自述，未独立复现 |
| 出图 381s→53s | ⚠️ 作者 README 自述，未独立复现 |
| 3 star / license NOASSERTION | ✅ GitHub API 核实 |

## 相关资料

- 仓库：[songchengtie/solidworks-agent](https://github.com/songchengtie/solidworks-agent) · [v1.4.0 下载](https://github.com/songchengtie/solidworks-agent/releases)
- 同类：[Ilaye-genai/solidworks-AI](https://github.com/Ilaye-genai/solidworks-AI)（5.7k star）· [linxi27667/agent-solidworks-flow](https://github.com/linxi27667/agent-solidworks-flow)
