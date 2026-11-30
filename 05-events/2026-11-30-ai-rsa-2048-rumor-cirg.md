# AI 疑似攻破 RSA-2048？传闻、Aaronson 的原话与 21 位密码学家成立 CIRG（机器之心）

> 来源：公众号「机器之心」，2026-11-30
> 原文：https://mp.weixin.qq.com/s/XI_gXO_3xQfN45CIhQ1a4A
> 交叉核对：cirg.org 官网（2026-11-30 访问）、Crypto Briefing 2026-11-28（Aaronson 原话）、CoinDesk 2026-11-29、Cybernews 2026-11-27
> ⚠️ 利益相关：传闻点名了 Anthropic，整理这篇笔记的助手跑在 Claude 上。

## 一句话

**截至 2026-11-30，没有任何实验室宣布破解 RSA-2048，也没有公开证据。** 真实发生的是三件事：Scott Aaronson 说他"几乎可以确定"前沿 AI 实验室手里有未公开的密码学成果；网上随即传成"某实验室已破解 RSA-2048"，马斯克回了句"好几个人跟我说过"；21 位密码学家成立了 CIRG，专门为"密码被攻破时怎么披露、怎么应对"做准备。

## 时间线

| 时间 | 事件 |
|---|---|
| 11 月中旬起 | 网上流传"某 AI 实验室搞出了多项式时间大整数分解算法" |
| 10-07 | Aaronson 提到 AI 公司在私下用模型测试密码协议；还注意到 AI 数学成果密集发布，唯独没有密码学（据 Crypto Briefing） |
| 约 11-25 | Google 发了一篇新的大整数分解算法论文：理论上有意思，但不能用来实际破解 RSA（据 Crypto Briefing） |
| 11-25 | Aaronson 博客："从多个可靠来源几乎可以确定"，领先 AI 实验室（点名 OpenAI 和 Anthropic）有未公开的密码学成果，可能削弱现行标准。**但他明确说没见到支持"多项式时间分解"传闻的可靠证据**，他自己也没看过这些成果 |
| 11-26 前后 | 独立开发者 Franz Bruckhoff 发帖说"刚打完电话，还是听说某前沿实验室破了 RSA-2048"，附 10 条防护建议 |
| 11-28/29 | 马斯克回复："我已经从好几个人那里听说过这件事。" |
| 同期 | CIRG（Cryptography Incident Review Group，密码事件审查小组）亮相；Anthropic 安全工程师 Steve Weis 转发官网，并澄清 CIRG 不是 Anthropic 旗下组织，他的转发也不是公司公告 |
| 11-30 | 据 nacionale.com 摘要，Nadim Kobeissi 称看过 Anthropic 即将发布的论文，**内容与 RSA 无关**（只看到搜索摘要，原文没打开，二手） |

## CIRG 是什么

- 官网 https://cirg.org/ 目前只有一段话："一群密码学家，旨在审查并帮助应对密码分析进展。我们就如何披露破解、与受影响方沟通、规划密码韧性提供建议。"原文说声明栏写着 Forthcoming statement（即将发布声明）。
- 21 名成员以个人身份参与，原文列出：Dan Boneh（斯坦福）、Matthew Green（约翰斯·霍普金斯）、Yael Tauman Kalai、Vinod Vaikuntanathan（MIT）、Nadia Heninger（UCSD/Inria）、Chris Peikert（密歇根）。
- 三方面建议：① 重大密码弱点什么时候、怎么公开；② 怎么通知大量共用同一密码系统的企业和基础设施；③ 算法失效后怎么迁移。
- 成员 Vaikuntanathan 在 X 上说：最近关于"AI 破解密码学"的讨论**有些被夸大，有些完全错误**；但应主动用最强 AI 模型测试现有密码体系，"Plan A 被攻破之前先备好 Plan B 和 Plan C"。

## 背景知识

- **RSA 靠什么安全**：两个大素数相乘很容易，只给乘积反推两个素数极难。RSA-2048 的模数有 2048 位，已知经典算法分解代价极高。用在数字证书、身份认证、数字签名、密钥保护上。
- **两条威胁路线别混**：量子计算机跑 Shor 算法能打 RSA **和椭圆曲线（ECC）**；而"AI 找到新的经典分解算法"只打 RSA 这类基于分解的方案，**ECC 不一定受影响**。
- **先窃取、后解密（Harvest Now, Decrypt Later）**：今天截获的密文先存着，等将来有能力再解。所以就算破解还没发生，没有前向保密的旧通信也有长期风险。

## Bruckhoff 的 10 条建议（原文转述）

1. RSA SSH 密钥全部换成 Ed25519
2. 优先用 TLS 1.3 + ECDSA 证书
3. 不要用 RSA 加密的邮件发敏感信息
4. 最高机密通信用 Signal
5. 能换就换混合后量子方案 X25519 + ML-KEM（已部署）
6. 不再信任 RSA 签名的身份认证
7. 当年没用前向保密、经 RSA 传过的秘密要轮换
8. 禁用 RSA SSH 主机密钥
9. 不轻信 RSA 签名的软件更新包和 JWT 令牌
10. 检查证书链里有没有 RSA 签名的证书或 RSA 密钥的 CA，有就迁到纯 ECC 信任链

## 整理时的判断

- **传闻没被证实**：唯一有分量的源头 Aaronson 本人说"有未公开成果"，同时否认"多项式时间分解"有证据。马斯克的回复是"听说"，不是证据；"21 位大牛紧急集结"是原文的渲染，CIRG 本身没提任何具体事件。
- **10 条建议不用慌着全做**，但有几条本来就是好习惯，值得顺手做：
  - SSH 换 Ed25519（`ssh-keygen -t ed25519`），服务器端禁掉 RSA 主机密钥；
  - 用 TLS 1.3；现代浏览器和 OpenSSH 10.x 默认已用 X25519 + ML-KEM 混合后量子密钥交换。
- 第 10 条"迁到纯 ECC"只针对"经典分解被破"的场景。如果担心的是量子，ECC 一样不安全，长期答案是后量子算法（ML-KEM/ML-DSA）。
- **对加密货币**：比特币、以太坊用的是 ECDSA/Schnorr 椭圆曲线签名，不是 RSA。就算 RSA 真被经典算法破了，对它们没有直接影响；它们怕的是量子（见 crypto-kb 的两篇：量子威胁比特币、以太坊 PQAI）。
- 值得继续盯：① OpenAI/Anthropic 是否公开任何密码学研究；② CIRG 的正式声明；③ Anthropic 那篇论文到底讲什么；④ Google 分解算法论文的后续评估。

## 相关笔记

- crypto-kb：`06-technical/2026-11-13-quantum-threat-bitcoin.md`（量子计算与比特币 ECDSA）
- crypto-kb：`06-technical/2026-11-24-ethereum-pqai-post-quantum-post-ai-security.md`（以太坊为"后量子、后 AI"改协议）
- [OpenSSH「sshhole」漏洞](2026-11-06-openssh-sshhole-musl-password-bypass.md)
