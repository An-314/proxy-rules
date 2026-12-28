# Shadowrocket 远程配置

iPhone 和 Mac 可以订阅同一套文件。每台设备独立保存服务器订阅、出口节点、认证信息和 Proxy Pass。仓库只包含规则、策略组名称和使用说明。

## 发布

将 `Campus.conf`、`Travel.conf`、`AI-Rules.sgmodule`、`.gitignore`、`README.md` 放到仓库根目录。若已有自定义忽略规则，保留原有内容，并在 `*.conf` 之后添加以下两个例外。

```gitignore
!/Campus.conf
!/Travel.conf
```

在仓库根目录检查准备提交的文件。不要上传设备导出的完整配置、订阅地址、节点密钥或访问令牌。忽略规则不会自动移除 Git 已跟踪的文件。

```sh
git add -- .gitignore README.md AI-Rules.sgmodule Campus.conf Travel.conf
git diff --cached --name-only
git ls-files -- local/
```

最后一条应无输出。发布后，在目标分支中分别打开三个配置文件并复制 **Raw** 地址。下面是公开仓库的示例，按实际所有者、仓库名和分支名替换。请使用分支地址，避免固定在某次提交。

```text
https://raw.githubusercontent.com/OWNER/proxy-rules/main/Campus.conf
https://raw.githubusercontent.com/OWNER/proxy-rules/main/Travel.conf
https://raw.githubusercontent.com/OWNER/proxy-rules/main/AI-Rules.sgmodule
```

在未登录的浏览器中检查地址能否打开纯文本。私有仓库的普通 Raw 地址可能需要登录。请勿将 GitHub 访问令牌放进公开配置。

## 每台设备首次设置

1. 在 Shadowrocket 首页确认已有两个订阅，备注分别为 `Gatern Nano` 和 `WallessPKU`。前者中间有一个半角空格。两台设备都保留这两个名称。订阅链接和认证信息只保存在本机。公开仓库中会显示这两个订阅的名称。
2. 在 **Config** 中按 URL 下载需要的父配置，确认文件名和下表一致。已下载的无需重复添加。
3. 在 **Config** 中按 URL 下载上面两个主配置并启用其中一个。全局路由选择 **Config**。
4. 打开代理分组，确认 `OpenAI-Relay` 出现来自两个订阅的候选节点。每台设备可独立选一个能访问出口的前置节点，初始 `select=0` 指第一个候选项。两个订阅提供并列选择，一次使用一个前置节点。请勿把本机的出口或经由该出口的节点选作前置。
5. 在本机保留或添加名为 `ChatGPT-SOCKS5` 的独立出口节点，编辑其 **Proxy Pass** 并选 `OpenAI-Relay`。确认 `OpenAI-SOCKS5` 策略组中选中这个出口。切换主配置后再核对一次选择。
6. 在 **Modules** 中按 URL 添加并启用 `AI-Rules.sgmodule`。停用重复的 AI-Rules 本地副本和旧模块 AI-SOCKS5-Siri、AI-SOCKS5、OpenAI-SOCKS5、Siri-AI。保留 OpenAI-SOCKS5 策略组及独立去广告模块。

| 主配置 | 父配置订阅 | 额外分流 |
| --- | --- | --- |
| Campus.conf | [sr_top500_whitelist_ad.conf](https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/sr_top500_whitelist_ad.conf) | 7 条 Apple 共享服务规则走普通 PROXY |
| Travel.conf | [sr_direct_banad.conf](https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/sr_direct_banad.conf) | 其余流量沿用父配置 |

## 更新与检查

在 GitHub 维护远程文件，随后在设备上刷新对应的配置或模块。远程刷新可能覆盖本地对文件文本的改动。每次订阅更新或切换主配置后，检查前置分组仍有节点、出口节点的 Proxy Pass 仍指向正确分组。若分组为空，先恢复原有本地配置，再核对订阅备注和名称是否唯一。

连接记录中，`chatgpt.com`、`claude.ai`、`gemini.google.com` 和 `apple-relay.apple.com` 应命中 `OpenAI-SOCKS5`，`www.bilibili.com` 应匹配 `DIRECT`。按域名匹配可能覆盖相同域名的其他应用。检查实际链路时还需查看所选前置和出口。

若两台设备上原本就有同名固定节点，也可在两个主配置中改用 `OpenAI-Relay = select,节点的完整名称,select=0`，不再使用订阅备注筛选。请勿把节点地址、账号或密码写进仓库。
