# Orca 一周体验：Slack 里派活回来一个 PR、协调者带多个 worker 并行、手机接管，以及不足（程序汪 + 核对）

- **日期**：2026-12-16（原文 2026-12-10）
- **来源**：微信公众号「Java项目分享」（作者 程序汪），原标题《Orca 再次封神！》
- **原文**：https://mp.weixin.qq.com/s/1S6Dl1BKpVz31xSOIov0uw
- **分类**：02 工具与产品 / ADE / 多 Agent 编排
- **项目**：[stablyai/orca](https://github.com/stablyai/orca) · orca.dev
- **相关**：[小团队怎么管一群 bot：组织方法](2026-12-28-orca-team-managing-bots-org-method.md) · [从零上手 Orca：Worktree 并行 + Bot 团队操作指南（胡瑞奇AI）](2026-12-16-orca-ade-worktree-multi-agent-bots-guide.md)（同一工具，那篇偏界面操作和 orca.yaml，这篇偏 Bots、编排和不足）· [Mira ADE](2026-12-11-mira-ade-multi-agent-multi-machine.md)

> 一句话：Orca 自己不做模型，是**调度层**：把终端里能跑的 CLI Agent（Claude Code、Codex、Grok、Copilot、DeepSeek Harness 等 30 多个）收进一个界面，让**一个协调者带多个 worker 并行**，还能从 Slack、Linear、GitHub 派活，在手机上接管。

## 一、Orca 是什么

- stablyai 开源的 Agent IDE，TypeScript，MIT
- 桌面端 macOS/Windows/Linux；Homebrew 要写全名 `brew install --cask stablyai/orca/orca`（作者说裸的 `orca` 是另一个无关的包）

## 二、Bots：在 Slack 里派活，回来是一个 PR（作者用得最多）

- 在 Slack、Linear 或 GitHub 里对 bot 说「修一下支付按钮在 Safari 上首次点击没反应」，它自己建工作区、复现、改代码、跑测试、提 PR
- 需要你拍板时进入 **Needs you** 状态（如「直接合并还是先修 Safari 那个标记」），可选它的建议或自己回复
- 定时和触发器：每个工作日早 9 点、PR 创建时、检查失败时、webhook
- bot 的设定和记忆就是两个普通 Markdown 文件 **`SOUL.md`、`MEMORY.md`**，打开就能看，改了就生效

## 三、一个协调者拆任务，多个 worker 并行

- 大任务交给协调者 → 拆成几块 → 每个 worker 单独开工作区、跑在不同 Agent 上（例：Codex 处理税务规则，Grok 写测试）→ 汇总结果
- 单个 worker 出错不拖垮整体，协调者只收结论；想插手就点进那个 worker 的会话接着聊，上下文不丢
- 同一个 Agent 可在聊天界面和原始终端之间切换，看到的是同一段对话

## 四、Worktree 隔离 + 任务跑在别的机器上

- git worktree 给每个任务独立目录和分支，任务名可以直接写需求（如「加快结账流程的 CI」）
- 创建时选：本机、SSH 主机，或给单个 worktree 临时开一台云环境
- 笔记本合盖后，远程任务不停；作者把长回归测试放 mac-mini 上跑
- 自动化按仓库排期：夜间升级依赖、每周清理 issue、扫不稳定测试

## 五、手机接管和代码评审

- 手机 App 配对后，Agent 需要输入时推送通知，回一句「可以，开 PR」就继续；iOS、安卓都有，安卓可直接下 APK
- diff 里在具体行写批注，Agent 只改那一处（例：「快递加急时也要拒绝邮政信箱」）
- 提交信息和 PR 描述可从 diff 生成；CI 失败、PR 评论可原样发回去让它修
- Design Mode：内置浏览器点任意元素，复制 HTML、样式和选择器贴进对话

## 六、不足和授权（这篇的价值所在）

- **只是调度层**：模型和额度是你自己的，订阅和 API 费都走你的账号；多 worker 并行时**额度消耗明显变快**，底部能看各账号用量和重置时间
- **发版很快、行为会变**：官方自己说 changelog 才是真正的功能清单，升级前看一眼
- **源码构建**要 Node 24，仓库很大；普通使用直接下安装包
- **远程/云环境**要你自己有机器或基础设施，SSH 主机、按需虚拟机得提前配好，不是开箱送算力
- **电脑操作和移动模拟器**依赖系统权限，macOS 要给辅助功能授权，部分软件界面点不动
- MIT：商用、修改、内部部署都允许

## 核对（2026-12-16，GitHub API + README + orca.dev 文档）

- 原文写作时（12-10）：v1.4.214、17.1 万 star、1.1 万 fork；今天：**v1.4.312**、约 **18.86 万 star**、约 **1.22 万 fork**，一周发了近百个版本，「发版很快」属实
- **open issue 数不准确**：原文「1.2 万多个 open issue」是把 PR 算进去了（GitHub 的 open_issues 计数含 PR，今天约 1.39 万）；实际 open issue 约 **8,000**、open PR 约 **5,900**
- README 确认：Slack/Linear/GitHub 派活回来带测试的 PR、Needs you、协调者拆任务给 worker（Orchestrate Agents）、Remote Orca Server/SSH/单 worktree 云 VM、定时与触发器（工作日 9 点、PR 打开、检查失败、webhook）、Bot 记忆是 `SOUL.md`/`MEMORY.md`、自动化排期、Computer Use、「changelog 才是真正的功能清单」原话
- README 支持的 Agent 列了 34 个，「30 多个」属实
- `package.json` engines 为 `"node": "24"`；仓库体积约 5 GB（原文「4GB 多」略低）
- 官方文档补充：bot 有 **24 个模板**，模板的定时任务默认关闭；从 Slack/GitHub/Linear 联系 bot 需要登录 Orca 账号，Chat、定时和 Google 不用；代码改动由 bot 交给 worker（各自的 git worktree），PR 回到 bot
- 未核：Homebrew 里裸 `orca` 是不是确有同名无关包
- 题外：Orca bot 的 `SOUL.md`/`MEMORY.md` 和 OpenClaw 的工作区约定同名，再加上它能直接导入 OpenClaw 的 bot（见相关笔记），迁移成本很低
