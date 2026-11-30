---
title: 书架
titleTemplate: 常见问题
description: 关于书架的常见问题。
---

# 书架 {#library}
关于书架的常见问题。

## 为什么全局更新会跳过某些作品？ {#why-is-global-update-skipping-entries}
本应用默认会跳过符合以下条件的作品的更新：

* 有未看的剧集/未读的章节
* 尚未开始观看/阅读
* 状态为“**已完结**”
* 预计暂时还不会有新章节

这些规则只适用于自动更新，不适用于你手动发起的刷新。

这一策略可以避免不必要的负载，以免图源采取针对 **Nekoyomi** 的限制措施。
对于很少更新或不再更新的作品，可以考虑使用分类并将其排除在更新之外。

我们建议使用默认设置，并优先观看未看的剧集、阅读未读的章节。

如果你想关闭关于已跳过项目的通知，可以前往 <nav to="advanced">，然后在**通知管理**中进行设置（需要 Android 8 或更高版本）。

## 为什么会提示大批量更新和下载的警告？ {#why-am-i-warned-about-large-bulk-updates-and-downloads}
服务器负载过高可能会导致图源采取针对 **Nekoyomi** 的限制措施，更多背景信息请参阅上一个问题。长时间运行的更新检查和下载也可能影响设备的续航。

为减轻这些问题：

* 使用分类来划分你的书架（如“在看”、“计划观看”、“已完结”等）。
* 只更新“在看”分类：前往 <nav to="library">，然后点击**全局更新**下的**分类**（小说则点击**小说分类**）。
* 如果警告仍然出现，请为更新不频繁的作品（例如月更作品或休刊中的作品）创建一个新分类，并将全局更新的范围设为更新较频繁的“在看”分类。

## 为什么书架更新不起作用？ {#why-aren-t-library-updates-working}
某些 Android 定制系统（例如 **MIUI**）会激进地节省电量，可能会在后台关闭应用。

前往 <nav to="advanced"> 并点击**关闭电池优化**，将 **Nekoyomi** 加入省电白名单。

如果仍然无效，请参阅 [Don't Kill My App](https://dontkillmyapp.com/)，了解如何在你的设备上关闭特定的省电选项。

## 如何查看已下载的剧集/章节数量？ {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
前往 <nav to="main_library">，打开**筛选**并点击**显示**标签页，即可启用标记。
然后在底部选择**下载标记**。

## 如何将多个作品归入同一个系列？ {#how-do-i-group-several-entries-into-one-series}
长按要归组的作品，点击**归入系列**并为该系列命名。
该系列会变成一个带有数量标记的文件夹，点击即可查看其中的作品。

在文件夹的 <nav to="overflow"> 菜单中（或长按文件夹），你可以重命名、设置自定义封面或 2×2 拼贴封面，也可以取消归组。

## 如何按图源、状态或标签对书架分组？ {#how-do-i-group-my-library-by-source-status-or-tag}
前往 <nav to="main_library">，打开**筛选**并选择**分组**标签页。
你可以按图源、状态、语言、标签或进度记录状态分组，不会影响你的分类。

## 如何按标签筛选书架？ {#how-do-i-filter-my-library-by-tags}
前往 <nav to="main_library">，打开**筛选**并展开**标签**部分。
点击一次标签，只显示带有该标签的作品；再点击一次，则改为隐藏这些作品。点击**重置**可全部清除。

## 如何让作品始终排在分类的最前面？ {#how-do-i-keep-entries-at-the-top-of-a-category}
长按作品并点击**置顶**。
置顶的作品始终排在所在分类的其他作品之上，并显示图钉标记。

## 如何查看某部作品我已看过或读过多少次？ {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
每看完一集或读完一章都会被计数，包括重看和重读。
次数超过一次后，会在剧集或章节列表中显示为 `×N`。

你还可以按**观看次数**或**阅读次数**对书架进行排序。

## 可以用网格显示剧集或章节吗？ {#can-i-show-episodes-or-chapters-as-a-grid}
可以。在作品页面中，打开剧集或章节列表的**筛选**菜单，进入**显示**标签页，然后开启**网格视图（2 列）**。

## 书架多久可以自动更新一次？ {#how-often-can-the-library-update-automatically}
在 <nav to="library"> 中，设置**全局更新**下的**自动更新**。
为避免给图源造成过大负载，最短间隔为每 12 小时一次。

## 可以选择书架在什么时间更新吗？ {#can-i-choose-what-time-the-library-updates}
可以。在 <nav to="library"> 中，设置**全局更新**下的**在指定时间更新**。
该选项适用于每天一次及更长的更新间隔。

## 可以在多台设备之间同步吗？ {#can-i-sync-between-multiple-devices}
**Nekoyomi** 无法在设备之间同步。
请使用它的[备份和恢复](/docs/guides/backups)功能（包括[自动备份](/docs/guides/backups#enabling-automatic-backups)），将作品数据库和内容迁移到另一台设备。

## 如何忽略重复的剧集？ {#how-can-i-ignore-duplicate-episodes}
遇到由多个字幕组翻译、导致剧集重复发布的作品？

为不需要的剧集添加书签或将其标记为已看，然后打开**筛选**菜单，确保位于**筛选**标签页，再双击**已添加书签**或单击**未看**。

这样会隐藏已添加书签或已看的剧集，让你在观看时跳过它们。
请确保在 <nav to="reader"> 的**在看**部分中已开启[跳过筛选掉的剧集](/docs/guides/reader-settings#skip-filtered-chapters)。

或者，迁移到没有重复剧集的图源。
详细说明请参阅[迁移指南](/docs/guides/source-migration)。

## 为什么有些封面缩略图损坏或空白？ {#why-are-some-cover-thumbnails-corrupted-or-blank}
如果封面缩略图显示为损坏、空白或无法加载，很可能是因为下载不完整。你可以在设置中刷新封面来解决此问题。

前往 <nav to="advanced">，然后点击**刷新书架封面**即可刷新封面。

## 为什么有些剧集被标记为未看？ {#why-have-some-episodes-been-marked-as-unwatched}
如果某些作品的剧集在你没有操作的情况下被标记为未看，可能是因为其网址发生了变化。
**Nekoyomi** 会检测到这些变化，并将这些剧集视为新剧集。

## 如何暂停记录观看历史？ {#how-do-i-pause-watching-history}
通过 <nav to="incognito-mode"> 开启**无痕模式**。
开启期间会显示一条通知。点击通知中的**关闭无痕模式**即可将其关闭。

## 可以自动删除旧的历史记录吗？ {#can-i-delete-old-history-automatically}
可以。在 <nav to="data-and-storage"> 中，将**自动删除早于此时间的历史记录**设置为你想要的时长。
早于该时长的阅读和观看历史记录会被自动删除。

## 如何只看已下载的剧集？ {#how-do-i-only-read-downloaded-episodes}
通过 <nav to="downloaded-only"> 开启**仅限已下载内容**。

## 为什么无法关闭“已下载”筛选？ {#why-can-t-i-disable-the-downloaded-filter}
通过 <nav to="downloaded-only"> 关闭**仅限已下载内容**。
