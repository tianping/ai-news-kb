# Cinetic Studio：让 Codex / Claude Code 用代码做产品宣传片，改一个词就换整套配色（小G开源 + 本机实测）

- **收藏日期**：2026-12-26
- **来源**：微信公众号「小G开源」，2026-12-19
- **原标题**：一个让 Codex 和 Claude Code 做动画的神级 Skill，开源了！
- **URL**：https://mp.weixin.qq.com/s/BoLOQ9clx4RZRiyKlm6mmw
- **仓库**：https://github.com/Leonxlnx/cinetic （作者 Leon Lin，MIT，13,772 Star，2026-09-28 创建）
- **标签**：#code2video #AgentSkill #动效设计 #宣传片 #Python #Skia
- **相关**：[Explainer Video：133 款科普视频模板](2026-12-25-explainer-video-code-skill.md) · [NVIDIA nano-code2video](2026-12-24-nvidia-nanolize-nano-code2video-skill.md) · [HyperFrames](2026-10-14-hyperframes-html-to-video-render-engine.md)

> 一句话：它教 Agent 像动效导演一样想问题（先写脚本、对音乐、抠转场），交付视频和源代码。原文讲的是 v3.0，**今天刚发布 3.1**。

## 是什么

给一段需求，Agent 写脚本、排分镜、用代码画动画、配音乐和音效，最后检查成片。适合产品发布、功能演示、更新说明、短讲解。默认 1920×1080、60 fps。

**和 Explainer Video 的区别**：那个是「挑一套现成风格」，这个是「为你的产品想一个画面」。前者省心，后者更像定制，对 Agent 的审美和你的反馈要求更高。

## 本机实测（2026-12-26，McCleary 登录节点）

跑了官方 `examples/jump` 示例（白字 jump 弹起，墨水溅开）：

| 项目 | 结果 |
|---|---|
| 换配色 | ✅ 只加 `--ink Coral`，蓝墨水变红，四周橙色墨点变紫，字的位置不变 |
| 渲染一帧 | 约 1.6 秒 |
| 导出 5 秒视频（1080p60，300 帧） | 约 41 秒，2 线程，5.8 MB，无声 |
| 需要 GPU 或浏览器吗 | 这个示例都不需要 |

- 只测了官方示例，**没有让 Agent 从零做一支片子**，成品质量没有验证。
- 踩坑：导出视频要用仓库里 `skills/cinetic-studio/scripts` 的模块，所以要**下载整个仓库**，只拷 `examples/jump` 会报 `No module named 'stage'`（单帧不受影响）。

自己试（不需要大模型）：

```bash
git clone https://github.com/Leonxlnx/cinetic.git && cd cinetic
python3 -m venv .venv && . .venv/bin/activate
pip install numpy skia-python opencv-python-headless
cd examples/jump
python ink.py --frame 270                          # 蓝色
python ink.py --ink Coral --frame 270              # 红色
python ink.py --ink Coral --output out/Jump.mp4    # 需要带 libx264 的 FFmpeg
```

## 安装 Skill

Claude Code 里依次执行：

```
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic
```

Codex 在终端执行 `codex plugin marketplace add Leonxlnx/cinetic`，再 `codex plugin add cinetic@cinetic`。

也可以把仓库里的 `skills/cinetic-studio` 整个拷进 Agent 的 skills 目录。完整工具需要 Python 3.10+、FFmpeg，以及 `numpy scipy skia-python uharfbuzz opencv-python-headless`。

提示词示例（官方）：

> Use $cinetic-studio to make a 20-second feature film for our translator. Show how the same invitation changes when you write to a friend instead of a new client. Deliver the movie with music, sound effects, credits and editable source.

## 值得学的做法

- **把会变的东西单独放**：产品名、版本号、配色各放一处，下次发版改一个值就能重新导出。
- **音效对准动作**：发布片有一份 `contact.json`，记了 64 处画面与音效的对应帧，例如第 850 帧「墨水拍到纸上」。
- **用形状接转场**：`1,200` 的最后一个 0 留下来，变成 Or 的字母 O，再变成太阳。前后圆圈的中心和内圈要对齐，否则粗细会突然跳变。
- **逐帧看关键点**：把第 224 帧和第 225 帧并排看，检查撞击那一下够不够干脆。

## 3.1 新增（12-26）

- 把活动画面放进文字里；让文字沿路径弯曲
- 对着录音波形拖动每个词的出现时间（浏览器打开 `assets/phrasing.html`）
- 可下载 3.1 发布片的完整工程

## 数据核实

| 说法 | 结果 |
|---|---|
| MIT 开源、仓库地址 | ✅ |
| `ink = "Cobalt"`，每套配色 6 个颜色，前 4 墨水、后 2 点缀 | ✅ 与源码一致 |
| `contact.json` 有 64 条记录，含第 850 帧 | ✅ |
| 作者视频 60 多万次浏览 | 未核 |

## 使用前注意

- 代码是 MIT，但**音乐和音效的授权要另查**，商用前确认每段素材的条款
- 仓库里还有旧版 `cinetic`（v2），它用 Remotion 渲染：个人和 3 人以下公司免费，更大的公司要买 Remotion 许可。新项目用 `cinetic-studio` 即可
- Agent 写代码和反复修改会消耗 token
- 长片渲染是重计算，在集群上要提交到计算节点，不要在登录节点跑
