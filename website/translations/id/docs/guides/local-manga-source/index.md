---
title: Sumber lokal
titleTemplate: Panduan
description: Untuk pengguna yang ingin mengunduh dan mengatur media mereka sendiri.
---

# Sumber lokal {#local-source}

Jika Anda suka mengunduh dan mengatur media sendiri, Anda tentu ingin tahu cara mengelola serial Anda sendiri di Nekoyomi.

::: warning
Halaman ini membahas beberapa fitur lanjutan.
:::

## Mengimpor dari aplikasi {#importing-from-the-app}

Cara termudah untuk menambahkan serial adalah dengan mengimpornya langsung dari **Nekoyomi**, tanpa pengelola file.

1. Buka <nav to="sources"> lalu ketuk **Sumber lokal**.
1. Ketuk tombol **Impor** di bilah alat.
1. Masukkan judul untuk serial tersebut.
1. Ketuk **Tambahkan file** atau **Tambahkan folder** lalu pilih apa yang ingin Anda impor. Subfolder bab akan tetap menjadi bab.
1. Konfirmasi, dan serial tersebut akan muncul di Sumber lokal.

**Nekoyomi** menyalin file ke folder `local` miliknya, sehingga file asli Anda tidak tersentuh.

::: tip Menghapus serial lokal
Tekan lama sebuah serial di Sumber lokal lalu pilih **Hapus dari lokal** untuk menghapusnya beserta file salinannya.
Jika nanti Anda mengimpor judul yang sama lagi, judul tersebut akan dimulai dari awal.
:::

::: tip Light novel
Untuk novel teks dalam format `.epub`, gunakan **Sumber lokal novel**. Lihat [panduan light novel](/docs/guides/novels#local-novels).
:::

## Membuat serial lokal {#creating-local-series}

1. Di lokasi yang Anda tetapkan sebagai lokasi penyimpanan (misalnya, `/Nekoyomi/`), seharusnya terdapat folder `local`. Letakkan serial dengan struktur yang benar di dalamnya (misalnya `/Nekoyomi/local/`).

    > Jika menambahkan serial dalam folder, disarankan untuk menambahkan file bernama `.nomedia` ke folder lokal agar gambar tidak muncul di galeri.

1. Sekarang Anda seharusnya dapat mengakses serial tersebut di <nav to="sources"> pada **Sumber lokal**.

Jika Anda menambahkan bab lagi, Anda harus memuat ulang daftar bab secara manual (dengan menarik daftar ke bawah).

Format bab yang didukung adalah folder berisi gambar (seperti `.jpg`, `.png`, dll.) atau file arsip (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT`, dan `EPUB`).
Untuk membaca light novel `.epub` sebagai teks, gunakan [Sumber lokal novel](/docs/guides/local-novel-source/) sebagai gantinya.
Namun, performa yang lebih baik bisa didapatkan dengan direktori dan `ZIP`/`CBZ`.

Perlu diketahui bahwa satu folder atau satu file arsip diperlakukan sebagai satu bab. Misalnya, Nekoyomi tidak akan secara otomatis memecah file `EPUB` yang berisi beberapa bab menjadi bab-bab terpisah di dalam aplikasi.

### Struktur folder {#folder-structure}

Nekoyomi memerlukan struktur folder tertentu agar serial lokal dapat diproses dengan benar.
Serial lokal akan dibaca dari folder `local`.
Setiap serial harus memiliki folder `Series` dan folder `Chapter`.
Gambar kemudian diletakkan di dalam folder bab.
Lihat di bawah untuk informasi lebih lanjut tentang file arsip.
Anda dapat merujuk ke contoh berikut:

:::info Contoh
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
    <span class="folder root">[lokasi penyimpanan Anda]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">[judul serial]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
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

Nekoyomi akan melihat tiga bab dalam satu serial.
Jalur ke folder yang berisi gambar harus mengandung judul serial sekaligus nama bab (seperti terlihat di atas).

### File arsip {#archive-files}

File arsip seperti `ZIP`/`CBZ` didukung, tetapi struktur folder di dalamnya tidak.
Folder apa pun di dalam file arsip akan diabaikan.
Anda harus meletakkan arsip di dalam folder `Series`, dan namanya akan menjadi judul `Chapter`.
Semua gambar di dalam arsip, apa pun struktur foldernya, akan menjadi halaman untuk bab tersebut.

#### Contoh {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
    <span class="folder root">[lokasi penyimpanan Anda]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">[judul serial]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="File terkompresi" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="File terkompresi" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="File terkompresi" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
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
