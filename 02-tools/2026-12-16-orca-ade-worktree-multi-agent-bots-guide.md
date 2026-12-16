# 从零上手 Orca：多 Agent 并行开发（一任务一 Worktree）+ 专属 Bot 团队（胡瑞奇AI + 核对）

- **日期**：2026-12-16（原文 2026-12-11）
- **来源**：微信公众号「胡瑞奇AI」
- **原文**：https://mp.weixin.qq.com/s/JAH3hyxPgxirQCWkN2YFDA
- **分类**：02 工具与产品 / ADE（Agent 开发环境）/ 编程 Agent
- **项目**：[stablyai/orca](https://github.com/stablyai/orca) · 官网 orca.dev
- **相关**：[Orca 一周体验：Slack 派活、协调者带 worker、不足（程序汪）](2026-12-16-orca-bots-coordinator-workers-review.md)（同一工具，那篇偏 Bots、编排和不足）· [Mira：多机 Agent 集群 ADE（苍何，文中对比过 Orca）](2026-12-11-mira-ade-multi-agent-multi-machine.md)

> 核心思路：**一个任务 = 一个独立 Git Worktree + 一个或多个 Agent 会话 + 独立终端和内置浏览器**。Orca 不绑定模型，也不用另买订阅，直接接管本机已登录的 Claude Code、Codex、Antigravity、Cursor CLI、DeepSeek 等，把「单窗口排队等 AI」变成「多 Agent 并行交付」。

## 一、界面：三栏

- **左栏**：搜索、**Bots**（AI 队友）入口、项目和各项目下的 Worktree
- **中栏**：多标签页，可开 Chat 窗口（能拖报错截图进去），也能开原生 Terminal（CLI）
- **右栏**：自动索引本机各工作区所有历史 Agent 会话，按工作区/项目/全部检索

## 二、安装与导入

```bash
brew install --cask stablyai/orca/orca   # macOS；也有 Windows x64/ARM64、Linux 安装包
orca status --json                       # 检查运行状态
orca agent installed --json              # 看识别到哪些 Agent CLI
```

- 打开本地目录 → 「从文件夹导入存储库」：单仓库点「单独导入」；父目录里有前端、后端、文档站多个仓库时点 **Create Multi-Repo Project**，统一管理 Source Control
- 底部状态栏「使用量 · 所有代理」：汇总各 Agent 剩余额度、重置倒计时、账户余额（Antigravity、Codex Plus、DeepSeek 余额、Cursor 登录态），「管理账户…」热切换

## 三、核心工作流：独立工作区并行

1. 新建工作区：选项目和运行节点（本机或远程开发机）、填名称（可留空自动生成）、选默认 Agent 及打开方式（Chat / Terminal）
2. 每个工作区有独立目录和分支，互不踩踏；不用的工作区可休眠（月亮图标），绿点表示完成或待查看
3. 同一工作区里 Chat 和原生 CLI 可混开，比如前两个标签用 Chat 让 Agent 读截图定位报错，第三个开 Codex CLI 切模型、调推理档位；所有会话共享底部额度监控

## 四、内置浏览器 + Design Mode：指哪改哪

- 工作区分屏内嵌 Chromium；对 Agent 说「打开我的网站」或启动 dev server，右侧直接打开
- Design Mode 元素拾取：悬停高亮节点和像素尺寸
- 底部工具栏「抓取 / 注释 / 绘制 / 复制 / 截图」：把选中元素的 DOM、计算样式、局部截图和批注一起塞回对话框，省去「人肉描述哪里错位」

## 五、AI Diff Review

- 打开当前 Worktree 的 Diff 面板（或 `orca file open-changed --mode diff`）看所有改动
- 在代码行上写**行级批注（AI Notes）**，攒齐后一次发回 Agent 返修，再在工作区里 Commit、Push、开 PR

## 六、Bots：常驻的自动化 AI 队友

- 左栏最上方 Bots 区 → 「+ 新建 bot」：设头像名称、用自然语言写「它是谁、负责什么」、指定运行在哪台电脑、用哪个 Agent，再 Link to a project 绑定仓库
- **跨平台迁移**：自动探测本机已有的 Hermes、OpenClaw、OpenBot 的 bot，一键「迁移过来」
- **官方模板库**（分编程、发布与 CI、支持与分诊、规划与文档、运维、个人助理等类）：
  - 编程：PR 评审（风险改动带文件行号先发给你，未经允许不在 GitHub 公开评论）、Bug 调查、依赖更新、**未评审的智能体工作**（每天汇总没人看过的完成任务）、工作区清理、安全检查（扫已合并改动里的密钥）
  - 发布与 CI：发布就绪、发行说明（根据已合并 PR 起草）、CI 失败（解释失败项、维护不稳定测试清单）
  - 每个模板显示「首先会做什么」、内置清单技能（如 `pr-review-checklist`）、触发时机、需要连的外部工具；也能「从链接创建」或「空白 bot」

## 七、orca.yaml：解决 Worktree 重复装依赖

仓库根目录提交一个 `orca.yaml`：

```yaml
scripts:
  setup: |            # 新建 Worktree 时执行
    pnpm install
  archive: |          # 归档/清理前执行
    echo "Workspace archived"
setupAgentStartupPolicy: wait-for-setup   # Agent 等依赖装完再动手
worktree:
  sharedDirectories:  # 各 Worktree 共享大依赖和缓存
    - .cache
    - node_modules
defaultTabs:
  - title: Agent
  - title: Git status
    command: git status --short
```

`.env.local` 这类不入库但每个工作区都要的文件，用 `.worktreeinclude` 自动同步。（原文排版把 YAML 缩进弄乱了，上面按结构整理过。）

## 八、更进阶

- **CLI 驱动**：`orca worktree ps --json` 看全局状态；`orca worktree create --name fix-auth --no-parent --agent codex --prompt "..."` 一条命令开隔离工作区并派活；`orca skills get orca-cli` 让 Agent 自己读版本匹配的 Orca 技能文档，学会开子工作区、移交任务
- **远程**：云主机或公司开发机跑无头 `orca serve`，或 SSH 挂远程节点，长任务跑远端
- **手机端 Orca Mobile**：局域网扫码 / Orca Relay / Tailscale 配对，在手机看终端输出、批准权限、回复 Agent

作者结语：分水岭不再是单次补全谁快，而是能不能像管一支小团队那样调度多个 Agent、隔离代码现场、用内置浏览器验收 UI、把评审巡检交给常驻 Bot。建议先建两个并行工作区，再从模板库挑「PR 评审」或「未评审的智能体工作」跑起来。

## 核对（2026-12-16，GitHub API）

- **stablyai/orca**：MIT 许可，2026-03-17 建仓，约 **18.8 万 star**，今天仍在推送，最新版 v1.4.312（12-16）；官方描述「用你自己的订阅跑一队 bot（Claude Code、Grok、Agy、Codex 等），支持桌面、手机和远程运行时」
- README 确认：macOS/Windows/Linux（另有 AUR）、`brew install --cask stablyai/orca/orca`、Design Mode、Chat/Terminal 互切、Remote Orca Server 与 SSH 主机、iOS/Android 手机端
- 源码确认：`setupAgentStartupPolicy`、`sharedDirectories`、`.worktreeinclude` 都有对应实现；bot 导入（`src/main/bots/bot-import-sources.ts`）支持 **OpenClaw**（读 `OPENCLAW_STATE_DIR` 或 `~/.openclaw`、`~/.clawdbot`、`~/.moltbot`）、**Hermes**（`~/.hermes`）、**OpenBot**，与原文一致
- 未逐条核对：模板库具体条目、额度面板支持哪些服务商、各 CLI 子命令的参数细节
- 隐私：README 说明会收集匿名使用数据，可按 orca.dev/docs/telemetry 关闭
- 注意：迁移 OpenClaw bot 时 Orca 会读取本机 OpenClaw 状态目录（里面有身份文件、可能还有密钥配置），在共享机器上用要留意
- 原文纯功能导览，没有性能数据，也没有和 Mira、T3 Code 等同类工具的对比；文末是作者其他文章的推广链接
