# Claude 桌面端上线 Quick Write：按住一个键说话，文字直接打进任何 App（新智元 + 对照官方公告核对）

- **收藏日期**：2026-12-18
- **来源**：微信公众号「新智元」（作者 ASI启示录），2026-12-18
- **原标题**：今天起，Claude要把电脑上的输入法送走了！
- **URL**：https://mp.weixin.qq.com/s/mMa6uf-nvgw7ZIkKRhA2Bg
- **官方**：更新日志 https://claude.com/changelog/dictate-with-quick-write · 公告《Talk instead of type》 https://claude.com/resources/articles/talk-instead-of-type · 帮助文档 https://support.claude.com/en/articles/18981055
- **分类**：02 工具与产品 / Claude / 语音输入
- **相关**：[Claude 上 CarPlay：车上用语音模式](2026-10-30-claude-carplay-voice-mode.md) · [Claude Duet 主动式智能体](2026-10-21-claude-duet-proactive-agent-opus-5-5.md)

> 一句话：2026-12-17，Anthropic 在 Claude 桌面端（Mac / Windows / Linux X11）推出 **Quick Write** 测试版：光标停在哪个 App 的输入框，按住快捷键说话，整理好的文字就直接打进去；也可以用第二个快捷键让 Claude 结合当前窗口内容替你起草回复。**免费档就能用。** 同时上线手机端实时同传、语音模式可派任务、更多语言。新智元的说法是「AI 语音输入法这条创业赛道被一个免费开关干爆了」。

## 怎么打开

Claude Desktop → **Settings → Desktop app → Quick write → 打开 Dictate anywhere**。Mac 上按提示授予「辅助功能」和「麦克风」权限。公司管理的电脑可能需要 IT 管理员放行。

## 三种用法

| 用法 | Mac | Windows / Linux | 说明 |
|---|---|---|---|
| **全局听写** | 按住右 Command | 按住右 Ctrl | 说完松手，文字打进光标处。默认「整理」口语：「咱们 3 点见，算了改 4 点」→「4 点见」；可关掉 Clean up dictation 改为逐字输出 |
| **代写 / 改稿** | 右 Command + 右 Option | 右 Ctrl + 右 Shift | 用大白话说意图，如「跟他说周四没问题，能不能改到下午 2 点」，Claude 读懂来信后起草完整回复，确认后点 Insert；也可以选中一段文字让它改短、改语气 |
| **静音指令框** | 按住右 Option | 按住右 Alt | 不方便出声时，在光标旁弹出小输入框打字下指令（缩短、改语气、对陌生内容弹出解释卡片） |

- **终端和密码框里不能用**；终端里说完的文字会进剪贴板，切过去 Ctrl+V 粘贴。
- 隐私：只在按住快捷键时监听，**不截屏**；需要读取你没选中的窗口内容时会先询问，除非你对该 App / 网站选了「始终允许」（注意：选了以后，之后弹出的其他邮件等内容也会被读取）。**音频不保存**，但请求和整理后的听写文本会作为文字保存；除非被标记做安全审查，否则不用于训练。

## 同一周的其他语音更新

- **语言**：听写从 23 种扩到 **60 种**，语音模式从 15 种扩到 **50 种**（全部套餐；英语以外为测试版）。
- **实时同传（Live Translation）**：两人共用一部手机，Claude 双向出声翻译，iPhone 和 Android，**Pro / Max / Ultra** 可用，支持全部 50 种语音模式语言。
- **语音模式可以派活**：比如「明天见客户，翻出前几次通话笔记帮我做套 PPT」，Claude 在后台做幻灯片、改表格，同时继续和你聊（Pro / Max / Ultra / Team）。
- **Claude Code 语音对话**：同一周早些时候在网页和桌面端上线测试版。

## 新智元引用的实测与对比

- 独立开发者 Kale 在 Windows 上测：听写上屏延迟 416 毫秒，比本地语音工具 Confab（512 毫秒）快；在代写模式下随口一句「看下那个语音流钩子，断连时重试 3 次」，Claude 读取窗口后扩写出一份含 5 条边界条件、775 个字符的需求文档。
- 官方 Claude Code 语音演示：一句「商品页加载太慢，帮我看看」，Claude 定位到 2.35 秒的评论阻塞，改 4 个文件，响应降到 0.044 秒。
- 对第三方的冲击：Wispr Flow、Typeless 等收费语音输入工具（文中称 Wispr Flow 月付 15 美元、Typeless 一年约 360 美元）被免费功能正面替代。
- **对比 OpenAI Skydive**：OpenAI 三天前（12-14）在 Mac 上推出语音控屏的 Skydive，要 ChatGPT Pro（每月 100–500 美元）、仅限 Mac、需要录屏和鼠标控制权；Anthropic 走轻量路线——免费、三大系统、不截屏不抢鼠标，只把字填进光标，发不发由你决定。

## 核对（2026-12-18）

**对得上的（官方更新日志和公告）：**
- 12-17 推出测试版；Mac、Windows、**Linux（仅 X11）**；**Free、Pro、Max、Ultra** 可用，**Team 和 Enterprise 暂不支持**；设置路径、Mac 右 Command / Windows 与 Linux 右 Ctrl、默认整理口语可关闭——与原文一致。
- 第二快捷键代写、选中文字改写、「3 点改 4 点」的例子、不截屏、读窗口前询问、音频不保存、不用于训练、终端和密码框不可用——都是官方原文。
- 听写 60 种、语音模式 50 种；实时同传仅 Pro 及以上；语音模式派任务；Claude Code 语音对话早几天上线——均属实。
- OpenAI Skydive：12-14 上线，ChatGPT Pro（每月 100–500 美元）与 Business Premium，仅 Mac（多家报道）。

**要打折扣的：**
- 代写和静音指令框的具体快捷键（右 Command+右 Option、右 Option 等）来自文章，官方公告只说「第二个快捷键」，以帮助文档为准。
- 「开启整理或代写会消耗聊天额度」出自文章对帮助文档的转述，我没有逐字核对。
- 延迟 416 毫秒、775 字符需求文档来自一位开发者的单次实测；53 倍提速来自官方演示，都不代表普遍表现。
- 「30 款工具全撞在枪口上」「输入法要被送走」是媒体修辞；Linux 用户如果用 Wayland，目前用不了。
