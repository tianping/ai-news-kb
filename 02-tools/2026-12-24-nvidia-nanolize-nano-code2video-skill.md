# NVIDIA 开源 nano-code2video：教 AI 用代码做 3D 视频的 Skill（宥歆的AI研究笔记 + GitHub 核对）

- **收藏日期**：2026-12-24
- **来源**：微信公众号「宥歆的AI研究笔记」，2026-12-24 00:33
- **原标题**：英伟达开源了一套专门教AI制作3D视频的Skill，支持Blender Three.js GLSL C++四种技术路线（附Skill和安装提示词）
- **URL**：https://mp.weixin.qq.com/s/d5b1yQEDjpKXstxt3qX7uQ
- **标签**：#code2video #AgentSkill #Blender #Three.js #GLSL #NVIDIA #Slurm

> 原文主体属实，数字都出自 NVIDIA 官方 README。但 **Skill 的链接给错了（404）**，「计划开源多 Agent 影视系统」也已过时，那套系统其实已经在仓库里了。

## 是什么

`NVlabs/nanolize` 是 NVIDIA 研究院的开源仓库（Apache-2.0），主题是「Start nano. Stay nano.」，让编程 Agent 第一遍就写出精简的代码。仓库里有三样东西：

| 组件 | 路径 | 作用 |
|---|---|---|
| **nano-code2video skill** | `nano-code2video/skill/` | 单个 Agent 用代码搭 3D 场景、做运镜、配声音 |
| **nano-code2video harness** | `nano-code2video/harness/` | 多个 Agent 协作搭 Blender 场景、比对镜头，在 **Slurm 集群**上渲染整部片子 |
| **nano-coding** | `nano-skill/SKILL.md` | 通用编程规范：最小设计、扁平架构、做完验证就停 |
| **nanolize** 引擎 | `nanolize/` | Python 核心、CLI、MCP server，用来精简已有的仓库 |

Skill 的 frontmatter 写明，凡是要「用代码生成程序化视频、动画、动态图形、GLSL/WebGL 着色器短片、Blender/Three.js/C++/2D canvas 渲染」都会触发它。目标是让代码的 token 数最少，同时**不降低画质、不砍需求、不搞假的压行**。写代码前只读自己那条技术栈的参考文件。

## 和 Seedance/Kling 这类视频生成模型的区别

原文这一点说得对。视频生成模型只给你一段视频；code2video 给的是**可以重新渲染的源代码**。运镜、灯光、颜色、Logo 都能直接改参数再渲染，还能用 Git 管版本。适合要反复改的商业片、产品展示片。

## 官方 benchmark（NVIDIA 自报）

23 组程序化视频对比（不用 vs 用 nano-code2video），平均：
- 代码体积 **−51.4%**
- 会话 token **−68.7%**
- 成本 **−53.2%**

同一份 README 里还有：用 nanolize 重写 23 个通用仓库，9 个 Python 全仓库基准平均 **少 45.3% token**，14 个多语言仓库 **少 58.8% 源码 token**，1,318/1,318 项冻结行为检查全部通过。

⚠️ 要注意的口径：
- 「模型成本」按历史价格算，**不含 GPU 费用**
- 「GPU 小时」按分配量算，包括两次渲染之间的空闲时间
- 一部正式作品的真实花费并不低，例如 README 表格里 Rally 那部，模型成本 **$4,518.60**
- 原文开头说对比用的是「GPT-6.3 Astra」，README 里没有写用哪个模型，未核

## 案例仓库 `nanolize/code2video-nano`

- 21 个项目、23 组对比，每组有 `no-skill/` 和 `with-skill/` 两版，共 46 个版本（Abyssal Bloom 和 Cyber Harbor Bridge 各有两组）
- 渲染器分布：Blender Cycles、ModernGL + GLSL、Three.js + WebGL、C++17 光线追踪器
- 每个项目有 `PROMPT.md`（创意 brief）和 `render.sh`；附离线源码浏览器 `index.html`
- ⚠️ 仓库自己声明：**源码通过了静态检查，但没有验证完整渲染**；实验账号、作业 ID、会话记录发布前已删除
- 该仓库没有 LICENSE 文件；所属的 `nanolize` 组织 2026-11-09 创建、未经 GitHub 验证。不过 NVlabs 主 README 直接链接了它，可以认定是官方配套仓库

## Harness：多 Agent 影视流水线（已经开源了）

原文说 NVIDIA「计划开源一套由大量 AI Agent 协同工作的自主影视制作系统」，**其实已经在仓库里了**，就是 `nano-code2video/harness/`。它的运行要求：

