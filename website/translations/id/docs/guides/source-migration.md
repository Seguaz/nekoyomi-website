---
title: Migrasi sumber
titleTemplate: Panduan
description: Migrasi adalah proses memindahkan serial antarsumber tanpa kehilangan progres.
---

# Migrasi sumber {#source-migration}
Migrasi adalah proses memindahkan serial antarsumber tanpa kehilangan progres. Proses ini paling sering digunakan ketika sebuah sumber sudah tidak dapat diakses atau ketika sumber lain lebih mutakhir.

::: warning
Selalu pastikan Anda memiliki cadangan untuk berjaga-jaga jika terjadi hal yang tidak terduga.
:::

::: danger
Episode/bab yang sudah diunduh tidak ikut dipindahkan saat migrasi.

Migrasi pada episode/bab yang sudah diunduh dapat meninggalkan unduhannya.
Anda perlu menghapusnya secara manual dengan pengelola file.
:::

## Panduan migrasi {#migration-guide}

::::tabs
==Nekoyomi
### Bermigrasi dari Serial {#migrating-from-series}

1. Ketuk sebuah **Serial** di Pustaka Anda.
1. Ketuk **Overflow** -> **Migrasi**.
    > **Nekoyomi** akan melakukan pencarian global di semua sumber yang telah Anda pasang dan aktifkan.
1. Pilih **Sumber** yang ingin Anda cari dan jadikan _tujuan_ migrasi, lalu tekan panah di kanan bawah.
1. Tunggu hingga serial ditemukan, lalu pilih _selesai_ di kanan atas, dan selesai.

    > Jika serial tidak ditemukan atau hasilnya salah, Anda dapat mencarinya secara manual dengan menekan Overflow -> **Cari secara manual**

### Bermigrasi dari Sumber {#migrating-from-source}

1. Ketuk Jelajahi di bilah navigasi bawah.
1. Buka tab **Migrasi Anime**, **Migrasi Manga**, atau **Migrasi Novel** di bagian atas.
1. Pilih **Sumber** _asal_ migrasi.
1. Ketuk **Serial** yang ingin Anda migrasikan _dari_ **Sumber** tersebut.

    > **Nekoyomi** akan melakukan pencarian global di semua sumber yang telah Anda pasang dan aktifkan.
1. Pilih **Sumber** _tujuan_ migrasi dengan mengetuk gambar mini **Serial**.
1. Pilih data mana yang ingin Anda pindahkan, dan selesai.

### Memigrasikan beberapa serial sekaligus {#migrating-several-series-at-once}

1. Ketuk Jelajahi di bilah navigasi bawah lalu buka tab **Migrasi Anime**, **Migrasi Manga**, atau **Migrasi Novel**.
1. Pilih **Sumber** _asal_ migrasi.
1. Tekan lama sebuah **Serial** untuk mulai memilih, lalu ketuk serial lain yang ingin Anda migrasikan (atau gunakan **Pilih semua**).
1. Ketuk panah **Migrasi** di bilah alat. **Nekoyomi** mencari setiap serial di sumber-sumber Anda dan menampilkan kecocokan terbaik yang ditemukan.
1. Tinjau hasilnya. Ketuk menu <nav to="overflow"> pada kartu mana pun untuk memilih kecocokan lain secara manual atau untuk melewati serial tersebut.
1. Ketuk **Migrasikan semua**.
1. Di **Pilih data yang ikut dipindah**, pilih apa saja yang ingin dibawa (seperti **Bab** atau **Episode**, **Kategori**, dan **Sampul kustom**) serta apakah file unduhan serial lama ikut dihapus (**Hapus unduhan**).
1. Ketuk **Pindah** untuk mengganti serial lama, atau **Salin** untuk menyimpan keduanya.

::::

## Prioritas sumber {#source-priority}

Anda dapat memilih urutan pencarian sumber saat melakukan migrasi.

1. Di layar migrasi, buka **Prioritas sumber**.
1. Seret sumber pilihan Anda ke atas. Kecocokan akan dicari di sana terlebih dahulu, baru kemudian di sumber lainnya.
1. Hapus centang sebuah sumber untuk melewatinya, dan gunakan chip bahasa untuk hanya menampilkan sumber dalam bahasa tertentu.

Urutan yang sama digunakan oleh [peralihan sumber otomatis](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback) di pemutar video.

::: tip
Migrasi memperhatikan jenis konten: novel hanya dicocokkan dengan sumber novel, dan manga hanya dengan sumber manga.
:::
