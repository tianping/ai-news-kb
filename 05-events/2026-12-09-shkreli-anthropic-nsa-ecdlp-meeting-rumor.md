# 传闻：Anthropic 办公室开密会、NSA 远程连线，讨论比「立方根」还快的椭圆曲线破解算法？（新智元 + 核对）

> 来源：微信公众号「新智元」（ASI启示录），2026-12-09
> 原文：https://mp.weixin.qq.com/s/Qgff5LLiKIqrtlrWMd-C5Q
> 原标题：Anthropic秘密会议曝光：椭圆曲线加密或已被破解？NSA紧急介入
> 收录时间：2026-12-09
> 分类：05 事件与评论（**单一来源传闻**）
> 核对来源：[Shkreli 12-08 推文](https://x.com/MartinShkreli/status/2130387407841497134)、[AlexTech 12-09 汇总](https://www.alextech.ai/en/news/nsa-and-anthropic-reportedly-reviewed-a-secret-ecdlp-attack-algorithm)、[TokenPost 12-06](https://www.tokenpost.com/news/technology/69710)、[The Decoder 12-05（OpenAI 否认 P=BQP）](https://the-decoder.com/openai-denies-martin-shkrelis-unsupported-claim-of-a-pbqp-proof-that-could-threaten-rsa-and-bitcoin-encryption/)
> 相关：[AI 找出密码学弱点的这一周（OpenAI/Anthropic 联合声明）](2026-12-09-ai-crypto-weakness-week-deepseek-minimax-open-weights.md)、[AI 疑似攻破 RSA-2048 传闻与 CIRG](2026-11-30-ai-rsa-2048-rumor-cirg.md)、crypto-kb《谷歌：13 台联网量子计算机 21 秒还原私钥》

## 传闻内容

- 爆料人 **Martin Shkreli**（Godel Terminal 创始人，「医药哥」，曾做空量子概念股）在 X 和自家 Godel Headlines 上说：
  - **12 月 2 日**前后，Anthropic 旧金山办公室开了一场闭门会，NSA 远程连线，参会者包括约翰霍普金斯大学密码学家 **Matthew Green**、另外两位未具名的密码学家和 Anthropic 高管（AlexTech 转述还点名 Dmitri Petrashko）。
  - 会上讨论的新算法**不仅胜过 Pollard Rho（约 √n），还快过传闻中的「立方根」加速（n^1/3）**，用来解椭圆曲线离散对数问题（ECDLP）。
  - 另一个说法（12-05）：一位未具名 CEO 从一位参加过 NSA 简报的未具名 CISO 那里得知，**用约 2500 万美元算力就能破解一个 ECC 私钥**（相当于租 1000 张 GPU 跑 10 天）。没说是哪条曲线。
- 原文写 Green 会后在酒吧「端着一杯绿色鸡尾酒」低声交谈，属于爆料人描述的场景，无从核实。

## 核对

| 说法 | 状态 |
|------|------|
| Shkreli 发了这些帖子 | ✅ 12-08 推文原话在 |
| 会议真实存在、NSA 参会、Green 参会 | ❌ 未证实。AlexTech 指出整件事**只有一个来源**，最早出自 Reddit r/ClaudeAI 帖子，没有任何技术文件；有参会者据称说 Anthropic「不是主角、搞不定」 |
| 新算法快过立方根 | ❌ 无任何公开论文或技术细节 |
| 2500 万美元破解 ECC 私钥 | ❌ 消息链是「未具名 CEO ← 未具名 CISO ← NSA 简报」，硬件和价格假设都没公开（TokenPost）。Shkreli 自称不持有加密货币 |
| Anthropic、Green 拒绝评论 | 原文说法，未核 |
| 「P=BQP」传闻已辟谣 | ✅ 12-05 OpenAI 首席研究官 Mark Chen、研究员 Dan Roberts 公开否认；原文称 Shkreli 12-08 也更正说那位数学家不是 OpenAI 员工 |
| 「NSA 向 AI 实验室施压叫停密码学研究」/「NSA 澄清从未叫停」 | 两种说法都在流传，未核 |

## 有据可查的背景

- **12-05 OpenAI/Anthropic 联合声明**（已读原文）：测试未发布模型时**分别**发现部分密码学的数学弱点，不影响 NIST 后量子标准、无即时威胁，已报美国政府；**没有点名任何算法，也没说是 secp256k1**。
- 另一种有公开讨论的推测：安全研究员 Neil Madden 讨论过（与密码学家 Alfred Menezes 的工作有关）一种**假设性**数学进展，可能把 256 位椭圆曲线的有效安全性从 128 位降到约 85 位。Ledger CTO Charles Guillemet 估算在这种假设下破解一个私钥要约 **8600 亿美元云算力**，专用硬件的电费也要 15–150 亿美元，**和 2500 万美元差了几个数量级**。
- 币安称没有发现针对比特币密码学成功攻击的公开证据。

## 我的笔记

- 新智元自己也写了「不可尽信」，但标题和正文大段渲染「比特币瞬间归零」「网银全部推翻」，结尾还说「AI 确实做出了密码学上的巨大突破，也是真的」。这句**混淆了两件事**：联合声明说的「发现弱点」是有据可查的，但「快过立方根的 ECDLP 算法」「2500 万美元破解」没有任何证据。
- Shkreli 有放大传闻、影响市场的前科（Aaronson 曾批他散布 P=BQP 传闻砸掉量子股约 10 亿美元市值）。在有论文或当事方确认之前，按**谣言**对待。
- 实操不变：后量子迁移照常推进（TLS 1.3 的 X25519+ML-KEM、关注比特币 BIP-360），不必因这条传闻恐慌抛售或转移资产。
- **利益相关**：整理助手跑在 Claude 上，传闻涉及 Anthropic。
