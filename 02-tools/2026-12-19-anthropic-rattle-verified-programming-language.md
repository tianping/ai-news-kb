# Anthropic 开源 Rattle：代码带着证明一起发布、一路验证到 x86 机器码的新编程语言（新智元 + 仓库核对）

- **收藏日期**：2026-12-19
- **来源**：微信公众号「新智元」（作者：ASI启示录），2026-12-18 23:12
- **原标题**：Anthropic开源AI新编程语言Rattle！Rust作者看呆了
- **URL**：https://mp.weixin.qq.com/s/74AoO0GUjsTNiG9hidGj0Q
- **项目**：[anthropics/rattle](https://github.com/anthropics/rattle)（Apache-2.0，2026-12-17 建仓，收藏时约 1.6 万 star / 975 fork，仓库约 151 MB）
- **分类**：02 工具与产品 / 编程语言 / 形式化验证
- **状态**：Research preview，**官方声明不维护、不接受贡献**

> 一句话：Rattle 是 Anthropic 发布的一门 Rust 风格系统编程语言。程序带着规格（contract）和证明一起写，编译器把证明一路检查到生成的 x86-64 Linux 可执行文件；设计目标是让 AI 写的大量代码不用人逐行审，只审规格。

## 是谁做的

- 主创 Sujay Jayakar（前 Convex 联合创始人），与 Ben Driscoll、Rohan Yadav 三人。Jayakar 在 X 上说提前放出来是为了「分享想法、征求社区反馈」。
- 仓库目前只有一个 committer（据 XiaoHu.AI 报道）。

## 仓库里有什么

| 目录 | 内容 |
|---|---|
| `rattle/` | 语言与编译器，附 GUIDE、THREAT_MODEL 等文档 |
| `antt/` | 自研证明系统 AnTT（证明检查内核 + elaborator） |
| `x86-model/` | x86 处理器和 Linux 进程的形式化模型（Lean 与 AnTT 两版） |
| `skills/` | 两个 Agent Skills 格式的技能，可直接拷进 Claude Code 等工具 |
| `AGENTS.md` / `CLAUDE.md` | 给 AI 代理的仓库约定 |

## 三个设计目标（README 原话的意思）

1. **编译快**：*目标*是 debug 构建比 Rust 快 10 倍；增量模式下从修改到出二进制不到 100ms。原文说「快了整整 10 倍」，写成了已实现，其实是目标。
2. **二进制快**：表达力与 Rust 相当，适合 OS 内核、驱动、语言运行时、分布式系统。自带**完全验证、自举的 O3 后端**，性能和 LLVM O3 有得一比。
3. **可完全验证**：MIR（编译器中间表示）有完整的形式语义，函数的 contract 被提升为 MIR 上的证明义务。各个后端都要证明自己保持语义，一路降到 x86 Linux 可执行文件。

## 演示（Demos）

**Rattle 程序**
- **验证过的小编译器**：把一个表达式小语言编译到 x86。规格就是一个解释器，定理只有一行：Linux 加载并运行它产出的字节，打印结果和解释器一致。
- **验证过的 zlib 解压**：三种实现满足同一份 500 行规格，连内联 AVX-512 汇编都证了。在 42 个没拿来调优的公开文件上，整文件解压约为 libdeflate 的 **1.5 倍**速度；libdeflate 是这次初步测试里最快的未验证库。原文给的 1880 vs 1179 MiB/s（1.59×）是图里的读数，README 文字写的是「约 1.5×」。对比对象还有 zlib、zlib-ng、zlib-rs、miniz_oxide、ISA-L 和 lean-zip。只在 AMD Zen 5 上调过优，不支持流式和预设字典，官方明确说「不是要宣称这是最好的 zlib」。
- **验证过的光线追踪器**：从实数上的物理（规格被证明收敛到渲染方程）一路证到浮点、SIMD 和多线程。
  - 与 Intel Embree 4.4 对比：百万级球体和立方体的大场景，用时是 Embree 的 **0.9–1.0 倍**；小场景是 **1.2–1.6 倍**（更慢）。测量用的是较早版本的编译器，各次运行之间波动约 10%。
  - 五个场景与 Embree 渲染结果的每通道平均绝对差在 0.001（stairs）到 1.9（hall）/255 之间。
  - 补证明条件时顺带查出 demo 场景自己的小 bug：town 有 64 处不同颜色形状共面（z-fighting），hall 有 675 个形状在某个颜色通道上全反射。之后又写了一个经过证明的场景检查器。

**AnTT 证明系统**
- 把 Lean Mathlib 几乎整个翻译成 AnTT 库，**23 万多条定理**都检查通过。
- 把一份已有的 Lean 广义黎曼猜想（GRH）证明翻译成 1.4 GB 的 AnTT 证明项并检查通过。这份证明基于 Levent Alpöge 与 Claude 合作的工作，README 特别注明**尚未经过同行评审**。

**形式化 x86 模型**（可执行，跑在 Lean 里）
- Linux 7.0 从复位启动到 shell，4 个处理器，5200 万步，约 **9 分钟**（Sapphire Rapids 服务器）。也能在虚拟机里再启一层 Linux。
- 用户态跑通了 GCC、Python、带 JIT 的 Java、nginx、Doom（画 70 帧，2.5 亿步，约 15 分钟）。Lean 本身也能跑在模型上，并在上面检查一个关于这个模型的证明。

## 信任边界（原文没讲清的部分）

原文说「只要能通过编译，就从数学上保证零崩溃」「绝对不可能出现意料之外的错误」，**说过头了**。按 README 和 THREAT_MODEL.md：

- **前端是被信任的**：证明是关于 MIR 的。从源码降到 MIR 这一步，或者读取 contract 时如果有 bug，验证的就是错的程序或错的命题。
- **证明止步于 x86/Linux 的模型**：模型和真实硬件、内核是否一致，靠测试而不是证明。还假设处理器和内核没有 bug、没挂调试器、没人通过 `/proc` 改写内存。
- **AnTT 内核和 elaborator 都是新写的**，「没有任何人逐行读过内核」。原文这句属实，说的是内核，不是整个系统。
- **资源耗尽不算违约**：栈、堆、线程用完照样会 abort。后端定理允许任何调用处栈溢出，所以证明不保证程序能往前跑。
- 运行的 `rattle` 可执行文件本身没被验证，只验证了后端源码；它的自举过程和链接的 AnTT、musl 库都在信任基里。
- 目前只支持 x86-64 Linux（无 glibc），只能验证单个用户态进程。

## 和 AI 写代码的关系

- 定位：让 Agent 去写证明和实现，人只审规格。README 的说法是，即使证明作者「粗心或想走捷径」，也能信任程序：证明里不能留洞、不能自加公理，规格不能依赖 `proofs/` 目录。
- 仓库自带给 AI 用的 skill。原文提到其中有「防偷懒」规矩：比如不准为了过关偷偷放松题目要求，不准塞一行 `proved = False` 假装证过。
- **Steve Klabnik**（《The Rust Programming Language》作者之一，正在做自己的语言 Rue）在 X 上说：「Oh man I've been building like 80% the same as this」。原文的引述属实。
- 原文的延伸观点（终结人肉审代码、用 Token 重写全世界基础软件、Claude 生态护城河、加速 RSI）是**公众号编辑部的发挥**，不是官方表述。

## 数据核实（2026-12-19）

| 原文说法 | 核对结果 |
|---|---|
| Anthropic 官方仓库、已开源 | ✅ `anthropics/rattle`，Apache-2.0，12-17 建仓 |
| 151MB 源码 | ✅ GitHub 显示仓库约 151 MB；「7 万多个文件」未核 |
| 比 Rust 编译快 10 倍、100ms | ⚠️ README 写的是「aims for」，属于目标 |
| 性能比肩 LLVM O3 | ✅ README 原话「competitive with LLVM O3」 |
| zlib 达到 libdeflate 的 1.59 倍 | ⚠️ README 文字写「约 1.5×」，1.59 是图上读数 |
| 比 Embree 快 10% | ⚠️ 挑了最好的情况：大场景用时 0.9–1.0×，小场景慢 1.2–1.6× |
| 23 万条定理、1.4GB GRH 证明 | ✅ 但 GRH 证明尚未经同行评审 |
| 9 分钟启动 4 核 Linux 7.0、Doom 70 帧 | ✅ x86-examples 表格一致 |
| 内核「没有人逐行读过」 | ✅ THREAT_MODEL 原话，指 AnTT 内核 |
| 编译通过即零崩溃 | ❌ 前端被信任、资源耗尽可 abort、证明止于模型 |
| Klabnik「80% 一样」 | ✅ X 原帖 |

其他报道：India Today、HackerNoon、36氪英文版、XiaoHu.AI（均为 2026-12-18/19）。
