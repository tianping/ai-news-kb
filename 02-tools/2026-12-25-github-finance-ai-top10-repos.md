# GitHub 金融 + AI 仓库十选：11 月初周涨星榜，附 12-25 现状核对

- **收藏日期**：2026-12-25
- **来源**：微信公众号「码农知道的事」，2026-11-09
- **原标题**：这周 GitHub 上涨星最猛的金融 + AI 仓库，前十都在这了
- **URL**：https://mp.weixin.qq.com/s/vtVhVx2g_UX2LGyvXTd4ZA
- **分类**：02 工具与产品 / 量化与金融 Agent
- **相关**：[Kronos 详解](../01-models/2026-12-19-kronos-financial-kline-foundation-model.md) · [TradingAgents 详解](2026-12-21-tradingagents-agentic-finance-research-cli.md) · [awesome-claude-trading 自学地图](2026-12-19-awesome-claude-trading-quant-learning-map.md)

> 十个仓库全部真实存在，功能描述与 README 基本相符。但这是一个半月前的周榜，排名已过时，**当工具清单用，别当热度榜用**。星数反映关注度，不代表能赚钱。

## 清单（星数为 2026-12-25 实查）

| 仓库 | 做什么 | 原文周增 | 现在总星 | 最近提交 | 许可证 |
|---|---|---|---|---|---|
| [Kronos](https://github.com/shiyu-coder/Kronos) | K 线基础模型，45+ 交易所数据训练 | +2846 | 50,657 | **2026-04-13** | MIT |
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | 金融投研 Agent | +2239 | 127,326 | 12-23 | Apache-2.0 |
| [day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) | 11 个日内交易 Claude Skill | +2061 | 13,295 | **2026-10-20** | MIT |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | 跨 Reddit、X、YouTube、HN、Polymarket 的话题调研 | +824 | 87,499 | 12-25 | MIT |
| [tick-stock-panel](https://github.com/shy3130/tick-stock-panel) | A 股自部署量化工作台：策略、回测、监控 | +638 | 9,358 | 12-24 | MIT |
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 港大 HKUDS 的个人交易 Agent，支持 MCP | +540 | 43,645 | 12-24 | MIT |
| [trader-skill](https://github.com/Jakeschincariol/trader-skill) | 照 13F 跟投、跟踪国会议员交易 | +508 | 2,734 | **2026-10-14** | MIT |
| [freqtrade](https://github.com/freqtrade/freqtrade) | 老牌加密货币交易机器人，含 FreqAI | +388 | 58,351 | 12-25 | GPL-3.0 |
| [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 多市场自选股 LLM 分析，每日推送看板 | +351 | 78,741 | 12-25 | MIT |
| [QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 自部署量化平台：研究、回测、模拟、实盘 | +256 | 14,662 | 12-25 | Apache-2.0 |

## 按用途挑

- **调研**：last30days-skill 其实不是金融工具，什么话题都能查，Reddit、HN、Polymarket、GitHub 免配置。
- **美股、想用 Claude**：两个 trader 系列 Skill。纯 Python 读公开数据，默认模拟盘，下单要逐笔确认。
- **A 股**：tick-stock-panel。README 写明产品范围不含 AI 荐股和涨停预测。
- **每日自动看盘**：daily_stock_analysis，用 GitHub Actions 就能跑，不需要服务器。
- **加密货币**：freqtrade，2017 年建仓，这十个里历史最长。

## 核对时发现的

1. **两个 trader Skill 都只有一次提交，发布后没更新过。** day-trader-skill 有 1.3 万星，但代码从 10-20 起没动，用之前要自己审。它的 README 也写明「大多数做日内交易的人亏钱」。
2. **Kronos 主仓库自 2026-04-13 起没有新提交**，涨星不等于还在活跃开发。最大的 499M 参数版没有开源。
3. **TradingAgents 的介绍已过时。** 原文说的是「分析师、研究员、交易员、风控每笔交易前先吵一轮」，现在的 README 是一个主 Agent 加四个专职研究 Agent 的终端投研工具，不再是模拟交易团队。
4. **daily_stock_analysis 的 fork 高达 6 万**，因为官方推荐的部署方式就是 fork 仓库，不能当成有 6 万人在二次开发。
5. **留意商业关系**：QuantDinger 的 README 有交易所返佣链接，并说明可能拿佣金；tick-stock-panel 和 daily_stock_analysis 有 AI 中转站赞助。

## 数据核实（2026-12-25）

| 说法 | 结果 |
|---|---|
| 十个仓库及链接 | ✅ GitHub API 全部查到，均未归档 |
| TradingAgents 总星 12.1 万 | ✅ 网页存档 11-09 当天为 121,508 |
| TradingAgents 周增 2239 | ✅ 量级吻合：存档 10-31 为 118,880，九天涨 2,628 |
| 其余九个的周增星数 | ⚠️ 无法核实。原文没写数据来源，GitHub 目前也查不到加星明细 |
| 「前十」排名、Kronos「三周里两周第一」 | ⚠️ 原文没说「金融 + AI」怎么圈定，无法复现 |
