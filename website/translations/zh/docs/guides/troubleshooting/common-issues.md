---
title: 常见故障
titleTemplate: 故障排除 - 指南
description: 图源或应用出现问题？以下是常见问题的解决方法。
---

# 常见故障 {#common-issues}

图源或应用出现问题？
以下是常见问题的解决方法。

## 基本问题 {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* 暂时将下载位置从 SD 卡切换到其他位置，然后再改回来并重启应用。
* 文件名过长会导致此问题。Android 文件管理器不支持超过 **255** 个字符的文件名。
  * 如果知道是哪个文件，可以在 SD 卡连接电脑时，通过电脑缩短文件或文件夹的名称。
* 否则，请删除 SD 卡上的 **Nekoyomi** 下载文件夹。

### Android 11+ 的存储问题 {#storage-issues-with-android-11}
请参阅常见问题中的[此部分](/docs/faq/storage)，了解分区存储如何在 **Android 11+** 上影响 **Nekoyomi** 以及如何解决。

### 加载缓慢 {#slow-loading}
图源加载缓慢可能是由于网站本身速度慢、你的网络问题，或者图源设置的访问频率限制/IP 封禁。

### 阅读时卡顿 {#reading-is-laggy}
* 原因是章节中的图片过大。
* 释放内存。
* 使用图片较小的图源。

### 应用未安装 {#app-not-installed}
请参阅“[无法安装应用或插件](/docs/guides/troubleshooting/#app-or-extension-installation-issues)”部分。

## 高级错误 {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
此错误表示所选图源受到 **Cloudflare** 保护。

解决方法请参阅 [Cloudflare 指南](/docs/guides/troubleshooting/#cloudflare)。
如果问题仍然存在，该图源可能启用了较高级别的 **Cloudflare** 保护。

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
这些错误表示存在连接问题。可能的原因包括：

* 网络连接信号弱。
* 应用没有联网权限。
* 你的网络服务提供商屏蔽了该网站。
* 该网站已宕机。

请尝试以下解决方法：

* 在 <nav to="advanced"> 中启用 **DNS over HTTPS**。
* 更换网络（Wi-Fi、移动数据、VPN）。
* 重启路由器。

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
图源的证书验证出现问题。

请尝试以下解决方法：

* 使用 SSL 检测工具检查证书是否已过期。
* 将设备设置为正确的日期和时间。
* 在 <nav to="advanced"> 中，尝试**清除缓存**和**清除 Cookie**。
* 更换网络（Wi-Fi、移动数据、VPN）。
* 重启设备。

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

导致此存储相关错误的原因：

* 存储空间已满，请检查设备/SD 卡。
* 在 Android 设置中授予 **Nekoyomi** SD 卡访问权限。
* 下载文件夹访问出现问题，请检查路径是否正确。
* 写入的存储设备已损坏或无法访问，请使用文件管理器进行确认。

## HTTP 错误 {#http-errors}
遇到 HTTP 错误？以下是它们的含义以及解决方法。

### `HTTP Error: 403` - 禁止访问 {#http-error-403-forbidden}
出现此错误的可能原因：
* 所选图源受 Cloudflare 保护。解决方法请参阅 [Cloudflare 指南](/docs/guides/troubleshooting/#cloudflare)。
* 该图源可能已宕机、删除了该作品，或者封禁了你的 IP。
  > 打开 WebView 进行确认。

### `HTTP Error: 404` - 未找到 {#http-error-404-not-found}
此错误很可能表示图源已宕机或该作品已被删除。
* 使用 **WebView** 进行确认。
  > 可以考虑为该作品更换其他图源。

### `HTTP Error: 429` - 请求过多 {#http-error-429-too-many-requests}
此错误表示由于下载/阅读速度过快，图源暂时封禁了你的 IP。

### `HTTP Error: 5xx` {#http-error-5xx}
`500`、`502` 等错误表示图源的服务器端出现问题。

[在 WebView 中检查该图源](/docs/guides/troubleshooting/#accessing-websites-via-webview)，确认其是否已宕机。

### `HTTP Error: 1006` {#http-error-1006}
此错误表示图源暂时封禁了你的 IP。

### `HTTP Error: 1020` {#http-error-1020}
此错误表示违反了网站所有者设置的防火墙规则。
网站所有者可能提高了 Cloudflare 的保护级别，或者屏蔽了来自其所在国家/地区以外的 IP。

::: warning
如果遇到未列出的错误，或者上述说明无法解决问题，请参阅[诊断](/docs/guides/troubleshooting/diagnosis)。
:::
