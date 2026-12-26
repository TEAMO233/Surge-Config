# Surge-Config

个人定制的 Surge iOS 6 分流配置（基于 [iFaNGMiNGi/Surge-Config](https://github.com/iFaNGMiNGi/Surge-Config) 改造，适配机场订阅 + Smart 智能选路）。

## 订阅链接

在 Surge iOS 6 中选择「从 URL 下载配置」，粘贴下方链接：

```text
https://raw.githubusercontent.com/TEAMO233/Surge-Config/main/Surge-iOS.conf
```

## 快速启用

1. 导入后，编辑 `[Proxy Group]` 中 **全部节点** 这一行的 `policy-path`，将 `你的机场订阅链接` 替换为你的 Surge 格式机场订阅 URL。
2. 如需启用内嵌的去广告脚本，请在 Surge 6 中开启 **MITM**，生成并安装信任 CA 证书。
3. 切勿将包含真实机场订阅链接的配置直接提交到公开仓库。
