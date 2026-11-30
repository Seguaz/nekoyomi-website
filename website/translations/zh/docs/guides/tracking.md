---
title: 进度记录
titleTemplate: 指南
description: 进度记录可以帮助你通过各种在线服务记录书架进度。
---

# 进度记录 {#tracking}
进度记录可以帮助你将已读章节自动同步到受支持的进度记录服务，让你在线记录读了什么、何时读的。

## 服务 {#services}

[MyAnimeList](https://myanimelist.net/)、[AniList](https://anilist.co/)、[MangaUpdates](https://www.mangaupdates.com/)、[Shikimori](https://shikimori.one/)、[Bangumi](https://bangumi.tv/) 和 [Kitsu](https://kitsu.io/)。

- 每部作品都需要手动开启进度记录。
- 你必须观看剧集达到指定的百分比（在播放器设置中设置），才能将该剧集标记为已看并记录进度；或者读到章节的最后一页，才能将该章节标记为已读并记录进度。
- 点击或拖动数字选择器即可设置章节/剧集。
- 离线时的进度会在联网后同步。
- 开始日期会自动设置。
- 完成状态会自动更新。
- 进度记录是单向的：**Nekoyomi -> 进度记录服务**。

## 增强型服务 {#enhanced-services}

::::tabs
==Komga
- 无需单独登录。
- 自动记录进度。
- 仅适用于 **Komga** 图源。
- 本地章节双向同步。
- 手动阅读的章节会延迟同步。
- 加入书架时自动记录进度：<nav to="tracking">。

> 请前往 [Komga](https://komga.org/) 网站了解如何设置。
==Kavita
> 请前往 [Kavita](https://www.kavitareader.com/) 网站了解如何设置。
==Suwayomi
> 请前往 [Suwayomi](https://suwayomi.org/) 网站了解如何设置。
::::

## 轻小说 {#light-novels}

小说同样有**进度记录**按钮，并且使用与漫画相同的进度记录服务。
不过，大多数进度记录服务的搜索结果中都不包含轻小说，因此你可能找不到正在阅读的小说。

## 常见问题 {#general-questions}

### 如何登录进度记录服务？ {#how-do-i-log-in-to-trackers}
1. 前往 <nav to="tracking">。
1. 点击所需的进度记录服务即可开始登录。

### 如何为每部作品设置进度记录？ {#how-do-i-set-up-tracking-for-each-series}
1. 打开该作品。
1. 点击**进度记录**。
1. 在所需的服务上点击**添加进度记录**。

::: tip
如果没有匹配结果，你也可以修改搜索关键词。
:::

### 如何使用 Kitsu 登录？ {#how-do-i-log-in-with-kitsu}
要使用 Kitsu 登录，你需要将电子邮件地址作为用户名。

### 在 MyAnimeList 上找不到作品？ {#can-t-find-a-series-on-myanimelist}
如果无法通过名称找到作品，你可以先在 MyAnimeList 上查找该作品，然后在 **Nekoyomi** 中按以下格式搜索：`id:<id from series URL>`。

你还可以按以下格式搜索，在你的 MAL 个人列表中查找作品：`my:<series name>`。

::: warning 须知
相关 GitHub Issue：[#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### 在书架中查找已记录/未记录进度的作品 {#finding-tracked-untracked-series-in-your-library}
前往 <nav to="main_library">，然后依次点击**筛选（右上角）-> 筛选标签页**，再切换**已记录进度**。
如果你登录了多个进度记录服务，请切换你想要包含或排除的服务。
