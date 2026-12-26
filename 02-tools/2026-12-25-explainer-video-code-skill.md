# Explainer Video：让 Codex / Claude Code 用纯代码做 1080p 科普视频，133 款模板（王二AI + 仓库源码核对）

- **收藏日期**：2026-12-25
- **来源**：微信公众号「王二AI」（沉默王二），2026-12-18
- **原标题**：装上这个插件，Codex 不用视频模型也能拍出 1080p 科普大片。
- **URL**：https://mp.weixin.qq.com/s/fSLB5yg_WBfiiu3jGZlQMw
- **补充来源**：微信公众号「要佳软」，2026-12-16，《Explainer Video：用纯代码复刻 100+ 病毒级 YouTube 风格的讲解视频引擎》，https://mp.weixin.qq.com/s/cksa8g-Oc7f7Y6FN3uWFPw （2026-12-26 并入）
- **仓库**：https://github.com/doorlessai/explainer-video （MIT）· [在线预览全部模板](https://doorlessai.github.io/explainer-video/)
- **标签**：#code2video #AgentSkill #Codex #ClaudeCode #Three.js #科普视频
- **相关**：[NVIDIA nano-code2video](2026-12-24-nvidia-nanolize-nano-code2video-skill.md) · [火柴人导演](2026-09-13-stickman-video-director.md)（package.json 署名作者相同）· [HyperFrames](2026-10-14-hyperframes-html-to-video-render-engine.md)

> 原文描述的功能与仓库源码基本一致。以下为读源码核对，**没有实际渲染过成片**。

## 是什么

给一个选题，Agent 按模板写旁白、排镜头，用 Three.js / Canvas 写出动画，再配音、加字幕和音效，在本地渲染成 MP4。不调用视频生成模型，所以文字和数字不会乱码，改一个字也不用重新抽卡。

- **模板**：现为 133 款，100 多款参考 3Blue1Brown、Vox、Kurzgesagt、Fern 等频道的风格，另外 33 款用于产品发布、命令行演示和短视频
- **画幅**：16:9 和 9:16
- **适合**：数据图表、三维拆解、地图航线、界面动效
- **不适合**：真人实拍、角色表演

## 工作流程：声音驱动画面

1. 选模板，写旁白
2. 用 edge-tts 配音，得到每个词的时间戳，输出 SRT 字幕和 JSON 时间轴
3. 按配音时长写每一幕的 HTML 场景。画面只由时间 t 决定，不用随机数，因此每次渲染结果一致
4. 自动质检：横竖屏各抽 8 个时间点，检查文字离边缘是否小于 14 像素、文字重叠是否超过 32%、有没有空白或静止画面
5. 无头浏览器逐帧截图（默认 30 fps），送给 FFmpeg 编码成 H.264，再混入音效和背景音乐

第 4 步值得借鉴：把「画面好不好」里能量化的部分写成脚本，让 Agent 自己改到通过，最多 3 轮。

## 安装

```bash
git clone https://github.com/doorlessai/explainer-video.git
cd explainer-video && npm install
ln -s "$PWD/skills/explainer-video" ~/.claude/skills/explainer-video   # Codex 换成 ~/.codex/skills/
```

依赖：Node.js、Chrome、FFmpeg、Python 3，以及 numpy、scipy、Pillow、edge-tts。

原文推荐的 `npx skills add doorlessai/explainer-video` 也是官方写法，但 skill 找不到引擎时，会再让 Agent 把整个仓库克隆到 `~/.cache/doorlessai/`。直接克隆更清楚，也方便先看代码。近期 [skills.sh 有大规模投毒](../05-events/2026-12-22-skills-sh-leaderboardcoup-malicious-ai-skills.md)，不要在它的榜单里按名字搜着装，认准仓库地址。

提示词示例（改自官方 README）：

```text
用 explainer-video 的 wealth-scale-skyscraper 风格做一条 25 秒 16:9 的视频，
用实际高度对比 100 万和 10 亿美元，要旁白、字幕和音效，输出 1080p MP4。
```

## 一行命令：把 GitHub 仓库变成宣传片（2026-12-26 补充）

```bash
npx github:doorlessai/explainer-video vercel/ai
npx github:doorlessai/explainer-video anthropics/claude-code --style skyline --aspect both --voice
```

