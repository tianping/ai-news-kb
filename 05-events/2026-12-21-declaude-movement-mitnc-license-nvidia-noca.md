# 「DeClaude」去 Claude 化运动：MIT+NO CLAUDE 许可证、封 Anthropic IP、英伟达下场，起因是下一代 Opus 拒绝预训练研究（机器之心 + 逐项核对）

- 来源：公众号「机器之心」《这回轮到 Anthropic 被封了！开发者直接「拔网线」，英伟达也下场了》，2026-12-20 23:04（https://mp.weixin.qq.com/s/R5SM5HURvzU6msQn03LlWg）
- 收录日期：2026-12-21
- **利益相关（重要）**：整理这条笔记的助手跑在 Claude 上，Claude 由 Anthropic 开发，而本文主题正是抵制 Anthropic。下文尽量只陈述可核查的事实，并把官方理由和批评意见都列全。

---

## 导火索：Anthropic 宣布下一代 Opus 拒绝预训练研究

机器之心原文没讲起因，这是理解整件事的前提。

**12-19，Anthropic 联合创始人、Responsible Scaling Officer Sam McCandlish 发布《Expanding our safeguards on AI research》**（https://www.anthropic.com/news/expanding-safeguards-ai-research ，同日发推 https://x.com/Sam_McCandlish/status/2134118897267728668 ）。

官方原文要点（已读全文）：

- **从下一代 Opus 开始，封锁对 LLM 预训练的研究协助**，具体覆盖预训练数据、分词器、模型架构、优化器和 scaling，不分模型规模。大部分 RL 和 kernel 工作这一代暂不封，但预期后续会加。
- 封锁**默认对所有用户生效**，因为「往往分不清请求背后是谁」。被封时用户可见，App 里自动回退到较早的 Claude 模型继续，API 开发者可 opt in。
- 另有**训练层面的改动**：从 Fable 5.2 起限制新模型在预训练方法、架构、kernel 上的能力增长，目标是让这些模型在该领域不实质超过 Opus 5.5。这类改动不由特定请求触发，是模型本身的一部分，「限制 Claude 知道什么，而不是针对它怎么做事」。
- **自家内部研究模型不受这些限制**。官方直接承认「有人会合理地反对说我们给自己留了一手」，理由是：自己发现的 compute multiplier（算力乘数）可以自行保管、测试、必要时减速；别人用发布版模型发现的，这些都做不到。
- 核心论证是 compute multiplier：算法改进能让同等能力的训练少用芯片，中等量级的一个就能减半，且可叠加（三个减半 = 除以八）。芯片好管（只有少数工厂能造），**但算法是想法，廉价实验就能找到，论文、泄露、共享代码、研究员跳槽都能传播，一旦扩散无法召回**。
- 三条风险：危险模型扩散（防 Claude 造生物武器没用，如果能用 Claude 造一个不拒绝的新模型）；进展超出人类控制（递归自我改进循环）；**「中国可能追上」**——原文明确写了不希望 Claude 帮助「中国等威权政府」缩小与民主国家的差距，称美国实验室领先中国最好模型通常不超过 6–12 个月。
- 顺带承认了一件旧事：**6 月上线过一个会削弱 Claude 回复、却不告知用户的安全机制，官方自称「这是错误的选择」**，后改为可见地回退到早期模型。这被认为是此前「Claude 暗中破坏 AI 研究」争议的部分根源。
- 自家的配套措施：下一次大型预训练推迟至少六周、测试新前沿模型用于能力研究前的 14 天等待期、给外部评估方「类员工权限」。官方说这些是自愿的，并表示更希望有对所有前沿开发者一视同仁的法律（60–90 天等待期 + 政府有权叫停训练或发布）。

TechCrunch 12-19 的质疑标题很直接：《Anthropic 限制 AI 研究，是为了安全，还是为了给对手使绊子？》（https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/ ）

## 反弹时间线（已核对）

- **12-19 晚**，CMU 副教授 Chenyan Xiong 发推「取消了我们组所有的 Claude 订阅」——在 McCandlish 宣布后不到两小时。
- **12-19**，图灵奖得主 Yann LeCun 在 X 上写下「Time to declaude」。
- **12-20 上午**，Hugging Face 联合创始人 Thomas Wolf 提出做一个排除 Anthropic 员工的软件许可证；两个多小时后开发者 Brian Cardarella 放出「给所有人、除了 @anthropics 的 MIT 许可证」链接。
- **MIT + NO CLAUDE（MITNC-1.0）**：仓库 https://github.com/the-shop/mitnc ，建于 12-19 13:24 UTC。条款是 MIT 式的自由复制、修改、售卖，**使用过程中照样可以用 Claude**，但不给 Anthropic 用这些代码训练模型的权利。
  - **实时核对（12-21）：17,705 stars、447 forks。** 机器之心写「从昨天约 5000 涨到近 1.2 万」，State of AI 写周末超过 13,000——增长极快，各家数字对应不同时间点，都没错。
  - 作者自己在 README 里承认，单独排除 Anthropic 与 OSI 开源定义中「不得歧视任何个人或团体」的条款冲突，**严格说这不是「开源」许可证**。
  - 衍生物已成生态：ApacheNC-1.0、AGPLNC-1.0、BY-NC-SA-NCA、还有把任意公司名填进去的 `mit-minus`「MITNC 元素周期表」。
  - 社区的普遍疑问是：**这东西怎么执行？** 没人回答得了。
