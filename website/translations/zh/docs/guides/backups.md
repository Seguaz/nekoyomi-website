---
title: 备份
titleTemplate: 指南
description: 备份可以帮助你在发生意外时避免丢失书架。
---

# 备份 {#backups}

**Nekoyomi** 的备份在应用的不同版本之间相互兼容。

::: tip 如何创建备份
1. 前往 <nav to="data-and-storage">。
1. 选择**创建备份**，然后选择保存位置。

![备份和恢复](/docs/guides/backups/backup.light.webp#light =414x194)

![备份和恢复](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## 备份的基本信息 {#general-backup-details}

### 备份包含哪些内容？ {#what-s-included-in-a-backup}
- **作品**（动画、漫画和小说）
- **分类**，包括小说分类
- 书架中作品的**已看剧集/已读章节**
- **观看次数/阅读次数**计数
- **进度记录设置**
- **观看/阅读历史**
- **作品信息**
  - 作者、画师、加入书架的日期、所选阅读器、阅读时长等。
- 使用过的**插件**
- **设置**，包括应用设置和各图源的专属设置

### 备份不包含哪些内容？ {#what-s-not-included-in-a-backup}
- **不在**书架中的作品的**观看/阅读历史**
- **已下载**的剧集/章节，包括[本地图源](/docs/faq/browse/local-source.md)中的剧集/章节
- **自定义封面**

## 恢复备份 {#restoring-a-backup}
你可以在“数据与存储”设置中恢复备份。

为确保恢复过程顺利，请记得：

1. 登录你之前使用过的进度记录服务。
1. 下载备份中用到的所有插件。

在开始导入所选备份之前，应用会提醒你完成这些操作。

### 将下载内容转移到新安装的应用 {#transferring-downloads-to-a-new-installation}
只要正确指定下载位置，你就可以将已下载的作品剧集/章节
从一个版本的 **Nekoyomi** 转移到另一个版本。

## 备份建议 {#suggestions-for-backups}

### 开启自动备份 {#enabling-automatic-backups}
强烈建议开启自动备份，以确保在出现任何问题时都能恢复数据。

::: tip 如何开启自动备份
1. 前往 <nav to="data-and-storage">。
1. 设置**自动备份频率**，定期自动备份。
这样，即使发生严重故障，你也能恢复数据。

![自动备份](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![自动备份](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### 使用外部云服务同步备份 {#syncing-backups-with-external-cloud-services}
**Nekoyomi** 目前不支持跨设备同步，但你可以使用
[Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)，
按照以下步骤将备份文件自动同步到 Drive：

1. 通过上方链接安装该应用
2. 开启[自动备份](/docs/guides/backups#enabling-automatic-backups)，并设置所需的频率和存储位置。
3. 从 Google Drive 下载最新的备份，然后在任意设备上恢复

熟悉 [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
或 [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) 的用户也可以用类似的方式设置备份的自动同步。

## 关于分支版本的补充信息 {#additional-information-for-forks}

::: warning
本节介绍与分支版本（应用的其他版本）相关的一些额外细节。
:::

**Nekoyomi**、**Aniyomi**、**Mihon** 及其大多数分支版本都支持使用 `.tachibk`/`.proto.gz` 格式备份/恢复书架。

此外，部分分支版本在恢复备份方面有特定限制：

- 所有分支版本都有其专属的设置和更改，这些内容可能会保存在备份中。
  这些设置不会在 **Nekoyomi** 中恢复，并且在创建新备份时会丢失。
- 小说和小说分类是 **Nekoyomi** 的专属功能，因此其他应用无法将它们作为小说恢复。

在不同的 **Aniyomi** 和 **Mihon** 分支版本之间使用备份时，请注意这些限制。
