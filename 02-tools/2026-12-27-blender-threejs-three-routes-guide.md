# Blender 和 Three.js 怎么选：三条路线、三个坑，附本库 3D 笔记导航（老刘的笔记本 + 核对）

- **收藏日期**：2026-12-27
- **来源**：微信公众号「老刘的笔记本」，2026-11-29
- **原标题**：Blender与Three.js：3大玩法一次讲透
- **URL**：https://mp.weixin.qq.com/s/IBBmEEH8u4fKtzHjNoRj4Q
- **标签**：#Blender #Threejs #3D #选型 #导航

> 一句话：**Blender 是做模型的工厂，Three.js 是在网页里展示和互动的引擎**，两者不是二选一。先想清楚交付的是视频、网页，还是两者都要。

## 按目标选路线

| 你要什么 | 选哪条 | 优点 | 代价 |
|---|---|---|---|
| 高画质图片或 3D 视频，镜头光影可控 | **AI + Blender** | 画质高，改参数就能重渲染 | 要装软件，渲染慢 |
| 机械拆解、原理演示、快速原型 | **AI 直接写 Three.js** | 文件小，改得快，发链接就能看 | 复杂造型和写实材质较弱 |
| 精致模型加网页互动 | **Blender 做模型 → Three.js 展示** | 画面和互动兼顾 | 步骤最多，要做压缩优化 |

科普和课件大多先选第二条，做出来不够精细再换第三条。

## ❗原文的安装命令不完整

原文说输入 `claude mcp add blender` 就行，**照抄用不了**，漏了启动程序。社区版的正确写法：

```bash
claude mcp add blender uvx mcp-for-blender
uvx mcp-for-blender install-addon
```

还要先装 uv 和 Blender，并在 Blender 里启用插件。它会执行 AI 写的代码，只在文件副本上操作。官方版和社区版的区别见下方导航。

## 模型上网页的步骤

1. Blender 里建模，检查破面、UV 和轴心点
2. 把光影**烘焙**进贴图，网页就不用实时计算
3. 导出 `.glb`，打开几何压缩：Draco，或 Blender 5.2 起内置的 Meshopt
4. 贴图转成 WebP 或 KTX2
5. 用 Three.js 加载，在**真手机**上测试

补充两点：
- 用了压缩，Three.js 里要配置对应的解码器，否则模型加载不出来
- WebP 只减小下载量，解压后照样占显存；KTX2 能同时减少显存占用，更适合贴图多的手机页面

## 三个常见坑

1. **面数和绘制次数太多**：重复物体用实例化渲染（InstancedMesh），一次画完
2. **原始文件直接上线**：先烘焙、再压缩
3. **AI 生成的模型直接用**：主角模型要在 Blender 里人工检查，轴心点偏了，动画就会歪

原文建议总面数控制在 5–10 万。这是**手机端的保守经验值，不是硬上限**：库里收过的 Human Atlas 有约 229 万个三角面，压缩后约 33 MB，也能在浏览器里跑。绘制次数和贴图往往比面数更关键，以实测为准。

## 本库 3D 笔记导航

**做原理演示和课件**
- [Visualize：3D 原理课](2026-12-27-visualize-interactive-3d-lesson-skill.md)
- [teardown：可拆解的机器](2026-12-26-teardown-3d-machine-simulator-skill.md)
- [平面图转 3D 课件：动物细胞](2026-12-27-image-to-3d-courseware-skill-animal-cell.md)
- [Cutaway：图片转可拆装模型](2026-11-25-cutaway-image-to-3d-exploded-model-skill.md)

**科研和生物**
- [Blender 导入 PDB 分子结构](2026-08-29-blender-pdb-molecule-import.md)
- [Codex + Blender 做科研插图](2026-09-19-codex-blender-research-figure-thinlens.md)
- [Human Atlas：人体 3D 结构](2026-09-14-human-atlas-3d-anatomy.md)

**AI 操作 Blender**
- [官方 MCP 与社区版怎么选](2026-12-27-blender-lab-official-mcp-server.md)
- [社区版 MCP 实操与五个坑](2026-11-27-gemini-neon-blender-mcp-3d-assets.md)
- [blender-skills 技能包](2026-11-18-blender-skills-94-technical-art-team.md)

**Blender + Three.js 完整案例**
- [可探索的 3D 世界](2026-11-18-codex-blender-threejs-explorable-3d-world.md)
- [3D 滚动网页](2026-10-27-scroll-world-3d-scroll-website-skill.md)

## 核对结果

- ✅ 两者分工、Blender 5.2 起支持 Meshopt 导出：Blender 官方发布说明
- ✅ 社区插件星数：原文写 3.6 万，今天约 4.2 万
- ❌ 安装命令不完整，已更正
- ⚠️ 「900 MB 压到 28.6 MB」、1,370 万和 213 万观看、3 句提示词做便利店等案例：原文没给链接，无法核对
- ⚠️ 作者的 3D 麻将游戏《这局不对劲R》：没有给网址，没有看到成品
- 我没有实际操作
