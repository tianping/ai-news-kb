# awesome-claude-trading：免费开源的量化交易自学课程 + 13 个「不骗自己」的回测脚本，每页一键交给 Claude（码上快跑 + 仓库核对）

- **收藏日期**：2026-12-19
- **来源**：微信公众号「码上快跑」（作者：H 马上跑路），2026-12-10
- **原标题**：Claude Trading：量化交易自学地图
- **URL**：https://mp.weixin.qq.com/s/nfOcaeubTR4JN0qu2p8AIw
- **项目**：[RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading)（2026-12-08 建仓；收藏时约 4.7K star、705 fork。许可证：代码 MIT，文字内容 CC BY 4.0。有中文版 README.zh-CN.md 和日文版）
- **分类**：02 工具与产品 / Claude 学习资源 / 量化
- **相关**：[PandaAI CLI：让 AI 助手操作期货账户](2026-12-19-pandaai-cli-agent-futures-trading.md)（同日收录，一个讲学方法和回测，一个讲接到柜台执行） · [《量化研究手册》](2026-12-19-quant-research-handbook-quantml.md)（进阶：A 股机构级全链路）

> 一句话：把「什么是夏普比率」到「带着护栏上线」整条路径铺进一个 GitHub 仓库：7 阶段学习地图加 30 天计划，44 条来自公开研究的策略，13 个共用同一个「诚实回测引擎」的 Python 脚本。每页都有「Ask Claude」或「Open in Claude Code」按钮，上下文和提示词已经预置好。没有现成的买卖信号，适合想系统学量化、或想给 Claude 写策略加约束的人。

## 仓库结构

| 目录 | 内容 |
|---|---|
| `learning-map/`、`learn/` | 7 阶段学习地图，配 30 天计划 |
| `foundations/` | 概率、统计、时间序列、机器学习、期权数学 |
| `strategies/` | 44 条策略（股票、多资产、加密货币），每页固定五栏：**想法 → 为什么 → 规则 → 怎么失效 → 原论文** |
| `backtesting/` | `pitfalls.md`（12 个常见陷阱）、`checklist.md`（回测前检查清单）、`metrics.md` |
| `code/` | `qtlib.py` 共用回测引擎 + `strategies/` 下 13 个脚本 |
| `claude/` | 入门、提示词、工作流、护栏（guardrails）、MCP/Skills/Agents，以及 `templates/CLAUDE.md` |
| `.claude/commands/` | Claude Code 斜杠命令，比如 `/backtest <一句话策略想法>` |
| `onchain/`、`risk/`、`tools/`、`interview-prep/`、`glossary.md` | 链上量化、风控、专业框架推荐、面试准备、术语表 |

13 个脚本：截面动量、短期反转、低波动、做空高 Beta（BAB）、配对交易、月末效应、隔夜对日内、时序动量（10 类资产）、GTAA 10 月均线过滤、双动量、风险平价对 60/40、波动率目标、BTC/ETH 50 日趋势。

## 回测引擎的「防作弊」写法（固定在 qtlib.py 里）

- 信号出现后**下一根 K 线**才成交，不能偷看未来。
- 每笔交易都**扣成本**：默认 10 bps，加密货币 20 bps。
- 同时输出**全样本**和**最后 30% 留出集**的毛收益、净收益统计。
- `--synthetic` 用带一点动量的随机游走数据离线跑。作者的意思是：「好策略在随机数据上**不该**看起来很厉害」。如果某个脚本在随机数据上表现亮眼，先查是不是有 bug。
- `--plot` 保存净值曲线。所有脚本都支持 `--tickers --start --end --cost-bps`。

## 怎么用

```bash
git clone https://github.com/RitOnchain/awesome-claude-trading
cd awesome-claude-trading
python -m venv .venv && source .venv/bin/activate     # 原文用 uv venv --python 3.12，效果一样
pip install -r code/requirements.txt                  # pandas / numpy / yfinance / matplotlib（原文漏了这一步）
python code/strategies/time_series_momentum.py --synthetic   # 离线，随机数据
python code/strategies/dual_momentum.py                      # 真实数据，要联网从 Yahoo Finance 下载
```

也可以不装环境：在仓库页面点「Open in Claude Code」，任务会预先填好，比如「用 --synthetic 跑完所有脚本，汇总夏普和最大回撤，解释为什么随机数据上的结果应该接近零」。

## 核对与更正（2026-12-19）

- ✅ 仓库存在，12-08 建仓，约 4.7K star（原文写 4k），Python。44 条策略、13 个脚本、五栏结构、Ask Claude / Open in Claude Code 按钮、`pitfalls.md`、`checklist.md`、`claude/templates/CLAUDE.md` 都和 README 一致。
- ❌ **「克隆下来脚本自带数据能离线执行，不用连数据源」不准确**。仓库不带行情数据：离线模式 `--synthetic` 用的是**随机生成**的价格，只能用来验证代码没有作弊；真实数据要联网，通过 yfinance 从 Yahoo Finance 下载。原文示范直接跑 `dual_momentum.py`（不加 `--synthetic`），就需要联网，还要先装依赖。说「不用先申请 API key」倒是对的。
- ⚠️ **「扣掉真实交易成本」是简化的说法**。作者在 README 的「Limits」一节自己说明：这是**教学引擎**，用日线、收盘价对收盘价成交、简单的成本模型、不按规模模拟滑点，免费的 Yahoo 数据**本身有幸存者偏差**。严肃的研究要换用 `tools/` 里推荐的专业框架。
- ℹ️ 许可证在 GitHub API 上显示为 NOASSERTION，是因为用了双许可：代码 MIT，文字 CC BY 4.0（可商用，需署名）。
- ℹ️ 作者 @RitOnchain 在脚本输出和页面里会给自己的 hft.md、quants.md 和 X 账号引流，属于常规的个人品牌推广。仓库建成 11 天就有 4.7K star，增长很快。
- ℹ️ 仓库里有 `DISCLAIMER.md`，明确不构成投资建议，也不提供买卖信号。
