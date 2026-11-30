---
title: 故障排除
titleTemplate: 指南
description: 图源或应用出现问题？以下是排查方法。
---

# 故障排除 {#troubleshooting}

图源或应用出现问题？以下是排查方法。

另外，也请务必查看[常见问题](/docs/faq/general)，了解常见问题的解决方法。

## WebView {#webview}

### 通过 WebView 访问网站 {#accessing-websites-via-webview}
进入图源/作品后，前往 <nav to="webview">，或者直接点击作品页面中的 <nav to="webview-single"> 图标。

::: tabs
== 从“浏览”页面
1. 从底部导航栏打开**浏览**。
2. 点击所需的图源。
3. 点击顶部工具栏中的 **WebView** 图标。
4. 如果出现**验证码**，请完成验证。
5. 点击左上角的 `X` 关闭。
== 从作品页面
1. 打开一部作品。
2. 点击 **WebView** 图标按钮。
3. 如果出现**验证码**，请完成验证。
4. 点击左上角的 `X` 关闭。
:::

### 清除 Cookie 和 WebView 数据 {#clearing-cookies-and-webview-data}
此操作会将你的 **WebView** 重置为初始状态，包括所有登录状态。

1. 前往 <nav to="advanced">。
1. 点击**清除 Cookie**。
1. 点击**清除 WebView 数据**。

### 更新 WebView {#webview-update}
要更新 **WebView**，你需要先确定设备上使用的是哪种 **WebView** 实现。

不同 Android 版本通常使用的默认实现如下：

::: tabs
== Android 10 及以上版本
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 及以下版本
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** 及以上版本
较新版本 Android 的用户可以在[开发者选项](https://developer.android.com/studio/debug/dev-options)中查看或更改 WebView。
:::

::: warning 请谨慎使用非标准 WebView
使用非标准的 **WebView**（例如 **Firefox**）可能会导致 **Nekoyomi** 运行异常或崩溃。

最好使用标准的 [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) 或 [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)。
:::

## Cloudflare {#cloudflare}

部分图源使用了 **Cloudflare** 这种反机器人机制。
有些图源会特意启用更高级别的 **Cloudflare** 保护，以阻止 **Nekoyomi** 这类应用访问。

### 应对 Cloudflare 循环验证 {#dealing-with-cloudflare-looping}
某些图源可能使用了更高级的 **Cloudflare** 保护，导致使用上述方法绕过时 **WebView** 不断重新加载。
如果出现这种情况，请尝试[通过 WebView 访问网站](#accessing-websites-via-webview)。

### 更改 User Agent {#changing-your-user-agent}
User Agent 字符串会向网站提供请求方的信息，这可能会影响 **Cloudflare** 的机器人检测。
虽然部分图源有特定的 User Agent 字符串，但大多数图源使用的是应用的默认值。

::: info 更改 User Agent
1. 前往 <nav to="advanced">。
1. 将**默认 User Agent 字符串**替换为其他 User Agent 字符串。
   >    [这里有一个参考网站](https://www.whatismybrowser.com/guides/the-latest-user-agent/)。
   * 你可以使用参考网站中或在网上搜索到的任何 User Agent 字符串。
   * 你可能需要尝试来自不同设备、浏览器和/或操作系统的 User Agent。
1. 更改 User Agent 字符串后，记得重启应用，并在 WebView 中检查是否能通过验证。
:::

::: tip 以上方法都无效？
请等待图源降低保护级别，或者切换到其他图源。
:::

## 常规 {#general}

### 获取崩溃/错误日志 {#obtaining-crash-error-logs}
如需排查崩溃问题，请前往 <nav to="advanced"> 并点击**导出崩溃日志**。

![导出崩溃日志](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### 获取更多日志 {#obtaining-more-logs}
要诊断应用的异常行为，请使用 [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp) 记录设备日志。

### 应用或插件安装问题 {#app-or-extension-installation-issues}
在安装应用或插件的 `.apk` 文件时遇到问题？
请按照以下步骤操作：

1. 从 Google Play Store 安装 [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai)。
1. 尝试使用 Split APK Installer 安装你的 `.apk`。

::: warning
Split APK Installer 不支持 Android 13+
:::

**Split APK Installer** 可以显示更清楚的错误信息，甚至可能直接顺利安装你的 `.apk`。
常见错误包括：

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
如果在来自其他地方的现有版本（例如非官方版本）之上覆盖安装 `.apk` 时出现此错误，说明签名不匹配。
你需要备份数据、卸载应用，然后重新安装。
:::

::: details `DISPLAY_NAME column is null`
出现此错误说明 `.apk` 已损坏。
请尝试重新下载 `.apk`。
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
出现此错误说明该 `.apk` 与你的 CPU 架构不兼容。
请获取合适的版本或通用 `.apk`（即 GitHub 上文件最大的那个选项）。
:::