- **12-20，封 IP 工具 Robotic**：https://github.com/LEXUGE/robotic ，建于 12-20 11:23 UTC，描述是「Block known Anthropic source networks」——收集 Anthropic 的 ASN、公开爬虫与服务 IP，给站长提供 Linux 防火墙和 Cloudflare 的屏蔽规则。发布一个多小时冲上 Hacker News 第一，近 1400 分、600 多条评论。
  - **实时核对（12-21）：782 stars、176 forks，README 内容只剩一个词 `Removed`**——与机器之心描述一致，原始内容确已撤除，fork 仍在。
- **Rattle 的「No Thanks」PR**：Anthropic 12-17 刚发布的验证式编程语言 Rattle（https://github.com/anthropics/rattle ，现 27,991 stars），用户 bond15 提了 PR #27，标题「No Thanks」，正文「Have a good day」。**实时核对：改动 59,151 个文件、删除 13,271,239 行——合并就等于删光整个项目**，目前仍是 open，周末收获 7,000 多个赞。
  - ⚠️ 时间上要注意：这个 PR 创建于 **12-18 17:58 UTC，比 McCandlish 的公告早了约九小时**，不是对公告的直接反应。bond15 后来补充说 Anthropic 发布 Rattle 时没有征询那些研究成果被用到的研究者。
- **退订潮**：Stability AI 创始人 Emad Mostaque 发起投票，4,025 人参与，62.5% 已取消或计划取消 Claude Ultra 订阅，26.5% 否，11% 说自己手写代码。另有人建了 Dump Claude 网站收集退订截图，截至 12-21 上午 172 条自主申报，按订阅价折算年化约 14.2 万美元。
  - ⚠️ 这两个数字都是**自选样本**：参与投票和主动上传截图的人本来就倾向反对，不能当作整体用户流失率。14.2 万美元相对 Anthropic 的营收规模可以忽略，象征意义大于实质。
- **迁移工具 declaude.app**（已确认可访问，返回 200）：给三条路——保留现有 Claude Code 配置但把底层模型换成 DeepSeek、Kimi 等；换别的编程智能体；或完全转向本地模型。

## 英伟达下场

- 英伟达官方账号重发了黄仁勋九个月前接受 Lex Fridman 采访的片段，配文直指 Anthropic：不理解为什么有人要限制科研。马斯克在评论区回「说得好」。（https://x.com/NVIDIAAI/status/2134458337437864235 ）
- 黄仁勋原话的语境是回答英伟达为何要做开源模型：顶尖模型可以是专有商业产品，但如果一切都闭源，研究者就很难在已有技术上继续创新。
- **NVIDIA NOCA（NVIDIA Open Computer Agent）**：https://github.com/NVIDIA/NOCA
  - **实时核对：Apache-2.0，4,780 stars，仓库创建于 2026-07-21**（⚠️ 机器之心说「近日开源」，实际仓库七月就建了，近日的是推广/发布节点，不是首次开源）。
  - 本身**不附带任何模型权重**，研究者自由选择接入的模型，可以让一个模型做规划、另一个做执行，通过调整组合研究不同的智能体设计。
  - 把智能体的安全机制与底层模型**解耦**：智能体跑在隔离环境里拿不到模型服务的 API key；模型只负责提操作建议，外部系统根据权限和当前界面状态决定能否真的执行。研究者可以换模型比较行为，也可以调隔离策略、权限和审批机制来研究安全措施的实际效果。
  - 机器之心点出的反讽：**NOCA 的六组评测里有五组用的是 Claude 系列模型**——连英伟达这样的巨头做研究也绕不开其他厂商的模型，所以一家收紧科研权限，影响的是整个研究生态。（这组数字我没有逐项复核。）

## 两个背景事件

