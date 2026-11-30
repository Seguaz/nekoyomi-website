---
title: Penyuntingan lanjutan
titleTemplate: Sumber lokal - Panduan
description: Penyuntingan metadata serial lokal tingkat lanjut untuk pengaturan pustaka yang lebih baik.
---

# Penyuntingan lanjutan {#advanced-editing}
Penyuntingan metadata serial lokal tingkat lanjut untuk pengaturan pustaka yang lebih baik.

## Menyunting detail serial lokal {#editing-local-series-details}

Anda dapat menambahkan detail ke serial lokal.
Seperti serial dari sumber lain, Anda dapat menambahkan informasi tentang serial tersebut, seperti tag `author`, `artist`, `description`, dan `genre`.

Untuk mengimpor detail bersama serial lokal Anda, Anda harus membuat file JSON dengan nama `details.json`.
File ini harus diletakkan di dalam folder **Series**.
File ini akan berisi detail lengkap tentang serial dalam format `JSON`.
Anda dapat melihat contoh di bawah tentang cara membuat file tersebut.
Setelah file tersebut ada, aplikasi seharusnya memuat datanya saat Anda pertama kali membuka serial tersebut, atau Anda dapat menarik ke bawah untuk memuat ulang detailnya.

Anda dapat menyalin contoh berikut dan menyunting detailnya sesuai kebutuhan:

```json
{
  "title": "Example Title",
  "author": "Example Author",
  "artist": "Example Artist",
  "description": "Example Description",
  "genre": ["genre 1", "genre 2", "etc"],
  "status": "0",
  "_status values": ["0 = Unknown", "1 = Ongoing", "2 = Completed", "3 = Licensed", "4 = Publishing finished", "5 = Cancelled", "6 = On hiatus"]
}
```
::: tip
Jika Anda tidak ingin membuat file `details.json` secara manual, Anda dapat menggunakan aplikasi Android [Koguma](https://github.com/ghostbear/koguma/releases/latest) atau [situs web ini](https://aniyomi-local.netlify.app/manga)
:::

## Menyunting detail bab {#editing-chapter-details}

Dengan cara yang sama, detail setiap bab dapat disesuaikan dengan file JSON.

Untuk menyesuaikan detailnya, buat file JSON dengan nama `chapters.json`.
File ini harus diletakkan di dalam folder **Series**.
Struktur file JSON ini berupa daftar objek JSON.
Setiap objek JSON harus berisi kunci `chapter_number` dan secara opsional kunci `name`, `date_upload`, atau `scanlator`.

Contohnya sebagai berikut:

```json
[
  {
    "chapter_number": 1,
    "name": "Ch 1 - His Name Is...",
    "date_upload": "2022-03-22T00:00:00"
  },
  {
    "chapter_number": 1.5,
    "name": "Ch 1.5 - Genius",
    "scanlator": "TranslatingTeam"
  }
]
```
::: warning Untuk informasi Anda
Karena Nekoyomi akan menggunakan kunci `chapter_number` untuk mencocokkan bab, urutan objek JSON di dalam daftar tidak berpengaruh.
:::

## Menggunakan gambar sampul kustom {#using-a-custom-cover-image}

Anda juga dapat menggunakan gambar kustom sebagai sampul untuk setiap serial lokal.

Untuk melakukannya, Anda cukup meletakkan file gambar, yang harus diberi nama `cover.jpg`, di root folder serial tersebut.
Aplikasi kemudian akan menggunakan gambar kustom Anda di daftar sumber lokal.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
