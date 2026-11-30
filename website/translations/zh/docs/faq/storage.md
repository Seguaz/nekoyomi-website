---
title: 存储
titleTemplate: 常见问题
description: 了解存储权限。
---

# 存储位置 {#storage-location}

Nekoyomi 会在所选的存储位置中管理多项内容，包括自动备份、章节下载以及本地图源。

文件夹结构如下所示：

:::info 示例
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
    <span class="folder root">[你选择的存储位置]</span>
    <li>
      <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="文件" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="文件" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder dynamic">图源名称 (LANG)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
                <span class="folder dynamic">动画标题</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="视频" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="视频" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
                <span class="folder dynamic">作品标题</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="压缩文件" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="压缩文件" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder dynamic">动画标题</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="视频" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="视频" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder dynamic">其他动画标题</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="视频" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder dynamic">作品标题</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="压缩文件" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="压缩文件" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder dynamic">其他作品标题</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="压缩文件" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder dynamic">小说标题</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="文件" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="文件" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="字体文件" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="字体文件" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="脚本文件" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="文件夹" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="脚本配置文件" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

备份文件名使用本应用特有的前缀，以避免与其他分支应用发生冲突。

## 从 v0.14.x 或更早版本迁移 {#migrating-from-v0-14-x-or-earlier}

如果你之前使用的是默认位置，只需选择现有的 `Nekoyomi` 文件夹即可。

::: warning
如果你已有 `downloads` 文件夹，应选择它的上级文件夹（如适用；请避免选择存储的根目录），或者将下载内容移动到新的位置。

请注意上方的示例：`downloads` 是位于所设置位置*之中*的文件夹，而各个图源文件夹则位于该 `downloads` 文件夹*之中*。
:::

如果你需要更改存储位置，或者在应用外移动过文件，可能需要前往 <nav to="data-and-storage">（或 <nav to="advanced">）并点击**重建下载索引**，强制应用重新检查文件。

# 分区存储 {#scoped-storage}

从 Android 11 开始，大多数应用都被强制使用[分区存储](https://developer.android.com/about/versions/11/privacy/storage)，以便更好地保护用户安全，使应用无法读取设备上的所有内容。

**分区存储**的引入影响了 **Nekoyomi** 中多项与存储相关的功能。
由于**分区存储**固有的延迟，这些功能可能会变慢，详细讨论请参阅[这里](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/)。

这可能会影响删除章节、书架加载时间、访问下载内容或本地图源等本地文件，以及其他操作。一如既往，如果你在意延迟，建议使用内部存储而不是 SD 卡。

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
