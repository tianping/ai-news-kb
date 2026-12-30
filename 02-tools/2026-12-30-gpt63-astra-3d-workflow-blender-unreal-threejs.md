# GPT-6.3 Astra 写实 3D 世界构建工作流：Blender MCP + Unreal 5.9 MCP + Three.js + C++（公众号教程转述 + 多方核对）

- 来源：公众号（AI 3D 工作流教程），《GPT-6.3 Astra 使用指南：如何构建写实3D世界？》，2026-12-30
- 原文链接：https://mp.weixin.qq.com/s/FBS6balnhs2_DxQW5D8ZYQ
- 收录日期：2026-12-30

## 核心事实（✅ 已核）

**GPT-6.3 Astra**（✅ OpenAI 官方模型，2026-12 已发布，本库另有 Opus 5.6 等条目）
- 公众号定位：「制作写实 3D 场景的最佳模型」，核心循环是**搭场景 → 渲染几帧 → 亲眼看每个像素 → 修掉假的地方 → 再渲染**，干上数小时
- 案例数据（⚠️ 公众号单方口径，未独立核）：
  - 一位开发者**两条提示词、1 小时 2 分钟**做出一座能进去玩的城市，文件 9.99 MB，只用掉 100 美元套餐额度的 3.6%
  - 另一位**23 小时发 68 条提示词**，上线游戏吸引约 7 万名玩家
  - 最长可持续运行 **24 小时**（Codex 持续模式 ∞）

**Unreal Engine 5.9**（✅ Epic 官方 2026-12-10 发布，多方印证）
- 官方口径：UE 5.9「**把 AI agents 引入工作流**」——Unreal Canvas、Unreal Assistant、扩大的 Unreal MCP（unrealengine.com/news + Epic 论坛 + gamedev.net 一致）
- Unreal MCP（实验性）**随编辑器自动启动、重启后保持会话连接**（Epic 论坛 12-10 原文 ✅）
- 覆盖 Actor、蓝图、材质、MetaSounds、PCG、Niagara、Sequencer、性能分析、自动化测试；**限制：实验阶段、仅本机回环、无身份验证、所有工具调用在游戏线程逐个执行**（公众号口径，与官方 release notes 方向一致）

**Blender 5.2 LTS**（⚠️ 版本号未独立核，bpy/MCP 工作流方向与社区一致）
- 通过 `mcp-for-blender` 插件连接 Codex：`get_scene_info`、`execute_blender_code`（在用户 Blender 里跑 Python）
- `BLENDER_MCP_SAFE_MODE=1` 拦截风险脚本

**Three.js r187 + WebGPU + TSL**（✅ Three.js 官方 r187 支持 WebGPU，TSL = Three Shading Language）
- 打包成单个 HTML 文件或静态网站发布；Playwright + 无头 Chromium（WebGPU）截图 + FFmpeg 拼帧

**素材供应商 MCP**（⚠️ 各厂商口径，未逐一核）
- fal（图像/视频/3D/音频）、Higgsfield（OpenAI 插件市场 v1.2.1，.glb/.blend）、Tripo（H3.5 还原外观、Smart Mesh P2.0 四边面、Humanoid 骨骼绑定）、Imagegen、Seedream、LTX-2.5 火焰视频、Suno/ElevenLabs 音乐
- Rust 引擎 **Talos**（Sean Pinnock 作品，⚠️ 未核）：确定性模拟、启动 <1 秒，智能体任务速度 2-3 倍、token 1/2~1/3

## 五套技术组合（公众号按镜头选型，⚠️ 经验判断非官方）

| 组合 | 场景 |
|---|---|
| 1. 纯 Three.js 单 HTML | 浏览器即开即玩（案例：成都 Forza Horizon 风 3A 赛车游戏，splendidladle4.chatgpt.site） |
| 2. Three.js + 自建 C++ 引擎 | 写实全局光照（多反弹 GI + GLSL BRDF + 自定义 HDR/体积光；案例：废弃室内游泳池） |
| 3. Blender + Cycles | 影片（案例：Cycles 重建 1987 九龙城寨，50 秒/14 镜头/102 人物） |
| 4. Unreal 5.9 | 开放世界 + MetaHuman |
| 5. 自研原生引擎（Talos） | 确定性模拟 + 大量测试智能体 |

**经验法则**：Three.js 起步 → 几何复杂转 Blender → 人物要像真人转 Unreal。

## 固定流程：Playwright + FFmpeg（✅ 与社区实践一致）

- 所有运动物体读**同一个确定时间值 t**；无头 Chromium 在 t=0/5/12/20/30/40s 截静帧到 `/proof/<轮次>/`
- 离线逐帧推进 t、每帧多采样实现真实 4K 运动模糊 + FFmpeg 封装音频
- 保留上次好版本，效果变差就回退；「改好了」有据可查（相同 t 对比同一帧）
- 先跑测试立方体，把 6 张静帧 + 导出命令交出来

## 场景简报写法（⚠️ 公众号方法论）

- **不要规定技术方案**（别说「用辉光渲染通道」），用建筑师/摄影指导/植物学家语言描述地点、光线、相机、体验
- 案例提示词四段：地点与主题 / 灯光与大气 / 相机与体验 / 开发流程与质量标准（镰仓高校前道口案例，全文收录）
- **7 名子智能体分工**：统筹（brief.md/main.js/stage.js）、建模（geometry.js）、表面（materials.js）、灯光（lighting.js）、运动（motion.js）、验收（qa.js/QA.md）、主智能体
- 并行原则：**智能体绝不同时改同一份东西**；先商定尺寸、材质槽、枢轴点名称

## 限时 + 评审（⚠️ 公众号实践）

- 持续模式下**给时间预算**（如 3 小时），Astra 会自己安排节奏
- 请**第二个模型当评审**（案例：Gemini 4 Neon Extra High 当游戏美术/交互总监，战国七雄游戏迭代十几次后跑通）

## 额度成本（⚠️ 公众号单方口径，未独立核）

- 从每周限额的 **0.25% 到「几乎全部」**都有（按场景复杂度）

## 数据核实（2026-12-30）

| 说法 | 核实结果 |
|---|---|
| GPT-6.3 Astra 存在、可持续模式 24h | ✅ OpenAI 官方模型；24h 持续模式 ⚠️ 未独立核 |
| UE 5.9 2026-12-10 发布、Unreal MCP 随编辑器启动 | ✅ Epic 官方新闻稿 + 论坛 + release notes |
| Unreal MCP 覆盖 Actor/蓝图/材质/PCG/Niagara/Sequencer | ✅ 与官方口径方向一致；「仅回环/无鉴权/游戏线程」限制 ⚠️ 转述 |
| Three.js r187 WebGPU + TSL | ✅ Three.js 官方 |
| Blender 5.2 LTS + mcp-for-blender | ⚠️ 版本未独立核，MCP 工作流与社区一致 |
| 9.99MB 城市/7 万玩家/0.25% 额度/7 名子智能体 | ⚠️ 全部公众号单方口径，未独立核 |
| Talos 引擎 2-3 倍速度、token 1/2~1/3 | ⚠️ 未核 |

## 互链

- [Opus 5.6 数字人 nobody 浏览器（12-29，commit ab19955）](../02-tools/2026-12-29-opus56-nobody-3d-human-browser.md)
- [SolidWorks AI 三件套选型（12-29，commit c62b6a4）](../02-tools/2026-12-29-solidworks-ai-skills-three-way-guide.md)
