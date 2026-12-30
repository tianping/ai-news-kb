# SolidWorks AI 自动建模三件套：建模 / 设计知识 / 交付验证三个 Skills 怎么选（公众号 + 仓库逐项核对）

- 来源：公众号（机械/CAD 类），《SolidWorks自动化建模必备！GitHub上值得收藏的3个AI Skills》，2026-12-29
- 原文链接：https://mp.weixin.qq.com/s/pg4Dq3U1ZqiPb6DeguBngQ
- 收录日期：2026-12-29
- 互链：[SolidWorks Agent 引擎（songchengtie/solidworks-agent，12-29 同批）](./2026-12-29-solidworks-agent-ai-cad-modeling-engine.md)

> 这篇是「选型指南」，把 GitHub 上 3 个 SolidWorks AI Skills 按**建模 / 设计辅助 / 交付验证**分工。与上一篇（solidworks-agent 单引擎推广稿）是同一赛道的互补视角——上一篇锁死了一个引擎，这篇给三层工作流。

## 三个项目（✅ 仓库已逐项核对）

| 项目 | 定位 | Stars（原文 vs 实际 12-29） | License | 创建 | 最近 push |
|---|---|---|---|---|---|
| **wzyn20051216/solidworks-automation-skill** | 自动建模主力：Skill+MCP+CAD Studio 三入口，能力检查/执行记录/错误恢复/结果验证 | 原文「约 2.3k」⚠️ 实际 **3730**（原文低估 40%） | MIT | 2026-03-17 | 2026-12-29（活跃） |
| **delancy827/solidworks-skills** | 设计知识包：solidworks-automation（API 经验）+ sw-designer（壁厚/圆角/工艺检查清单） | 原文「172」⚠️ 实际 **208** | MIT | 2026-05-30 | 2026-10-07 |
| **KidSkills/engineering-software-codex-skills**（solidworks-validated-delivery 模块） | 交付验证：文件存在/几何核对/体积检查/孔阵列/原生格式确认，API 失败时降级 STEP/STL | 原文「11」✅ 一致 | 无 license | 2026-06-14 | 2026-06-14（停更 6 个月） |

## 核心论点（原文观点，非事实）

- **分工而非叠加**：「设计任务分析 → 自动化建模 → 结果验证」三层，但原文自认「不能简单认为安装三个项目就可以自动完成所有环节」，仍需处理 Skill 调用规则、运行环境、接口兼容。
- **可靠性是关键差异**：主力项目不只看 API 返回成功，还核验特征重建与尺寸（例：带螺纹孔安装座要确认草图/拉伸/孔特征都建对、尺寸合规）；验证项目则是独立的「交前质检」。
- **STEP/STL ≠ 原生文件**：验证项目明确说降级产出的 STEP/STL 不等于有完整参数化特征树的 SLDPRT，交付要区分。

## ⚠️ 使用限制（原文已列）

- 依赖本机 Windows 下安装的 SolidWorks 与有效许可（COM API），**不能脱离 SolidWorks 独立生成原生模型**。
- 不同 SolidWorks 版本模板路径/API 参数/特征支持有差异，先跑简单模型再扩展。
- 科研/工程场景必须重点核对尺寸、几何完整性、参数化特征树与保存结果；按图纸/图片重建时要写明缺失尺寸与建模假设。

## 怎么看

- **原文 Stars 数过时**：主力项目实际 3730（不是 2.3k），说明这篇公众号写稿到收录间隔较长；收录时已按 12-29 实时值更正。
- **与 solidworks-agent 的区分**：`solidworks-agent`（songchengtie）主打**千件级大型装配体 + 国标出图**（v1.4.0、3 star）；`solidworks-automation-skill`（wzyn）主打**单件/通用 CAD 自动化的可靠性框架**（3730 star、MIT、活跃）。前者是「重型装配」引擎，后者是「通用建模」工具包，赛道不同。
- 三个项目里**只有 wzyn 一个还在活跃 push（12-29）**，delancy 停在 10-07、KidSkills 停在 6-14——选型时活跃度也是隐性指标。

## 数据核实（2026-12-29）

| 说法 | 核实结果 |
|---|---|
| wzyn 仓库 Stars「约 2.3k」 | ⚠️ 实际 3730（GitHub API 12-29），原文低估 |
| delancy Stars「172」 | ⚠️ 实际 208 |
| KidSkills Stars「11」 | ✅ 一致 |
| 三项目功能分工（建模/设计知识/验证） | ✅ 与仓库 README 描述一致 |
| 「不能脱离 SolidWorks 独立生成模型」 | ✅ 原文限制，与 COM API 机制一致 |

## 相关资料

- 仓库：[wzyn20051216/solidworks-automation-skill](https://github.com/wzyn20051216/solidworks-automation-skill) · [delancy827/solidworks-skills](https://github.com/delancy827/solidworks-skills) · [KidSkills/engineering-software-codex-skills](https://github.com/KidSkills/engineering-software-codex-skills)
- 同赛道引擎：[SolidWorks Agent（songchengtie）](./2026-12-29-solidworks-agent-ai-cad-modeling-engine.md)
