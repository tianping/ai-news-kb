# 英伟达 Nemotron 4 全面击败 Fable 5.2？X 爆料 + Nemotron 联盟围堵（超思 + web 核实）

- **来源**：超思，2027-01-01，[原文链接](https://mp.weixin.qq.com/s/XyUHuedQMISG1GG_kDLVVA)
- **原始来源**：X 平台 Omar Qadmiri 12-29 爆料（"BREAKING: Nvidia open weight model Nemotron 4 reported to have beat Claude Fable 5.2 on all internal benchmarks"）
- **主题**：英伟达开源模型 Nemotron 4 据称在内部测试全面击败 Claude Fable 5.2；结合 12-22 黄仁勋宣布英伟达转型前沿 AI 模型公司 + Nemotron 联盟（Mistral/Perplexity/Cursor/LangChain 等），被视为对 Anthropic 的开源反击；但权重未公布、独立基准未出，「击败」仍属未证实爆料
- **关键词**：Nemotron 4、开源 vs 闭源、Nemotron 联盟、黄仁勋、GTC 2026-12

## 爆料核心（12-29）

- **Omar Qadmiri**（X 账号 @QadmiriOmar）12-29 发推：Nemotron 4 在**所有内部基准**击败 Claude Fable 5.2
- 原文用词是「reported to have beat」（据报击败了），非英伟达官方确认
- 文章标题「Anthropic 和 OpenAI 完蛋了」为公众号叙事放大；Nemotron 4 权重、参数规模、独立基准分均未公布，**详细对比需等官方数据**

## Nemotron 4 系列（12-01 GTC 预告）

- 2026-12-01 GTC（华盛顿）预告下一代开源权重家族 **Nemotron 4**，分三档：
  - **Super**：面向长时间编程与企业知识工作 Agent，**预计 2027 年初上线**（首个版本）
  - **Ultra**：复杂推理与高阶规划，成本最高
  - **Lightning**：大批量高频常规任务，成本最低
- 英伟达声称 Super 在编程/数学/多语言基准吞吐量最高提升 5 倍、保持前沿级准确率
- 同期还预告安全套件 **Model Risk Bench**

## Nemotron 联盟（2026-03 成立）

成员包括 **Mistral AI、Perplexity、Cursor、LangChain、Black Forest Labs、Thinking Machines Lab、Cognition、Databricks** 等。

分工思路：
- 英伟达负责高成本**预训练**，构建基础核心模型
- Mistral/Perplexity/Cognition 等合作方利用领域专长做**微调/强化学习**，把特定能力推到极高水准
- 黄仁勋 12-22 访谈：Nemotron 4 会让英伟达「非常接近前沿」，但**不需要成为前沿通用模型**，主要定位是给合作伙伴做后训练底座

## 文章观点

「如果 Nemotron 4 击败或追上 Fable 5.2，那绝对是开源模型的重大时刻，特别对 Anthropic 的领先地位构成致命威胁」——英伟达不仅要在通用模型上硬刚 Anthropic/OpenAI，还要通过联盟在专用模型上围堵其他 AI 公司。

## 数据核实（2027-01-01）

- **Omar Qadmiri 爆料** ✅：X 原帖 12-29（@QadmiriOmar，"BREAKING: Nvidia open weight model Nemotron 4 reported to have beat Claude Fable 5.2 on all internal benchmarks"），12-30 上 X 热搜
- 「内部基准全面击败」为爆料口径，**英伟达未官方证实**；权重/参数/独立基准未公布
- GTC 12-01 预告 Nemotron 4 三档（Super 2027 年初、Ultra、Lightning）✅（qz.com/unusualwhales/eigent.ai 多方报道一致）
- 吞吐量最高提升 5 倍为英伟达声称，未独立核实
- **Nemotron 联盟 2026-03 成立及成员名单**（Mistral/Perplexity/Cursor/LangChain/Black Forest Labs/Thinking Machines Lab/Cognition/Databricks）：文章引述，未独立核实具体成立日期与完整名单
- 「黄仁勋离职风波」为文章叙事，未核实（本库 12-19 Anthropic 市值笔记中提及黄仁勋，但离职风波无来源，存疑）
