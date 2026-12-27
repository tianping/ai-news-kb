# Visualize：一句话生成可动手操作的 3D 原理课，12-26 发布 5.0（极客之家 + 仓库核对）

- **收藏日期**：2026-12-27
- **来源**：微信公众号「极客之家」，作者丛林，2026-12-22
- **原标题**：Codex + Visualize，一句话生成 3D 原理课，太硬核了！
- **URL**：https://mp.weixin.qq.com/s/8MKSLHBNJkOzhO8mAOH6_w
- **仓库**：https://github.com/Aaryan1524/Visualize （MIT，3,157 Star，2026-11-11 创建，5.0.0 于 2026-12-26 发布）
- **在线作品库**：https://aaryan1524.github.io/Visualize/ （不用安装，浏览器直接打开）
- **标签**：#AgentSkill #Threejs #3D #科普 #互动教学
- **相关**：[teardown：可拆解的 3D 机器](2026-12-26-teardown-3d-machine-simulator-skill.md) · [11 个科普动画 Skill 怎么选](2026-12-26-science-animation-skills-11-picks.md) · [Human Atlas](2026-09-14-human-atlas-3d-anatomy.md)

> 一句话：问「喷气发动机怎么工作」，得到一个断网可用的 HTML 课件：能转、能拖滑块改参数、有分步讲解和小测验，关键结论带出处。

## 能做什么

- **两种画法自动选**：有形状、会动的东西用 3D 剖面（A 引擎）；算法、协议用 2D 图解（C 引擎）
- **两种看法随时切**：互动模式自己拖参数；讲解模式一步步演示，可带语音。切换时进度、参数和视角都保留
- **小测验**：Now You Try 环节，例如猜缓存下一个淘汰谁
- **出处面板**：Evidence 里列来源、假设、数字从哪来、画面哪里做了简化

现成课程有涡扇发动机、猛禽火箭发动机、V6 发动机、EUV 光刻机、火箭回收塔、线粒体造 ATP、钢琴击弦、香水喷头等。5.0 新增心跳、声音、黑洞、电、拉链、注意力机制等。

## 它怎么防止讲错

1. 部分主题有独立维护的参考答案，用来检验模型计算，如黑洞的史瓦西半径
2. 用无界面 Chrome 打开页面截图检查
3. 两个 AI 评审各开新会话，一个查事实，一个查设计

⚠️ **这些都是自动检查，不是专家审核**。5.0 更新日志写明，新课程没有经过学科专家审阅。拿去教学前，关键数字要自己核对。

## 安装

```bash
npx skills add Aaryan1524/Visualize -g -y
```

原文用的是手动安装（Codex）：

```bash
git clone https://github.com/Aaryan1524/Visualize.git ~/.agents/skills/visualize
cd ~/.agents/skills/visualize && npm install
```

- 需要 **Node.js 24+**，页面检查需要 Chrome 或 Chromium
- 装完开新会话，直接问即可；想点名：Claude Code 用 `/visualize`，Codex 用 `$visualize`
- 语音可选，本地合成。说明里有两个数字：语音模型约 90 MB，完整语音组件约 450 MB

提示词示例：

```text
$visualize 给我讲讲锂电池充放电时里面发生了什么
```

## 和 teardown 怎么选

- **Visualize**：题材更广，算法、生物、物理现象都能讲；有讲解、测验和出处，更像一堂课
- **teardown**：专做机器，重在拆开看结构和实时读数，还能录 60 fps 视频

## 注意

- 生成一课通常要十几二十分钟，要跑测试和评审，也会多耗 token
- 主要按电脑屏幕设计，手机能打开但摆不开，5.0 仍注明手机布局未打磨
- 仓库说明里没找到中文语音的说法，中文配音能不能用要先试
- 同名 Skill 较多（OpenClaw 自带的也叫 visualize），没反应或效果不对时先确认调用的是哪一个
- 更新很快，原文讲的是 5.0 之前的版本

*我没有安装或生成课程，只确认了在线作品库和涡扇发动机页面可以访问。*
