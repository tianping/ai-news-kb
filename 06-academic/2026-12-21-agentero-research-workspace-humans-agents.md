# Agentero：浙大团队开源的科研工作台，人和 Agent 共用一个文献库（经管智能体 + 仓库逐项核对）

- 来源：公众号「经管智能体」《浙江大学团队开源Agentero：论文、笔记和AI放进一个窗口，人和Agent共用一个文献库！》，2026-12-21 21:00
- 原文链接：https://mp.weixin.qq.com/s/6rZFhN8vzVb1Ch9zSJtOKw
- 项目：https://github.com/poco-ai/Agentero ｜ 官网 https://agentero.app ｜ 文档 docs.agentero.app
- 收录日期：2026-12-22
- 相关：[WorkBuddy + Zotero + Obsidian 搭个人科研知识库](2026-11-11-workbuddy-zotero-obsidian-research-kb.md)（同类需求的另一种拼装方案）

---

## 解决的是什么问题

论文在 Zotero、笔记在 Obsidian、问 AI 要切到网页端，聊完一轮回头找上次那个结论，不知道散在哪个软件的哪个角落。Agentero 把这几件事收进同一个窗口，**笔记和对话都跟着论文走**，Agent 能读到完整上下文。

仓库自己的定位写得更准：**「补齐 Zotero 时代的人机上下文断点」**。

## 实时核对（2026-12-22）

| 项 | 实时数据 |
|---|---|
| 仓库 | `poco-ai/Agentero`，**MIT 许可** |
| Star / Fork | **3,330 / 250**（原文写 3.3k / 242，几天内小涨） |
| 建仓时间 | **2026-07-07**（⚠️ 原文说「2026 年 8 月上线」，仓库创建是 7 月，8 月可能指首个发行版） |
| 技术栈 | TypeScript + **Tauri**（桌面端） |
| 最新版本 | **v0.20.5（12-16）**，12 月已连发 v0.20.0 / .1 / .3 / .4 / .5 |
| 活跃度 | **今天（12-22）仍在提交**，open issues 20 |

**维护强度是这条笔记里最值得记的一点**：12-19 到 12-21 三天内就有 100 笔提交，而且今天还在推 OCR、扫描件选词搜索、翻译对齐这些功能。这不是一个发完就撂下的仓库。

## 核心设计：为 Agent 重做文献的组织方式

排版好的 PDF 对 Agent 很不友好——双栏、跨页表格、公式都容易解析错。团队的做法是**让 Agent 先读摘要、结论这些核心部分，再回头看笔记和全文**。

具体用法：

- 选中一段文字直接问 Agent
- 用 `@` 把两三篇论文放进同一条消息，让它对照着找方法上的关联
- **高亮、批注、划词翻译和对话都留在文献文件夹里**，Agent 能看到你之前是怎么想的
- 回答里引用的原文**点一下就跳回 PDF 核对**

最后这条是我觉得最实用的——**引用可回溯到原文位置**，这是判断一个文献 AI 工具能不能用的分水岭，没有这个就只能靠信任模型不胡说。

## README 的演示案例

用一个具体问题串起全流程：**同一张图切成 196 个图块，为什么 MAE 预训练时只把 49 个送进编码器？**

1. 从 arXiv 每日推荐、RSS 或引用图谱发现论文，也能把 Zotero 文献库整体导入
2. 用 `@` 把 ViT 和 MAE 放进同一条消息，请 Agent 对照两篇的图 1，找出掩码标记在哪一步加入
3. 划词看译文、高亮关键句、把判断写在页边，PDF 和 Markdown 笔记分屏对照
4. **本机或通过 SSH 提交实验**，日志和指标进结果表，每次运行摆一起对比——README 记录了 9 组 CPU 测量，图块从 196 减到 49 时，算注意力分数的矩阵乘法耗时**从 6.12 降到 1.40 微秒**
5. 从会议模板写 LaTeX，直接从文献库插引用，边改源码边看编译后的 PDF，审阅意见发给 Agent 讨论，连 GitHub 可比较和恢复稿件版本

## 12-20 那批更新（提交记录已逐条核对）

- **内置 Agentero harness**：新增 Rust 原生 crate，带 **ACP、工具、记忆、快照和 28 家模型供应商预设**（提交原文：`feat(harness): add Rust-native agentero-harness crate with ACP, tools, memory, snapshots and 28 prov...`）
- **BYOK 模型接入**：简化的 provider 目录 + 自定义 provider 界面，用自己的密钥接模型
- **CLI 接入**：`agentero agent --acp` 直接把内置 harness 起成服务
- PDFium 多模态页面渲染（把 PDF 页面和指定区域渲染成 PNG 交给多模态 Agent 看）——原文所述，我在可见提交里未逐条对上，按原文记

