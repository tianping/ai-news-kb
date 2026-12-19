# 《量化研究手册》：8 模块 31 讲的开源 A 股买方量化工程教程，从 PIT 数据到 Barra 优化、事件驱动撮合和归因风控（QuantML + 仓库核对）

- **收藏日期**：2026-12-19
- **来源**：微信公众号「QuantML」，2026-10-29（团队自述访谈）
- **原标题**：专业级量化研究手册
- **URL**：https://mp.weixin.qq.com/s/j2rz2EIMU2XfTe6F3oJ3Ew
- **项目**：[QuantMLResearch/quant-handbook](https://github.com/QuantMLResearch/quant-handbook)（MIT，2026-10-27 建仓，最后推送 12-08，收藏时约 550 star、95 fork）· 网页版 https://www.quantml.cn/tutorial/
- **分类**：02 工具与产品 / 量化教程
- **相关**：[awesome-claude-trading 量化自学地图](2026-12-19-awesome-claude-trading-quant-learning-map.md)（入门级、美股 ETF 为主、配 Claude）· [PandaAI CLI 让 AI 助手操作期货账户](2026-12-19-pandaai-cli-agent-futures-trading.md)（执行端） · [Kronos 金融 K 线基础模型](../01-models/2026-12-19-kronos-financial-kline-foundation-model.md)（信号来源之一）
- **性质**：作者团队的自我介绍。QuantML 同时经营付费社群，文末有引流。

> 一句话：一套面向「买方或私募机构级」A 股量化的系统教程，8 个模块、31 讲，每讲配一个能独立运行的 Python 脚本，加上 85 项离线单元测试。主打把开源玩具代码里常见的「自欺欺人」逐一堵上：财报时间戳穿越、风格敞口裸奔、忽略 T+1、涨跌停和价格笼子、大资金冲击成本。和 awesome-claude-trading 比，它更深、更偏工程，也更本土化。

## 为什么做（作者列举的玩具代码通病）

- **财报时间穿越**：用季末报告期去匹配当时的价格，等于 9 月底就拿到了 10 月底才公布的三季报。
- **只看收益不做归因**：几百只股票等权、年化 40%，拆开一看，其实是在极端押注小微盘和个别行业。2024 年初微盘股流动性枯竭时，这类策略几天就回撤三四十个点。
- **忽略 A 股微观规则**：T+1 交收、涨跌停排队、2% 申报价格笼子，以及大资金建仓的平方根冲击成本。

## 8 个模块

| 模块 | 讲次 | 要点 |
|---|---|---|
| 01 认知与基础设施 | 1–3 | A 股规则、综合成本引擎、回测「消毒器」、基准 |
| 02 数据工程与防泄漏 | 4–8 | 用 **Polars + DuckDB + Parquet 分区**替代单机 Pandas；动态股票池：剔除次新股和 ST、标记停牌，借鉴 Barra 给进出股票池边界的股票留缓冲期，防止协方差预测突变；**PIT 财报引擎**区分生效日和策略实际可用时刻，有会计差错更正时，回测也只能看到当时已知的版本；行业分类 |
| 03 特征工程 | 9–11 | 价量因子、基本面因子、高频转低频（含微观 OFI） |
| 04 因子评价 | 12–17 | 预处理流水线；中性化用**流通市值平方根加权 WLS** 应对异方差；**Löwdin 对称正交化**替代有顺序依赖的 Gram-Schmidt；Newey-West HAC 修正 IC；分层单调性（检查融券受限导致的多头失效）；换手率和 Alpha 半衰期；「伪 Alpha 法医」：IC 全靠微盘股撑着的直接判为伪 Alpha |
| 05 机器学习 | 18–22 | López de Prado 的 **Purging + Embargo** 金融交叉验证；LightGBM / CatBoost LambdaMART 排序学习；TreeSHAP 解释；深度学习的适用边界；用样本外校准器把排序分映射回预期收益 |
| 06 风险模型与组合优化 | 23–26 | 参考 **MSCI Barra CNE5** 重构十大风格因子；协方差特征谱校正、波动率机制调整、特异方差贝叶斯收缩；**cvxpy + Clarabel** 锥优化（行业中性、个股权重上下限、跟踪误差上限）；换手约束；风险平价与 HRP |
| 07 回测与交易摩擦 | 27–29 | 向量化回测对比**事件驱动**回测（复式记账）；平方根市场冲击；涨跌停与停牌撮合规则 |
| 08 归因与监控 | 30–31 | **Brinson-Fachler** 行业和选股剥离、**Carino** 多期链接、Barra 因子损益和边际主动风险贡献；跟踪误差漂移告警、PSI 特征分布监控、带回滞的三级净值熔断状态机 |

## 怎么跑

```bash
git clone https://github.com/QuantMLResearch/quant-handbook
cd quant-handbook
uv sync                                   # uv 锁定依赖，Python 3.11–3.13
uv run python examples/lecture_06_pit_financial_engine.py
uv run pytest                             # 85 项离线测试
```

文档用 VitePress 构建，也可以直接看网页版。

## 核对（2026-12-19）

- ✅ 仓库存在，MIT 协议，8 个 `module_*` 目录，`examples/` 下有 31 讲脚本（第 30 讲拆成 Brinson/Barra 归因和 Carino 两个脚本）。`tests/` 下 4 个文件共 **85 个** `test_` 函数，和原文一致。uv、Polars、DuckDB、cvxpy 都和 README 徽章一致。
- ⚠️ **原文没说的关键边界：所有示例都跑在自带的「合成教学数据」上**。README 的「教学与实盘边界声明」原话是：测试通过只验证工程逻辑和数学算法，**不代表真实交易收益，合成数据也不代表真实行情**；要接实盘，得自己对接合规的行情、交易接口和历史数据源。所以访谈里的「全真撮合」指的是撮合**规则**按真实市场实现，不是用真实数据回测过。
- ℹ️ star 约 550，比访谈里「GitHub 千星作者」那种社群宣传低调得多，属于小众但内容扎实的教程。几个技术点可以独立对照文献：Löwdin 正交化、Purging/Embargo（López de Prado《Advances in Financial Machine Learning》）、Brinson-Fachler、Carino 链接。股票池缓冲期的具体参数（原文说是「18 个月」）没有逐一查证。
- ℹ️ 适合人群：有 Python 基础、想了解机构级 A 股量化全链路的人。完全的新手建议先看 awesome-claude-trading 的入门路线，再来读这套。
