---
title: 插件
titleTemplate: 浏览 - 常见问题
description: 关于插件的常见问题。
---

# 插件 {#extensions}
关于插件的常见问题。

## 有哪些推荐的插件和图源？ {#what-are-some-recommended-extensions-and-sources}
Nekoyomi 需要你自行添加内容，本身不提供任何内容。

::: info 免责声明
**Nekoyomi** 不托管任何内容，因此不对图源的加载缓慢、无法访问、章节/剧集缺失或图片/视频质量不佳负责。
:::

## 允许安装第三方应用 {#enabling-third-party-installations}
::::tabs
== Android 8.0 及更高版本
首次安装插件时，如果出现提示，请允许从该来源安装未知应用。在较新的 Android 版本中，需要在**安装未知应用**中为每个应用单独开启。

::: details 视频指南 - 录制于 Android 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip 还有疑问？
如果你在这方面需要更多帮助，请阅读[这篇文章](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie")。
:::
== Android 7.1 及更低版本
首次安装插件时，如果出现提示，请允许从该来源安装未知应用。在较旧的 Android 版本中，需要在**未知来源**中全局开启。

::: details 视频指南 - 录制于 Android 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## 可以添加哪些仓库？ {#which-repositories-can-i-add}
**Nekoyomi** 支持 Aniyomi 和 Mihon 的插件仓库，包括使用新版漫画插件格式（tachiyomix 1.6）的仓库，例如 Keiyoushi。
你可以通过仓库的基础网址或其任意索引文件（`index.min.json`、`index.json` 或 `index.pb`）添加仓库。
每个已安装的插件都会显示它来自哪个仓库。

关于小说仓库，请参阅[轻小说指南](/docs/guides/novels#add-novel-sources)。

## 可以一次安装多个插件吗？ {#can-i-install-several-extensions-at-once}
可以。插件会进入队列并逐个安装，因此系统的安装提示不会堆积在一起。
等待安装的插件会显示**排队中**。

## 为什么无法更新插件？ {#why-can-t-i-update-an-extension}
如果新版本使用了不同的证书签名（通常是因为它来自另一个仓库），Android 不允许它替换已安装的版本。
发生这种情况时，**Nekoyomi** 会显示一条提示：请先卸载该插件，然后重新安装。

## 如何卸载插件？ {#how-do-i-uninstall-an-extension}
插件的卸载方式与普通应用相同：可以通过设备设置卸载，也可以在 **Nekoyomi** 中卸载。

::: tip 卸载插件
在 **Nekoyomi** 中，前往 <nav to="extensions">，然后在所选插件上点击**卸载**即可卸载。
:::
