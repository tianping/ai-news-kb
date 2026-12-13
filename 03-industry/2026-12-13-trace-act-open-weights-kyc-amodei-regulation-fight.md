# 开源模型下载要实名？TRACE Act 草案、Amodei 自述推动立法、MiniMax 甩磁力链（华尔街见闻 + 核对）

> 来源：微信公众号「华尔街见闻」（作者 许超），2026-12-13
> 原文：https://mp.weixin.qq.com/s/oN05yLdGWbHqhkLOYm-Kmw
> 原标题：扳倒黄仁勋只是开始？未来3个月生死决战，目标"绞杀"开源！微软已点火，Anthropic下场
> 收录时间：2026-12-13
> 分类：03 行业动态 / AI 监管
> 核对来源：[Gottheimer 办公室新闻稿 12-09](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)（含[法案文本](https://d12t4t5x3vyizu.cloudfront.net/gottheimer.house.gov/uploads/2026/12/TRACE_Act_xml.pdf)）、Yahoo/BigGo 12-10、MLQ/CEO Economy 12-07（Amodei 长文）、[NVIDIA 博客 09-03](https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face/)
> 相关：[AI 找出密码学弱点这一周：DeepSeek 三级开源门槛、MiniMax M4 暂缓开源](../05-events/2026-12-09-ai-crypto-weakness-week-deepseek-minimax-open-weights.md)、[黄仁勋参议院银行委员会听证](2026-12-07-jensen-huang-senate-banking-hearing-full-transcript.md)

## 一、TRACE Act（已核）

- **12-09（周三）** 众议员 Josh Gottheimer（民主党，新泽西）和 John Moolenaar（共和党，众院中国问题特别委员会主席）提出，**两党联合**。注意：是**已正式提出的法案**，原文说「草案」不准确；离通过还很远。
- 新闻稿口径：要求 Hugging Face、GitHub 等开源平台**登记上传或下载**「中国等外国对手开发的强能力 AI 模型、AI 智能体和黑客工具」的人。理由是中国国家背景黑客用开源工具（举例 ARTEX）自动化攻击美国目标，事后查不到是谁下的。
- 原文和外媒（Yahoo）描述的覆盖范围还包括：**规模或能力超过商务部门槛的前沿模型**；下载者需留姓名、国家、机构、验证过的邮箱和手机、支付信息，并记录下载时间、IP、模型；上传者个人要证件，企业要注册文件和实际受益人；平台每次违规最高罚 **5 万美元**，个人故意提供虚假信息每次最高 **1 万美元**；**微调、蒸馏、合并、量化**的衍生模型也算在内。*（这部分细节我没逐条对法案原文，以法案 PDF 为准）*
- 原文称前一天微软总裁 Brad Smith 倡议对**云服务商**实行金融级 KYC（未核）。

## 二、Amodei 的长文（已核要点）

- **12-07** 回应 LawAI 的 Charlie Bullock「只说不做」的批评，文中承认：
  - 2024 年 SB 1047 争议时亲手写过替代架构、给立法机构写修正案信、给州长打电话；
  - Anthropic 出资对抗反监管联盟「Leading the Future」；SB 53 之后在佛罗里达、田纳西、犹他、路易斯安那、马萨诸塞推动「更强的法案」，自称在伊利诺伊州立法中起了关键作用；
  - 10 月泄露的联邦法案草案是应部分国会办公室要求，把公司「先进 AI 框架」转成立法语言；**联邦优先权条款写得过宽**，他**本人没读过**那份文本，称「最终都是我的错」。
- 重申五项主张：内部风险评估、强制测试与审计、有类雇员访问权限的嵌入式评估员、放缓递归自我改进的等待期、以安全为前提的节奏控制；**除非有包括中国在内的全球可核查暂停，美国不应单方面暂停**；否认「监管套利」。
- 反对声音：投资人 David Sacks（All-In 播客）说「未来三个月就是决战」，担心 Anthropic 想把监管扩到初创公司和开源；众议员 Thomas Massie 转发「监管套利六步」并标注「AI 大约在第三步」。网友把这和「扳倒黄仁勋」「政变」联系起来——**纯属网友猜测**，原文标题拿来当噱头。
- ⚠️ 文中没有证据显示 Anthropic 参与了 TRACE Act；这是两件事被放在一起。

## 三、英伟达与开源社区的反应

- **英伟达 9-03 宣布以 129.3 亿美元收购 Hugging Face**（已核，NVIDIA 博客 / TechCrunch），交易待监管审批。原文称英伟达 12-09 季报把政府对开源 AI 的监管列为重大风险（未核）。
- 原文称 Politico 曾披露 9 月底英伟达、微软召集 Meta、亚马逊、Palantir 游说代表商量开放权重新规（未核）。
- Hugging Face CEO Clément Delangue 呼吁为开源发声；开发者讨论转向魔搭（ModelScope），调侃替代品叫「Pirate Face」。
- **MiniMax 开源负责人 Ryan Lee**：「如果 Hugging Face 引入 KYC，它肯定会死」；长文《下载的自由》称真正的攻击者拦不住，实名制打击的是学生、研究者和小团队；12-11 贴出 11 条开源模型磁力链接，配文「Save it.」（原文说法，未核）。

## 四、传闻（未证实）

- 开发者 Franz Bruckhoff 称「美国政府与前沿实验室密谋扼杀开放权重」：先 KYC 抬门槛、再天价罚款、先打 Hugging Face/GitHub；动机被归为闭源实验室要垄断收入以便 **2027 年再融资巨额债务**、开放权重削弱政府安全优势、开放权重逼近递归自我改进临界点。并列了「趁还合法时」囤模型的 10 条清单。**单一来源**，这人也是 11 月 RSA-2048 传闻的转述者之一（见相关笔记）。

## 我的笔记

- 能确认的：**TRACE Act 已两党提出**，官方口径聚焦「外国对手开发的模型和黑客工具」；Amodei 公开承认深度参与州级立法、泄露草案的优先权条款过宽。其余（磁力链、Politico 游说会、英伟达季报措辞、Bruckhoff 路线图）未核或是传闻。
- 原文标题「扳倒黄仁勋」「绞杀开源」是情绪化包装；文章把 Anthropic 的州级立法、微软的云 KYC、TRACE Act、传闻串成一条「围剿」叙事，**因果关系没有证据**。
- 对我自己的影响：如果法案范围真覆盖到中国开源模型（Qwen、DeepSeek、MiniMax 等）和它们的量化版，在美国从 Hugging Face 下载就要实名登记。科研常用的模型如果来自这些机构，提前在本地留一份副本和许可证文件是合理的预防，但不必跟着恐慌「囤」。
- **利益相关**：整理助手跑在 Claude 上，文中涉及 Anthropic 和 Amodei。
