# Forma：给 Agent 用的纯 Rust 3D 建模引擎，替代 headless Blender（开源星探）

- **收藏日期**：2026-12-04
- **来源**：微信公众号「开源星探」，2026-12-03
- **原标题**：Agent 专用的 3D 建模引擎！开源不到 24 小时就斩获 3.2K Star！
- **URL**：https://mp.weixin.qq.com/s/XbAisrdC12hm3Y0E0X6Qhg
- **仓库**：https://github.com/wrong-nebula/forma
- **npm**：https://www.npmjs.com/package/forma-3d
- **标签**：#3D建模 #MCP #AgentTool #Rust #WASM #CAD
- **相关**：[Scenario for Blender](2026-12-02-scenario-blender-plugin-ai-studio-mcp.md) · [用 Gemini Neon + Blender MCP 做 3D 资产](2026-11-27-gemini-neon-blender-mcp-3d-assets.md) · [blender-skills](2026-11-18-blender-skills-94-technical-art-team.md)

## 仓库核对（2026-12-04）
- wrong-nebula/forma，**GPL-3.0**，Rust，2026-12-02 建仓；star 已涨到约 **7.4K**（原文写 3.2K 是发文时的数）。作者匿名。
- npm 包 `forma-3d` 存在且指向该仓库，最新 0.4.5（12-02 首发）。
- 跟原文对不上的几处，以 README 为准：
  - MCP 4 个工具的 Schema 现在标的是 **900 个 o200k token**（原文 723）。
  - Token 节省：12 个模型平均 **3.49 倍**，最高 15.5 倍（原文「1/5」偏乐观）。
  - 速度：冷启动建模加导出 GLB 15.3 ms，Blender 1306.8 ms，约 77–89 倍。
  - 体积：原生约 1.7–1.8 MB、WASM 约 0.8–0.99 MB，Blender 953 MB；内存 6.1 MB（macOS）/ 13.5 MB（Linux），Blender 223 MB。
- ⚠️ 是**多面体网格内核**，不是真正的参数化 CAD：导出的 STEP 是「faceted」平面面片实体，**没有解析圆柱面和 NURBS**，原文「瞄准完整工程链路」要打折扣。
- 所有数字都来自作者自测，没有第三方复现。

## 它解决什么
Agent 通过 MCP 写 bpy 驱动 Blender 的老路有三个问题：冷启动慢（1.3 秒、223 MB 内存）、bpy 代码长（脚手架多）、顶点索引、布尔拓扑、非流形网格容易出错。Forma 去掉 GUI 和交互，只保留建模、布尔、预览渲染、导出，用声明式语言给 Agent 调。

## 核心设计
- **Forma-Pipe DSL**：用管道符串操作，语义选择器（`top`、`bottom`、`vertical`、`top_rim`、`outer_rim`、`sides`）代替顶点索引。法兰盘示例：
  ```
  flange = box(4, 2, 0.4)
    | cut(cyl(0.5, 1))
    | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (1.4,0.5,0)])
  ```
- **布尔默认严格**：保证水密流形，BVH 加速，多孔自动分批。
- **事务快照**：每步可存 checkpoint，出错回滚，不用从头重跑。
- **MCP 只有 4 个工具**：`eval`、`inspect`、`tx`、`export`，Claude Code / Cursor / Codex 加一段配置就能用。
- **零 GPU 渲染**：内置纯 Rust 渲染器，约 3–4 ms 出一张四视角（前/右/上/等轴测）PNG，带 SSAO 和轮廓线；`forma draw` 出带尺寸标注的 1200×900 SVG 工程图。
- **给 Agent 的配套**：`forma spec` 输出约 485 token 的语言参考；仓库带 SKILL.md、AGENTS.md、llms.txt 和 GBNF 语法文件（约束解码用）；`forma lint` 做几何检查和装配接触关系（相交/接触/近距/分离）。

## 功能
- 几何：并/差/交、倒角、抽壳、螺纹、扫掠、放样、线性/圆形阵列、3D 文字、Catmull-Clark 细分、QEM 减面、PBR 材质。
- 查询：`clearance(a, b)` 间隙、`section(part, z)` 截面、欧拉亏格、`features()` 提取平面/孔/凸台/对称/壁厚。
- 导入：GLB、OBJ、STL。导出：GLB（PBR + UV）、STEP（平面面片）、3MF、STL、OBJ、SVG、PNG；`.blend` 要走可选的 Blender 桥接。
- 单位：`units("mm")` 或 `--unit mm`，默认米；3MF/STEP 保留单位，GLB 换算成米。
- 可选 `forma-server`：独立 HTTP worker，Docker 镜像小于 5 MB。

## 上手
```bash
# 零安装（WASM）
npx -y forma-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
EOF

# 原生二进制
git clone https://github.com/wrong-nebula/forma.git && cd forma && cargo build --release

# JS/TS / Cloudflare Workers
npm install forma-3d   # evalPipe / exportMesh / renderPng
```

MCP 配置：
```json
{ "mcpServers": { "forma": { "command": "npx", "args": ["-y", "-p", "forma-3d", "forma-3d-mcp"] } } }
```

## 适用判断
- 适合：Agent 批量生成简单机械零件、3D 打印件、网页/边缘/Serverless 里出模型和预览图，或者把 Blender 依赖从流水线里去掉。
- 不适合：需要精确曲面的 CAD（STEP 只有面片）、角色/有机建模、需要 Blender 完整渲染和动画的场景。
- 许可证是 GPL-3.0，嵌入闭源产品要注意。项目才两天，接口可能还会变。
