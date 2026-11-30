---
title: 本地小说源
titleTemplate: 指南
description: 通过本地小说源，在 Nekoyomi 中阅读你自己的 EPUB 轻小说。
---

# 本地小说源 {#local-novel-source}

如果你有 `.epub` 格式的轻小说，可以通过**本地小说源**在 **Nekoyomi** 中阅读它们。
它们会进入你的小说书架、更新和历史记录，并在[文本阅读器](/docs/guides/novels#reading)中打开。

## 从应用内导入 {#importing-from-the-app}

添加小说最简单的方法是直接在 **Nekoyomi** 中导入，无需使用文件管理器。

1. 在 <nav to="main_browse"> 中打开**小说源**标签页，然后点击**本地小说源**。
1. 点击工具栏中的**导入**按钮。
1. 输入小说的标题。
1. 点击**添加文件**或**添加文件夹**，然后选择你的 `.epub` 文件。其他类型的文件会被跳过。
1. 点击**导入**，该小说就会出现在本地小说源中。

**Nekoyomi** 会将文件复制到它的 `localnovel` 文件夹中，因此不会改动你的原始文件。
如果之后要添加更多卷，请使用相同的标题导入。

::: tip 删除本地小说
在本地小说源中长按某部小说，然后选择**从本地删除**，即可删除该小说及其复制的文件。
:::

## 创建本地小说 {#creating-local-novels}

1. 在你的存储位置中（例如 `/Nekoyomi/`），应该有一个 `localnovel` 文件夹。将你的小说放入该文件夹中（例如 `/Nekoyomi/localnovel/`）。
1. 现在，你应该可以在 <nav to="main_browse"> 的**小说源**标签页中，通过**本地小说源**访问这些小说了。

如果之后添加了更多文件，下拉章节列表即可刷新。

支持的格式为 `.epub`。

### 文件夹结构 {#folder-structure}

每部小说都需要在 `localnovel` 中有一个单独的文件夹。文件夹名称就是小说的标题。
其中的每个 `.epub` 文件都是一个章节，因此你可以每卷使用一个文件。
章节会根据文件名进行编号。

:::info 示例
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
    <span class="folder root">[你的存储位置]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
      <span class="folder main">[小说标题]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="文件" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="文件" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="文件" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## 封面和详情 {#covers-and-details}

- **封面**：小说文件夹中名为 `cover` 的图片（例如 `cover.jpg`）会被用作封面。如果没有，**Nekoyomi** 会使用第一个 `.epub` 中的第一张图片，并将其保存为 `cover.jpg`。
- **作者和简介**：从 `.epub` 文件中读取。
- **章节名称**：每个章节使用其 `.epub` 中存储的标题。

如需自行设置详情，请在小说文件夹中添加 `details.json` 文件（章节名称则添加 `chapters.json` 文件），具体请参阅[高级编辑指南](/docs/guides/local-manga-source/advanced)。该方法同样适用于小说。

::: tip
主要由图片组成的 `.epub`（例如漫画单行本）会在漫画阅读器中打开，而不是在文本阅读器中打开。
本地小说无法下载，因为它们已经在你的设备上了。
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
