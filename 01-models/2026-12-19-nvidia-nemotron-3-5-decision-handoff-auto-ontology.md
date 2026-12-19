# 英伟达同周三篇企业 Agent 方案：Nemotron 3.5 Decision 8B 微调做金融新闻分类（54.9%→91.8%）、Switchyard 大小模型交接省 44.2%、Auto-Ontology 业务本体（小明的AI财金星球 + 原文核对）

- **收藏日期**：2026-12-19
- **来源**：微信公众号「小明的AI财金星球」（作者：清华小明），2026-12-18
- **原标题**：英伟达新出金融决策神器！准确率飙到91.8%，Agent成本直接砍掉44.2%！
- **URL**：https://mp.weixin.qq.com/s/LYEFQ9aVCEbGgPBtOAAI8Q
- **一手来源**（2026-12-17）：
  1. NVIDIA 技术博客 [Fine-Tune NVIDIA Nemotron 3.5 Decision with PyTorch](https://developer.nvidia.com/blog/fine-tune-nvidia-nemotron-3-5-decision-with-pytorch/)
  2. Hugging Face 博客 [Fine-Tuning NVIDIA Nemotron 3.5 Decision for Model Handoff in Agents](https://huggingface.co/blog/nvidia/nemotron-decide-handoff)
  3. NVIDIA 技术博客 [Ground Agents in Business Context with NVIDIA Auto-Ontology](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)
- **模型和代码**：HF `nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16` / `-NVFP4` · GitHub [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)（Apache-2.0，2026-04 建仓，约 2.06 万 star）· [NVIDIA/auto-ontology-eval](https://github.com/NVIDIA/auto-ontology-eval)（Apache-2.0）
- **分类**：01 模型 / 小模型决策 + Agent 路由 + Text-to-SQL
- **相关**：[Kronos 金融 K 线基础模型](2026-12-19-kronos-financial-kline-foundation-model.md) · [Claude Code 四种 Agent 模式](../02-tools/2026-11-19-claude-code-four-agent-modes.md)
- **性质**：编译稿，文末要求关注公众号才能「领取原文件」（引流）。原文件其实就是上面三篇公开博客。

> 一句话：三篇其实是一个思路，**别拿最贵的大模型干所有事**。第一，固定类别的判断（新闻打标、合规初筛）交给 8B 的 Nemotron 3.5 Decision，一次前向就给出各类别的概率，微调后又准又校准得好。第二，编码 Agent 让强模型先探明方向，再由 8B 决策模型判断「何时可以交给便宜模型收尾」，省下约四成 API 费。第三，问企业数据时，先用 Auto-Ontology 把库表整理成经过专家认证的业务本体（指标口径），Agent 就不会写出语法正确、口径却错的 SQL。

## 一、Nemotron 3.5 Decision：8B 单次前向的分类和打分模型

- 输入一段背景、一个问题和所有候选项的文字描述，**一次前向传播**就输出每个候选项的概率，不用逐字生成。
- **金融新闻实验**：合成数据集 FinHeadlineMix，35 个金融事件类别（盈利超预期、指引修正、网络安全事故等）。训练集 189,990 条、验证集 10,000 条、测试集 10,151 条，标签由 Nemotron 3 Super 生成，相当于把大模型的判断蒸馏进 8B。
- **硬件和配方**：1 个 GB200 NVL72 计算托盘（4 颗 Blackwell GPU）。
  - LoRA（DDP）：lr 3e-4，rank 32，alpha 64，全局 batch 768，1 个 epoch 用时 1:56:44。
  - 全量微调（FSDP2，冻结词嵌入和输出头）：lr 5e-6，用时 1:36:58。
  - 共处理约 2.62 亿训练 token。
- **测试集结果**：

| 指标 | 基座 | LoRA | 全量 |
|---|---|---|---|
| 准确率 | 54.90% | 91.80% | 91.63% |
| Macro F1 | 54.96% | 80.92% | 81.35% |
| ECE（期望校准误差） | 39.91% | 0.54% | 0.48% |
| NLL | 2.92 | 约 0.21 | 约 0.21 |

  ECE 低，意思是模型说 90% 的时候，实际也大约对九成。

## 二、Switchyard：强模型开局、8B 判断交接、便宜模型收尾

- **机制**：强模型每做完一轮工具调用，Switchyard 就把任务目标和截至当时的完整历史（最多 128K）交给 Nemotron 3.5 Decision，让它在 `NOT_READY`（还没摸清，强模型继续）和 `READY`（障碍已扫清，交给便宜模型）之间打分。**单向交接**，交出去就不再收回。思路来自 NVIDIA Research 的 AgentBaton。
- **训练数据**：在 1,338 个 SWE-rebench 任务上收集了 1,727 条轨迹（含多种模型和 harness，成功和失败的都有）。由更大的教师模型复盘每条轨迹，标出「最早可以安全交接」的那一轮：之前的轮次标 NOT_READY，之后的标 READY，每个样本只看截至当轮的历史。共得到 9.8 万多条决策，过滤并平衡后留下 52,260 条训练样本。用 LoRA 微调（rank 16、alpha 32、lr 1e-5）。
- **验证集**：与教师标注的一致率从 76.00% 提升到 86.95%；教师标 NOT_READY 时模型误判 READY（过早交接）的比例从 21.9% 降到 14.4%。
- **Terminal-Bench 2.1（89 个任务，阈值 0.5）**：微调后，Switchyard 的解决率从 74.16%（基座决策模型）升到 78.65%。和强模型单独跑完相比：**解决约 70 题对 69 题，NVIDIA 明确说当作持平**；**每轮完整跑一遍（per pass，89 个任务合计）的执行模型 API 费用从 51.58 美元降到 28.79 美元，降 44.2%**。案例：fix-git 任务里，强模型用 `git reflog` 找回丢失的提交后交接，便宜模型解决合并冲突，单次从 0.22 美元降到 0.08 美元。
- **DeepSWE 1.1（113 个任务，阈值 0.5–0.9 五档）**：阈值 0.9 时，解决率 66.08%，比强模型单跑（69.03%）**低 2.95 个百分点**，执行费用降 39.0%（101.16 → 61.69 美元）；便宜模型承担了 72.9% 的编码请求，只花了 15.4% 的费用。代价是：阈值越高，决策模型调用越多（每任务 12.1 → 22.3 次），输入 token 也越多（26.1 万 → 73.3 万），中位交接轮次从第 12 轮推迟到第 20 轮。
- **官方提醒**：READY 分数是「要在你自己的负载上调的阈值，**不是**校准过的正确率」。上线前要多试几档阈值。

## 三、Auto-Ontology：给 Agent 一层经过认证的业务口径

- **要解决的问题**：只给 Agent 看表结构，它能写出语法正确的 SQL，但「营收」「活跃客户」该怎么算，销售和财务口径不一致，结果答非所问。
- **四个独立工具包**（属于 NVIDIA Agent Knowledge Foundation）：
  1. **Build**：读取表结构、主键、历史 SQL 和文档，自动生成实体、关系、指标口径的草案，交给业务专家审定；
  2. **Answer**：通过 MCP 或 REST 把认证后的本体提供给 Agent，回答时附上底层 SQL 和执行步骤；
  3. **Evaluate**：同一问题跑两遍，一遍只给表结构，一遍加本体，量化本体修好了多少题；
  4. **Exchange**：导出成 YAML，在数据目录、数仓和 Agent 应用之间迁移。
- **示例**（Wide World Importers 库）：问「2015 年 6 月宾夕法尼亚州某款寿司造型 U 盘的营收」，Agent 串联发票明细、客户、城市、州四张表，算出 588.80 美元并给出 SQL。追问 ROAS 时，Agent 在本体里查不到广告费用，就如实说没有这个指标，并问要不要改用营收，不会硬编。
- **联动案例**：供应链断供接 cuOpt 做重新分配，金融研报接 Nemotron Retriever 查 SEC 8-K，医疗账单接 Kumo 预测 90 天内的高风险机构。
- **榜单**（搭配 Claude Opus 5.5）：BIRD-Interact 成功率 24.9%，排第 2（只给表结构的基线 12.2%）；BEAVER 执行准确率 14.1%，排第 1（基线 7.0%）。eval 工具默认两组都用 `claude-opus-5-5`。

## 核对与更正（2026-12-19）

- ✅ 三篇一手博客都是 12-17 发布，原文的绝大多数数字和原文一致：54.90→91.80/91.63、ECE 0.54/0.48、两种微调的用时、1,727 条轨迹、52,260 条样本、76.00→86.95、21.9→14.4、44.2%、51.58→28.79、78.65%、39.0%、72.9%/15.4%、0.22→0.08、24.9% 第 2、14.1% 第 1。
- ⚠️ **「平均每轮花费从 51.58 降到 28.79」口径写错了**：原文是「per pass」，指 89 个任务完整跑一遍的总花费，不是「每轮」。
- ⚠️ **「解决率小幅反超强模型」是夸大**：70 题对 69 题（78.65% 对 77.53%），NVIDIA 原文明说「运行次数少，一题之差视为持平」。DeepSWE 上交接策略还**低了** 2.95 个百分点。
- ⚠️ **首屏写成「BIRDS 榜单」**，应为 **BIRD-Interact**（交互式数据库问答）。
- ℹ️ **Auto-Ontology 不是新开源的**：GitHub 仓库 2026-04 就建了，已有约 2.06 万 star。12-17 发的是新博客和榜单成绩。「Apache Ossie 标准」这一说法未核实。
- ℹ️ 金融分类实验用的是**合成**新闻、**大模型生成**的标签，91.8% 衡量的是「和 Nemotron 3 Super 的判断一致」，不是和人工标注或真实市场影响一致。
- ℹ️ 原文结尾三条「落地军规」是作者自己的引申，英伟达博客没这么说。
