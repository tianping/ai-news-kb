# Academic Humanizer：Nature 新闻报道过的论文 / 基金申请「去 AI 腔」Skill，11 类学术 AI 腔清单，不动数字和引用（自由的小乌龙 + Nature / 仓库核对）

- **收藏日期**：2026-12-20
- **来源**：微信公众号「自由的小乌龙」（作者：小乌龙），2026-11-17
- **原标题**：Nature亲自报道了一个去AI痕迹的Skill，学术圈看完直接沉默了。
- **URL**：https://mp.weixin.qq.com/s/PBHA1Ec6-vvMgVd2JGI7rw
- **项目**：[AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer)（MIT，基于 blader/humanizer；2026-06-20 建仓，收藏时约 7.8K star、531 fork，v0.3.2；作者关联 MorphMind）
- **Nature 报道**：Edward Chen，[‘Humanizer’ tool can erase signs of AI-written text — alarming scientists](https://www.nature.com/articles/d41586-026-02105-3)，*Nature* 655, 556–557，**2026-07-07**（付费墙）
- **分类**：06 AI 学术应用 / 写作
- **相关**：[编辑如何一眼看出 AI 写的论文：七个破绽 + academic-prose-refine](2026-10-30-academic-prose-refine-ai-writing-signs.md) · [研究生常用 Skill 清单](2026-11-28-grad-student-skills-list.md)（第 1 条就是它）

> 一句话：一个给 Claude Code、Codex、MorphMind 用的 Skill，专门改 AI 起草的论文和 NSF/NIH 基金申请：删掉「In recent years…」「paves the way」「delve」这类套话和过度宣称，让措辞贴近作者自己的风格，**数字、引用和结论一个不改**。Nature 7 月做了新闻报道，学界评价两极：有人认为它对非英语母语研究者很实用，也有人担心它成了「隐藏 AI 使用、绕过检测」的工具。

## 它做什么（据 SKILL.md）

- **流程**：先读一遍 → 重写 → 输出改后的文本和一份简短的修改报告（按类型列出删了哪些套路、哪些结论被弱化或补上了证据）。
- **第 1 层**：通用 AI 腔清单，比如「it is worth noting that」「in order to」、层层叠加的超长句、破折号滥用、三连排比等。
- **第 2 层：11 类学术 AI 腔**（原文说的「11 条」）：①过度宣称的动词（prove → show empirically）②夸大意义 ③空洞的强调词 ④堆砌「新颖性」⑤套路开场白 ⑥连接词滥用 ⑦贡献列表的陈词滥调 ⑧堆砌引用 ⑨用模糊来含糊其辞 ⑩模板化强调 ⑪层层叠加的超长句。
- **第 3 层：这些要保留**，防止改过头，比如必要的术语和谨慎的限定语。
- **第 4 层：结论和证据对应**：动词强度不能超过数据能支撑的程度，模糊的量级要改成有出处的范围。
- **第 5 层**：匹配作者自己的风格和目标期刊。
- **第 6 层：基金申请模式**：NSF 的 Project Summary 和 NIH R01 的 Specific Aims 页结构；**「前 3 页优先」**，评审到第 3 页还没被说服，第 10 页也救不回来，所以最用力改前几页。
- **校准方法**：作者团队让 AI 拿自己的草稿和团队已录用的论文、已获资助的申请书对比，再人工逐条过一遍差异。README 里有 NIH Specific Aims 和 NSF CAREER 摘要的改写前后对照。

## 争议（Nature 和东亚科学的报道）

- **支持方**：密歇根大学科技政策学者 Misha Teplitskiy 认为，非英语母语研究者用这类 AI 工具是「合理的」。
- **担忧方**：它实际上提供了一种隐藏 AI 使用、绕过「AI 检测网」的方法。有学者说，伦理问题不在于编辑辅助工具本身，而在于**故意隐瞒 AI 使用**及其意图。
- **后续变化**：报道之后，仓库把功能描述从「去除常见 AI 痕迹」改成了「提升清晰度和风格」，并加了伦理声明：这是编辑辅助工具，不生成结论、不编数据、不改引用，**不是为了规避 AI 检测**，使用它也不免除按投稿要求披露 AI 辅助的义务。AI 检测平台 **Pangram** 则宣布会升级系统，专门识别 Humanizer 改过的文本。
- Nature 还在 2026-07-29 发了评论文章《Use AI, but don't mask it》（用 AI 可以，但别掩盖）。

## 核对与提醒（2026-12-20）

- ✅ Nature 确实发过新闻报道，标题、「alarming scientists」都和原文一致。东亚科学（DongA Science）7-09 的报道直接引用了 `AIScientists-Dev/academic-humanizer` 的 SKILL.md，可以确认 Nature 报道的就是这个仓库。11 类学术 AI 腔、「前三页优先」、不改数字和引用、支持 Codex 等，都和 SKILL.md 一致。
- ⚠️ **不是新闻**：Nature 的报道在 2026-07-07，原文 11-17 发出时已经过去 4 个多月，标题的「学术圈看完直接沉默了」是营销话术。
- ℹ️ star 数：原文写 5.3K（11 月），收藏时约 7.8K。GitHub 上同名或类似的项目很多（中文学术版、医学版、印尼语版等），认准 `AIScientists-Dev`。
- ⚠️ **原文结尾说「装上它至少是最后一道保险」，方向有问题**：作者自己声明它不是用来躲检测的，Pangram 也在专门针对它升级。真正的「保险」是按期刊或基金机构的要求**如实披露 AI 使用**。把它当作提升表达清晰度的编辑工具来用，比较稳妥。
