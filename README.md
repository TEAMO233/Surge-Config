# Surge-Config

个人定制的 Surge iOS 6 分流配置（基于 [iFaNGMiNGi/Surge-Config](https://github.com/iFaNGMiNGi/Surge-Config) 改造，适配机场订阅 + Smart 智能选路）。

## 订阅链接

在 Surge iOS 6 中选择「从 URL 下载配置」，粘贴下方链接：

```text
https://raw.githubusercontent.com/TEAMO233/Surge-Config/main/Surge-iOS.conf
```

## 快速启用

1. 导入后，编辑 `[Proxy Group]` 中 **全部节点** 这一行的 `policy-path`，将 `你的机场订阅链接` 替换为你的 Surge 格式机场订阅 URL。
2. 如需使用 **Surge 6 原生 MCP**：请务必在手机本地将 `[General]` 中 `http-api` 的 `CHANGE_ME_STRONG_KEY` 替换为强密码；之后局域网内的 MCP 客户端可连接 `http://<iPhone局域网IP>:6171/v1/mcp`（鉴权头 `Authorization: Bearer <你的密钥>` 或 `X-Key: <你的密钥>`）。
3. 如需启用内嵌的去广告脚本，请在 Surge 6 中开启 **MITM**，生成并安装信任 CA 证书。
4. 切勿将包含真实机场订阅链接或 HTTP API 密钥的配置直接提交到公开仓库。
