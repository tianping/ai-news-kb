# VoiceStudio：在自己电脑上做声音克隆、配音和转写，但默认模型不能商用（GitHub宝典 + 仓库核对）

- **收藏日期**：2026-12-27
- **来源**：微信公众号「GitHub宝典」，2026-12-11
- **原标题**：再见 ElevenLabs，一个神级声音克隆工具！
- **URL**：https://mp.weixin.qq.com/s/6TzKe9cTpsAjXxM-Q9czrg
- **追加来源**：公众号「Github开源项目优选」，2026-12-27，《135k star！…VoiceStudio 上手》，https://mp.weixin.qq.com/s/tSa2Zae6cFoxgNQEhz5t3g （2026-12-28 并入安装步骤）
- **仓库**：https://github.com/debpalash/VoiceStudio （软件 AGPL-3.0，136,525 Star，稳定版 v0.6.3，2026-12-24）
- **官网**：https://voicestudio.sh
- **标签**：#声音克隆 #TTS #视频配音 #语音转文字 #本地部署
- **相关**：[Concat 开源剪辑器](2026-11-22-concat-open-source-video-editor-mcp.md) · [Remotion MG 动画提示词卡](2026-12-27-remotion-mg-animation-prompt-cards.md)

> 一句话：把克隆声音、设计音色、视频翻译配音、语音转文字、有声书放进一个本地软件，不用账号，也不按字数收费。

## ❗先看这条：免费不等于能商用

原文把它推荐给自媒体，却没提**默认模型 OmniVoice 的权重是 CC-BY-NC 许可，只能非商用**。

- 软件本身可以商用（遵守 AGPL-3.0），但**模型另有许可**
- 接广告、带货、付费课程、客户项目都可能算商用
- 买付费的 Pro 版也**不包含**模型的商用授权，官方说明里写得很清楚
- 要商用，先在软件的模型管理器里换一个许可允许商用的模型，并逐个确认

个人学习、非营利教学通常风险较低，但仍要以许可原文为准。

## 能做什么

- **声音克隆**：一段清晰录音即可。软件界面建议 5–15 秒，模型说明建议 3–10 秒，太长反而可能变差
- **音色设计**：用文字描述年龄、性别、口音，生成新声音
- **视频配音**：翻译后按原视频时间对齐
- **转写和听写**：本地语音转文字
- **有声书和多角色故事**
- **自动化**：本地接口和 MCP，可让 Agent 调用

## 中文效果相关

- 支持普通话，也能指定四川话、陕西话等方言口音
- 多音字读错时，可用带声调的拼音纠正
- 音色设计主要用中文和英文训练，这两种语言最稳
- **跨语言会带口音**：用中文录音克隆后说英文，会有中文口音。想要地道英文，就用英文录音当参考
- 「646 种语言」是支持范围，小语种质量不一定稳定

## 安装

选**稳定版**，不要选 beta。命令已对照官方 README。

**最简单：下载安装包**
- Windows 10/11：[微软商店](https://apps.microsoft.com/detail/9PDMFM4FG106)，或[发布页](https://github.com/debpalash/VoiceStudio/releases/latest)的 `.exe`。约需 10 GB 空闲磁盘
- Mac：发布页的 `.dmg`，拖进「应用程序」。需要 Apple 芯片和 macOS 13.3 以上；Intel Mac 只能连接另一台电脑
- Ubuntu / Debian：发布页的 `.deb`；其他 Linux 用 AppImage

**用命令安装**

```bash
# Mac（Homebrew）
brew tap debpalash/tap
brew trust --cask debpalash/tap/voicestudio
brew install --cask debpalash/tap/voicestudio

# Mac 或 Linux 一键脚本
curl -fsSL https://voicestudio.sh/install | sh

# 卸载，保留数据
curl -fsSL https://voicestudio.sh/install | sh -s -- --uninstall
```

```powershell
# Windows PowerShell
irm https://voicestudio.sh/install.ps1 | iex
```

一键脚本会直接运行网上下载的代码，不放心就用安装包。

**Docker（无界面服务器，CPU）**

```bash
export OMNIVOICE_API_KEY="$(openssl rand -hex 32)"
docker run -d --name omnivoice \
  -p 127.0.0.1:3900:3900 \
  -e OMNIVOICE_API_KEY \
  -e OMNIVOICE_DATA_DIR=/app/omnivoice_data \
  -v omnivoice-data:/app/omnivoice_data \
  ghcr.io/debpalash/voicestudio:stable
printf 'API key: %s\n' "$OMNIVOICE_API_KEY"
```

然后打开 http://localhost:3900 ，填入上面显示的密钥。

**让 Claude Code / Codex 代装**

```text
Install the VoiceStudio app on this device and verify it works, following https://github.com/debpalash/VoiceStudio/blob/main/docs/install/agent.md
```

**常见问题**
- Mac 提示「已损坏，无法打开」：是系统安全拦截，不是文件坏了，按[官方说明](https://github.com/debpalash/VoiceStudio/blob/main/docs/install/macos.md#gatekeeper-quarantine)处理
- 没有显卡也能用，只是更慢
- 手机版（Android 10+、iOS 17+）目前是预览版

## 第一次使用

1. 打开「声音克隆」，选一个现成声音，或添加一段干净的录音
2. 输入文字，点生成
3. 软件会先询问是否下载模型。**这时看清模型的许可和大小**，再同意

## 隐私和合规

- 核心功能在本机处理，不必上传音频。首次使用要联网下载模型
- 首次运行可能询问是否发送使用统计，不同意就保持关闭
- 局域网共享的 MCP 访问默认开启，由 PIN 码保护；不共享就不要打开局域网共享
- **只克隆自己的，或已获明确同意的声音**。冒充他人可能违法
- 发布 AI 配音内容时注明是合成的，部分平台有强制要求

## 防诈骗提醒

十秒左右的录音就能克隆声音。家人之间可以约定一个暗号，**接到「亲人」急着要钱的电话，先挂断再打原号码确认**。

## 核对结果

- ✅ 仓库真实，星数从原文的 12.5 万涨到约 13.7 万
- ✅ 本地运行、无需账号、646 种语言、多引擎、MCP：与仓库说明一致
- ❗GitHub宝典一文漏掉默认模型的非商用限制；「Github开源项目优选」一文写明了
- ⚠️ 「神级」「替代 ElevenLabs」是宣传说法，没有看到同条件的音质对比
- 我没有安装，也没有试听

**资料**：[OmniVoice 模型](https://github.com/k2-fsa/OmniVoice) · [模型许可说明](https://huggingface.co/k2-fsa/OmniVoice) · [隐私说明](https://github.com/debpalash/VoiceStudio/blob/main/docs/electron-privacy.md)
