# Pocket City & Pocket Nature：把地图上任意地点变成可交互的手绘等距微缩沙盘（梧桐GIS）

- **收藏日期**：2026-12-02
- **来源**：微信公众号「梧桐GIS」，作者 泽南照北，2026-12-01
- **原标题**：一个开源 Skill，把地图上任何地方变成"3D微缩世界"！
- **URL**：https://mp.weixin.qq.com/s/m3uvHd31avl5MTp3KJF2Ew
- **官网**：https://april-zhu.com/pocketcity （城市） / https://april-zhu.com/pocketnature （自然）
- **作者**：April Zhu
- **标签**：#AgentSkill #ClaudeCode #Codex #GIS #OpenStreetMap #等距插画 #可视化

## 一句话
一个 Agent Skill：说出地点和范围，Agent 自动抓 OpenStreetMap（自然景观再加高程数据）、查资料，生成一个**单文件 HTML** 的手绘等距（isometric）微缩场景，可旋转缩放、切换季节和节庆，行人、车辆、船只会动。

## ⚠️ 不是「开源」
原文标题说「开源 Skill」，但包里的 LICENSE 是 **PolyForm Noncommercial 1.0.0**：
- 个人项目、学习、科研、教学、公益和公共机构可以免费用、改；
- **不能商用**，包括用它做的页面和图片：不能卖、不能接付费外包、不能用于企业产品或营销；商用要买作者的 All Access 或单独联系。
- 没有官方 GitHub 仓库（GitHub 上同名的 Sol4rOnGit/PocketCity 等都无关），只从官网下载 tar 包。
- 绘图套件基于 Colorfigures，后者又基于 Tolga Cohce 的 iso-figure；地图数据 © OpenStreetMap contributors。

## 能做什么
**城市（Pocket City）**：一块正方形街区，真实的建筑、街道、树木、店面，加上交通和行人。
- 官网阿姆斯特丹示例：170 m × 170 m，98 栋建筑、43 棵登记树木、3 座桥、2 条运河。
- 季节切换（路人衣着随季节变）、降雪、视角调整、点选地物。
- 特殊场景：冬季运河结冰、小人滑冰；国王节船只巡游、街道挂满彩旗。
- 选地块时会避免把著名建筑切掉一半，并会查当地的气候、节日。

**自然（Pocket Nature）**：峡谷、瀑布、喀斯特河流、梯田、岩石海岸等，基于真实高程数据画岩石、水体、瀑布、植被、天气和游客。包内示例有桂林、芙蓉镇、萨帕梯田、莱茵瀑布、马蹄湾、渡良濑等。

## 数据来源（阿姆斯特丹示例）
| 地理要素 | 数据来源 |
|---|---|
| 建筑轮廓 | BAG（荷兰建筑登记） |
| 屋顶结构 | 3DBAG LoD2.2 |
| 地形高程 | AHN 激光测量 |
| 道路与桥梁 | BGT、OpenStreetMap |
| 树木位置 | 城市树木登记库 |
| 屋顶颜色 | 航空影像 |
| 季节变化 | 当地气候资料 |

行人、车辆、水面倒影、光照、建筑装饰是程序化的艺术表达，不是真实数据。荷兰这些高精度数据是示例专用；一般地点（包括国内）只用 OSM，作者实测武汉巴公房子、东湖之眼就是抓 OSM 建模的。有更好的 2D/3D 数据或实拍照片可以作为辅助资料，结果更贴近实际。

## 安装与使用
依赖：Python 3.9+ 和 `shapely`（自然景观另需 `numpy scipy pillow`），Node 18+（推荐 22+），检查渲染要 Chrome/Chromium，还要能联网访问 OSM、高程瓦片和网页检索。

```bash
# Claude Code
curl -fsSL https://april-zhu.com/pocketcity/skill/pocket-city.tar.gz | tar -xz -C ~/.claude/skills
# Codex
curl -fsSL https://april-zhu.com/pocketcity/skill/pocket-city.tar.gz | tar -xz -C ~/.codex/skills
```
Claude.ai 可在 Settings → Capabilities → Skills 上传 `pocket-city.skill`；其他读 SKILL.md 的 Agent 解压进 skills 目录即可。

提示词至少写清**城市、地点、范围**，例如：
- `make a pocket city of Rossio in Lisbon` / `make a pocket nature of Havasu Falls`
- 「Pocket City Skill，生成 xxx 的微缩三维交互地图，范围为 200×200m」

产出是一个文件夹（工作目录如 `pocket-city-<地点>/`），里面的 html 直接用浏览器打开查看，再按需微调。

## 包结构（2026-12-02 下载核对，共 76 个文件）
- `SKILL.md`、`README.md`、`LICENSE`
- `assets/kit/`：城市引擎（city.js、painter.js、projection.js、streetFigures.js、foliage.js…）
- `assets/nature/`：地形引擎 nature.js，及梯田、茶园、铁路、雪场等专项模块
- `scripts/`：fetch_osm.py、plot.py、prep.py、build.py、render.mjs 等；`scripts/nature/` 处理 GeoTIFF 高程、地形、聚落
- `references/`：city-json、landmarks、research、seasons-occasions、nature 等说明
- `assets/examples/`：祇园、波托菲诺及多个自然景观示例

## 备注
- 「3D」其实是等距 2.5D 手绘风格，不是可导出的三维模型。
- 安装方式是 `curl | tar` 直接从个人网站下载，装前可以先下载下来看一眼内容。
