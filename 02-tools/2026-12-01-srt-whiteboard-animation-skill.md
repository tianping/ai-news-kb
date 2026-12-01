# srt-whiteboard-animation：字幕文件丢给 Agent，自动做白板手绘动画（不会笑青年）

- **日期**：2026-12-01
- **来源**：微信公众号「不会笑青年」
- **原标题**：又发现个神级Skill，字幕文件丢给WorkBuddy，AI会自动生成手绘动画视频。
- **分类**：02-tools（视频生成 / Agent Skill）
- **URL**：https://mp.weixin.qq.com/s/CkVbCG_5OZ5prbjgehdbSg
- **仓库**：https://github.com/geeklee/srt-whiteboard-animation （已核对：MIT，约 6K star，2026-07-27 建仓，之后没有新提交；作者是「江哥是老登啊」。GitHub 上有一批同名 fork 和越南语改版，认准 geeklee）
- **相关**：本机已有 `skills/story-to-handdrawn-video`（Remotion 彩铅日记风），定位类似；本 skill 的特点是字幕驱动 + 手握笔逐笔画

## 一句话

输入 SRT 字幕，skill 先拆分镜、生成线稿，再把线稿拆成按字幕顺序出场的元素，一只手拿笔先勾线（ink）再上色（color），渲染成米黄纸底的白板手绘 MP4。每一步都停下来等你确认。

## 工作流程（7 步，每步需确认）

1. 解析 SRT，按每幕 25–35 秒拆场景，输出分镜和配图策略。这一步不生成图片。
2. 生成风格统一的线稿：暖米黄纸 `#F5EBD7`、深灰素描线，红橙蓝只做少量点缀；不放文字标签，不用 3D 或照片感。
3. 结合字幕和线稿，创建 `annotation.json`：每个元素带像素区域、`sequence`、对应字幕和叙事角色。出场顺序按「场景铺垫 → 关键人物/物体 → 动作变化 → 反应结果」排，按字幕事件排序，不按画面坐标。
4. 生成分区和方向检查图。
5. 在浏览器预览台 `assets/preview.html` 里调整区域、顺序、时间和字幕关联。原文里 WorkBuddy 会自己打开浏览器完成这一步。
6. 逐幕渲染 MP4（`render_stream_whiteboard.py`，`--ink-path grid|skeleton --color-fill contour-wipe`）。
7. 多幕确认后用 `merge_scenes.py` 合并。

遮挡处理：较早出场的元素可以用 `protectedRegions` 标出后出场的部分，防止后面的内容提前露出。

## 环境

- `python scripts/prepare_env.py --check` 后再执行 `prepare_env.py`，会在 skill 内建 `.venv`，装 opencv-python、numpy、av。之后用它输出的 `ENV_PY` 解释器渲染。
- 线稿由 Agent 自己的生图能力生成，用到的生图模型和费用取决于你的 Agent 平台。
- 自带 Codex 元数据（`agents/openai.yaml`）。原文在 WorkBuddy 上安装：直接对它说「帮我安装 github 上的 srt-whiteboard-animation」。

## 作者实测（WorkBuddy）

- 主题是人类社会发展阶段（农业、工业革命、信息技术、AI）。先让 WorkBuddy 写口播文案并转成 SRT，再交给 skill。
- 两幕各 30 秒，合成了一条「工业革命简史」。

## 局限

- **成片没有配音**，要另外做 TTS 再合到视频里。原文的做法是再让 WorkBuddy 根据字幕合成音频。
- 适合短内容：一幕几十秒。长视频要拆成多幕渲染再合并，需要检查的画面也会跟着变多。
- 分镜、线稿和标注都需要人工把关，不能保证一次就完美。
- 适合知识科普、历史讲解、技术介绍、短视频口播。
