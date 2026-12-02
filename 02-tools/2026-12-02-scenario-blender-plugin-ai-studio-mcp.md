# Scenario for Blender：图像、视频、3D 网格、PBR 材质、音效都在视口里生成，自带 MCP 给 Agent 操作场景（开源星探）

- **收藏日期**：2026-12-02
- **来源**：微信公众号「开源星探」，2026-12-01
- **原标题**：1.5K Star！把整个 AI 工作室塞进 Blender：这个开源插件彻底重做了 3D 工作流！
- **URL**：https://mp.weixin.qq.com/s/kuPC6-Vm6h2HT0c0AW790g
- **仓库**：https://github.com/scenario-labs/blender-plugin
- **标签**：#Blender #MCP #AgentTool #3D生成 #PBR #游戏美术
- **相关**：[用 Gemini Neon + Blender MCP 做 3D 资产](2026-11-27-gemini-neon-blender-mcp-3d-assets.md) · [StableGen](2026-11-27-stablegen-blender-ai-mesh-texture-rig.md) · [Blueprint](2026-11-26-blueprint-claude-code-sketch-to-blender-house.md) · [blender-skills](2026-11-18-blender-skills-94-technical-art-team.md)

## 仓库核对（2026-12-02）
- scenario-labs/blender-plugin，**GPL-3.0-or-later**，约 **1.6K star**，2026-08-30 建仓，最近提交 11-27。
- Blender 5.0+ 扩展（CI 测 5.0.1 / 5.1.2 / 5.2.3，Linux 和 Windows）。
- ⚠️ **插件开源，但生成全走 Scenario 云端**：需要 Scenario 账号和 API Key（Organization settings → API Keys），生成和提示词助手都消耗 credits（付费）。原文说 Agent「不是在调用云端合成 API」是误导——Agent 操作的是本地 Blender，但图像、视频、3D、材质都是插件调 Scenario API 生成的。
- 开发方 Scenario Inc. 自 2021 年起做游戏行业生成式 AI 工具。

## 四个亮点
1. **可直接用的 PBR 材质**：自家 PATINA 模型一次输出五张贴图（base color、normal、roughness、metalness、height），无缝平铺，可指定贴到某个 mesh 的某个 material slot。
2. **本地 MCP 服务器**：默认 `http://127.0.0.1:9876/mcp`，Claude Code、Codex、Cursor、Claude Desktop 都能连，能读场景、选对象、截图、快速渲染、规划相机路径、调用 Scenario 生成功能。README 提醒：连上的 Agent 能读你的场景并**用你的账号发起付费生成**。
3. **Blockout 灰盒**：一段场景描述（或一张概念图）→ 带颜色标记的基础体布局，放进 Blockout collection；四档密度 Simple / Medium / Advanced / Expert，适合立项阶段验证布局。
4. **场景捕捉作输入**：Render Image 截取当前视角（光照、材质、相机）加风格参考图，出保持结构的风格化图；Render Video 用时间轴多帧 + 相机路径 + 风格参考，生成镜头运动与原场景一致的 AI 视频。

## 功能全览
- **图像**：文生图、参考图生图，结果可作贴图导入。
- **视频**：文生视频、图+文生视频、场景 playblast 风格化。
- **3D 网格**：文本 / 参考图 / 多视角图生成 mesh；选中 mesh 描述修改就地编辑，可保存反复应用。
- **材质**：PATINA Material（文本→PBR 五图）、Image to Maps（照片→PBR）、Material Extract（从多材质照片里分离一种）、Scenario Texture（单张无缝 base color）。
- **音频**：语音、背景音乐、音效，直接放进 Blender Sequencer。
- **360 环境 / HDRI**：全景图与 HDRI，可超分，一键应用到 World。
- **Floating Composer**：视口里直接调当前生成通道。
- **Film 任务**：JSON 配方定义镜头序列，自动生成 shots、时间轴、审片场景并导出成片。
- 提示词助手与模型选择器（助手会扣少量 credits）、Studio 视图管理资产库和历史项目。

## 原文开头的演示
原文称看到一段视频：Claude Opus 5.5 在 Mac 上用 Blender 5.2 连续工作 84 分钟，独立完成建模、材质、打光、渲染和混音，产出深海空间站短片「Hadal」。视频出处原文未给，未核实。

## 备注
- 适合已经在用或愿意付费用 Scenario 的游戏美术团队；想要完全本地、免费的方案，可以看 StableGen 或 Blender MCP。
- API Key 默认存在 Blender 偏好设置里（不是系统钥匙串），共享电脑上要注意。
