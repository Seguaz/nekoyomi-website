---
title: Penyimpanan
titleTemplate: Pertanyaan yang Sering Diajukan
description: Memahami Izin Penyimpanan.
---

# Lokasi penyimpanan {#storage-location}

Nekoyomi mengelola beberapa hal di dalam lokasi penyimpanan yang dipilih, termasuk pencadangan otomatis, unduhan bab, dan Sumber lokal.

Berikut gambaran struktur foldernya:

:::info Contoh
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
    <span class="folder root">[lokasi penyimpanan yang Anda pilih]</span>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="File" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="File" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder dynamic">Nama sumber (BAHASA)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
                <span class="folder dynamic">Judul anime</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="Video" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
                <span class="folder dynamic">Judul serial</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="File terkompresi" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="File terkompresi" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder dynamic">Judul anime</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder dynamic">Judul anime lain</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder dynamic">Judul serial</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="File terkompresi" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="File terkompresi" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder dynamic">Judul serial lain</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="File terkompresi" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder dynamic">Judul novel</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="File" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="File" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="File font" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="File font" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="File skrip" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="File konfigurasi skrip" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Awalan nama file cadangan dibuat unik untuk aplikasi ini guna menghindari kemungkinan bentrok antar-fork.

## Bermigrasi dari v0.14.x atau versi sebelumnya {#migrating-from-v0-14-x-or-earlier}

Jika sebelumnya Anda menggunakan lokasi bawaan, cukup pilih folder `Nekoyomi` yang sudah ada.

::: warning
Jika Anda sudah memiliki folder `downloads`, Anda harus memilih folder induknya (jika ada; hindari memilih root penyimpanan Anda) atau memindahkan unduhan Anda ke lokasi baru.

Perhatikan contoh ilustrasi di atas, di mana `downloads` adalah folder _di dalam_ lokasi yang sedang diatur, dan folder masing-masing sumber berada _di dalam_ folder `downloads` tersebut.
:::

Jika Anda perlu mengubah lokasi penyimpanan atau telah memindahkan file dari luar aplikasi, Anda mungkin perlu memaksa aplikasi untuk memeriksa ulang file-file tersebut dengan membuka <nav to="data-and-storage"> (atau <nav to="advanced">) lalu mengetuk **Mengindeks ulang unduhan**.

# Scoped Storage {#scoped-storage}

Sejak Android 11, sebagian besar aplikasi diwajibkan menggunakan [Scoped Storage](https://developer.android.com/about/versions/11/privacy/storage) demi keamanan yang lebih baik bagi pengguna, sehingga aplikasi tidak dapat membaca semua isi perangkat.

Hadirnya **Scoped Storage** memengaruhi berbagai fungsi yang berkaitan dengan penyimpanan di **Nekoyomi**.
Fungsi-fungsi ini dapat menjadi lebih lambat karena latensi bawaan **Scoped Storage**, seperti yang dibahas secara mendetail [di sini](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

Hal ini dapat memengaruhi tugas seperti menghapus bab, waktu pemuatan pustaka, akses ke file lokal seperti unduhan atau sumber lokal, dan lainnya. Seperti biasa, penggunaan penyimpanan internal lebih disarankan daripada kartu SD jika latensi menjadi perhatian Anda.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
