# img2threejs：把一张参考图直接写成可动画的 Three.js 代码，自带分阶段质检

- **项目**：[img2threejs/img2threejs](https://github.com/img2threejs/img2threejs)（Apache-2.0，约 24,300 星，2026-07-15 建仓）
- **定位**：不走摄影测量、不抽网格、不下载美术资源包，做「代码重建（reconstruction-by-code）」——给一张参考图，驱动编程 Agent（Claude Code、Codex、OpenCode、Hermes 等）通过带严格质量门禁的流水线，把物体写成纯 TypeScript 的 Three.js 程序化模型
- **在线演示**：https://img2threejs.io/
- **演示源码**：https://github.com/img2threejs/img2threejs-showcase
- **来源**：我是小清禾，2026-12-11，[原文链接](https://mp.weixin.qq.com/s/bvR94Dqv4VnoPftTaiFm2w)

## 和两条传统路线的区别

- 图生 3D 工具导出 .glb/.obj：黑盒二进制网格，改倒角、调反光、加枢轴做交互动画无从下手
- 直接把图扔给编程 Agent 手写 Three.js：每改一次重新吐整份代码，token 烧得快；模型常把手悬空、左右对称件长成同边、外轮廓像但转个角度里面少一块

img2threejs 的交付物是两样纯文本、可做 diff 和版本管理的：

1. **ObjectSculptSpec JSON 规格书**：组件树、材质配置、重复结构、挂点定义、各阶段审查历史
2. **TypeScript 工厂函数**（形如 `createObjectNameModel(spec, options)`）：调用后直接返回 `THREE.Group`，模型全部由基础几何体 + 程序化着色器 + 代码生成几何体拼出，运行时不需下载外部网格文件

根节点通过 `root.userData.sculptRuntime` 暴露节点（nodes）、挂点（sockets）、碰撞体（colliders）、破坏分组（destruction groups）；角色模型额外挂 `root.userData.rig`（骨骼、共享 THREE.Skeleton、`bound` 标记只有每个蒙皮网格都真正绑定成功才为 true）。

## 五段流水线（确定性 Python 管规则质检，大模型只管看图判断和写代码）

1. **入口检查、拆细节、fail-closed 路由**：`probe_image.py` 读元数据排查技术问题 → `build_detail_inventory.py` 列细节清单（高光/哑光、倒角、螺丝铆钉、刻线涂装、磨损等，每项须对应真实组件或材质条目）→ 材质区域裁剪取样提取 PBR 证据；`pipeline_routing.py` 判断主体是武器还是角色，置信度 < 0.82 直接 `request-input` 问人，绝不硬猜
2. **生成规格书，先卡死低质量方案**：`validate_sculpt_spec.py --strict-quality` 在写任何代码前拦截敷衍规格（如复合结构硬塞进单个根节点），触发手性检查（chirality：左右手必须镜像对称，不能把左手旋转当右手）
3. **8 个锁定阶段逐级出码，渲染前先查几何硬伤**：blockout → structural → form-refinement → material → surface → lighting → interaction → optimization；每阶段只生成当前已解锁的代码；渲染前先跑硬门禁（秃斑检测 `scalp_exposure.py`、穿模 `self_intersection.py`、浮空部件 `attachment_anchor.py`）
4. **浏览器渲染 + 并排图 + 五选一复审**：参考图和渲染结果拼成一张对比图；先跑确定性评估（`interior_difference.py` 按高度分段对比轮廓内部差异、`divine_eye.py` 多信号、`material_comparator.py` + `material_gate.py` 逐区核对材质），硬门禁全过后才交给 Agent 视觉判断；Agent 每轮必须在 continue / refine-spec / refine-code / request-input / stop 五选一
5. **角色绑骨与结构校验**：从组件树直接推导骨骼定义（`rig_spec.py`），用 `geodesic_skinning.py` 做测地蒙皮（按模型内部最短路径分配顶点权重，坚硬部件排除在平滑变形外），`validate_rig_payload.py` 校验后才绑到 THREE.Skeleton

### 省 Token 的四个设计

- 全套约 90 个 `forge/` 模块只用 Python 3.10+ 标准库（连 PNG 读写都用 struct + zlib 实现），零第三方依赖（不用装 pip/PIL/numpy/Playwright）
- 每次只生成当前解锁阶段代码，不反复重写全文件
- 浅规格在代码生成前直接拦截
- 每轮视觉审查只给模型看一张拼好的对比图，把昂贵上下文留给视觉判断和写代码

## 完整示例：./reference.png → src/createObjectModel.ts

输入：本地参考图 + 一条把质量约束写实的调用指令（含 Fidelity / Materials / Runtime / Gates 四段）。

材质环节的关键例子：torso-armor 组件上的 gold-trim 区域，分析器输出结构化假设：

```json
{"componentId": "torso-armor", "regionId": "gold-trim", "family": "metal", "subtype": "brass", "finish": "polished", "confidence": 0.81, "alternatives": ["metal.gold.polished", "coating.metallic-paint"]}
```

流水线拿版本化的 material-reference.json 取有界先验 → 对去光照后的区域裁剪图提取实际颜色和纹理（避免把阴影高光当成底色）→ 写 Three.js 材质代码时强制色彩贴图放 `THREE.SRGBColorSpace`、数据贴图（粗糙度/金属度/法线/AO）放 `THREE.NoColorSpace`。用户提示里明确指定的材质身份优先于图像猜测。

跑完一次任务，可核对三类落地产物：

1. `assessment.json` + `spec.json`（组件树、材质先验、挂点、各阶段打分和决策记录）
2. `src/createObjectModel.ts`（可直接在浏览器 Three.js 场景调用的工厂函数）
3. 各阶段渲染结果、参考-渲染并排对比图、遮挡区域逐区置信度说明

官方演示示例：

- Ocean Blue PRS Guitar（v1.5.2 构建）：https://img2threejs.io/#/demo/prs-ocean
- AWP | Medusa V2（v1.4.4 构建）：https://img2threejs.io/#/demo/awp-medusa-v2
- Dual-Sword Warrior 角色（v1.5.1 构建）：https://img2threejs.io/#/demo/girl-character-3

## 本地上手

前置：Node.js ≥ 18、Git、Python ≥ 3.10、装好任意一个编程 Agent（Claude Code / Codex / OpenCode / Hermes）

```bash
npx --yes img2threejs@latest install
npx --yes img2threejs@latest doctor
# 每个检测到的 Agent 显示 "managed" 即安装到位；完成后重启 Agent
```

按需装插件框架 + 领域插件（cs2、character 绑骨动画等）：

```bash
npx --yes @img2threejs/img2@latest install --yes
npx --yes @img2threejs/img2@latest plugins
# 例：img2 add cs2 --yes && img2 doctor && img2 sync --check
```

注意：基础 Skill 不是插件，不要用 `img2 add` 去装主仓库本身。

判断一次重建真正跑通（不是 doctor 绿灯就行）：

1. Agent 走完了校验 → 规格 → 分阶段出码 → 渲染审查全流程
2. 拿到 spec.json + 工厂代码（角色模型检查 `root.userData.rig.bound` 为 true）
3. 交付记录含各阶段渲染结果和并排对比图
4. Agent 明确列出哪些背面/遮挡部分属于推断区域

## 已知限制（官方明确写的）

- **单张图片天花板**：背面和被遮挡结构看不到，无法 100% 精确还原；系统遇不到面会按可见面镜像推断并标低置信度，甚至直接拒答「仅凭这张图达不到要求的还原度」（拒答是设计内的正常预期）
- **材质歧义**：单张 RGB 照片无法唯一分离光照、反光率、粗糙度和几何形状；钢与铝、真皮与人造革、真金与金属漆在缺少多视角或受控光照时仍有歧义
- **角色偏风格化**：产出风格化 3D 重建，不是写实肖像；v1.5 暂未包含 hairProfile 编译器、IK、姿态扫描门禁和服装系统
- **仍是推理消耗型**：每轮门禁重跑、并排图审查、材质拟合都消耗 token，不是零成本一次性生成
- **路线图**：环境场景重建（v2.2）、Unity/Unreal 导出器与 Blender 桥接（v2.3）、自动绑骨与 Mixamo 兼容及面部骨骼（v2.4）、Web UI 与云端渲染（v2.5）、多视角程序化世界生成（v3.0）

## 插件体系（v2.0 起独立）

基础版内置 generic（通用物体）和 character（基础角色）两套配置；按需安装：

| 插件 | 说明 |
|------|------|
| cs2 | CS2 武器与手套皮肤重建 |
| character | 完整角色绑骨与动画，12 项骨骼门禁 |
| hello-cube | 流程契约测试用立方体插件 |
| img2glb | 通过托管 TRELLIS 空间把图片转 GLB 网格 |
| environment | 私有插件，需对应 GitHub 仓库访问权限和 Git 凭据 |

调用未安装插件的配置会直接报错并列出当前已装插件，不会悄悄降级凑合。

## 本库相关笔记

- [Blender 和 Three.js 怎么选：三条路线、三个坑，附本库 3D 笔记导航](blender-threejs-three-routes-guide.md)
- [Claude Opus 5.6 纯代码在浏览器里造出 3D 交互数字人 Nobody](2026-12-29-opus56-nobody-3d-human-browser.md)
- [平面图转 3D 互动课件](2026-12-27-image-to-3d-courseware-skill-animal-cell.md)

## 数据核实（2026-12-30）

- GitHub 仓库核实：`img2threejs/img2threejs` 存在，Apache-2.0，约 24,313 星，2026-07-15 建仓，描述与文章一致 ✓
- `img2threejs/img2threejs-showcase` 存在（263 星）✓
- `img2threejs/plugin-cs2`、`plugin-character`、`plugin-img2glb`、`img2`（插件脚手架）均存在 ✓
- 在线演示 https://img2threejs.io/ 可访问（未逐一验证 demo 内容）
