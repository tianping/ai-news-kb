# 11 个科普动画 Skill 怎么选：先看画面是模型画的还是代码画的（凡哥AI商业实战 + 仓库逐个核对）

- **收藏日期**：2026-12-26
- **来源**：微信公众号「凡哥AI商业实战」，2026-12-01（图片消息，细节来自图片 OCR）
- **原标题**：11个科普动画Skill，按需求挑
- **URL**：https://mp.weixin.qq.com/s/VBT2u6PFewXgbbYtrls9NQ
- **标签**：#AgentSkill #科普动画 #code2video #选型
- **相关**：[HyperFrames](2026-10-14-hyperframes-html-to-video-render-engine.md) · [Manim](2026-08-22-manim-animation-engine.md) · [BB-Video](2026-12-26-bb-video-code-animation-skill.md) · [Explainer Video：133 款模板](2026-12-25-explainer-video-code-skill.md) · [Cinetic Studio](2026-12-26-cinetic-studio-motion-design-skill.md)

> 一句话：**模型画的**出图快、画面丰富，但每改一次都可能再花钱；**代码画的**起步慢，改个数字重新渲染不用付生成费。

原文没给仓库地址。下面的链接是按名称和功能在 GitHub 上找到的，Star 为 2026-12-26 数据。**都没有安装或实际出片。**

## 按需求挑

- 只要一张配图 → visual-explainer
- 把抽象概念做成可互动的「机器」→ anatomy
- 讲数学公式 → manim_skill
- 有现成 Markdown 稿子，想快速出片 → knowledge-explainer
- 演示或录屏用的网页动画 → AI-Animation-Skill
- 一份数据表批量出很多条短片 → explainer-video-skills
- 想自己搭视频流程 → hyperframes
- 要纪录片质感、能接受付费 → vox-explainer

## 逐个看

### 出一张图

**1. visual-explainer-skill** — [ericblue/visual-explainer-skill](https://github.com/ericblue/visual-explainer-skill)（115 星，MIT）
把文字变成信息图、白板草图、思维导图。画面由 OpenAI 或 Gemini 的生图模型生成，所以每张都要调用模型。原文提醒别放中文小字，它的示例图里小字确实糊了。

**2. anatomy** — [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)（33,209 星，MIT）
把概念做成能互动的等距机器，例如把限流算法「令牌桶」画成按速率发糖的机器。输出 SVG、WebGL 或 3D，不需要 API Key。原文说很慢，需求要讲清楚。

### 引擎和模板

**3. hyperframes** — [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)（114,501 星，Apache-2.0）
把网页逐帧截图合成视频，本地渲染不收费。它是底层引擎，第 7 个就跑在它上面。

**4. AI-Animation-Skill** — [Unclecheng-li/AI-Animation-Skill](https://github.com/Unclecheng-li/AI-Animation-Skill)（642 星，MIT）
产出可全屏播放的 HTML 演示，带 26 个高级模板、4 个基础模板和 14 个流程图模板。**产出是网页不是视频**，要视频得另外录屏。原文说模板感较重。

### 代码画每一帧

**5. knowledge-explainer-skill** — [znyupup/knowledge-explainer-skill](https://github.com/znyupup/knowledge-explainer-skill)（85 星，MIT）
一份 Markdown，一行命令出 720p 视频，内置六种版式。只用内置版式会像 PPT，想要好看得让 Agent 写自定义组件。

**6. animated-explainer-skills** — [BusyBee3333/animated-explainer-skills](https://github.com/BusyBee3333/animated-explainer-skills)（55 星，MIT）
Kurzgesagt 那种扁平卡通风，产出是单个 HTML 文件，不是现成的 MP4。配音流程用 ElevenLabs。

**7. whiteboard-explainer** — [brandonvant/claude-skill-whiteboard-explainer](https://github.com/brandonvant/claude-skill-whiteboard-explainer)（16 星，MIT）
一只手拿马克笔，说到哪画到哪。先用生图模型出成品插画，再用蒙版逐步揭开，所以**插画部分仍要模型费用**。要自备生图模型和配音，还要 Whisper 对时间。原文称它最贵最慢，未验证。

**8. manim_skill** — [adithya-s-k/manim_skill](https://github.com/adithya-s-k/manim_skill)（1,477 星，MIT，2026-01 后未更新）
让 Agent 写 3Blue1Brown 式数学动画。分 ManimCE 和 ManimGL 两套，**代码互不兼容**，先选定一套。

### 批量生产

**9. explainer-video-skills** — [iart-ai/explainer-video-skills](https://github.com/iart-ai/explainer-video-skills)（310 星，MIT）
原文说五个技能，现在是六个，新增了用仓库做发布视频的 repo-launch-video。其中 wrapped-video 用「一个模板 × 一张数据表」批量出竖屏短片，适合年度总结类。

### 模型画每一帧

**10. vox-explainer-skill** — [CK42BB/vox-explainer-skill](https://github.com/CK42BB/vox-explainer-skill)（543 星，MIT）
一句话出 Vox 式拼贴纪录片。仓库写明 60 秒约 **3–8 美元**（2026 年 7 月价格），需要 Atlas Cloud 的 Key，开始花钱前会先报预算，也有便宜的草稿档。

**11. higgsfield-video-explainer** — [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills)（2,263 星，MIT）
⚠️ **原文之后有变化**：这个名字现在只是兼容入口，官方已转到同一仓库的 `higgsfield-faceless-video`，新项目直接用后者。生成按 Higgsfield 账号计费。

## 看原文时要注意

- 「改数字重跑不花钱」指的是渲染。让 Agent 改代码仍会消耗 token，配音服务也可能收费。
- 「唯一能批量出短片」只是在这 11 个里比较。
- 有几个仓库 Star 很少（16、55、85），更像个人项目，用前先试跑。
- 名字相近的仓库很多，例如 whiteboard-explainer 还有 [liangdabiao 版](https://github.com/liangdabiao/whiteboard-explainer)（122 星），走逐笔描画、本地零成本路线，和原文介绍的不是同一个。
