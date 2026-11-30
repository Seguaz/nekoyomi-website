---
title: Local novel source
titleTemplate: Guides
description: Read your own EPUB light novels in Nekoyomi with the Local novel source.
---

# Local novel source {#local-novel-source}

If you have light novels as `.epub` files, you can read them in **Nekoyomi** with the **Local novel source**.
They go to your novel library, updates and history, and they open in the [text reader](/docs/guides/novels#reading).

## Importing from the app {#importing-from-the-app}

The easiest way to add novels is to import them from **Nekoyomi** itself, without a file manager.

1. Open the **Novel sources** tab in <nav to="main_browse"> and tap the **Local novel source**.
1. Tap the **Import** button in the toolbar.
1. Enter a title for the novel.
1. Tap **Add files** or **Add folder** and pick your `.epub` files. Other file types are skipped.
1. Tap **Import**, and the novel appears in the Local novel source.

**Nekoyomi** copies the files into its `localnovel` folder, so your original files aren't touched.
To add more volumes later, import them with the same title.

::: tip Deleting local novels
Long-press a novel in the Local novel source and choose **Delete from local** to remove it and its copied files.
:::

## Creating local novels {#creating-local-novels}

1. In your storage location (e.g., `/Nekoyomi/`), there should be a `localnovel` folder. Place your novels inside it (e.g. `/Nekoyomi/localnovel/`).
1. You should now be able to access the novels in the **Novel sources** tab of <nav to="main_browse"> under **Local novel source**.

If you add more files later, pull down the chapter list to refresh it.

The supported format is `.epub`.

### Folder structure {#folder-structure}

Each novel needs its own folder inside `localnovel`. The folder name is the novel's title.
Each `.epub` file inside it is one chapter, so you can have one file per volume.
Chapters are numbered from their file names.

:::info Example
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
    <span class="folder root">[your storage location]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">[the novel title]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="File" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="File" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## Covers and details {#covers-and-details}

- **Cover:** an image named `cover` (e.g. `cover.jpg`) in the novel's folder is used as the cover. Without one, **Nekoyomi** uses the first image of the first `.epub` and saves it as `cover.jpg`.
- **Author and description:** they are read from the `.epub` files.
- **Chapter names:** each chapter takes the title stored in its `.epub`.

To set the details yourself, add a `details.json` file to the novel's folder (and a `chapters.json` file for chapter names), as explained in the [advanced editing guide](/docs/guides/local-manga-source/advanced). It works the same for novels.

::: tip
An `.epub` that is mostly pictures (such as a manga volume) opens in the manga reader instead of the text reader.
Local novels can't be downloaded, since they are already on your device.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
