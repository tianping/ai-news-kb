# openctp 发布 ctpcmd：把 CTP 期货接口封成命令行，一条「自然语言式」命令下单，JSON 输出方便脚本和 AI 调用（openctp + 仓库核对）

- **收藏日期**：2026-12-19
- **来源**：微信公众号「openctp」，2026-12-11
- **原标题**：正式发布ctpcmd程序化交易工具
- **URL**：https://mp.weixin.qq.com/s/xo3eDckiNfzaGadjZzgNtg
- **项目**：[openctp/openctp → tools/ctpcmd/ctpcmd](https://github.com/openctp/openctp/tree/master/tools/ctpcmd/ctpcmd)（openctp 主仓库 BSD-3-Clause，约 3K star，C++；2021 年起维护）· 预编译下载 http://www.openctp.cn/ctpcmd.html
- **分类**：02 工具与产品 / 量化交易工具
- **相关**：[PandaAI CLI：让 AI 助手操作期货账户](2026-12-19-pandaai-cli-agent-futures-trading.md)（同样走 CTP 柜台，但带预演闸门）· [awesome-claude-trading](2026-12-19-awesome-claude-trading-quant-learning-map.md) · [《量化研究手册》](2026-12-19-quant-research-handbook-quantml.md)

> 一句话：openctp 团队把 CTP 接口的初始化、登录、报文解析、断线重连这些底层细节，全部封进两个命令行程序：`ctporder` 管交易，`ctpprice` 管行情（股票期权对应 `ctpoptorder`、`ctpoptprice`）。下单写成 `ctporder buy open 1 share of SHFE.ag2701 at 10000` 这样一条命令，输出是 JSON。用 Shell、Bat、Python 把命令串起来就能做批量下单、条件单、行情监控。原文说 8 个 demo 脚本基本都是 AI 写的。

## openctp 是什么

国内期货程序化开发圈的老牌开源项目。它给中泰 XTP、华鑫奇点 TORA、东方证券 OST、东方财富 EMT、盈透 TWS、易盛 TAP 等各家柜台提供 **CTPAPI 兼容接口**，CTP 程序不用改代码就能接股票柜台。它还提供一套基于 TTS 的 **7×24 模拟环境**，覆盖期货、期权、A 股、基金、债券、股票期权，可以替代 SimNow。

## ctpcmd 能做什么

- **ctporder**：登录、下单（开仓 / 平仓 / 平今）、撤单、查资金、持仓、委托、成交、合约、行情。
  ```
  ctporder buy open 1 share of SHFE.fu2701 at 3500.0
  ctporder sell close 3 shares of CZCE.MA701 at market
  ctporder sell closetoday 1 share of SHFE.fu2701 at 4000
  ctporder cancel "    157620" of CFFEX.IF2612
  ```
- **ctpprice**：一次查询或订阅多个合约的快照和实时行情。
  ```
  ctpprice --channel SimNow-7x24 query CFFEX.IF2612,SHFE.ag2701,MA701,i2612
  ctpprice subscribe fu2701,rb2612,cu2701,AP612
  ```
- 输出 JSON，过滤掉 SDK 自带的冗余日志：默认是美化格式，`--no-pretty` 输出单行，适合程序解析。12-11 的提交把响应字段统一成 `code` / `message`，并新增 `latency` 业务耗时字段，还支持「空登录」用来检测系统状态。
- 通道和账号写在 `brokers.xml` 里，用 `--channel` 选择，也可以用环境变量 `CTPCMD_CHANNEL`、`CTPCMD_USER`、`CTPCMD_PASSWORD` 省去重复输入。
- 支持 Windows、Linux、macOS（原文正文只说 Windows 和 Linux，下载段又写了 macOS；12-11 的提交修复了 macOS 编译问题）。可以接 SimNow 仿真、openctp 模拟环境和实盘经纪商通道。

## 附带的 8 个 demo（`samples/`）

`sendorders.py` / `.bat` 批量下单 · `cancelorders.py` 一键撤掉所有挂单 · `trigger_order.py` 行情触发下单 · `subscribe_prices.py` 订阅并输出行情 · `price_monitor.py` 涨跌监控 · `trading_monitor.py` 频繁报撤单监控 · `query_prices.bat` 行情快照

## 注意事项（含我补充的部分）

- **作者自己的提示**：目前定位是原型验证、仿真测试和学习研究。上实盘要自己补风控：断线检测、异常重试、仓位上限、最大下单次数。demo 不对实盘风控负责。
- ⚠️ **复制原文命令要小心**：公众号正文里 `SimNow‑7x24`、`ctp‑python` 中间的连字符，是 Unicode 不换行连字符（U+2011），不是 ASCII 减号，直接复制粘贴大概率会报通道不存在。以 GitHub README 为准，手敲成 `SimNow-7x24`。
- ⚠️ **密码别写在命令行里**：`--password xxx` 会留在 shell 历史和进程列表（`ps`）里，环境变量也可能被同一台机器上的其他进程读到。更稳妥的做法是写进权限设为 600 的配置文件，或者每次运行时临时注入。
- ⚠️ **和 PandaAI CLI 的关键区别**：ctpcmd 是一条命令直接报单，**没有内置的预演或二次确认**。如果让 AI Agent 直接调 `ctporder`，模型一旦误解、被提示注入或者陷入循环，就会立刻真实下单。建议只给 Agent 用仿真或 openctp 模拟通道；如果接实盘，在外面包一层「先输出计划，人工确认后再执行」的脚本，并加上下单次数和仓位的硬上限。
- ℹ️ 原文最后鼓励用 DeepSeek、豆包等 AI 根据使用说明写小策略。JSON 输出加自然语言式语法，确实很适合 LLM 调用。

## 核对（2026-12-19）

- ✅ GitHub 路径存在，有 `ctporder.cpp` / `ctpprice.cpp` / `ctpoptorder.cpp` / `ctpoptprice.cpp`、`brokers.xml`、`samples/`，8 个 demo 文件名和原文完全一致。最近的提交在 12-11（JSON 字段调整、latency、空登录、Linux 和 macOS 编译修复），和发布时间吻合。
- ✅ openctp 主仓库：BSD-3-Clause，约 3K star、606 fork，2021-08 建仓，仓库描述和上文一致。
- ℹ️ 原文没有性能和稳定性的数据，纯属功能发布说明。
