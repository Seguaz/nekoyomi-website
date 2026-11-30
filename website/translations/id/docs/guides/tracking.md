---
title: Pelacakan
titleTemplate: Panduan
description: Pelacakan membantu melacak pustaka Anda dengan berbagai layanan online.
---

# Pelacakan {#tracking}
Pelacakan membantu Anda mengirim bab yang sudah dibaca secara otomatis ke pelacak yang didukung, sehingga Anda dapat mencatat apa dan kapan Anda membacanya secara online.

## Layanan {#services}

[MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [MangaUpdates](https://www.mangaupdates.com/), [Shikimori](https://shikimori.one/), [Bangumi](https://bangumi.tv/), dan [Kitsu](https://kitsu.io/).

- Pelacakan dilakukan secara manual untuk setiap entri.
- Anda harus menonton persentase tertentu dari sebuah episode (diatur di Pengaturan Pemutar) agar episode ditandai sudah dilihat dan dilacak, atau membaca halaman terakhir sebuah bab agar bab ditandai sudah dibaca dan dilacak.
- Atur bab/episode dengan mengetuk atau menyeret penghitungnya.
- Progres offline akan disinkronkan saat online.
- Tanggal mulai diatur secara otomatis.
- Status penyelesaian diperbarui secara otomatis.
- Pelacakan bersifat satu arah: **Nekoyomi -> Pelacak**.

## Layanan yang disempurnakan {#enhanced-services}

::::tabs
==Komga
- Tidak perlu login terpisah.
- Pelacakan otomatis.
- Hanya berfungsi dengan sumber **Komga**.
- Sinkronisasi dua arah untuk bab lokal.
- Bab yang dibaca secara manual disinkronkan dengan sedikit jeda.
- Lacak otomatis saat ditambahkan ke pustaka: <nav to="tracking">.

> Pelajari cara menyiapkannya di situs web [Komga](https://komga.org/).
==Kavita
> Pelajari cara menyiapkannya di situs web [Kavita](https://www.kavitareader.com/).
==Suwayomi
> Pelajari cara menyiapkannya di situs web [Suwayomi](https://suwayomi.org/).
::::

## Light novel {#light-novels}

Novel juga memiliki tombol **Pelacakan**, dan menggunakan pelacak yang sama dengan manga.
Namun, sebagian besar pelacak tidak menyertakan light novel dalam hasil pencariannya, sehingga Anda mungkin tidak menemukan novel yang sedang Anda baca.

## Pertanyaan umum {#general-questions}

### Bagaimana cara masuk ke pelacak? {#how-do-i-log-in-to-trackers}
1. Buka <nav to="tracking">.
1. Ketuk pelacak yang diinginkan untuk mulai masuk.

### Bagaimana cara mengatur pelacakan untuk setiap serial? {#how-do-i-set-up-tracking-for-each-series}
1. Buka serial tersebut.
1. Ketuk **Pelacakan**.
1. Ketuk **Tambahkan pelacak** pada layanan yang diinginkan.

::: tip
Anda juga dapat mengubah kata kunci pencarian jika tidak ada yang cocok.
:::

### Bagaimana cara masuk dengan Kitsu? {#how-do-i-log-in-with-kitsu}
Untuk masuk dengan Kitsu, Anda harus menggunakan alamat email Anda sebagai nama pengguna.

### Tidak dapat menemukan serial di MyAnimeList? {#can-t-find-a-series-on-myanimelist}
Jika Anda tidak dapat menemukan serial berdasarkan namanya, Anda dapat mencarinya di MyAnimeList lalu mencarinya di **Nekoyomi** menggunakan format berikut: `id:<id from series URL>`.

Anda juga dapat mencari serial di daftar profil MAL Anda dengan menggunakan format berikut: `my:<series name>`.

::: warning Untuk informasi Anda
Issue GitHub terkait: [#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### Menemukan serial yang dilacak/tidak dilacak di pustaka Anda {#finding-tracked-untracked-series-in-your-library}
Buka <nav to="main_library">, lalu **Filter (kanan atas) -> tab Filter**, lalu **Aktifkan/nonaktifkan Dilacak**.
Jika Anda masuk ke lebih dari satu pelacak, aktifkan atau nonaktifkan pelacak yang ingin Anda sertakan atau kecualikan.
