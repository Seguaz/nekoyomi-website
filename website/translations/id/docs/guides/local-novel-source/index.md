---
title: Sumber lokal novel
titleTemplate: Panduan
description: Baca light novel EPUB milik Anda sendiri di Nekoyomi dengan Sumber lokal novel.
---

# Sumber lokal novel {#local-novel-source}

Jika Anda memiliki light novel dalam bentuk file `.epub`, Anda dapat membacanya di **Nekoyomi** dengan **Sumber lokal novel**.
Novel tersebut masuk ke pustaka, pembaruan, dan riwayat novel Anda, serta dibuka di [pembaca teks](/docs/guides/novels#reading).

## Mengimpor dari aplikasi {#importing-from-the-app}

Cara termudah untuk menambahkan novel adalah dengan mengimpornya langsung dari **Nekoyomi**, tanpa pengelola file.

1. Buka tab **Sumber novel** di <nav to="main_browse"> lalu ketuk **Sumber lokal novel**.
1. Ketuk tombol **Impor** di bilah alat.
1. Masukkan judul untuk novel tersebut.
1. Ketuk **Tambahkan file** atau **Tambahkan folder** lalu pilih file `.epub` Anda. Jenis file lain akan dilewati.
1. Ketuk **Impor**, dan novel tersebut akan muncul di Sumber lokal novel.

**Nekoyomi** menyalin file ke folder `localnovel` miliknya, sehingga file asli Anda tidak tersentuh.
Untuk menambahkan volume lain nanti, impor volume tersebut dengan judul yang sama.

::: tip Menghapus novel lokal
Tekan lama sebuah novel di Sumber lokal novel lalu pilih **Hapus dari lokal** untuk menghapusnya beserta file salinannya.
:::

## Membuat novel lokal {#creating-local-novels}

1. Di lokasi penyimpanan Anda (misalnya, `/Nekoyomi/`), seharusnya terdapat folder `localnovel`. Letakkan novel Anda di dalamnya (misalnya `/Nekoyomi/localnovel/`).
1. Sekarang Anda seharusnya dapat mengakses novel tersebut di tab **Sumber novel** pada <nav to="main_browse">, di **Sumber lokal novel**.

Jika nanti Anda menambahkan file lagi, tarik daftar bab ke bawah untuk memuatnya ulang.

Format yang didukung adalah `.epub`.

### Struktur folder {#folder-structure}

Setiap novel memerlukan foldernya sendiri di dalam `localnovel`. Nama folder tersebut adalah judul novelnya.
Setiap file `.epub` di dalamnya adalah satu bab, sehingga Anda dapat memiliki satu file untuk setiap volume.
Bab diberi nomor berdasarkan nama filenya.

:::info Contoh
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
    <span class="folder root">[lokasi penyimpanan Anda]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Folder" class="tree-icon icon-folder">
      <span class="folder main">[judul novel]</span>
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

## Sampul dan detail {#covers-and-details}

- **Sampul:** gambar bernama `cover` (misalnya `cover.jpg`) di folder novel akan digunakan sebagai sampul. Jika tidak ada, **Nekoyomi** menggunakan gambar pertama dari `.epub` pertama dan menyimpannya sebagai `cover.jpg`.
- **Pengarang dan deskripsi:** keduanya dibaca dari file `.epub`.
- **Nama bab:** setiap bab mengambil judul yang tersimpan di `.epub`-nya.

Untuk mengatur detailnya sendiri, tambahkan file `details.json` ke folder novel (dan file `chapters.json` untuk nama bab), seperti yang dijelaskan dalam [panduan penyuntingan lanjutan](/docs/guides/local-manga-source/advanced). Cara ini juga berlaku untuk novel.

::: tip
File `.epub` yang sebagian besar berisi gambar (seperti volume manga) akan dibuka di pembaca manga, bukan di pembaca teks.
Novel lokal tidak dapat diunduh, karena sudah tersimpan di perangkat Anda.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
