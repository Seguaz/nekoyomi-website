---
title: Sumber anime lokal
titleTemplate: Panduan
description: Untuk pengguna yang ingin mengunduh dan mengatur media mereka sendiri.
---

# Sumber anime lokal {#local-anime-source}

Jika Anda suka mengunduh dan mengatur media sendiri, Anda tentu ingin tahu cara mengelola anime Anda sendiri di Nekoyomi.

::: warning
Halaman ini membahas beberapa fitur lanjutan.
:::

## Mengimpor dari aplikasi {#importing-from-the-app}

Cara termudah untuk menambahkan anime adalah dengan mengimpornya langsung dari **Nekoyomi**, tanpa pengelola file.

1. Buka <nav to="sources"> lalu ketuk **Sumber lokal anime**.
1. Ketuk tombol **Impor** di bilah alat.
1. Masukkan judul untuk anime tersebut.
1. Ketuk **Tambahkan file** atau **Tambahkan folder** lalu pilih apa yang ingin Anda impor. Video di dalam subfolder per episode akan diimpor sebagai episode.
1. Konfirmasi, dan anime tersebut akan muncul di Sumber lokal anime.

**Nekoyomi** menyalin file ke folder `localanime` miliknya, sehingga file asli Anda tidak tersentuh.

::: tip Menghapus anime lokal
Tekan lama sebuah anime di Sumber lokal anime lalu pilih **Hapus dari lokal** untuk menghapusnya beserta file salinannya.
Jika nanti Anda mengimpor judul yang sama lagi, judul tersebut akan dimulai dari awal.
:::

## Membuat serial lokal {#creating-local-series}

1. Di lokasi yang Anda tetapkan sebagai lokasi penyimpanan (misalnya, `/Nekoyomi/`), seharusnya terdapat folder `localanime`. Letakkan serial dengan struktur yang benar di dalamnya (misalnya `/Nekoyomi/localanime/`).

    > Jika menambahkan serial dalam folder, disarankan untuk menambahkan file bernama `.nomedia` ke folder lokal agar gambar dan video tidak muncul di galeri.

1. Sekarang Anda seharusnya dapat mengakses serial tersebut di <nav to="sources"> pada **Sumber lokal anime**.

Jika Anda menambahkan episode lagi, Anda harus memuat ulang daftar episode secara manual (dengan menarik daftar ke bawah).

Format episode yang didukung adalah file video `.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.wmv`, dan `.flv`.

### Struktur folder {#folder-structure}

Nekoyomi memerlukan struktur folder tertentu agar serial lokal dapat diproses dengan benar.
Anime lokal akan dibaca dari folder `localanime`.
Setiap serial harus memiliki folder `Anime`.
Video kemudian diletakkan di dalam folder Anime tersebut.
Lihat di bawah untuk informasi lebih lanjut tentang file arsip.
Anda dapat merujuk ke contoh berikut:

:::info Contoh
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
    <span class="folder root">[lokasi penyimpanan Anda]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">[judul anime]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
          <span class="file jpg">ep01<span class="file-extension">.mp4</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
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
