# Blender Agent Skills（EL4CTEO）：28 个技能带新手从建模走到渲染，原文版本已过时（AI傻瓜学堂 + 仓库核对）

- **收藏日期**：2026-12-28
- **来源**：微信公众号「AI傻瓜学堂」，2026-12-01
- **原标题**：小白也能玩转 Blender：先装这 28 个 Skill，再把建模、材质、打光和渲染串起来
- **URL**：https://mp.weixin.qq.com/s/tnTqIJ3N_VfrpzBCurQdMA
- **追加来源**：公众号「开源星探」，2026-11-14，《把建模到渲染的整套流程打包成 28 个 Agent Skill，一个月 Stars 破千！》，https://mp.weixin.qq.com/s/jvqJ8zkEsP1pfTiJjF11og （2026-12-28 并入）
- **仓库**：https://github.com/EL4CTEO/blender-skills （MIT，7,997 Star，v2.1.3，2026-12-26）
- **标签**：#Blender #AgentSkill #3D #新手入门
- **相关**：[Blender 与 Three.js 选型及导航](2026-12-27-blender-threejs-three-routes-guide.md) · [官方 MCP 与社区版](2026-12-27-blender-lab-official-mcp-server.md) · [四个 AI 插件](2026-10-23-blender-ai-plugins-loopcut-video-to-blender-skills.md)

> 一句话：给 Agent 读的 Blender 说明书加检查工具。你用平常的话提要求，它在**你电脑上的 Blender** 里做出能继续改的文件，而不是一张 AI 图片。

## ⚠️ 有两个同名项目，别装错

| | 本篇：EL4CTEO | [另一篇](2026-11-18-blender-skills-94-technical-art-team.md)：arjun988 |
|---|---|---|
| 仓库 | `EL4CTEO/blender-skills` | `arjun988/blender-skills` |
| 数量 | 28 个技能 + 45 个后台工具 | 95 个技能 |
| 需要 MCP 吗 | **不需要**，可后台运行 | 需要 |
| 侧重 | 通用建模到渲染，重视检查 | 游戏美术 |

新手建议先试本篇：少装一样东西，每一步都有检查。

## ❗原文讲的是 1.3.4，现在是 2.1.3

总数还是 28，但清单变了：

- **新增**：相机构图、合成、高斯泼溅（需 Blender 5.3）
- **并入其他技能**：流程手册并入 `blender-core`，贴图并入 `blender-pbr-materials`，时间与光线并入 `blender-weather-fx`

原文里提到的 `blender-workflow-recipes`、`blender-texturing`、`blender-time-of-day` 现在都已不单独存在。

## 安装

先准备：**Blender 5.2 LTS 或更新版**、Python 3.9+，以及 Claude Code、Codex、Cursor 等 Agent。

```text
# Claude Code
/plugin marketplace add EL4CTEO/blender-skills
/plugin install blender-agent-skills@blender-agent-skills
```

```bash
# Codex：先添加插件市场，再按仓库说明安装
codex plugin marketplace add EL4CTEO/blender-skills

# Cursor：只装到当前项目，选两个最基础的
npx @el4cteo/blender-skills --project . --agent cursor --skills blender-core,blender-asset-qa
```

选一种方式即可，装完要**开新会话**。其他方式见[安装说明](https://github.com/EL4CTEO/blender-skills/blob/main/docs/install.md)。

## 第一次怎么用

先做小东西，别一上来就做城市：

```text
做一个适合网页展示的木箱，尺寸 1 米见方，带木纹材质和简单棚拍灯光。
完成后渲染一张预览图，并用数字报告三角面数、尺寸、材质数量和输出文件。不要只说做好了。
```

仓库早期给的三句英文示例：

```text
Make a game-ready crate for Unreal with baked normals and LODs.
Rig this character with Rigify and export it to Unity with a walk cycle.
Make this street a rainy night with puddles and lightning.
```

后两句要求场景里**已经有**角色或街道模型。

「开源星探」一文还给了三句，同样需要先有模型或场景：

```text
Check this model for z-fighting and floating parts, then export it for Roblox.
Give my character a shirt and hair cards, then retarget this Mixamo run onto it.
Light this scene like golden hour and render it with Cycles.
```

## 从建模到渲染会用到什么

- **起点**：`blender-core`，分配任务，规定 5.x 的写法
- **建模**：硬表面、雕刻、几何节点、拓扑与 UV
- **材质**：PBR 材质、贴图烘焙
- **灯光和天气**：棚拍、HDRI、转台；雨雪和夜景
- **出图**：渲染、合成、相机构图
- **导出**：Unity、Unreal、Godot、Roblox、网页、USD
- **收尾**：`blender-asset-qa`，查面重叠、浮空零件、法线和权重

## 它主要防哪些坑

直接让 AI 写 Blender 脚本，常见问题不只是报错，还有「能跑但做得不对」：

- 贴图烘焙前没处理好 UV，贴上去发糊
- 权重分配不当，角色一抬手皮肤就撕裂
- 坐标轴没转换，导进引擎后模型躺倒。Blender 是 Z 轴朝上，**Unity 是 Y 轴朝上**
- 毛发没做 LOD，镜头拉远还在渲染全部细节

提要求时把这些写成验收条件，比只说「做好看点」有用。

## 两种运行方式

- **后台运行**：不用 MCP，处理保存好的文件，适合批量和服务器
- **连着打开的 Blender**：能看着它改，需另装 MCP

它会执行 AI 写的代码。**先另存副本**，不要在唯一的工程文件上试。

## 效果有多可信

项目有一页[有无技能的对照](https://el4cteo.github.io/blender-skills/comparison/)：六个任务，用 Sonnet 5.5 各跑一次。这是**作者自测，每项只跑一次**，只能参考，不能当作性能结论。

## 核对结果

- ✅ 仓库、MIT 许可、28 个技能、支持的 Agent：属实
- ❗技能清单和安装方式以最新版为准
- ❗「开源星探」一文写「Unity 的 Z-up 坐标」，写反了，见上文
- ⚠️ 中文提示词效果：原文说没有实测，我也没有
- 我没有安装或运行