- 自动读取仓库简介、Star 数等信息，套模板输出 1080p MP4。这种模式只有三种风格：`macbook`（默认）、`skyline`、`cli`
- `--aspect both` 同时出横屏和竖屏，`--voice` 加配音和字幕
- ⚠️ **`github:` 前缀不能省**。工具自己的帮助信息写的是 `npx explainer-video ...`，但 npm 上的 `explainer-video` 是**另一个作者（akshaydev17）的无关项目**，照抄会下载到别人的包

## 使用细节（2026-12-26 补充）

- **中文配音**：预设云希（`zh`）和晓晓（`zh-female`）
- **节奏**：SKILL.md 要求前 3.5 秒抛出钩子，之后每 3.5～5 秒换一次画面焦点或构图
- **质检有盲区**：只检查用 `st.drawText`、`st.drawParagraph`、`st.drawChip` 画的文字。Agent 如果自己写绘字代码，质检通过也不代表没问题，成片仍要自己看一遍

## 和 givemotion 怎么选（2026-12-26 补充）

| | Explainer Video | [givemotion](https://github.com/givemotion/givemotion) |
|---|---|---|
| 定位 | 现成的风格模板库 | 轻量的代码视频引擎 |
| 技术 | Three.js、WebGL、Canvas | HTML、CSS、JavaScript |
| 适合 | 想快速做出某种科普频道的感觉 | 定制品牌动效，反复精细修改 |
| 现状（12-26） | 6,669 Star，MIT | 620 Star，MIT |

**耗时参考**：givemotion 公布了实测，由 Agent 从零做一条 12 秒视频，多数要 10～17 分钟，three.js 的 3D 讲解用了 45 分钟（主要是用 CPU 跑 WebGL）。Explainer Video 没有公布耗时，但它也以 3D 为主，没有显卡时要有类似的心理准备。

同类项目（均已确认存在）：[stickman-video-director](https://github.com/doorlessai/stickman-video-director)（同一团队，1.4 万 Star）· [anything2explainer](https://github.com/Vincentwei1021/anything2explainer)（4,304 Star，许可证非标准，商用前先看）· [vox-explainer-skill](https://github.com/CK42BB/vox-explainer-skill) · [manim-skill](https://github.com/Yusuke710/manim-skill)

## 数据核实（2026-12-25）

| 说法 | 结果 |
|---|---|
| 3294 Star | ⚠️ 已过时：现为 6,500 Star、1,027 Fork。仓库 12-06 才创建 |
| 132 款模板，其中 32 款产品类 | ⚠️ 已更新为 133 款和 33 款 |
| 8 个时间点、14 像素、32% 重叠 | ✅ 与 `readcheck.mjs` 一致 |
| 6 种背景音乐、14 种音效，由代码合成 | ✅ 与 `synth_audio.py` 一致 |
| 默认用免费的 edge-tts | ✅ 但它是微软的**在线**服务，旁白文本会发出去。连不上时 macOS 改用系统语音，**其他系统会输出静音音轨**，只给一条警告 |
| 全程不用视频模型 | ✅ 但写脚本和代码仍消耗 Agent 的 token，README 的「$0」只指视频生成费用 |
| 普通电脑也不掉帧 | ⚠️ 逐帧截图确实不会掉帧，代价是渲染可能比较慢；原文没有给出耗时 |

## 安全与版权

- 粗查 HEAD 版本：`package.json` 没有安装钩子，依赖只有 `playwright-core` 和 `three`；核心代码里看到的联网是读取 GitHub 仓库信息、edge-tts，以及可选的 OpenSpeaker。这不是完整审计。
- README 带有 OpenSpeaker（付费配音，推荐链接）等赞助内容；SKILL.md 规定只有用户主动要求并确认后才能使用。
- 渲染时 Chrome 以 `--no-sandbox` 启动，不要拿它打开来历不明的 HTML。
- 模板是模仿知名频道的画风，与这些频道没有看到授权关系。公开发布时不要用对方的名称、标志，也不要做得让人误认。

## 在本机（McCleary 登录节点）上能不能用

现在不能直接用：默认路径下没有 Chrome，当前 Python 也缺 numpy。Node、FFmpeg、edge-tts 已有。渲染是重计算，不应在登录节点上跑；最省事的是装在自己的 Mac 或 PC 上。
