# macOS 27 终端自带本地大模型命令 fm：免费离线，适合摘要提取，4096 token 上限（极客精研社 + 核对）

- **收藏日期**：2026-12-15
- **来源**：微信公众号「极客精研社」，2026-11-20
- **原标题**：升级 macOS 27 后，终端里悄悄多了个自带的本地大模型
- **URL**：https://mp.weixin.qq.com/s/CA5RQScfSXhdx-4SIBTpcA
- **官方**：WWDC26 Session 334「Build AI-powered scripts with the fm CLI and Python SDK」https://developer.apple.com/videos/play/wwdc2026/334/
- **实测参考**：https://mac.install.guide/terminal/fm-command （macOS 27.0 build 26A428，2026-09）
- **分类**：02 工具与产品

## 一句话

macOS 27 预装了 `/usr/bin/fm`，把 Apple Intelligence 背后的端侧 Foundation Model（约 30 亿参数）接进终端：不用账号、不用 API Key、断网能跑、不花钱。适合摘要、提取、分类、改写这类「给它一段文字、让它变换」的小活，不适合写代码、做数学、推理或问常识。

## 上手

```bash
sudo fm license     # 只需一次，同意许可（对本机所有用户生效）；不同意的话 fm 什么都不做
fm available        # 确认本机模型就绪
fm respond "你的问题"
```

- 只支持 Apple Silicon + macOS 27（Golden Gate），macOS 26 及以前没有，也没有单独下载

## 子命令

- `respond`：单次提问；`-i` / `--instructions` 指定指令
- `chat`：交互式对话，会话存在 `~/.fm/sessions/`，`fm chat --continue` 接着上次、`--resume <名字>` 打开指定会话
- `schema`：生成 JSON Schema，例 `fm schema object --name Person --string name --int age`，再用 `--schema` 约束输出成结构化 JSON
- `count-tokens`：计算一段文本占多少 token（原文写成 `token-count`，实测帮助列表里是 `count-tokens`）
- `serve`：在本地起一个兼容 OpenAI Chat Completions 格式的 HTTP 服务（端口或 Unix socket），现成工具改 Base URL 就能接
- `license`、`available`
- 另有 Python SDK

## 实用用法

- **管道处理本地文件**：`cat notes.txt | fm respond -i "把这个总结一下"`，数据不出本机，适合塞进脚本、定时任务处理内部文档和私人笔记
- **强制结构化 JSON**：用 `fm schema` 生成定义再 `--schema` 传入，避免模型多回一句「好的，以下是结果」把解析搞崩
- **当轻量本地接口**：`fm serve` 后把编辑器插件、快捷指令的 Base URL 指向 localhost

## 限制

- **上下文只有 4,096 token**，指令、提示词和回答合并计算；长文档或几百行代码就会超
- 苹果自己的文档说：别用它写代码、做数学和逻辑推理，也别指望它懂世界知识
- mac.install.guide 实测：拿 5 个真实的新手终端问题问它，两轮都没有一个完全答对——编造不存在的 `brew update-all` 用法、说 Homebrew 是 macOS 默认安装的、问最新 macOS 版本一次答 Sonoma 一次答 Monterey；但让它总结一篇文章、给文件打标签都做得准确
- 内存占用小：空闲时很少，生成回答时约 650 MB

## 原文的出入

- **私有云模型 pcc**：原文说 fm 的模型列表里有 `system`（本地）和 `pcc`（苹果私有云计算），切到 pcc 就不是纯离线、会有配额。实测资料显示：苹果在 WWDC26 演示过 `--model pcc`，但 **macOS 27.0 里还没有**，目前唯一可用的是 `system`，`fm respond --help` 也不列其他模型，可能后续更新加入
- **`quota-usage` 子命令**：原文列了，我找到的实测帮助列表（available、chat、count-tokens、license、respond、schema、serve）里没有，可能对应尚未上线的 pcc，未核实
- **`token-count`**：应为 `count-tokens`
- 原文批评营销号「所有 M1 以上都能零门槛离线白嫖」说法笼统，这一点是对的：要先 `fm available` 确认模型就绪

## 数据核实（2026-12-15）

- ✅ fm 是 macOS 27 预装的 Foundation Models 命令行工具，WWDC26 Session 334 发布（Apple Developer 视频页）
- ✅ 4,096 token 上限（指令 + 提示 + 回答合计）、约 30 亿参数、只限 Apple Silicon、需 `sudo fm license`、会话存 `~/.fm/sessions/`、`fm serve` 兼容 OpenAI 格式：mac.install.guide 实测
- ⚠️ 子命令名和 pcc 可用性与原文不符，见上；以本机 `fm --help` 为准
