# Headscale：自建「私人 Tailscale」控制服务器，4.7 万星的开源项目（江达小记 + 核对）

- **收藏日期**：2026-12-18
- **来源**：微信公众号「江达小记」（作者：江达），2026-12-17
- **原标题**：不再受限于 Tailscale 免费版：这个 4.7 万 Star 的项目让你自建「私人 Tailscale」
- **URL**：https://mp.weixin.qq.com/s/dpthNWsE0ZCo9IweIO4zHw
- **项目**：[juanfont/headscale](https://github.com/juanfont/headscale) · 文档 https://headscale.net/stable/
- **分类**：02 工具与产品 / 组网 / 自托管
- **相关**：[为什么越来越多 AI 玩家装 Tailscale](2026-12-14-tailscale-ai-multi-device-private-network.md)（先看那篇了解 Tailscale 本身）· [doops：SSH 替代网关](2026-11-08-doops-ssh-alternative-gateway-agent.md)

> 一句话：Tailscale 的客户端是开源的，但负责「谁认识谁、谁能访问谁」的**控制服务器**是闭源的、跑在官方云上。Headscale 用 Go 重新实现了这个控制平面，你可以在自己的服务器上跑：**客户端还用官方 Tailscale，控制平面换成自己的**，密钥和网络拓扑都不出自己手里，也没有免费版的用户数、设备数限制。

## 解决什么问题

- Tailscale 免费版限制用户数和节点数，团队协作要升级付费。
- 控制平面在官方服务器上，节点密钥、网络拓扑要经过别人的手。
- 想接入公司自己的身份系统和网络规范时，「钥匙不在自己兜里」。

### 先分清两层

- **数据面**：设备之间基于 WireGuard 两两直连（P2P）传数据。
- **控制面（coordination server）**：交换 WireGuard 公钥、分配内网 IP、划分用户、下发路由和访问策略。Headscale 替代的就是这一层。NAT 打洞失败时，再走 DERP 中继兜底（Headscale 自带内置 DERP，不依赖官方中继）。

## 功能对照（据官方文档）

| 类别 | 支持情况 |
|---|---|
| 节点注册 | 浏览器认证、预认证密钥（preauthkey）、OIDC 单点登录（Keycloak、Authentik、Zitadel 等，员工离职在身份系统里一关就断） |
| DNS | MagicDNS、全局 / 分域（split DNS）nameserver、搜索域、Headscale 独有的 extra records |
| 路由 | 子网路由（Subnet Router）、出口节点（Exit Node）、Via 路由过滤 |
| 策略 | ACL、Grants、部分 Autogroups、自动审批、Tailscale SSH、节点属性、策略测试 |
| 其他 | 内置 DERP、Taildrop / Taildrive 文件分享、IPv4+IPv6 双栈、临时节点、`tailscale serve` |
| **还不支持** | **Funnel**（把内网服务暴露到公网）、网络流日志（flow logs） |

## 0.30 版：大改

目前 v0.30.0-alpha.1 已发布，CHANGELOG 写着 "0.30 is a large release"：
- **直接提供 Tailscale API**：官方 Terraform provider 和 Kubernetes operator 不改代码就能对着 Headscale 用。
- **OAuth clients**：给工具发受限 token，容器、tsnet、GitHub Action 可以直接入网。
- `tailscale cert` 和 HTTPS（`tailscale serve`）可用，内网服务也能自动上证书。
- 新设备入网需管理员批准，还能远程触发客户端升级。
- 全新命令行：直接用节点名 / 用户名代替 ID，列表可过滤排序，`--output json`。
- ⚠️ **大量破坏性变更**：配置改为严格类型校验（写错一个键就拒绝启动）、gRPC 立即移除、旧 `/api/v1` 在 0.33 移除。升级前读官方 upgrade checklist，先跑 `headscale check all` 离线体检。**生产环境用稳定版 0.29.x。**

## 快速开始（Debian/Ubuntu）

```bash
HEADSCALE_VERSION="0.29.8"   # 去 GitHub Releases 查，不带 v 前缀
HEADSCALE_ARCH="amd64"
wget --output-document=headscale.deb \
  "https://github.com/juanfont/headscale/releases/download/v${HEADSCALE_VERSION}/headscale_${HEADSCALE_VERSION}_linux_${HEADSCALE_ARCH}.deb"
sudo apt install ./headscale.deb        # 自动建用户、写默认配置、注册 systemd 服务
sudo nano /etc/headscale/config.yaml    # 至少把 server_url 改成你的域名
sudo systemctl restart headscale
```

加第一台设备：

```bash
headscale users create alice          # 1. 建用户
headscale auth keys create alice      # 2. 生成预认证密钥（默认 1 小时有效、只能用一次）
tailscale up --login-server https://headscale.example.com --auth-key <密钥>   # 3. 客户端指向自己的服务器
```

也可以交互式注册：客户端 `tailscale up --login-server <URL>` 会弹出审批页，服务器上 `headscale auth register <AUTH_ID> alice` 批准。

- 官方**不建议用反向代理或容器**跑 Headscale，原生部署最省心。
- Go 单二进制，依赖少，1 核 1G 的小 VPS 就能服务一个小型 tailnet；数据库支持 SQLite（默认）/ PostgreSQL / MySQL，也有 NixOS 模块。

## 技术亮点

- 代码围绕 `hscontrol` 展开：`policy`（策略引擎，全仓最大的模块）、`db` / `state`（持久化）、`mapper`（把策略翻译成每台设备能看到的 peer 列表）、`api`、`derp`。
- **以官方行为为靶子的测试**：维护者 Juan Font 和 Kristoffer Dalby 在 FOSDEM 2023 讲过「用集成测试重新实现 Tailscale」——对着 Tailscale 官方 SaaS 的行为抓包做断言，这是它兼容性跟得紧的原因。
- 一位活跃维护者受雇于 Tailscale 官方，并被允许用工作时间贡献代码（提交由其他维护者评审）。

## 优缺点

- **优点**：功能覆盖日常自组网的刚需；控制平面完全自托管；项目活跃（几乎每月一个稳定版）；BSD-3 许可证可商用；0.30 起兼容 Tailscale API，能直接用 Terraform / K8s 生态。
- **注意**：定位是「单一 tailnet、个人或小团队」，官方明说不鼓励大规模多租户；不建议容器化部署；0.30 破坏性变更多；不支持 Funnel。

作者结论：几个人、几十台设备、想要完全自己掌控的 WireGuard 内网，Headscale 是目前开源方案里的首选。

## 核对（2026-12-18，GitHub API）

- 仓库 `juanfont/headscale`：**47,014 星、2,696 个 fork**（原文 12-17 写 46,949 / 2,691，一天之内的正常增长），贡献者 271 位，2020-06-21 建仓，许可证 BSD-3-Clause，最近一次 push 为 2026-12-18——均与原文一致。
- 版本：**v0.29.8（2026-11-26，稳定版）**；**v0.30.0-alpha.1（2026-12-17，预发布）**；前几个稳定版 v0.29.5–0.29.7 分别在 10-13、10-24、10-30 发布，「几乎每月一个稳定版」属实。
- 功能对照表、0.30 的变更列表、维护者受雇于 Tailscale 等说法，来自项目 README / 文档 / CHANGELOG 的转述，未逐条对照原文。
- 对比：Tailscale 本身的免费版限制和收费以 https://tailscale.com/pricing 为准，前一篇 [Tailscale 笔记](2026-12-14-tailscale-ai-multi-device-private-network.md) 有记录。
