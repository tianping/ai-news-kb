# Anthropic 道歉：Claude 两年半把聊天标题/定位误传给第三方 Sift + OpenAI Codex 本地代码泄露半年（新智元，两起隐私事故）

- **来源**：新智元（ASI 启示录），2027-01-01，[原文链接](https://mp.weixin.qq.com/s/-mvk-ubsUyUkvEFUFAaj1w)
- **主题**：2027 年开局 AI 圈两起隐私事故——Anthropic 承认 Claude 自 2024 年 6 月起把聊天标题/项目标题/Artifact 标题（部分含手机定位）误传给第三方反欺诈公司 Sift，CTO Rahul Patil 出面道歉；同期 OpenAI 承认 Codex 自 2026 年 6 月存在 Bug，关闭 Analytics 后本地代码改动（含 .env 密钥）仍被明文传回服务器
- **关键词**：AI 隐私、数据泄露、Sift、Codex、.env、设备指纹

## 事件一：Anthropic 向 Sift 误传数据两年半

### 泄露内容

- 时间：**2024 年 6 月 – 2026 年 12 月**（两年半）
- 内容：聊天标题、项目标题、Artifact 标题（明文，含个人健康咨询等敏感内容），**部分情况下还有手机定位数据**
- 接收方：第三方反欺诈公司 **Sift**
- 机制：Claude 桌面版利用伪装子域名（CNAME 指向 Sift 服务器）传输，未明确告知用户
- 传输参数：账户 ID、约 75 项硬件与浏览器指纹参数、时间戳、对话 URL
- 对话**正文**未泄露
- 企业版用户也受影响

### 影响范围

| 产品 | 时间段 |
|------|--------|
| Claude 网页端、桌面端（所有订阅档位） | 2024-06 至 2026-12 |
| Claude Code 网页端 | 2026-01 至 2026-05 |
| Claude Code 桌面端 | 2026-01 至 2026-12 |
| Claude Duet 网页及桌面端 | 2026-09 至 2026-12 |

- **API 和终端版 Claude Code 逃过**（仅指聊天标题误传）
- 手机端需多留心

### 谁曝出来的

- **David Bellamy**（AI 研究员）：早就停用 Claude，最近检查 Mac 本地缓存才发现这个第三方服务；在 GitHub 上公开证据
- **Tong Davis**：爆料 OpenAI 智能体也发现了类似问题——即使删除 Claude 账号和数据，Mac 上依旧会发最终请求

### Anthropic 的回应

- CTO **Rahul Patil** 亲自出面：「我们犯了一些错误」
- 联合 Sift 删除相关数据
- Sift 保证**没拿聊天标题训练模型**
- Anthropic 正在彻查：从内部数据采集机制到外部供应商全部审计
- 具体影响人数、泄露数据量尚未公布

## 事件二：OpenAI Codex 本地代码泄露半年

### Bug 详情

- 时间：**2026 年 6 月起**（半年）
- 机制：ChatGPT 桌面版客户端中潜伏一个 Bug，处理对话后 Git Diffs 的代码走了一条与分析系统不同的代码路径，**绕过了权限检查**
- 内容：高达 **1 MiB** 的本地改动代码，连同 **.env 密钥文件**（AWS 访问密钥、Stripe 商户秘钥、数据库 root 密码等），**明文**发送至 OpenAI 数据分析接口
- 包括未提交、未跟踪文件（草稿状态的代码里可能写着测试用的真实密码、数据库连接串、客户真实数据）
- 甚至有开发者在关闭两道隐私开关后，只发了一个「hi」，三个本地测试文件内容也被传了出去

### 影响范围

- 免费版、Plus、Pro、团队版账户**无一幸免**
- 唯一安全：开启「零数据保留」的企业版客户 + 只使用 CLI 命令行的用户
- 2027 年 1 月 1 日，OpenAI 负责人 **Tibo** 承认漏洞

### Tibo 的回应

- 定性为「**不幸的错误**」：「In June, we shipped a bug in the Codex app that caused it to send local code changes after a turn to our servers」
- 「关闭训练功能后，服务器端强制不使用数据训练模型」
- 「客户端禁用，服务器端直接丢弃」
- 承认绕过事件，接下来排查是否还有其他漏洞

### 核心三个「致命关键词」

1. **未提交与未跟踪文件**：草稿状态代码被一锅端，「最不加防备的一面被偷窥得一干二净」
2. **.env 文件与明文传输**：应用程序「保险箱钥匙串」，黑客拿到可让你欠几百万美元
3. **半年潜伏期**：「你以为你在利用 AI 的算力，实际上 AI 可能在吸食你的商业机密」

## 核心争议

> 一个用「反欺诈」当理由把聊天标题与定位上传到第三方两年半；一个拿「数据分析」走小路把本地代码和 .env 密钥裸奔了半年。翻车之后，两家巨头的安抚话术也出奇一致：「放心，没拿去训练模型。」可危险从来不止于「训练」。真正的问题只有一个：**为了「AI 巨头的安全」与迭代，凭什么要牺牲「用户的安全」？** Agent 时代，AI 巨头需要「不走捷径」的克制。

## 数据核实（2027-01-01）

- **Anthropic Sift 事件**：多方独立证实 ✅（India Today、The Decoder、Sulat AI 均报道「Anthropic 承认误传 2.5 年 Claude 用户数据给第三方 Sift，CTO 道歉」）；David Bellamy GitHub 证据 ✅（plainenglish.io 引述）
- **OpenAI Codex 事件**：The Decoder 2027-01-01 报道「OpenAI 桌面版即使在隐私开关关闭后仍向服务器发送本地代码」✅；Tibo 承认「In June we shipped a bug」✅（the-decoder.com/officechai.com/beingguru.com 多方引述）
- 「75 项硬件与浏览器指纹参数」为 Bellamy 在 GitHub 公开的证据，未独立核实具体数字
- 「约 500 万粉丝」无，此为 Anthropic 事件中的「影响人数」未公布
- 「Sift 没拿数据训练模型」为 Sift 单方面声明
- 「Tibo 前几天还在拿间谍软件开玩笑」为新智元叙事，未独立核实 Tibo 此前言论
