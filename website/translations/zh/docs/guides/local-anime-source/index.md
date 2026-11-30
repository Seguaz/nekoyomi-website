---
title: 本地动画源
titleTemplate: 指南
description: 适合想要自行下载和整理媒体文件的用户。
---

# 本地动画源 {#local-anime-source}

如果你喜欢自行下载和整理媒体文件，那么你一定想了解如何在 Nekoyomi 中管理自己的动画。

::: warning
本页介绍了一些高级功能。
:::

## 从应用内导入 {#importing-from-the-app}

添加动画最简单的方法是直接在 **Nekoyomi** 中导入，无需使用文件管理器。

1. 打开 <nav to="sources"> 并点击**本地动画资源**。
1. 点击工具栏中的**导入**按钮。
1. 输入动画的标题。
1. 点击**添加文件**或**添加文件夹**，然后选择要导入的内容。位于每集子文件夹中的视频会被导入为剧集。
1. 确认后，该动画就会出现在本地动画源中。

**Nekoyomi** 会将文件复制到它的 `localanime` 文件夹中，因此不会改动你的原始文件。

::: tip 删除本地动画
在本地动画源中长按某部动画，然后选择**从本地删除**，即可删除该动画及其复制的文件。
如果之后再次导入同一标题，它会作为全新的作品导入。
:::

## 创建本地作品 {#creating-local-series}

1. 在你指定为存储位置的目录中（例如 `/Nekoyomi/`），应该有一个 `localanime` 文件夹。将结构正确的作品放入该文件夹中（例如 `/Nekoyomi/localanime/`）。

    > 如果以文件夹形式添加作品，建议在本地文件夹中添加一个名为 `.nomedia` 的文件，这样图片和视频就不会出现在相册中。

1. 现在，你应该可以在 <nav to="sources"> 的**本地动画资源**中访问这些作品了。

如果你添加了更多剧集，则需要手动刷新剧集列表（下拉列表即可）。

支持的剧集格式为 `.mp4`、`.mkv`、`.webm`、`.avi`、`.mov`、`.wmv` 和 `.flv` 视频文件。

### 文件夹结构 {#folder-structure}

Nekoyomi 要求本地作品采用特定的文件夹结构，才能被正确处理。
本地动画会从 `localanime` 文件夹中读取。
每部作品都必须有一个 `Anime` 文件夹。
视频则放入该动画文件夹中。
关于压缩文件的更多信息，请参阅下文。
你可以参考以下示例：

:::info 示例
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
    <span class="folder root">[你的存储位置]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
      <span class="folder main">[动画标题]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="文件" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="视频" class="tree-icon icon-video">
          <span class="file jpg">ep01<span class="file-extension">.mp4</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="视频" class="tree-icon icon-video">
          <span class="file jpg">ep02<span class="file-extension">.mkv</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
