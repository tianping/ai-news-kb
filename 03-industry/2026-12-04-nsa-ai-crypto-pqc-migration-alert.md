# NSA 紧急催换后量子密码、九家科技公司联署：AI 先于量子计算机逼着互联网「换锁」（DeepTech深科技）

- **收藏日期**：2026-12-04
- **来源**：微信公众号「DeepTech深科技」，作者杨梦，2026-12-04
- **原标题**：美国政府突发预警、九大科技巨头罕见联署：AI正在终结互联网的"十年换锁期"
- **URL**：https://mp.weixin.qq.com/s/CdCn7tcY8yLS7EiGuq4LRw
- **标签**：#密码学 #后量子密码 #PQC #NSA #Anthropic #OpenAI #比特币 #AI安全

## 一手来源核对（2026-12-04）
| 原文说法 | 核对结果 |
|---|---|
| NSA 12-02 发紧急公告，前沿 AI 公司闭门通报影响现行加密的发现 | ✅ NSA 新闻稿 + 公告 PDF「Immediate Actions to Push Toward Post-Quantum」（12-01 发布）：「Frontier SI companies … responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use」 |
| ONCD、NSA、CISA 联合声明称「尚未构成迫在眉睫且广泛的威胁」 | ✅ 原话「do not present an immediate and widespread threat」；声明提到 6 月特朗普签署 EO 14412「Securing the Nation Against Advanced Cryptographic Attacks」。注意美国政府文件里把 AI 叫「SI（Super Intelligence）」 |
| 九家公司联署 | ✅ Anthropic 官网：Amazon、Anthropic、Apple、Cloudflare、Google、Meta、Microsoft、OpenAI、Oracle。原文列举时漏了 Amazon、Cloudflare、Oracle（Fortune 报道写的是八家、没有 Meta） |
| 比特币单日跌超 14% | ✅ Fortune：从近 6 万美元跌到 5.1 万美元以下，约 15%；Coinbase CEO Brian Armstrong 内部发「Code Red」加速后量子保护 |
| Anthropic 模型找出 HAWK 弱点 | ✅ Anthropic 研究博客：Claude Mythos Preview 用 60 小时改进对 HAWK 的已知最佳攻击，密钥强度约减半；同文还有对轮数削减版 AES 的攻击（提速 200–800 倍），两项各花约 10 万美元 API 费用，均不影响生产系统。「开发团队第二天退赛」未在 Anthropic 文中看到，未核实 |
| Filippo Valsorda 的解读 | ✅ 博客原文：256 位椭圆曲线（P-256、Curve25519/X25519/Ed25519）「很可能被攻破或比预想弱很多」；RSA、P-384 可作过渡；ML-KEM、ML-DSA 没问题，要尽快迁移。依据是 NSA 清单点名排查「P-384/P-521 以外的椭圆曲线、EdDSA、配对密码」却没点 RSA，还破例允许 X25519MLKEM768 混合密钥交换；他判断是经典攻击而非量子算法 |
| Cloudflare 期限提前到 2027、73% 流量已后量子 | ✅ Cloudflare 博客「Cloudflare will be fully post-quantum in 2027」（原定 2029），73% 人类连接已用后量子加密 |
| 推翻 ETH、11-30 四篇 Lean 验证格密码论文、OpenAI 内部叫停、NYT 称 NSA 要求暂停研究、CIRG 评估 | 未逐条核对 |

## 事件脉络
1. **7 月**：Anthropic 公布 Mythos 攻击 HAWK（NIST 附加签名第三轮唯一格基方案）和轮数削减版 AES。
2. **11 月中**：据报道 OpenAI 首席研究官 Mark Chen 内部叫停用模型做可能破解加密的数学题；Anthropic 把格密码发现私下交给 MIT 闭门研讨会、CIRG 和美国政府。研讨会议题外泄后社交平台传「AI 攻破 RSA-2048」。
3. **11-30**：Anthropic 公开四篇格密码论文（一篇是针对 ML-KEM/ML-DSA 结构化模格的量子算法，另三篇建立新的格问题归约）。CIRG 和 Cloudflare 评估：按现行参数，新算法比已知攻击更费算力，属于「银河算法」，标准仍安全。
4. **12-01/02**：NSA 公告 + ONCD/NSA/CISA 联合声明 + 九家公司联署；比特币跌约 15%。
5. **之后**：Cloudflare 把全面后量子化提前到 2027 年底；NCSC CTO Ollie Whitehouse 暗示问题涉及「其他正在使用中的算法」（不是 RSA-2048）；Cloudflare CEO Matthew Prince 称简报「非同小可」但离实际攻击还有时间。

## 现在哪些算法要紧（按 Filippo 的推断，非官方确认）
- **可能已经削弱**：P-256、Curve25519/X25519、Ed25519、配对密码（BLS12-381 等）。比特币用的 secp256k1 也是 256 位曲线，原文没单独讨论，但同属这一类。
- **暂时可用作过渡**：RSA-3072、P-384（量子计算机来了仍不安全）。
- **迁移目标**：ML-KEM（密钥封装）、ML-DSA（签名），NIST 2024-08 标准；备用哈希签名 SLH-DSA。过渡期可用 X25519MLKEM768 混合密钥交换。
- 反对意见：Blockstream CEO Adam Back 认为弃用 256 位曲线是早有规划，和 AI 无关。

## NSA 建议的动作
1. 盘点加密依赖（公钥算法、签名、证书、固件验签）。
2. 评估风险，优先处理固件签名和硬件信任根（出厂后很难再改）。
3. 采购写明 CNSA 2.0 要求；为在用设备做迁移计划，必要时换硬件。
4. 系统要有密码敏捷性：留够算力、内存，以后能改配置换算法。

时间线：国家安全系统新采购 2027 年达标；白宫行政令和 NIST 过渡指南把 2030 年定为淘汰传统公钥算法的期限。

## 争议
- 闭门通报只有 AI 实验室、政府和少数云厂商知道细节，下游机构无法独立验证。Vitalik Buterin 要求公开受影响算法清单和削弱程度；Matt Blaze 警告把公共密码学研究锁进保密体系历史上行不通。
- 也有人质疑 AI 公司借官方背书放出「很严重但不能说」的消息，既不受同行评议，又顺带宣传模型能力。
- 清华王安宇：王小云院士团队早判断结构格有隐患，布局无结构格方案 SCloud / SCloud+，已提交我国新一代商用密码算法征集。

## 对个人的意义
- 浏览器和 Cloudflare 一类服务大多已默认后量子密钥交换，普通用户不用自己动手，保持系统和软件更新即可。
- 自己维护的 SSH、VPN、服务器：检查是否支持 ML-KEM 混合密钥交换（如 OpenSSH 的 mlkem768x25519-sha256），Ed25519 密钥的长期替代要关注后续指南。
- 持有加密货币：关注各链的后量子迁移方案，地址复用（公钥已上链暴露）的风险更高。

## 参考
- NSA 新闻稿：https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/
- NSA 公告 PDF：https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
- 联合声明：https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- 九家联署：https://www.anthropic.com/news/joint-statement-post-quantum-cryptography
- Anthropic 研究：https://www.anthropic.com/research/discovering-cryptographic-weaknesses
- Filippo 解读：https://words.filippo.io/nsa-advisory/
- Cloudflare：https://blog.cloudflare.com/project-quantum-leap/
- Fortune：https://fortune.com/2026/12/03/bitcoin-anthropic-coinbase-ai-encryption/
