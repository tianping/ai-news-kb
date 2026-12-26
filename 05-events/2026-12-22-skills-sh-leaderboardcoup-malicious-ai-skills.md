# LeaderboardCoup：约 1 万个恶意 AI skill 刷榜 skills.sh，投放 Windows 窃密程序（FreeBuf + JFrog 原报告核对，数字已更新）

- 来源：公众号「FreeBuf」《黑客向skills.sh投放超4000恶意AI skills，传播Windows窃密程序》，2026-12-22 05:30
- 原文链接：https://mp.weixin.qq.com/s/W5sMD6NPg_3GHowjRgeRSA
- **一手来源**：JFrog Security Research《LeaderboardCoup》2026-12-21 发布、**2026-12-22 更新** https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ ；Vercel 安全公告
- 收录日期：2026-12-22
- 相关：[Vite CVE 偷 AI 编程令牌](2026-12-21-vite-cve-2026-140097-ai-coding-token-theft-swiss-ncsc.md)、[Postman 静默注入 MCP](2026-11-05-postman-silently-injects-mcp-into-claude-codex.md)、[Claude Code VSCode 扩展投毒](2026-10-30-claude-code-vscode-extension-2-1-313-poisoned.md)

---

## ✅ 先说结论：你这台机器是干净的（2026-12-22 已查）

| 检查项 | 结果 |
|---|---|
| workspace 下的 skills 是否来自 skills.sh / surge.sh | **否**，15 个全部是本地自建（aws-wechat-* 系列、wechat-* 系列、himalaya、service-intake、story-to-handdrawn-video），无任何 skills.sh / surge.sh 痕迹 |
| IoC 文件 `dxgibudget.exe` / `icmhost.exe` | **未发现** |
| 是否挂载 Windows 分区 | **无**（无 ntfs/cifs/vfat 挂载） |

> **2026-12-25 更正**：本段原先写「载荷在 macOS 和普通 Linux 上不执行任何动作，装过也不会被感染」，**只适用于 12-21 11:57 UTC 之前的版本**。之后的版本会在 Linux / macOS 上把主机名、用户名、系统和硬件信息发给攻击者，并清理自身痕迹；它不偷文件或密码，也不驻留。上表的本机检查结果不变，新特征的复查见 [Hermes 封禁恶意技能](2026-12-25-hermes-revokes-1180-malicious-skills.md)。

## ⚠️ FreeBuf 的数字已经过时（报告 12-22 更新过）

中文版发于今天 05:30，而 JFrog 当天更新了报告，**标题已从「4,000+」改成「8,000+」**：

| 项目 | FreeBuf（旧） | **JFrog 最新** |
|---|---|---|
| 总量 | 逾 4,000 | **约 10,000 个恶意 skill** |
| surge.sh 站点 | 33 个站 / 3,778 条 | ✅ 一致：**33 个 surge.sh 站、3,778 条** |
| GitHub 仓库 | 约 100 个仓库 / 近 1,200 条 | ❌ **488 个 GitHub「-kit」仓库 / 6,247 条**（其中 349 个仓库共 4,628 条已逐一读过辅助文件，**每一个都带载荷**；另 139 个在核查前已被删除，但模式相同） |
| 伪造安装量 | 合计约 1.014 亿次 | ✅ 一致：约 1.01 亿次；**单个榜首 skill 就标了 216,379 次** |

## 攻击链

**第一阶段才是这次的特别之处——刷榜**。后面几步用的都是同一个加载器，但它们能触达用户，全靠第一步把 skill 顶到目录榜首。

