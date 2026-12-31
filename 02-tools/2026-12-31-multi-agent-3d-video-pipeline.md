# 一条 9 分钟 3D 科普视频，是怎么被一群 AI Agent 做出来的

- **来源**：TDMonk，2026-11-25，[原文链接](https://mp.weixin.qq.com/s/NcEg4lJhfY7nE_tQQBlevQ)
- **主题**：多 Agent 协同长流水线工作流，以制作一条 9 分钟盾构机 3D 科普视频为例，用 Claude 系列模型（Fable 5.2 / Opus / Sonnet / Haiku）分角色完成
- **关键词**：多 Agent 协同、3D 科普视频、Blender 渲染、模型分级、Effort 选择

## 核心思路

做长流水线活只用一个 Agent 从头干到尾很低效也不经济。长任务适合多 Agent 协同：每个子 Agent 只干一件事，主 Agent 统一协调。Google Antigravity 的 Orchestrator 也是这种模式。给每个子 Agent 配不同模型和 Effort，主 Agent 整体把控，既高效又 token-efficient。

实际开发或做 Skill 时都可套用这个思路。

## 流水线全貌（四段十几步）

1. **定内容**：调研 → 事实核查 → 写旁白 → 配音出时间轴
2. **做画面**：建模 → 分镜 → Blender 渲染 → Canvas 叠字
3. **出成片**：合成 → 抽帧体检 → 修复
4. **收尾**：封面、各平台发布信息

Blender 只负责出画面，标题、数字、注释和字幕都是后面 Canvas 叠上去的。

## Agent 团队设计（各管一件事）

| 角色 | 模型 · Effort | 职责 |
|------|--------------|------|
| 主 Agent | Fable 5.2 | 拆任务、验收每个产出、卡点拍板，不做具体活 |
| 调研 | Sonnet | 查文献、整理资料、每个数字标来源 |
| fact-checker | Opus · high | 逐条核对数字和出处，挑出夸大和站不住的引用 |
| narration-writer | Opus · high | 写旁白稿和分镜结构 |
| 建模 | Opus | 写 Blender 脚本，搭盾构机模型 |
| 分镜 ×4 | Sonnet | 每人负责一个场景镜头脚本，四人并行 |
| render-runner | Haiku · low | 开渲染进程、看进度、崩了续渲，只执行不判断 |
| Canvas 叠字 ×4 | Sonnet | 每人写一个场景的标题/数字/注释叠层，四人并行 |
| frame-checker | Sonnet · medium | 看联络表，找标注重叠、文字出界，只报告不改 |
| fixer | Sonnet | 按问题清单改代码，只改点名的地方 |
| release-writer | Sonnet · medium | 写各平台标题、简介、标签和时间戳 |
| 配音 | edge-tts（脚本） | 不用模型 |
| 合成 | ffmpeg（脚本） | 不用模型 |

模型颜色图例：橙色 Opus（错了会出事的几步）、蓝色 Sonnet（大部分活）、绿色 Haiku（只盯渲染别停）、灰色纯脚本。

建模步骤中，Agent 写完脚本后先出一张预览联络表，人看过没问题再往下走。

这些 Agent 不是一开始就设计好的，是在使用中反复磨合出来的（例：发现某镜头画面一闪一闪，专门加了个渲染素材检查 Agent；通过把每帧平均亮度拉成曲线发现尖峰 = 闪烁位置，修复后对比差异）。

## 模型和 Effort 选择四条原则

1. **错了会出事的 → Opus + high**：事实核查、旁白、需要推理几何和装配关系的建模。钱花在这里最划算，因为后面所有环节都依赖它们
2. **有明确规则、可并行的 → Sonnet**：分镜、Canvas 叠字、修复、发布信息。任务边界清楚（每人一个文件、数字有来源、画面有规则）就很稳
3. **只执行、不判断的 → Haiku + low**：渲染看护只需知道「进程在不在、哪些帧没渲」
4. **主 Agent 用最好的模型**：不写代码、不改标注、不渲帧，但每个子 Agent 产出都要经它判断能不能收。验收标准高一点，下游的错就少一点

## A/B 测试：同一视频不同平台表现

作者用同一条视频做了横竖版 A/B 测试：

- 16:9 横版发 B 站和视频号 → B 站播放量明显更好
- 9:16 竖版发视频号 → 视频号数据明显更好

结论：同一条视频要针对不同平台做适配才能达到最佳效果，封面也要按各平台比例重新做。

## 本库相关笔记

- [超高品质 Claude 3D 内容视频 Skill：Fable 5.2 + 3×Opus 5.5 六小时 $118.66 建水冷电脑](2026-12-30-claude-blender-3d-video-skill-mrtacticalx.md)
- [Blender 和 Three.js 怎么选：三条路线、三个坑](2026-12-27-blender-threejs-three-routes-guide.md)
- [11 个科普动画 Skill 怎么选：先看画面是模型画的还是代码画的](2026-12-26-science-animation-skills-11-picks.md)
- [Explainer Video：纯代码做 1080p 科普视频](2026-12-25-explainer-video-code-skill.md)

## 数据核实（2026-12-31）

本文是工作流经验分享，无具体开源项目或模型 benchmark 数字需要核实。提到的模型（Fable 5.2 / Opus / Sonnet / Haiku / edge-tts / ffmpeg / Blender）均为已知工具，无虚假引用。A/B 测试结论（横版 B 站好、竖版视频号好）是作者单样本观察，未给出具体播放量数字。
