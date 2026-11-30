---
title: 本地图源
titleTemplate: 指南
description: 适合想要自行下载和整理媒体文件的用户。
---

# 本地图源 {#local-source}

如果你喜欢自行下载和整理媒体文件，那么你一定想了解如何在 Nekoyomi 中管理自己的作品。

::: warning
本页介绍了一些高级功能。
:::

## 从应用内导入 {#importing-from-the-app}

添加作品最简单的方法是直接在 **Nekoyomi** 中导入，无需使用文件管理器。

1. 打开 <nav to="sources"> 并点击**本地图源**。
1. 点击工具栏中的**导入**按钮。
1. 输入作品的标题。
1. 点击**添加文件**或**添加文件夹**，然后选择要导入的内容。章节子文件夹会保留为章节。
1. 确认后，该作品就会出现在本地图源中。

**Nekoyomi** 会将文件复制到它的 `local` 文件夹中，因此不会改动你的原始文件。

::: tip 删除本地作品
在本地图源中长按某部作品，然后选择**从本地删除**，即可删除该作品及其复制的文件。
如果之后再次导入同一标题，它会作为全新的作品导入。
:::

::: tip 轻小说
对于 `.epub` 格式的文字小说，请改用**本地小说源**。请参阅[轻小说指南](/docs/guides/novels#local-novels)。
:::

## 创建本地作品 {#creating-local-series}

1. 在你指定为存储位置的目录中（例如 `/Nekoyomi/`），应该有一个 `local` 文件夹。将结构正确的作品放入该文件夹中（例如 `/Nekoyomi/local/`）。

    > 如果以文件夹形式添加作品，建议在本地文件夹中添加一个名为 `.nomedia` 的文件，这样图片就不会出现在相册中。

1. 现在，你应该可以在 <nav to="sources"> 的**本地图源**中访问这些作品了。

如果你添加了更多章节，则需要手动刷新章节列表（下拉列表即可）。

支持的章节格式包括内含图片（如 `.jpg`、`.png` 等）的文件夹，以及压缩文件（`ZIP`/`CBZ`、`RAR`/`CBR`、`7Z`/`CB7`、`TAR`/`CBT` 和 `EPUB`）。
如果想以文本形式阅读 `.epub` 格式的轻小说，请改用[本地小说源](/docs/guides/local-novel-source/)。
不过，使用文件夹和 `ZIP`/`CBZ` 的性能会更好。

请注意，一个文件夹或压缩文件会被视为一个章节。例如，Nekoyomi 不会自动将包含多个章节的 `EPUB` 文件在应用中拆分成多个单独的章节。

### 文件夹结构 {#folder-structure}

Nekoyomi 要求本地作品采用特定的文件夹结构，才能被正确处理。
本地作品会从 `local` 文件夹中读取。
每部作品都必须有一个 `Series` 文件夹和一个 `Chapter` 文件夹。
图片则放入章节文件夹中。
关于压缩文件的更多信息，请参阅下文。
你可以参考以下示例：

:::info 示例
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
    <span class="folder root">[你的存储位置]/local</span>
    <li>
      <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
      <span class="folder main">[作品标题]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="文件" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder">chapter_n</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Nekoyomi 会在同一部作品中识别出三个章节。
包含图片的文件夹路径中必须同时包含作品标题和章节名称（如上所示）。

### 压缩文件 {#archive-files}

支持 `ZIP`/`CBZ` 等压缩文件，但不支持压缩文件内部的文件夹结构。
压缩文件中的所有文件夹都会被忽略。
你必须将压缩文件放在 `Series` 文件夹中，其文件名将成为 `Chapter` 的标题。
压缩文件中的所有图片，无论文件夹结构如何，都会成为该章节的页面。

#### 示例 {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
    <span class="folder root">[你的存储位置]/local</span>
    <li>
      <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
      <span class="folder main">[作品标题]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="文件" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="压缩文件" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="文件" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="文件" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="压缩文件" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="文件" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="文件" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="压缩文件" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="文件" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="文件" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
