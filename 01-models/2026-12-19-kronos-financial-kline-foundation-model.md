# Kronos：把 K 线当「语言」预训练的开源金融基础模型，4.1M～102.3M 参数可本地跑，AAAI 2026（AI工具教程 + Github开源项目优选 + 论文核对）

- **收藏日期**：2026-12-19
- **来源 1**：微信公众号「AI工具教程」，2026-12-16，原标题《好家伙！GitHub 开源金融大模型 Kronos，专门研究 K 线数据，连量化分析都能用上！》，https://mp.weixin.qq.com/s/3o9J465ZL0Wc5efm1ciNHA
- **来源 2**：微信公众号「Github开源项目优选」，2026-12-17，原标题《49k star! 开源金融K线基础模型Kronos：专为行情预测打造的轻量级方案》，https://mp.weixin.qq.com/s/C1OOzmMIn2iOLjgoMRJFhw （比来源 1 更详细，含完整预测代码）
- **项目**：[shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)（MIT，2025-07-01 建仓，最后推送 2026-04-13，收藏时约 5.03 万 star、8.3K fork）· 权重在 Hugging Face [NeoQuasar](https://huggingface.co/NeoQuasar) · [在线 Demo（BTC/USDT 未来 24 小时）](https://shiyu-coder.github.io/Kronos-demo/)
- **论文**：*Kronos: A Foundation Model for the Language of Financial Markets*，[arXiv:2508.02739](https://arxiv.org/abs/2508.02739)（2025-08-02），AAAI 2026 接收（README 2025-11-10 公告）
- **分类**：01 模型 / 时间序列基础模型 / 金融
- **相关**：[《量化研究手册》](../02-tools/2026-12-19-quant-research-handbook-quantml.md)（信号之后的中性化、组合优化、回测）· [awesome-claude-trading](../02-tools/2026-12-19-awesome-claude-trading-quant-learning-map.md)

> 一句话：通用时间序列基础模型（TSFM）用在 K 线上，往往还不如不做预训练的模型。Kronos 先用专门的分词器把 OHLCV（开、高、低、收、量，外加成交额）离散成分层 token，再在 45 家以上交易所、超过 120 亿条 K 线上做自回归 Transformer 预训练（Decoder-only）。零样本就能做价格预测、波动率预测和合成 K 线生成。注意：这不是新项目，2025 年 7 月就开源了，这两篇是最近的介绍文。

## 两阶段框架

1. **Tokenizer**：把连续、多维的 K 线量化成**分层离散 token**，同时保留价格走势和成交活跃度的模式。
2. **自回归预训练**：在 token 序列上训练大规模 Transformer，作为各种量化任务的统一模型。

## 模型规格

| 模型 | Tokenizer | 上下文长度 | 参数 | 开源 |
|---|---|---|---|---|
| Kronos-mini | Kronos-Tokenizer-**2k** | **2048** | 4.1M | ✅ |
| Kronos-small | Kronos-Tokenizer-base | 512 | 24.7M | ✅ |
| Kronos-base | Kronos-Tokenizer-base | 512 | 102.3M | ✅ |
| Kronos-large | Kronos-Tokenizer-base | 512 | 499.2M | ❌ |

⚠️ 来源 1 只列了参数，没写 **mini 要配不同的分词器（Tokenizer-2k），上下文是 2048**。照它给的 base tokenizer 代码去加载 mini 会对不上。

## 用法（来源 2 和 README 一致）

```python
from model import Kronos, KronosTokenizer, KronosPredictor   # 先 clone 仓库，pip install -r requirements.txt（Python 3.10+）
import pandas as pd

tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
model = Kronos.from_pretrained("NeoQuasar/Kronos-small")
predictor = KronosPredictor(model, tokenizer, max_context=512)   # 超出 512 的历史会被自动截断

df = pd.read_csv("./data/XSHG_5min_600977.csv"); df['timestamps'] = pd.to_datetime(df['timestamps'])
lookback, pred_len = 400, 120
x_df = df.loc[:lookback-1, ['open','high','low','close','volume','amount']]   # 必须有 OHLC，volume/amount 可选，缺失自动补零
x_ts = df.loc[:lookback-1, 'timestamps']; y_ts = df.loc[lookback:lookback+pred_len-1, 'timestamps']
pred_df = predictor.predict(df=x_df, x_timestamp=x_ts, y_timestamp=y_ts, pred_len=pred_len,
                            T=1.0, top_p=0.9, sample_count=1)   # 概率采样；sample_count>1 会生成多条路径再取平均
```

- `predict_batch()`：GPU 并行预测多个标的或多个时段，要求所有序列的 lookback 和 pred_len 一致。
- **微调**：基于 Qlib（`pip install pyqlib`，需要自己按官方指南准备好本地 A 股日频数据）。配置 `finetune/config.py` 后，依次做数据预处理、用 torchrun 先后微调 Tokenizer 和 Predictor（支持多卡）、用 `finetune/qlib_test.py` 做 Top-K 策略回测。

## 论文结论（摘要原文）

- 基准数据集上，价格序列预测的 **RankIC 比最强 TSFM 提升 93%，比最强的非预训练基线提升 87%**。
- 波动率预测的 **MAE 低 9%**。
- 合成 K 线的生成保真度提升 **22%**。
- 预训练语料：**45 家全球交易所、超过 120 亿条 K 线记录**。

## 核对与提醒（2026-12-19）

- ✅ 仓库、MIT 协议、四档参数和上下文、45 家交易所、AAAI 2026、在线 Demo、Qlib 微调流程，都和 README 一致。来源 2 标题说「49k star」，收藏时约 5.03 万。
- ℹ️ **不是新项目**：2025-07 建仓，2025-08 论文上线，仓库最后一次推送在 2026-04。两篇公众号都是推荐稿，没有作者自己的实测结果。
- ⚠️ **README 自带免责声明**：微调和回测流程「只是演示，不是可投入生产的量化交易系统」。要得到稳定的 Alpha，还需要组合优化、风险因子中性化等步骤。两篇文章都转述了这一点。
- ℹ️ 两个提醒：一是论文里的提升是相对其他模型的 RankIC 和 MAE 改善，不等于扣除成本后能赚钱；二是 Demo 是概率采样的单条或平均路径，看着像「预测未来 24 小时走势」，实际不确定性很大。
