# Visualize Skill：一句话生成带语音讲解的 3D 交互剖面图（光刻机/火箭引擎/涡扇发动机）

- **日期**：2026-12-30
- **来源**：微信公众号「拾码备忘录」，《牛逼！又一个神级 Skill 火了：输入一句话，直接生成带语音讲解的光刻机、火箭引擎 3D 交互剖面图！》
- **URL**：https://mp.weixin.qq.com/s/l6I8LcvHOEouIekm0MTIBw
- **项目**：https://github.com/Aaryan1524/Visualize （MIT，2026-11-11 开源）
- **分类**：02 工具与产品 / Agent Skill / 3D 可视化
- **相关**：[Cutaway：three.js 拍 3D 机械](2026-11-25-cutaway-image-to-3d-exploded-model-skill.md) · [dsh-blender](2026-10-07-dsh-blender-headless-ai-3d-modeling.md) · [Blender 官方 MCP Server](2026-12-27-blender-lab-official-mcp-server.md) · [GPT-6.3 Astra 3D 工作流](2026-12-30-gpt63-astra-3d-workflow-blender-unreal-threejs.md)

## 一句话

**Visualize**（Aaryan1524，MIT）是一个 Agent Skill：给一行自然语言（如 "explain how a V6 internal combustion engine works"），编程助手在本地编出一个**完整单文件离线 HTML**——可旋转缩放的 3D 剖面、实时读数、步进讲解、预测练习，外加本地 Kokoro 语音旁白。可放进 Claude Code / Codex / Antigravity 使用。

## GitHub 实时核对（2026-12-30，api.github.com）

| 项 | 文章口径 | 实时值 |
|---|---|---|
| Star | 1380+（写稿时） | **3397** |
| Fork | — | 372 |
| 创建 | 11-11 | 2026-11-11 ✅ |
| license | MIT | MIT ✅ |
| 活跃度 | — | 最近推送 2026-12-28（活跃） |

官方 description：「An Agent Skill that turns a one-line request into a step-through visual explanation: a figure checked against a running model, a voice that explains it, and a reader who predicts and practises.」

## 效果（文章示例）

- **高涵道比涡扇发动机**：鼠标旋转缩放；外壳灰白哑光，当前讲解部位与气流火焰用蓝/橙高亮；右上实时显示涵道比、风扇推力占比、压缩比；七步步进到压气机/燃烧室时自动隐藏外壳；可在客机 8:1 与战斗机 1:1 构型间切换；油门拉过 90% 可见热喷流推力占比反超到 65%
- **抽象概念另有平面展示风格**：LRU 缓存（读写请求流 + 命中/未命中/淘汰统计 + 数据块沿滑轨弹起挪位 + 手写下一步判断）、TCP 三次握手、布隆过滤器、多智能体调度、Transformer 注意力
- 作品集还有：SpaceX 猛禽发动机、ASML EUV 光刻机光路、V6 内燃机、发射塔接住助推器等十多组 3D 页
- 单文件 HTML 自带全部图形脚本，发别人浏览器直接打开，无需后台服务

## 工作机制（v3.2.0 六步串行检验）

1. **建模前强制查证**：真实机器/器官必须先查工程资料里的部件位置与运行参数（更新日志提到早期猛禽发动机被模型画成对称草图、臆想管路的问题）
2. 动画运动、右上角读数、末尾测验题**同一份仿真模型驱动**（避免图与公式各算各的）
3. 本地 Chrome 跑一遍检查：脚本报错、读数出问号、标签遮挡 → 构建直接拦截
4. 再开**两个隔离会话**做全新上下文复核：对照参数清单 + 仿真代码 + 四张实机截图交叉查验
5. 全过后 **SHA-256 哈希签名锁定**
6. 调本地 **Kokoro** 语音模型生成分段旁白，与深浅双主题界面一起打进单文件 HTML

## 安装与运行条件

```bash
git clone https://github.com/Aaryan1524/Visualize.git ~/.claude/skills/visualize
cd ~/.claude/skills/visualize && npm install
/visualize explain how a V6 internal combustion engine works
```

- 需 **Node.js 24+**（构建脚本直接跑 TS）
- 需本机有 **Chrome/Chromium**（自动化截图检查）
- 首次合成语音自动下载约 **90MB Kokoro 模型**，之后可完全离线
- 语音管线目前主要针对**英文**旁白与术语读音优化
- Codex 沙箱里无头浏览器检查可能被权限拦，需在沙箱外放行该命令
- 交互面向 1280×800+ 桌面调校（手机能打开但体验打折）
- 每次生成要跑完查资料→建模→截图→两轮复核，耗时与额度消耗明显高于出静态图

## 怎么看待

- 数据核对：Star 数文章写 1380+，实时 3397（1 个月 2.5 倍增长，开源热度真实）；「v3.2.0」「六步检验」「Kokoro 90MB」「Node 24」均为公众号转述，未逐条进仓库验证
- 同类思路对照：cutaway 走 three.js 代码建模 + 编号检查清单，本篇走单文件 HTML + 仿真驱动 + 浏览器自动截图拦截，质检更重（双隔离会话复核 + SHA-256 锁定）
- 语音是本地 Kokoro 而非 TTS 服务，离线可用是亮点；英文优先是明确限制
