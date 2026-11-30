---
title: 诊断
titleTemplate: 故障排除 - 指南
description: 图源或应用出现问题？按照以下步骤排查问题并找到解决方法。
---

# 诊断 {#diagnosis}

图源或应用出现问题？
按照以下步骤排查问题并找到解决方法。

## 初步诊断 {#primary-diagnosis}

1. **更新插件**：在 <nav to="extensions"> 中检查更新，确保没有待更新的插件。
1. **更新应用**：前往 <nav to="about"> 并点击**检查更新**。
1. **手动刷新作品**：下拉以手动刷新出现问题的作品。
1. **测试其他作品**：尝试同一图源中的其他作品。
1. **更新 WebView**：确保你的 WebView 是最新版本。
1. **公共 WebView**：尝试在公共 WebView 中打开作品。如有需要，请等待验证码或 Cloudflare 保护验证完成。
1. **更换网络**：切换网络（Wi-Fi、移动数据、VPN），并确认 IP 已发生变化。
1. **协作排查**：请其他人尝试复现该错误。
1. **图源状态**：在浏览器中确认图源的状态。
1. **重试按钮**：在作品页面上查找重试按钮。
1. **高级设置**：在 <nav to="advanced"> 中尝试以下选项：
   - 清除缓存
   - 清除 Cookie
   - 清理数据库
   - DNS over HTTPS
1. **下载问题**：删除下载队列并重新下载。
1. **重启 Nekoyomi**：强制关闭应用后重新打开。

如果以上任一方法有效，请前往[个别问题](#personalized-issue)。
如果不只是你遇到了这个问题，请前往[普遍问题](#widespread-issue)。

如果以上方法都无效，可以在我们的 [Discord 服务器](https://discord.gg/ZAUadQD5EM)中提问。

请先查看 Discord 频道，确认你的问题是否已知。
如果没有被列出，请说明你的应用版本，以及出现问题的图源、动画和剧集。

::: tip 插件更新可能会解决你的问题
如果你还没有更新插件，请等待或检查插件更新。
插件更新没有预计的发布时间。
:::

## 个别问题 {#personalized-issue}
如果只有你一个人遇到问题，你可能遇到了 [Cloudflare](/docs/guides/troubleshooting/#cloudflare) 保护、IP 封禁，或者网站所有者针对 **Nekoyomi** 这类程序设置的其他防范措施。

**为减少今后出现问题：**
- 避免从该图源下载。
- 减少书架中来自该图源的作品数量。

::: warning
以上仅为一般性建议，因为每个网站都有其特定的、未公开的限制和触发条件。
:::

## 普遍问题 {#widespread-issue}
如果所有人都遇到了同样的问题，那么问题可能出在插件或应用上：

1. 查看[未解决的问题](https://github.com/Seguaz/Nekoyomi/issues)
2. 查看[已关闭的问题](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed)，以防问题已修复但尚未发布。
3. 如果没有找到，请创建一个新问题。

::: warning
如果是网站本身出现问题，那么在其恢复正常之前，只能耐心等待。
:::
