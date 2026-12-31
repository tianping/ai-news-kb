# 全体起立！AMD 把大模型 API 免费了：Token Factory 上线，每天刷新免费额度

- **来源**：积木，好奇心AI实战，2026-12-31，[原文链接](https://mp.weixin.qq.com/s/dirrwbMHkrXktNNkZhRYDg)
- **主题**：AMD 中国站 Token Factory 免费开放热门大模型 API，兼容 OpenAI 和 Anthropic 接口
- **关键词**：AMD Token Factory、免费 API、DeepSeek V4.1 Flash、Qwen4-35B-A3B、GLM-5.3-Flash、MiMo-V2.6-Flash

## 核心信息

AMD 中国站（developer.amd.com.cn）上线 Token Factory，把热门大模型 API 免费开放了。

- **不需要**买显卡、不需要本地部署
- 拿到 API Key，直接调用模型
- 免费额度每天北京时间零点刷新
- 不消耗原有的 GPU 算力积分
- 兼容 OpenAI 和 Anthropic 接口，Claude Code、Cherry Studio 等工具都能接入

## 可用模型（截至文章发布时）

- DeepSeek V4.1 Flash
- Qwen4-35B-A3B
- GLM-5.3-Flash
- 小米 MiMo-V2.6-Flash

## 上手步骤

1. 打开 [https://developer.amd.com.cn/radeon/tokenfactory](https://developer.amd.com.cn/radeon/tokenfactory)
2. 登录并完成审核，进入 Token Factory，复制 API Key

**Cherry Studio 接入（OpenAI 兼容）：**
- 类型：OpenAI 兼容
- API 地址：`https://developer.amd.com.cn/radeon/api/v1`
- 密钥：AMD API Key
- 模型 ID 示例：`DeepSeek-V4.1-Flash`

**Claude Code 接入（Anthropic 接口）：**
- `ANTHROPIC_BASE_URL`：`https://developer.amd.com.cn/radeon/api`
- 密钥：AMD API Key
- 模型指定 Token Factory 目录里的模型 ID

## 适用场景

- 开发 AI Agent
- 测试自动化工作流
- 跑自动化脚本（多了一个每天刷新的免费额度选择，省一点是一点）

## 本库相关笔记

- [免费 API！DeepSeek V4 Flash 还能白嫖，AMD 日送 $10](01-models/2026-08-17-deepseek-v4-flash-amd-free-api.md) — 早期 AMD Token Factory 日送 $10 额度版，本文是升级后完全免费版
- [DeepSeek 涨价后免费模型 API 盘点](01-models/2026-08-20-deepseek-free-api-alternatives.md)
- [商汤 Token Plan + AMD GPU Cloud 双渠道，含接入参数与使用建议](01-models/2026-08-20-deepseek-free-api-alternatives.md)

## 数据核实（2026-12-31）

- AMD Token Factory 中国站存在 ✅（web_search 核实：aifree.dev、modelscope.cn、llmmodels.org 均有收录）
- 模型目录 ✅：DeepSeek-V4.1-Flash、GLM-5.3-Flash、MiMo-V2.6-Flash 均在 llmmodels.org 的 AMD 列表中出现；Qwen4-35B-A3B 未见于核实来源，标注为「文章所述」
- 免费额度每天零点刷新、不消耗 GPU 算力积分：来自文章自述，未找到 AMD 官方说明页
- OpenAI 兼容接口地址 `https://developer.amd.com.cn/radeon/api/v1` 和 Anthropic 接口地址 `https://developer.amd.com.cn/radeon/api`：来自文章，未独立核实
- 本库已有 2026-08 的 AMD 免费 API 笔记（日送 $10），本文是 Token Factory 完全免费版的新进展，非同一批
