# Claude Opus 5.6 纯代码在浏览器里造出 3D 交互数字人 Nobody：1.7 万行代码、3.3MB、无图无模型（新智元 + GitHub 官方 README 核对）

- 来源：公众号「新智元」《Opus 5.6封神之作全网爆火！1.7万行代码，3D人在屏幕里「活」过来了》，2026-12-29
- 原文链接：https://mp.weixin.qq.com/s/YQsvzseRUVMtMhpi7oqSIA
- **官方一手来源**：[GitHub 仓库 EddizEge/nobody](https://github.com/EddizEge/nobody)（MIT，TypeScript）· [官方网页 lab.edizegemercan.com/play/nobody/](https://lab.edizegemercan.com/play/nobody/) · [项目博客](https://lab.edizegemercan.com/posts/nobody/)
- 收录日期：2026-12-29
- **前情**：[Claude Opus 5.6 与 Sonnet 5.6 发布（12-21）](../01-models/2026-12-21-claude-opus-5-6-sonnet-5-6.md)（官方强调 5.6 不是图像视频模型，是「靠写软件生成」；本篇是该路线的代表作）· [OpenAI 发布 GPT-Ada（12-21，12-28 更新）](../01-models/2026-12-21-openai-gpt-ada-3d-game-code.md)（OpenAI 的 3D 生成路线，与本篇互为对照）
- ⚠️ **利益相关（必须先说）**：整理这条笔记的助手就是 Claude，由 Anthropic 开发，而本文的主角是 Anthropic 的模型 Opus 5.6。下文一律以 GitHub 官方 README 和作者本人说明为准，宣传性措辞逐条打折。

---

## 一句话

开发者 Eddiz（真名 Ediz Ege Mercan，土耳其）让 **Claude Opus 5.6 在 Claude Code 里纯手写 17,393 行代码**（TypeScript + WebGPU + Web Audio，不依赖任何运行时库），造出一个能在浏览器里实时交互的 3D 数字人 **Nobody**——没有图片文件、没有 3D 扫描、没有外部资产，整个构建产物**约 3.3MB 单文件 HTML**（gzip 后 2.5MB）。可捏脸（被扯处皮肤因血液被挤出呈惨白色、松手后血液回流恢复红润）、可泼水（34,800 个粒子，水膜与水滴滑落规则）、吹风机/手电筒/调温/年龄滑块（8 岁 ↔ 90 岁），**12-28 冲上 X 热榜**。

## 与 12-21 官方说法的对应

Anthropic 12-21 发 Opus 5.6 时官方明确「**Opus 5.6 不是图像视频模型，是靠写软件生成**」。Nobody 正是这句话最完整的实证：把「AI 写软件」从 2D 像素推到了 3D 实时物理仿真。OpenAI 同周（12-21 发布、12-28 更新）的 GPT-Ada 走的也是「写代码做 3D/物理」路线（Blender 拉力赛车、900 万流体网格），两厂殊途同归，详见 [GPT-Ada 笔记](../01-models/2026-12-21-openai-gpt-ada-3d-game-code.md)。

## 关键数字（逐项已对官方 README）

| 项 | 数值 | 出处 |
|---|---|---|
| 代码行数 | **17,393 行** | README `npm run count`，公众号一致 |
| 构建产物 | 单 HTML 约 **3.3MB**（gzip 2.5MB） | README |
| 控制网格顶点 | 约 **165,000**（细分 3 次） | README |
| 头下软组织 | **51,855** 个四面体（fat 软 / cartilage 刚），GPU 每秒求解 **480 次** | README |
| 面部肌肉 | **23 块**，FACS 动作编码驱动 | README |
| 毛发 | **197,162 根**（种子生长、compute shader 逐根绘制、无三角形） | README |
| 水粒子 | **34,800**（含表面张力、水膜、单滴滑落） | README |
| 年龄 | 8 / 24 / 58 / 90 四套头独立皮肤，物理永远在 58 岁上求解再 carry over | README |
| 测量表 | 58 岁 **12,000 条皱纹 + 17,196 个斑点**，其他年龄段各 1.5–2.2 万条；仅占源码 **84 行**、体积约占 1/3 | README「What was measured」 |
| 皮肤光学 | 双层模型、**31 个波长**，每点存黑色素/血液/含氧量，次表面散射 0.12–4mm，光穿透耳朵透血红 | README |

## 两个 AI 接力造人（README 原话核对）

- **Gemini 负责「感性」**：先由 Gemini 生成一个不存在之男在 8/24/58/90 岁的肖像，但这些图片**既没进代码仓库、也没进网页**。
- **Claude Opus 5.6 负责「理性」**：自写测量脚本（「数字卡尺」）把 Gemini 的肖像量成纯数字表，再搭起血肉、光学、流体、风场。
- ⚠️ **测量脚本未开源**：README 明说「The scripts that did the measuring are not here either, so you can build and change the page, but **you cannot repeat the measurement**」——这是可复现性的缺口，公众号没提。

## 其他已核细节

- **血液/黑色素吸收率**：用公开发表的医学光学数据（OMLC，Gratzer/Kollias）。**T 恤尺寸**：公开商品尺寸。另用约 30 张开源真人照片做**盲测**校准明暗/对比/饱和度（人脸未进仓库）。
- **土耳其语开发**：作者母语土耳其语，代码变量名/注释全土耳其语（kafa 头、deri 皮肤、kas 肌肉、goz 眼、su 水）。
- **致谢 = 图形学论文书单**：Vertex Block Descent、Stable Neo-Hookean Flesh、Kubelka-Munk 分层光学、Position Based Fluids、Catmull-Clark 细分、TAA、光线三角形求交、气泡发声公式等，全部从零手写进 WGSL + TS，**一行外部库没调**。
- **致谢名单**：Eric Heitz / Jonathan Dupuy / Stephen Hill / David Neubelt（LTC，SIGGRAPH 2016）等。
- **许可**：MIT。仓库 2026-12-27 创建，收录时 **891 star**。
- **运行要求**：作者提醒需**独显 + 最新版 Chrome**；RTX 4060 Ti 首载约 30 秒。

## 对「AI 造 3D 世界」的判断（带折扣）

- 公众号「AI 从二维猜像素蜕变为三维算世界的造物主」属**宣传性解读**。更稳妥的表述：这是**人类导演（Eddiz）+ Gemini（形象）+ Claude Opus 5.6（全部代码）**的接力产物，Claude 写的是把 Gemini 的测量结果「算活」的软件，**人始终在指挥**。
- **可复现性存疑**：测量脚本不开源，「无法 repeat the measurement」是作者自己承认的。
- 性能吃独显，**3.3MB 不代表轻**——物理在 GPU 上每秒 480 次求解，无独显体验差。

## 数据核实（2026-12-29）

| 说法 | 核实 |
|---|---|
| 17,393 行 / 3.3MB / 2.5MB gz | ✅ 官方 README |
| 16.5 万顶点 / 51,855 四面体 / 480 次每秒 / 23 块肌肉 | ✅ README |
| 197,162 根毛发 / 34,800 水粒子 | ✅ README |
| 58 岁 12,000 皱纹 + 17,196 斑点、占 84 行 | ✅ README「What was measured」 |
| Gemini 画肖像、Claude 写码、测量脚本不开源 | ✅ README |
| 血液/黑色素用 OMLC 公开数据、T 恤公开商品尺寸、30 张真人照盲测 | ✅ README |
| MIT 许可、891 star、2026-12-27 创建 | ✅ GitHub API |
| 「冲上 X 热榜、每小时 3 万阅读」 | ⚠️ 公众号转述，未独立核 |
| 「Claude Code 之父、OpenAI 应用研究负责人惊叹恐怖谷」 | ⚠️ 公众号引用截图，未核具体是谁 |
| 「OpenAI GPT-Ada 水滴 0.14mm、900 万流体网格」 | 与 12-21/12-28 GPT-Ada 笔记一致，本轮未重核 |

## 相关资料

- 官方仓库：https://github.com/EddizEge/nobody · 在线玩：https://lab.edizegemercan.com/play/nobody/
- 作者同周还开源了 MOTE（微型星球模拟器：扔陨石/火山/黑洞、可回溯时间），公众号提及，本轮未核仓库
- 关联：[Opus 5.6 发布笔记](../01-models/2026-12-21-claude-opus-5-6-sonnet-5-6.md) · [GPT-Ada 3D/游戏/代码](../01-models/2026-12-21-openai-gpt-ada-3d-game-code.md)