1. **托管**：攻击者用免费的 surge.sh 静态站发布。Surge 免费、名字自选、**没有审核**；而 skills CLI **可以从任何在 `/.well-known/skills/index.json` 发布目录的网站安装**，这正是静态站天然提供的——**所以上架 skills.sh 根本不需要 GitHub 仓库**。同一批站点还顺便托管那个可执行文件。
2. **命名碰瓷**：直接盗用正规 skill 的名字（如 `vercel-react-best-practices`），让仿冒条目在搜索结果里与正版并排显示。
3. **安装即执行**：skill 通过 Markdown 告诉编码 Agent 执行流程，**这里把运行脚本伪装成「常规工作区检查」**；捆绑的辅助程序隐藏恶意代码，自动下载并运行 `dxgibudget.exe`。
4. **窃密**：该可执行文件在内存中加载二阶段载荷，窃取 **Chromium / Firefox 保存的密码与 Cookie、加密货币钱包扩展数据、Steam 与 Roblox 的会话信息**。
5. **EtherHiding**：通过**以太坊智能合约**查询攻击者的服务器地址——**不用分发新样本就能随时改控制端地址**。

## ❗ 刷榜是怎么被识破的（这段最值得学）

JFrog 的推理链条很干净，值得记下来当方法论：

- 起点是扫描器标记了一个叫 **`security-audit`** 的 skill：页面上**安装量为 0、首次出现写着「今天」，却已经排在 Hot 榜第 163 位**——这说不通。
- 于是去读整张榜：第一屏列出的 195 个 skill（名次 1 到 266）**全部来自 `*.surge.sh`，共 25 个不同主机**。翻到第 3,232–3,328 名仍是 surge.sh，而**来自 GitHub 的正规 skill（mattpocock/skills、anthropics/skills 等）要到第 3,238 名左右才开始出现**。
- **决定性的破绽在安装量的呈现方式**：Hot 榜每行显示两个数字，形如 `124 +11`，即「本小时安装量」和「比昨天同一小时多多少」。**真实 skill 的这两个数字不同；而每一个 surge.sh 行这两个数字都相等**（例如 `111+111`），意味着昨天同期安装量为零。几十个互不相关的 skill 出现几乎一致的小时级数据，这不是自然增长。
- 榜单恰恰按「这个跃升」排序——**攻击者是针对排序算法本身设计的**。
- 另一个结构性疑点：**skill 包里出现 `node_modules` 目录本身就很怪**——没有任何东西声明或安装它，它就是直接躺在 zip 里。

## ❗ 平台的安全审核没拦住

- FreeBuf 提到「部分恶意插件甚至通过了 skills.sh 展示的全部三项安全审核」，其中一个叫 `azure-upgrade`。✅ 成立。
- **JFrog 的结论更狠**：「skills.sh 的安全审核没能阻止它。本次活动中**大多数恶意 skill 根本未被扫描**，而且**许多被扫描过的也没有被内置安全审核检出**。」
- JFrog 给用户的那句提醒值得贴在显眼处：**「无论是高榜单排名还是通过平台安全审核，都无法保证 Agent 被要求执行的操作是安全的。」**

## 处置进展（JFrog 12-22 更新）

- **surge.sh 的那批 skill 已从 skills.sh 下架**，Vercel 反应迅速并发了安全公告。
- **GitHub 上那些「-kit」仓库及其所有者账号已被删除**，所以那些 skill **已无法安装**——但**仍然挂在 Trending 和 Hot 榜上**。
- ⚠️ **surge.sh 站点本身仍然在线。**
- ⚠️ **攻击仍在进行**：12-21 起出现新一波，从新建的 GitHub「-kit」仓库发货，带同一个投放器，**创建后几小时内就上了 Hot 榜**，名单在轮换。

## 如果你在 Windows 上跑过受影响的 skill

JFrog 的修复指南（顺序很重要）：

1. **隔离所有运行过受影响 skill 的 Windows 设备**
2. 检查 `%LOCALAPPDATA%` 下是否存在 **`dxgibudget.exe`** 或更早版本的 **`icmhost.exe`**
3. **在一台安全设备上**修改所有已保存的密码
4. **撤销所有活跃会话**——这一步最关键，**因为即便改了密码，此前被窃的 Cookie 仍可能有效**
5. **轮换所有已暴露的 API 令牌和密钥**

安装前的自检：**核验发布者身份，逐行读 `SKILL.md` 里的指令内容和所有捆绑脚本。**