## 接得进来的工具 / 数据留在本地

- **Agent 走 ACP 协议，Claude Code、Codex、OpenCode 都能接**
- 研究方法可封成 **Skills** 复用，外部客户端通过 **MCP** 连进来，批量处理文献有 **CLI**
- PDF、Markdown、LaTeX 直接打开；**文献元数据存在本地 `.agentero/catalog.sqlite`**
- 支持 **BibTeX / BibLaTeX 导出**；可用账号、对象存储、**WebDAV 或 Git 同步**，也能**通过 SSH 打开远程知识库**
- README 明确提示：**用外部 Agent 或在线服务时，所选资料会交给相应服务处理，取决于你的配置**
- macOS / Windows / Linux 都有桌面版；Homebrew：`brew tap poco-ai/agentero` + `brew install --cask agentero`
- 另有 **DeepSeek Harness（dsh）插件**，在 dsh 里也能用 Agentero 的文献库、笔记与阅读器：`dsh plugin --profile web add @poco-ai/agentero-dsh`

## 我的看法

- **ACP + 本地 SQLite + SSH 远程库这三条组合起来，是它和同类工具拉开差距的地方。** 文献元数据在本地、能用 Git 同步、能 SSH 打开远程知识库——意味着可以把文献库放在服务器上，本地客户端连过去，不用把 PDF 全量同步到笔记本。对在 HPC 上干活的人这是实打实的。
- **ACP 接 Claude Code 的意义**：不用换 Agent。已有的 Claude Code 工作流可以直接把 Agentero 当文献上下文的提供方，而不是再学一套新对话界面。
- **「引用点一下跳回 PDF」比任何大模型能力都重要。** 文献工具的真正风险不是答得不够漂亮，是答得漂亮但对不上原文。有可回溯的引用，才敢拿它读没读过的论文。
- **需要注意的边界**：README 的演示案例是计算机视觉论文（ViT/MAE），但工具本身是通用的，用户里有生物、建筑等专业。原文最后那段「经管研究者拿它做文献管理完全对得上，但它不是专为经管做的」说得挺实在——公众号没硬往自己领域上套。
- **可以观望的理由**：v0.20.x、每天几十笔提交说明还在高速迭代期，功能面变动快。如果你的文献库是核心资产，建议先用一个子集试，且注意它会把资料交给你配置的外部模型服务。
- 对你的几个知识库（尤其 single-cell-kb）来说，这个工具的位置是**读论文阶段**，不替代现在「抓取 → 核实 → 写笔记 → 推 git」那套收录流程，但可以接在前面——精读和对照多篇论文时用它，结论再整理进知识库。

## 数据核实（2026-12-22）

| 说法 | 核实结果 |
|---|---|
| 仓库地址、MIT 开源 | ✅ `poco-ai/Agentero`，MIT |
| 3.3k star、242 fork | ✅ 实时 3,330 / 250 |
| 2026 年 8 月上线 | ⚠️ 仓库创建于 **2026-07-07**；8 月或指首个发行版 |
| 12-20 更新：Rust harness / ACP / 28 家供应商 / BYOK / CLI `--acp` | ✅ 提交记录逐条对上 |
| PDFium 多模态页面渲染 | ⚠️ 原文所述，可见提交中未逐条对上 |
| ACP 接 Claude Code / Codex / OpenCode；MCP；Skills；CLI | ✅ README 已核 |
| 元数据存 `.agentero/catalog.sqlite`，BibTeX/BibLaTeX 导出，WebDAV / Git 同步，SSH 远程库 | ✅ README 已核 |
| 三平台桌面版 + Homebrew | ✅ README 已核 |
| DeepSeek Harness 插件 | ✅ README 已核，含安装命令 |
| 196→49 图块、耗时 6.12→1.40 微秒 | ✅ README 原文一致（9 组 CPU 测量，为演示用例非基准测试） |
| 团队为浙大 Poco-AI，成员樊铧纬、陈启源、陈家和 | 原文说法，个人信息未独立核实 |
| 进入世界人工智能开源大赛（GOAI）「无界应用」赛道决赛 | 未核实 |
| 「配套 DeepSeek Harness 插件被几家插件市场收录」 | 插件本身已核，「几家市场收录」未核实 |
