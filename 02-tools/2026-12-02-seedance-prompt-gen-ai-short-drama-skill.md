# seedance-prompt-gen：AI 短剧全流程 Skill，先定妆定站位再烧视频积分，只需点三次头（ENCORD）

- **收藏日期**：2026-12-02
- **来源**：微信公众号「ENCORD」，作者 Enzo（AboutEnz），2026-11-25
- **原标题**：我把改了半年的 AI 短剧生成 Skill 正式开源了
- **URL**：https://mp.weixin.qq.com/s/uFM-ajPxs5_jkJxkHOZ70A
- **仓库**：https://github.com/enzoyoyo/seedance-prompt-gen
- **标签**：#AgentSkill #AI短剧 #Seedance #ClaudeCode #Codex #视频生成
- **相关**：[做一部 AI 漫剧的五步流程](2026-11-25-ai-comic-drama-five-step-workflow.md) · [Claude + Blender 白模锁镜头再交给 Seedance 2.5](2026-11-25-claude-blender-3d-reference-ai-video-workflow.md) · [Toonflow](2026-11-25-toonflow-open-source-ai-short-drama-platform.md) · [Reveric](2026-11-25-reveric-ai-novel-shortdrama-workbench.md)

## 仓库核对（2026-12-02）
- enzoyoyo/seedance-prompt-gen，**MIT**，规范版本 v7.0.1；**11-25 刚建仓**，当天提交后未再更新，约 **16 star**（作者说「改了半年」指的是私下迭代，公开仓库很新）。
- 结构：SKILL.md、references/、templates/、scripts/、tools/、assets/、install.sh，约 150 个文件。
- `install.sh`：把仓库克隆到 `~/.local/share/seedance-prompt-gen`，再给检测到的 AI 工具（Claude Code、Codex、Cursor、Gemini CLI）建 skill 软链接和斜杠命令；支持 `--dry-run` 先预览要写哪些文件，需要 Python 3.10+。

## 能做什么
从一句想法到成片：选题脑暴 → 剧本与台词 → 人物定妆照 → 每镜站位和首帧 → 生成视频 → 配音 + 双语字幕 → 成片存进本地文件夹。横屏双人戏、竖屏带字幕爽剧、静帧微动怀旧短片都走同一套流程。

核心卖点：**先把定妆和每镜首帧定准，画歪了当场拦下重画，不带着错图去烧视频积分**，专治换脸、两人左右站反、白烧积分。

## 准备程度（按需）
| 档位 | 能做什么 | 要准备什么 |
|---|---|---|
| 基础 | 聊剧本、拆分镜提示词 | Python、Git；不需要任何密钥；`/seedance-prompt-gen` 或直接说大白话 |
| 成片 | 画图、跑视频、加双语字幕 | 再装免费 FFmpeg；普通对话用内置平面站位图，复杂多人走位用自带网页 3D 导演台或 Blender |
| 密钥 | 调用各平台 | 用哪家填哪家，只存本地；不想填密钥也可以登录对应网页版跑 |

安装口令（原文）：让 Claude Code / Codex / Cursor / Gemini CLI「克隆仓库运行 install.sh，装完检查哪些模型和工具能直接用」。

## 作者的模型搭配
- **指挥整套流程**：首选 Fable 5.2，Claude Opus 5.5、GPT Astra 也稳；国产用 DeepSeek 或 Kimi。
- **剧本台词**：Gemini 3.8 / Gemini 4，反转包袱抓得准、没有播音腔。
- **定妆与首帧**：Google Flow（Nano Banana 2.1），连载跨集人脸最稳。
- **出片**：优先 Seedance 2.5，先跑 Draft / Flash 确认再升高清，省钱；中文快嘴切 Grok 1.5 或用 ElevenLabs 补配音；单人怀旧小片偶尔用 Flow 两步法；只看粗剪节奏才用 MiniMax H3。
- 作者观点：Flow、MiniMax 等虽能免费用但抽卡严重，人物动作难控，「免费就是最贵的」。

## 出第一条片：点三次头
1. **定剧本**：AI 拆好分镜和台词，确认定稿。
2. **挑定妆与站位**：从候选图里选编号，防换脸、防站反。多人戏先画平面站位图或摆 Blender 白模锁住机位朝向，再套人脸。
3. **看 480p 小样**：哪镜演歪只修那一镜，全过再升 1080p、配乐、加双语字幕。

交付：无字幕母片、双语字幕成片、横竖屏多比例封面，归整在本地目录。也能只改剧本、单出定妆照，或接手拍了一半的旧文件夹。

## 备注
- 第 4 节推荐的 YouArt（称第三档年付跑 Seedance 2.5 Flash 最划算）、Higgsfield、ElevenLabs 都附二维码配黑五优惠，带推广性质；Skill 本身不绑定平台。
- 作者的示例是「老黄 AI 短剧」系列，用真实公众人物形象做 AI 短剧，自己用时注意肖像权和平台关于 AI 生成内容的标注规则。
- 仓库刚公开、star 很少，稳定性还要看后续更新；作者说导演工作台和 APP 视情况再做。
