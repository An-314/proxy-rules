# Shadowrocket 分流规则

iPhone 和 Mac 共用 `AI-Rules.sgmodule`。两种网络环境共用同一个模块，切换主配置就能切换普通流量的去向。

| 规则 | 策略 |
| --- | --- |
| ChatGPT、OpenAI、Claude、Gemini、Siri 和 Apple Intelligence 的已列域名 | `OpenAI-SOCKS5` |
| 哔哩哔哩的四个域名后缀 | `DIRECT` |
| 其他网站 | 由当前主配置处理 |

按域名匹配会影响使用相同域名的其他应用，例如 Spotlight 搜索和 Cloudflare 验证。设备本地处理的 Siri 请求没有网络记录。

## 每台设备只需配置一次

1. 在 Shadowrocket 内保留本机节点 `ChatGPT-SOCKS5`，将它的 **Proxy Pass** 指向 `OpenAI-Relay`。前置节点必须能访问出口节点，不能再选回出口本身。
2. 下载下表中的父配置，核对本地文件名。导入对应的本地配置。若之前已经导入同名配置，且策略组和父配置相同，可以继续使用。
3. 核对 `OpenAI-Relay` 的节点名称与本机订阅一致。`OpenAI-SOCKS5` 策略组选择 `ChatGPT-SOCKS5`。全局路由设为 **Config**。
4. 在 **Modules** 中导入 `AI-Rules.sgmodule` 并启用。可使用本地文件，或使用下方的 GitHub 订阅地址。两个版本只启用一个。
5. 停用重复模块 `AI-SOCKS5-Siri`、`AI-SOCKS5`、`OpenAI-SOCKS5` 和 `Siri-AI`。保留同名的 `OpenAI-SOCKS5` 策略组及已有的独立去广告模块。

| 本地文件 | 需预先下载的父配置 | 额外规则 |
| --- | --- | --- |
| `local/Campus-Local.conf` | [`sr_top500_whitelist_ad.conf`](https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/sr_top500_whitelist_ad.conf) | 7 条 Apple 共享服务规则走普通 `PROXY` |
| `local/Travel-Local.conf` | [`sr_direct_banad.conf`](https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/sr_direct_banad.conf) | 沿用父配置 |

## 通过 GitHub 更新

将共享模块放在 GitHub 后，进入目标分支的模块文件页，点击 **Raw**，复制地址作为 Shadowrocket 模块的 URL。用未登录的浏览器确认内容以 `#!name=AI-Rules` 开头。不要把密码、令牌或订阅密钥写入链接。

如果仓库名为 `proxy-rules`，分支为 `main`，模块位于仓库根目录，地址格式如下。将 OWNER 换成实际仓库所有者。

```text
https://raw.githubusercontent.com/OWNER/proxy-rules/main/AI-Rules.sgmodule
```

修改规则后，更新同一分支上的模块，在两台设备分别刷新该模块。若需要按环境改变策略组，只修改本机配置。

## 发布前检查

本机配置和节点信息保留在设备上。只提交模块、说明和忽略规则。已跟踪的文件不会被忽略规则自动移除。已有仓库可在本目录检查以下三条命令的输出。

```sh
git check-ignore -v local/Campus-Local.conf local/Travel-Local.conf
git ls-files -- local/ '*.conf'
git diff --cached --name-only
```

第一条应列出两份本地配置，第二条应为空。检查最后一条没有列出本地配置、导出包和密钥，再决定是否发布。

## 验证分流

在 Shadowrocket 中查看新建连接。访问 `chatgpt.com`、`claude.ai`、`gemini.google.com` 应命中专用策略组，`www.bilibili.com` 应直连。调用 Siri 的 ChatGPT 扩展时，若出现 `apple-relay.apple.com`，检查其策略是否为 `OpenAI-SOCKS5`。