- **Slurm 集群**（`sbatch`/`squeue`/`scancel`），开发环境是 H100，按 1/2/4/8 卡分配，另有小 CPU 节点和所有节点共享的文件系统
- Blender 4.5 LTS、FFmpeg、bubblewrap（`bwrap`；每个会话、Blender 任务、渲染 worker 都跑在沙箱里）
- 同时登录 Codex CLI 和 Claude Code
- 所有集群配置写在一个 site JSON 里：账户、分区、各类节点的 `sbatch` 参数、Blender 路径
- 建议先在 CPU 节点上跑冒烟测试（The Marble：一颗玻璃弹珠滚过桌面，单镜头 4 秒），再用 4 张 GPU 试真实场景。生产示例的上限是 **80 张 GPU**，README 提醒启动前先检查这个上限
- `nanolize stop` 也会取消本机上你的**其他**任务，先用 `--dry-run` 看会影响哪些进程

## 原文的安装提示词：小心使用

原文给了一段「交给 AI 去安装」的提示词：读文档、装两个 Skill、下载案例仓库、配本地渲染环境、复现 Cyber Harbor Bridge、建自动截图反馈循环。

- 仓库本身是 NVlabs 官方的，可信。但「让 Agent 自己去下载并执行仓库代码」这个模式，正是 [skills.sh 恶意 Skill 事件](../05-events/2026-12-22-skills-sh-leaderboardcoup-malicious-ai-skills.md) 的攻击面。按原文给的路径去找 Skill 会 404，Agent 可能自己找替代来源，要盯着它实际装了什么
- 提示词最后那句「不要未经确认调用付费服务」是对的，应该保留

## 数据核实（2026-12-24）

| 原文说法 | 结果 |
|---|---|
| NVIDIA 官方开源，Apache-2.0 | ✅ `NVlabs/nanolize`，Apache-2.0，2026-12-04 创建，2,514★ / 176 forks，今天仍有推送 |
| Skill 地址 `.../tree/main/nano-skill/nano-code2video` | ❌ **404**。正确路径是 `nano-code2video/skill/`；`nano-skill/` 里只有 nano-coding 的 `SKILL.md` 和 README |
| 代码 −51.4%、token −68.7%、成本 −53.2%（23 组） | ✅ 与 NVlabs README 原文一致（自报；成本不含 GPU） |
| 四种技术路线 Blender / Three.js / GLSL / C++ | ✅ Skill 描述和案例仓库都覆盖（另外还支持 2D canvas） |
| 21 个项目、23 组对比、46 套版本 | ✅ `nanolize/code2video-nano` README 原文 |
| 案例包括黑洞、太空电梯、戴森球、机甲、赛博朋克大桥 | ✅ 项目表里有 Black Hole Horizon、Wandering Earth Elevator、Dyson Sphere、Mech Arena、Cyber Harbor Bridge |
| 「计划开源」多 Agent 影视系统 | ❌ **已过时**：harness 已经在仓库里，跑在 Slurm 集群上 |
| 支持 Claude Code / Codex / Cursor / Gemini CLI / Antigravity | ⚠️ 仓库里有 `.claude-plugin`、`.codex-plugin`、`.antigravity-plugin`、`.agents`、`.pi`，Cursor 和 Gemini CLI 没看到专门的插件目录 |
| 对比用 GPT-6.3 Astra | ⚠️ README 没写模型，未核 |

## 和我们环境的关系

之前问过「Code to video 能本地做吗」，当时的盘点是：登录节点上有 ffmpeg、Node、Python，**没有 Blender、Manim、numpy**，也没有 GPU。这套 harness 本来就是为 Slurm + 共享存储设计的，和 McCleary 的结构对得上：
- Three.js 和 GLSL 两条路线只需要 Node/Chromium 或 Python + ModernGL，门槛最低
- Blender 路线要自己装 Blender 4.5 LTS（放项目目录，不用 root）
- 渲染要放到计算节点上跑（gpu / gpu_devel / scavenge 分区），GPU 利用率要符合 YCRC 的规定；冒烟测试在 CPU 节点就能跑

## 相关笔记
- [LibTV code-to-video 提示词技巧](2026-12-22-libtv-code-to-video-prompt-techniques.md)：同一方向，但那篇是商业平台推广，这篇是开源方案
- [skills.sh 排行榜投毒与恶意 AI Skill](../05-events/2026-12-22-skills-sh-leaderboardcoup-malicious-ai-skills.md)

## 参考
- https://github.com/NVlabs/nanolize
- https://github.com/NVlabs/nanolize/tree/main/nano-code2video/skill
- https://github.com/NVlabs/nanolize/tree/main/nano-code2video/harness
- https://github.com/nanolize/code2video-nano
- https://nanolize.github.io/nanolize-code2video-page/
- https://nvlabs.github.io/nanolize/
