# BB-Video：让 Agent 用代码画讲解视频和宣传片，风格已从 30 种增至 49 种（皮咻喵 AI 知识库 + 仓库核对）

- **收藏日期**：2026-12-26
- **来源**：微信公众号「皮咻喵 AI 知识库」，2026-10-31
- **原标题**：开源的BB-Video Skill，拥有30种视频风格，让 Agent 用代码把知识画出来
- **URL**：https://mp.weixin.qq.com/s/yP0imTM0-Li7a6QJ6M6BvA
- **仓库**：https://github.com/BubbleBrainBB/BB-Video （MIT，338 Star，2026-10-05 创建，最近推送 2026-12-22）
- **标签**：#code2video #AgentSkill #知识视频 #宣传片 #edge-tts
- **相关**：[Cinetic Studio](2026-12-26-cinetic-studio-motion-design-skill.md) · [Explainer Video：133 款模板](2026-12-25-explainer-video-code-skill.md) · [NVIDIA nano-code2video](2026-12-24-nvidia-nanolize-nano-code2video-skill.md) · [onetake](2026-10-21-onetake-one-shot-promo-video-skill.md)

> 一句话：选一种视觉风格，旁白、分镜、配音、动画、音乐和检查由 Agent 完成。它不是文生视频模型，每一帧都是代码画的。**没有实际渲染过，以下来自原文和仓库说明。**

## 是什么

用 HTML / SVG / Canvas 画每一帧，无界面 Chrome 逐帧截图，ffmpeg 编码成 MP4。核心是 `renderFrame(t)`：画面只由时间 t 决定，所以同一项目重复渲染结果一致，也能先抽查某一秒再渲染全片。

两类视频，都支持 16:9 和 9:16：

- **讲解视频**：旁白 + 字幕 + 背景音乐，适合科普、历史、解题、新闻、数据
- **宣传视频**：给一个网址，Agent 读页面、截真实界面，按音乐节拍组织画面（默认参考 120 BPM）

## 与原文不同的地方（2026-12-26 核对）

- 原文写 30 种风格，仓库 `styles/` 目录现有 **49 种**。
- 原文之后新增的 19 种：arc-match、cutaway、drawnworld、glitch、goldenage、hudson、impressionist、kinetic-print、marker、monolith、pencil、popup、qinglu（青绿山水）、rubberhose、supercut、tableau、tarot、watercolour、y2k。
- 仓库说明中文和英文调校得最完整，其他语言可用对应的 edge-tts 音色。

## 怎么选风格

原文的思路：别先问哪个最酷，先看内容里最强的证据是什么。

- **推理过程、公式**：whiteboard（拿不准时也先用它）
- **榜单、价格、数字**：swiss
- **文件、出处、财报政策**：dossier；带历史照片的新闻：collage、newsreel
- **机械结构、工程**：blueprint
- **系统流程、供应链**：isometric；**地理路线**：map
- **真实产品界面**：launch、toy3d
- **古诗词、中国历史**：ink、shadow（皮影）
- **人物冲突、反转**：manga、trailer；**多人对话、典故**：chat
- **儿童、家庭科普**：storybook、pixel
- **习惯、自律类**：lumen、parable（15–45 秒单观点）
- **辟谣、误区**：mystery；**体育或录像拆解**：filmroom
- **其余**：riso、bauhaus、ascii、op、cutout、origami、pop、grain、tapestry，偏平面设计、手工或年代感

## 讲解视频六步

1. 把观点、数字、出处写进 `brief.md`，画面上的事实要能在这里找到
2. 写旁白和分镜，每句话配一个真正有信息的画面
3. edge-tts 配音，并得到逐词时间轴
4. 按风格用代码画动画，复杂镜头先看关键帧
5. 检查文字重叠、出画、没读完就消失、brief 里没有的事实等
6. 渲染成片，再查跳帧、单帧闪烁和空放

`brief.md` 检查只能发现「画面写了清单里没有的内容」，**清单本身写错它查不出来**，事实仍要人核对。

## 安装

```bash
npx skills add BubbleBrainBB/BB-Video --skill bb-video -a claude-code -g
```

需要 Node.js 18+、Chrome 或 Chromium（不在默认位置就设 `CHROME_PATH`）、ffmpeg、Python 3 和 edge-tts。`toy3d` 可选 Blender 3.6+。成片在 `videos/<名称>/out/`。

第一次建议做 45–90 秒，并要求先交事实清单和分镜，确认后再渲染：

```text
用白板风格做一支 90 秒中文讲解视频。
主题：<主题>　目标观众：<观众>　核心结论：<一句话>
先完成三件事，再开始渲染：
1. 列出事实清单和需要核验的观点
2. 写旁白，每句话配一个承担解释任务的画面
3. 输出分镜，说明图、文字、动画和时间轴如何对应
规格：16:9，1080p，30fps，中文字幕、封面、背景音乐
```

## 隐私与限制

- 旁白会发给微软在线语音服务，**不要写机密或未发表的内容**
- 渲染会运行项目里的代码且有本地文件访问权限，只渲染自己或自己的 Agent 做的项目
- 搜档案照片时，搜索词会发给 Wikimedia Commons
- 需要联网取配音、字体和部分前端库；仓库说明没有遥测，不需要账号或 API Key
- 不适合真人表演、纪录片采访、电影级人物镜头
- 本 Skill 是 MIT；CDN 加载的库和字体各有许可，GSAP 用的是它自己的免费许可

## 和同类怎么选

- **BB-Video**：风格跨度大，有水墨、皮影、青绿山水等中文题材，讲解和宣传都做
- **Explainer Video**：科普模板更多（133 款）
- **Cinetic Studio**：为单个产品定制画面，偏宣传片，本机已跑通官方示例
