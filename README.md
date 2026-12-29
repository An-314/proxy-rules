# Shadowrocket 与 Clash Party 分流规则

这套规则把 AI 服务送到 `OpenAI-SOCKS5`，让个人域名、校园网、Tailscale 和哔哩哔哩直连。节点、认证信息和机场订阅链接由各台设备管理。两端沿用相同的组名，实际前置节点可以不同。

## 订阅地址

复制表中链接的地址即可订阅。文件都位于 `main` 分支根目录。两个客户端使用各自的文件格式。

| 客户端 | Raw 链接 | 用途 |
| --- | --- | --- |
| Shadowrocket | [Campus.conf](https://raw.githubusercontent.com/An-314/proxy-rules/main/Campus.conf) | 校园主配置，7 条 Apple 共享服务规则走普通 PROXY |
| Shadowrocket | [Travel.conf](https://raw.githubusercontent.com/An-314/proxy-rules/main/Travel.conf) | 旅行主配置，未匹配的流量沿用直连版父配置 |
| Shadowrocket | [AI-Rules.sgmodule](https://raw.githubusercontent.com/An-314/proxy-rules/main/AI-Rules.sgmodule) | AI 与 Siri 分流，另含 4 条哔哩哔哩直连规则 |
| Shadowrocket | [Direct-Whitelist.sgmodule](https://raw.githubusercontent.com/An-314/proxy-rules/main/Direct-Whitelist.sgmodule) | 个人域名、校园网和 Tailscale 直连 |
| Clash Party | [AI-Rules.yaml](https://raw.githubusercontent.com/An-314/proxy-rules/main/AI-Rules.yaml) | AI 与 Siri 域名分流，另含一条桌面进程规则 |
| Clash Party | [Direct-Whitelist.yaml](https://raw.githubusercontent.com/An-314/proxy-rules/main/Direct-Whitelist.yaml) | 11 条直连规则，含哔哩哔哩 |

## Shadowrocket · iPhone 与 Mac

1. 先在「配置」下载需要的 [Johnshall 校园父配置](https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/sr_top500_whitelist_ad.conf) 和 [Johnshall 旅行父配置](https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/sr_direct_banad.conf)。分别保留原名 `sr_top500_whitelist_ad.conf`、`sr_direct_banad.conf`，主配置按文件名引用。两份父配置由上游维护。
2. 在「配置」下载上表中的两个主配置，每次只启用一个。全局路由选「配置 / Config」。
3. 确认首页的订阅备注为 `Gatern Nano` 和 `WallessPKU`。在本机添加独立出口节点 `ChatGPT-SOCKS5`，将其 Proxy Pass 设为 `OpenAI-Relay`。
4. 在代理分组中，`OpenAI-Relay` 从两家订阅里手动选一个前置节点，`OpenAI-SOCKS5` 选择 `ChatGPT-SOCKS5`。切换主配置后复查选择。前置不能选出口自身。
5. 在「配置 → 模块」添加并同时启用上表两份 .sgmodule。停用重复的旧 AI 模块，保留需要的独立去广告模块。

## Clash Party · Windows 与 Arch Linux

使用「规则」模式。保留原来的独立机场订阅。每份需要分流的订阅均绑定同一套覆写，切换后从当前订阅选择前置。

1. 先在本机定义 SOCKS5 出口 `ChatGPT-SOCKS5`，其 `dialer-proxy` 指向 `OpenAI-Relay`。前置组从当前配置选节点，排除出口自身。另建 `OpenAI-SOCKS5` 组，只加入 `ChatGPT-SOCKS5`。本机私有覆写可以一次完成这些定义。
2. 在「覆写」中导入上表的两个 YAML 链接。只需导入一次。在「订阅管理 → ⋮ → 编辑信息 → 覆写」中为目标订阅逐一关联。停用原先把节点和分流规则放在一起的旧覆写。
3. 执行顺序为本机代理链、可选的普通组出口排除脚本、AI-Rules.yaml、Direct-Whitelist.yaml。两个规则文件都用 `+rules` 前插规则，因此最后执行的白名单优先。建议四项在同一层级按订阅绑定。
4. 选择 `OpenAI-Relay` 的前置节点。若只有 REJECT，检查订阅节点是否载入。确认普通自动选择组没有误选专用出口。仅开启系统代理时，忽略系统代理且没有进入内核的连接不受规则影响。

## 检查与维护

- 用新连接检查。AI 域名如 `chatgpt.com`、`claude.ai`、`gemini.google.com` 应命中 `OpenAI-SOCKS5`。检查 `www.bilibili.com` 和校园域名是否命中 DIRECT。部分登录、验证和 Apple 服务域名由多个应用共享，访问同一域名的其他应用也可能命中。
- 规则更新时刷新相应的订阅、模块或覆写。切换机场或更换出口时，公开规则文件无需更改。
- 本仓库只跟踪根目录的 6 个订阅文件、本说明和 .gitignore。请使用 `git ls-files -- local/` 检查本地文件，预期没有输出。提交前再通过 `git diff --cached --name-only` 和 `git diff --cached` 检查内容。忽略规则无法移除已跟踪文件。