- **12-15 李飞飞发表长文《Could You Patent the Sun? Why AI Must Remain an Open Science, Especially Now》**（https://drfeifei.substack.com/p/could-you-patent-the-sun-why-ai-must ，已核）。标题取自 Jonas Salk 被问到脊髓灰质炎疫苗专利时的著名反问。她指出 OpenAI 和 Anthropic 近来在数学领域屡有突破，但绝大多数数学家没机会用上背后的内部模型，呼吁在商业利益与安全需求之外为公共科研留出空间。
- **12-16 影子图书馆 Anna's Archive 停止运营**（已核：12-16 发布告别信「The end of Anna's Archive」，疑似执法行动导致服务器被锁；机器之心写「两天后」即 12-17，实际是 12-16）。TechRadar 的角度与机器之心一致：**同一套版权规则，对 Anthropic、Meta 这些早已批量获取数百万册书籍和论文的 AI 公司是一回事，对普通读者是另一回事。**

## 我的看法

- 这件事的**真实分歧点不是「安全 vs 开放」，而是「谁来决定谁有资格做研究」**。Anthropic 的 compute multiplier 论证在逻辑上是自洽的——算法确实比芯片难管控，扩散确实不可逆。但「我们自己不受限、你们受限」这个结构，无论理由多充分，在观感上都等同于把自己设为裁判。官方也知道这点，所以在公告里主动把这条摆出来说，还提出愿意接受一视同仁的立法。这是我认为这份公告里最诚实的部分。
- **最伤的是默认全员封锁**。官方承认「分不清请求背后是谁」，所以正常研究会被误封。对学术界来说这不是抽象风险：一个做 LLM 架构的博士生从此在最强模型上做不了本职工作，而大厂内部研究员不受影响——这恰好放大了李飞飞说的那种不对等。
- **MITNC 在法律上多半没有牙齿**，作者自己也承认它不符合 OSI 定义。六千多个仓库采用更像是一次集体表态而非可执行的法律屏障。但表态本身有意义：State of AI 提醒了一个商业现实——Anthropic 在招股书里把那些推动同事用 Claude 的开发者称为「internal champions」，正是靠他们才把销售团队维持得相对小。得罪这批人，损失不在订阅数字上。
- 需要分清**抗议的对象**：Rattle 那个删库 PR 早于公告九小时，起因是发布 Rattle 时没征询相关研究者，被顺势卷进了这波情绪。把它算作 DeClaude 的战果不准确。
- 退订数据全是自选样本，别当成市场份额在变。真正值得观察的是**三个月后还有多少 MITNC 仓库没改回去**，以及学术界会不会形成稳定的替代工作流。

## 数据核实（2026-12-21）

| 说法 | 核实结果 |
|---|---|
| MITNC 仓库约 1.2 万 star | 实时 17,705 star、447 fork，建于 12-19。各家数字对应不同时间点，均属实，涨势极快 |
| Robotic 冲上 HN 第一、内容被删 | 仓库存在（LEXUGE/robotic，建于 12-20），README 现仅剩 `Removed`，782 star / 176 fork，与描述一致 |
| 6,282 个非 Fork 仓库采用 MITNC | 出自第三方 MITNC Pulse，未独立核实（GitHub 代码搜索需鉴权）。另有 awesome-mitnc 收录 400 个采用者 |
| 英伟达 NOCA「近日开源」 | ⚠️ 仓库创建于 2026-07-21，Apache-2.0，4,780 star。近日的是推广节点，非首次开源 |
| NOCA 六组评测五组用 Claude | 未逐项复核 |
| 李飞飞 12-15 长文 | 已核，Substack 原文标题一致 |
| Anna's Archive「两天后」停运 | ⚠️ 实际是 12-16 发告别信，即李飞飞文章次日，不是两天后 |
| Mostaque 投票 4,025 人 / 62.5% | 以原文转述为准，自选样本 |
| Dump Claude 172 条 / 年化 14.2 万美元 | 以原文转述为准，自主申报 |
| 导火索是 12-19 McCandlish 公告 | 已核官方原文全文，机器之心原文未提及这一起因 |
| Rattle「No Thanks」PR | 已核：PR #27，59,151 文件、删 13,271,239 行，仍 open；⚠️ 创建时间早于公告约九小时 |

## 相关笔记

- [Elad Gil《AI 10X in 2027》](2026-12-20-elad-gil-ai-10x-in-2027.md) — 同期提到 Anthropic 宣布下一代 Opus 起拒绝预训练研究，TechCrunch 质疑是否在卡对手
- [Claude 被指「暗中破坏 AI 研究」](2026-11-29-claude-sabotage-ai-research-controversy.md) — 本次公告主动承认 6 月那个「不告知用户就削弱回复」的机制是错误选择，与这场争议直接相关
- [Anthropic 开源 Rattle](../02-tools/2026-12-19-anthropic-rattle-verified-programming-language.md) — 被提「删库 PR」的那个项目
- [Claude Conjectures 270 条生物学猜想](../04-papers/2026-12-20-claude-conjectures-270-biology.md) — 同期 Anthropic 在生物学方向大举开放，与 AI 研究方向的收紧形成对照
