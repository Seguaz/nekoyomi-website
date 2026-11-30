---
title: 下载
titleTemplate: 常见问题
description: 关于下载的常见问题。
---

# 下载 {#downloads}
关于下载的常见问题。

## 如何同时下载多个章节/剧集或多部作品？ {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
本应用不支持从同一图源并行下载，以避免因请求过多而导致 IP 被封禁。
虽然这可能会影响速度，但总比让图源无法访问要好。

请注意，Nekoyomi 最多会同时从五个不同的图源并行下载。

## 为什么下载中途停止了？ {#why-did-my-downloads-stop-midway}
下载中途停止可能与网络连接问题或图源问题有关。
**Nekoyomi** 会在下载过程中遇到错误时发出通知。

如果网络连接中断，下载会暂停，并在连接恢复后自动继续。

## 如何查看下载内容占用了多少空间？ {#how-can-i-see-how-much-space-my-downloads-use}
在 <nav to="appearance"> 中开启**显示下载大小**，即可在列表中看到每个已下载章节或剧集在磁盘上的大小。

## 为什么看不到我的下载内容？ {#why-can-t-i-see-my-downloads}
下载内容无法被识别可能有多种原因：

* 无法访问下载位置。
  > 如果使用了 SD 卡，请确保它已被正确识别。
* 图源名称发生了变化。
  > 将该图源的文件夹重命名为新名称。
* 作品标题被图源修改。
  > 将文件夹名称改为更新后的标题。
* 应用没有察觉到你自行移动过的文件。
  > 前往 <nav to="data-and-storage"> 并点击**重建下载索引**。

## 可以下载小说吗？ {#can-i-download-novels}
可以。来自插件的小说章节可以下载，并在文本阅读器中离线阅读。
它们会显示在下载队列的**漫画**标签页中。由于它们以文本形式保存，**保存为 CBZ 压缩包**对它们不适用。

## 如何管理正在下载的内容？ {#how-do-i-manage-what-s-downloading}
前往 <nav to="download-queue"> 管理队列中的下载。

点击作品章节旁边或右上角的**更多选项**按钮，即可取消所有项目。

要调整队列顺序，请长按并拖动队列项目旁边的 `=` 图标。

## 可以同时使用内部存储和外置 SD 卡吗？ {#can-i-use-both-internal-storage-and-external-sd-card-storage}
不可以，你只能选择一个位置。内部存储的性能优于外置 SD 卡。

## 为什么设备相册中出现了作品缩略图和剧集？ {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
**Nekoyomi** 默认会通过 `.nomedia` 文件，防止下载内容中的作品图片/视频出现在设备相册中。
但在某些情况下，这可能无法按预期生效。

一个简单的解决方法是自行创建一个名为 `.nomedia` 的文件，并将其放入下载文件夹。如果问题与本地图源有关，请将 `.nomedia` 文件放入相应的本地文件夹。
