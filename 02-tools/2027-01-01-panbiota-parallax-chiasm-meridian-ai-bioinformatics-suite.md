# 生信的天又塌了？！AI 大人脚踩 bcftools，拳打 DeepVariant，生撕 UMAP（PANBIOTA 23 工具 + web 核实）

- **来源**：循因缉药（星海领航员），2026-12-31，[原文链接](https://mp.weixin.qq.com/s/gsE0TXjdBCoXNPM7XG09jA)
- **主题**：前 Anthropic 研究员、Claude Science 开发者 Alexander (Alec) Tarashansky 宣布 PARALLAX 及 PANBIOTA 生信套件（23 个开源工具、16 个核心方法），由 AI 智能体蜂群（Gemini 4 Neon / Claude Fable 5.2 / OpenAI Astra）开发；PARALLAX 快 Foldseek 2.3 倍、CHIASM 碾压 DeepVariant/Sniffles/Clair3、MERIDIAN 130 万细胞降维 5.5 秒 vs UMAP 18.3 分钟，一张 H100 搞定
- **关键词**：PANBIOTA、PARALLAX、CHIASM、MERIDIAN、AI 生信工具、零调参、单细胞、变异检测、序列比对

## 核心人物与背景

- **Alexander (Alec) Tarashansky**：前 Anthropic 研究员，主导开发 **Claude Science**（Anthropic 的科学产品线）；现就职于 **OpenEvidence**
- 2026-07 Claude Science 发布会时曾在台上做 extended on-stage demo（Fast Company 报道）
- 2026-12-31 宣布 PARALLAX 及整个 PANBIOTA 套件

## PARALLAX：零调参结构-进化序列比对工具

- 面向**蛋白质和 DNA 序列**的远程同源检测与比对
- 多基准测试击败 DIAMOND、MMseqs2、NCBI BLAST+、Foldseek 等主流工具
- 相同硬件：冷启动端到端搜索比 **Foldseek 快 2.3 倍**，目标数据库索引构建快 **6 倍**
- 「零调参」（zero-tuning-knob）——不需要用户调任何参数
- 已上架 PyPI：`parallax-align`（支持 blastx/blastp/tblastn/tblastx 模式）

## PANBIOTA：23 工具、16 方法的 AI 蜂群开发生信套件

- **23 个开源工具、16 个核心方法**，GitHub：`openevidence/panbiota`
- **由 AI 智能体蜂群（swarm）开发**，据说同时使用：
  - Google Gemini 4 Neon
  - Anthropic Claude Fable 5.2
  - OpenAI Astra
- 核心 8 方法：Meniscus、MERIDIAN、FISSURE、Rheon、Fulcrum、Nomos、SOLSTICE、PARALLAX
- `pip install "panbiota[core-live]"` 一键安装
- MIT License，Copyright 2026 Alexander Tarashansky, OpenEvidence
- 单张 **NVIDIA H100 80GB** GPU 即可运行

### 重点工具

**CHIASM**（开源 C++ 工具，替代一整套 DNA 变异检测工具）：
- 处理短读长和长读长测序数据、SNP、indel、大型结构重排（SV）、非人类基因组、亲子三人组（Trios）
- 在 18 个未见过的数据集上（与 Genome in a Bottle 零重叠），以 **45 比 6 比 1** 领先顶尖深度学习检测工具
- 比专门的结构变异工具高出 **8.5 分**
- 相同 CPU 上运行速度快 **2.4 倍至 4.1 倍**
- SNP 分析几乎一边倒领先（Illumina 短读长、PacBio Revio 长读长、ONT 纳米孔都几乎毫无败绩），仅 indel 检测中 ONT 数据不理想
- **峰值内存仅 1.36GB**

**MERIDIAN**（单细胞数据分析「新神」）：
- 多尺度流形嵌入方法，同时保留局部关系（相似细胞）和整体结构（不同细胞群体）
- 接受 NumPy 数组、稀疏 CSR 矩阵、AnnData 对象、本地/HTTP 的 .pbx 文件，可直接嵌入 Scanpy/AnnData 工作流
- 1.198 亿细胞图谱（CELLxGENE 645 个数据集）降维仅需 **76 秒**
- 20 个未见真实数据集上测试 8 种工具，平均内存 **547MB**，平均时间 **1.3 秒**，「毫无例外，碾压式胜利」
- 130 万细胞测试集：MERIDIAN **5.5 秒** vs UMAP **18.3 分钟**

**STADIA**（序列比对组装软件，翻车案例）：
- Illumina 短读长测试中速度低于对比的其他软件
- 全基因组数据上内存使用远超老前辈
- 说明 AI 开发不是万能的，「这套玩法也不总是成功的」

## 循环观点

「还学什么生信、写什么代码……洗洗睡吧」——生信工具被 AI 全面碾压的可能性正在快速逼近，但新工具也需要在实际运行中发现问题并不断完善。好在有 AI 辅助，迭代速度前所未有地快。

## 数据核实（2027-01-01）

- **PANBIOTA 仓库真实存在** ✅：`github.com/openevidence/panbiota`（12-17 发布 v0.2.0，MIT License，Copyright Alexander Tarashansky / OpenEvidence）
- **PARALLAX PyPI 包** ✅：`parallax-align` v1.5.1，描述「Single-setting three-phase structural-evolutionary sequence aligner」
- **16 个核心方法、23 个工具** ✅：PyPI 描述「16 methods」、GitHub 确认 `pip install "panbiota[core-live]"` 核心 8 方法
- **NVIDIA H100 80GB GPU** ✅：PyPI 描述确认「a single NVIDIA H100 80 GB GPU」
- **CHIASM 45 比 6 比 1 / 8.5 分 / 2.4-4.1 倍**：文章引述 PANBIOTA 官方基准测试，未独立核实
- **MERIDIAN 76 秒 / 5.5 秒 vs UMAP 18.3 分钟 / 547MB / 1.3 秒**：文章引述官方测试，未独立核实
- **AI 蜂群同时使用 Gemini 4 Neon / Claude Fable 5.2 / OpenAI Astra**：文章引述，未独立核实具体模型名称
- **Alec 前 Anthropic 研究员 + Claude Science 开发者** ✅：Fast Company 2026-07 报道「Alexander Tarashansky led development of Claude Science product, did extended on-stage demo」
- **现就职 OpenEvidence** ✅：PANBIOTA 仓库归属 openevidence 组织
