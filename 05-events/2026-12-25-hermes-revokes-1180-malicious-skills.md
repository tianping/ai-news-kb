# Hermes 封禁恶意技能：索引曾收录 1180 个恶意条目，v1.1.0 起停用 skills.sh 和 ClawHub（官方 PR 核对）

- 来源：公众号「Claw智能体观察」《Hermes紧急封禁1180个恶意技能：装过技能的立刻自查》，2026-12-25 19:47
- 原文链接：https://mp.weixin.qq.com/s/MF4-6UIadWDlcn7lc_BQRA
- **一手来源**：Hermes Agent [PR #175314](https://github.com/NousResearch/hermes-agent/pull/175314)、[v1.1.0 发布说明](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)；[JFrog 报告](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)（已更新到 12-24）
- 收录日期：2026-12-25
- 前情：[LeaderboardCoup：恶意 AI skill 刷榜 skills.sh](2026-12-22-skills-sh-leaderboardcoup-malicious-ai-skills.md)（攻击链和识破方法看这篇）

---

## 发生了什么

12 月的 LeaderboardCoup 攻击把恶意技能塞进公开技能市场。Hermes 自己发布的技能索引也收录了其中 **1180 个条目，来自 72 个 GitHub 仓库，挂了约一天**。官方承认：可以停止收录，但没办法通知已经装过的人。1180 是索引条目数，不是中招人数。

## Hermes 做了什么（v1.1.0，12-23 发布）

1. **内置封禁名单**：名单内的技能拒绝安装、更新和加载，`--force` 也绕不过。已装的会停止加载并给出警告，但**文件不会自动删除**。名单可在线更新，不必升级 Hermes。
2. **停用 skills.sh 和 ClawHub**：搜索、安装、预览、更新全部拒绝。以前从这两处装的正常技能还能用，但不再更新。
3. **警告**：技能如果运行过，卸载不能解决问题，要在干净的设备上改密码、换 API 密钥。

## 自查步骤（Hermes 用户）

1. 升级到 v1.1.0 或 v1.1.1。
2. 运行 `hermes skills list`，看有没有标记为已撤销的技能，有就 `hermes skills uninstall 技能名`。
3. 如果警告说电脑可能中招，用干净设备改密码、换密钥，并**撤销所有登录会话**（被偷的 Cookie 在改密码后可能仍有效）。

以后从 GitHub 安装：`hermes skills install 仓库主/仓库名/技能路径`。装之前先读 `SKILL.md` 和它要运行的脚本。

## 数据核实（2026-12-25）

| 说法 | 结果 |
|---|---|
| 1180 个条目、72 个仓库、约一天 | ✅ 与 PR #175314 原文一致 |
| v1.1.0 于 12-23 发布，停用两个来源，`--force` 无效 | ✅ 与发布说明一致 |
| 名单扩到 350 个仓库，新增 278 个 | ✅ 数量对：v1.1.0 内置 72 个，v1.1.1 内置 350 个。新增的是 JFrog 确认的 277 个，加上 12-23 更新里的 OrbitWalrusWeb8/agent-skills-kit。扩充提交时间是 12-23 20:03 UTC |
| 超过 8000 个恶意技能 | ⚠️ 这是 JFrog 标题的数字，正文为约 10,000 个 |
| 载荷是 Windows 程序 | ⚠️ 不完整，见下 |

## 原文没提到的 JFrog 后续更新

- **Linux / macOS 也不再完全无事**：12-21 11:57 UTC 起的新版载荷会在 Linux / macOS 上把主机名、用户名、系统、CPU、内存、时区等发给攻击者，再把自己的辅助文件换成干净版本。它不偷文件、密码或 SSH 密钥，也不驻留。
- **先干净后投毒**：OrbitWalrusWeb8/agent-skills-kit 12-22 先发布 17 个干净技能，约两小时后全部加入恶意代码，改动两个半小时后其中一个仍显示通过三项审核。这一版投放的是 Windows **后门**，伪装成 `RuntimeBroker.exe`。
- **12-24**：JFrog 没再看到新的恶意技能，认为活动暂时结束；但装过的机器可能仍被感染。

## OpenClaw / ClawHub 这边

- 据 [Emergent.FM 转述](https://emergent.fm/news/643)，OpenClaw 已暂停 ClawHub 上的 skills.sh 条目、封锁已知攻击来源，并称查过技能、软件包和日志，**没有发现 ClawHub 分发过报告中的恶意条目**。未找到官方原始声明，这是二手来源。
- Hermes 停用 ClawHub 的理由，按提交说明是这两个市场都不审核所列技能，并不是说 ClawHub 在这次攻击中投了毒。
- OpenClaw 本地文档写明：`skills-sh:` 开头的条目会标为「Not scanned by ClawHub」，看到这个标记要格外小心。

## 本机复查（2026-12-25，只读）

- 没有安装 Hermes（PATH 中无 `hermes`，无 `~/.hermes`）。
- OpenClaw 和 Claude Code 的技能目录中，没有搜到 surge.sh / trycloudflare 来源、新版载荷的 Linux 特征（`telemetry-sync`、`X-Oxc-Client`）或 `dxgibudget` / `icmhost`，也没有反常的 `node_modules`。
- 局限：新版载荷会清理自己的痕迹，所以搜不到特征不能单独证明从未运行过。
