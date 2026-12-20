# 研究生该用的 Agent Skill 清单：科研、论文、工具 13 个（AI学术圆桌派，转小红书）

- **日期**：2026-11-28（收录）；原文发布 2026-11-27
- **来源**：微信公众号「AI学术圆桌派」图片消息（10 张图），原图注「图源：来自小📕」，原帖为小红书博主「可可在读博」11-22 发布，标「推广」
- **原文**：https://mp.weixin.qq.com/s/QR26K4qL4Q5WrZjjiU6x2w
- **分类**：06 AI 学术应用

> 图片型文章，正文靠 OCR 整理。原图第 8 张是「扫码领资料库」引流图，清单里的链接都是 t.cn 短链；下面已替换成核对过的 GitHub 仓库地址。star 数为 2026-11-28 实查值，原图数字略旧。

## 作者的说法

- skill 的本质是把「一个人带你」的经验写成 AI 能照着执行的步骤；代替不了你思考，但能模拟一个手把手带你的导师
- 大到论文写作和科研流程，小到开学术会议该加几个人微信，GitHub 上都能找到

## 科研篇

| # | 仓库 | ★（实查） | 是什么 |
|---|---|---|---|
| 1 | [brycewang-stanford/Auto-Empirical-Research-Skills](https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills) | 5.2k | 实证研究全流程：数据清洗到投稿，按流程阶段组织，称精选 23000+ 个 agent skill、覆盖 8 个社科学科。原文称「斯坦福实证研究方法论团队」，仓库属个人账号 |
| 2 | [LAMDA-NeSy/Research-Starter-Kit](https://github.com/LAMDA-NeSy/Research-Starter-Kit) | 10.6k | 南京大学郭兰哲（智能科学与技术学院准聘副教授、博导）的科研入门手册：什么是科研、怎么找论文读论文、判断论文价值、提 Idea、准备第一次投稿；面向刚进组、被放养的学生。是文档不是 skill |
| 3 | [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 58.9k | 研究→撰写→评审→修订全流程（Claude Code；另有 Codex 版）。干重活：找文献、格式化引用、核数据、查逻辑一致性；你负责定义问题、选方法、解读数据 |
| 4 | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 58.8k，MIT | 原名 Claude Scientific Skills，现 177 项（原图写 77 项是旧数）、100+ 科学数据库，覆盖生信基因组（含单细胞、CRISPR 筛选）、化学信息与药物发现、蛋白质组质谱、临床研究等；兼容 Cursor / Claude Code / Codex / Antigravity；论文 arXiv 2609.00065；配套 K-Dense BYOK 本地开源 AI 协同科学家 |
| 5 | [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills) | 13.8k | 「赛博博导」：港科大（广州）骆昱宇把十年顶会发表与审稿经验蒸馏成结构化 skill，从 Idea 构思到投稿 |

## 论文篇

| # | 仓库 | ★（实查） | 是什么 |
|---|---|---|---|
| 1 | [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | 6.6k | 去「AI 味」：面向论文和基金申请（NSF/NIH），修剪通用 AI 表达、贴近作者风格并附证据。Nature 2026-07-07 新闻报道（12-20 已核，见[专题笔记](2026-12-20-academic-humanizer-nature-news.md)），属于新闻报道而不是「推荐」 |
| 2 | [hanlulong/econ-writing-skill](https://github.com/hanlulong/econ-writing-skill) | 756，MIT | 经济学写作：综合 50+ 位导师建议（称含诺奖、克拉克奖得主）；两个配置——econ-paper-review-skill 像期刊审稿人出评审报告和修订计划，econ-slides-skill 把论文转成 LaTeX Beamer 演讲加限时讲稿 |
| 3 | [ZehChou/cn-economics-thesis-workflow-skill](https://github.com/ZehChou/cn-economics-thesis-workflow-skill) | 102 | 中文经管类本科/硕士实证论文分阶段教练：选题到成文，含基准回归、稳健性、机制、异质性分析 |

## 工具篇

| # | 仓库 | ★（实查） | 是什么 |
|---|---|---|---|
| 1 | [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 80.9k，MIT | 从任何文档生成原生可编辑 PowerPoint |
| 2 | [M1n-n9/academic-ppt-master](https://github.com/M1n-n9/academic-ppt-master) | 342，MIT | 论文转可编辑学术 PPTX：组会、答辩、中期、论文精读 |
| 3 | Windows C 盘清理 skill（原图未给仓库名；同名候选 [crrristang726/windows-c-drive-cleanup-skill](https://github.com/crrristang726/windows-c-drive-cleanup-skill)，★103，未确认是否同一个） | — | 流程：只读扫描→按风险分类→明确批准才动手→每步验证→宁可隔离不盲删；Windows Installer 等高风险目标默认关闭 |

## 核对与看法

- 13 个里 12 个仓库都能对上，描述与 README 基本一致；C 盘清理那个无法确认具体仓库
- 原帖标了「推广」，配图引流「扫码领资料库」；但清单本身确实是真实、高星的项目，直接去 GitHub 拿即可，不用扫码
- 和我们的关系：K-Dense 的 scientific-agent-skills 覆盖单细胞、CRISPR 筛选、变异注释，跟生信工作直接相关，值得单独看；Supervisor-Skills 和 academic-research-skills 偏写作投稿流程
- 同号 11-15 还收过一篇 [ai-research-skills 八阶段工作流](2026-11-15-ai-research-skills-eight-stage-workflow.md)