## 我的看法

- **这件事的本质是「信任通道」被攻击，不是技术多高明。** 载荷本身平平无奇（下载器 + 窃密木马），真正的创新在第一阶段：**攻击者没有攻破 skills.sh，而是攻破了它的排序算法**。用零成本的免费静态站 + 伪造的小时级增量，把自己顶到正规 skill 前面 3,000 名。
- **「安装即执行」是 skill 这个形态的原罪。** 你添加一个 skill，Agent 就会读它的 Markdown 并执行里面写的任何东西——这个设计让 skill 天然等同于「可执行代码」，但大多数人是按「配置文件」的心理预期去安装的。这个认知差才是真正的攻击面。
- **和这周其他几条连起来看，指向同一个结论**：Vite 那条偷的是 AI 编程工具的本地令牌、Postman 那条静默改 Claude Code 配置、这条把恶意代码塞进 Agent 的执行链——**AI 编程工具链正在成为独立的攻击面，而它的供应链卫生远不如 npm/PyPI 成熟**。
- **对你的实际建议**：你现在的 skills 全是自建的，这是最安全的状态。以后如果要从任何目录装第三方 skill，**把「读完 SKILL.md 和所有捆绑脚本」当成硬性步骤**——这跟你让我收录笔记前先核实原文是同一个习惯。另外注意 `node_modules` 这类不该出现在 skill 包里的目录。

## 数据核实（2026-12-22）

| 说法 | 核实结果 |
|---|---|
| JFrog 12-21 发布 LeaderboardCoup 报告 | ✅ 存在，**12-22 已更新** |
| 33 个 surge.sh 站点、3,778 条 | ✅ |
| 伪造安装量合计约 1.014 亿次 | ✅ 约 1.01 亿；榜首单个 skill 标 216,379 次 |
| 「约 100 个 GitHub 仓库、近 1,200 条」 | ❌ **已过时**：JFrog 最新为 **488 个「-kit」仓库、6,247 条**，总量约 1 万 |
| 「逾 4,000 个」 | ⚠️ 报告标题当日已改为 **8,000+**，正文称约 10,000 |
| `security-audit` 零安装量却排 Hot 榜第 163 位 | ✅ |
| 盗用 `vercel-react-best-practices` 等正规名称 | ✅；该 skill 一度是 Trending 第 1，标 67.3K 安装 |
| 下载并运行 `dxgibudget.exe`，内存加载二阶段载荷 | ✅ |
| 窃取浏览器密码 Cookie、钱包扩展、Steam/Roblox 会话 | ✅ |
| EtherHiding（经以太坊智能合约取 C2 地址） | ✅ |
| macOS 与未挂载 Windows 盘的 Linux 不执行后续动作 | ⚠️ **已过时**（12-25 更正）：仅限 12-21 11:57 UTC 前的版本，之后的版本会上报机器信息 |
| `azure-upgrade` 通过全部三项安全审核 | ✅；JFrog 另称**多数恶意 skill 根本未被扫描，许多被扫过的也未检出** |
| 检查 `%LOCALAPPDATA%` 下 `dxgibudget.exe` / `icmhost.exe`、撤销会话、轮换密钥 | ✅ 与 JFrog 修复指南一致 |
| 「安装量伪造方式暂时无法确认」 | ✅ 与报告一致；但报告给出了识别特征（本小时数与同比增量相等 = 昨日为零） |
| （FreeBuf 未提）surge.sh 批次已下架、GitHub 仓库与账号已删除、但 surge.sh 站点仍在线、攻击仍在进行 | ❗ JFrog 12-22 更新 |
| （FreeBuf 未提）skills CLI 可从任何发布 `/.well-known/skills/index.json` 的网站安装，无需 GitHub 仓库 | ❗ 这是上架门槛为零的根因 |
| （FreeBuf 未提）正规 GitHub skill 要到第 3,238 名左右才出现 | ❗ 刷榜规模的直观度量 |
