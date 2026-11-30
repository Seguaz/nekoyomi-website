---
title: Light novel
titleTemplate: Panduan
description: Cara menambahkan sumber novel, membaca light novel sebagai teks, dan mengatur pustaka novel Anda di Nekoyomi.
---

# Light novel {#light-novels}

**Nekoyomi** memperlakukan light novel sebagai jenis konten tersendiri, berdampingan dengan anime dan manga.
Novel memiliki pustaka terpisah, kategori terpisah, serta bagiannya sendiri di Pembaruan dan Riwayat, dan dibuka di pembaca teks yang dirancang untuk sesi membaca yang panjang.

## Menampilkan tab Novel {#show-the-novels-tab}

Instalasi baru maupun yang sudah ada tidak menampilkan tab **Novel** di bilah bawah secara bawaan.
Sebelum Anda menambahkannya, Anda dapat membuka pustaka novel dari tab <nav to="main_more">.

Untuk menambahkannya ke bilah bawah:

1. Buka <nav to="appearance"> -> **Gaya navigasi**.
1. Centang **Novel** lalu seret ke posisi yang Anda inginkan.

## Menambahkan sumber novel {#add-novel-sources}

Sumber novel berasal dari repositori ekstensi novel, sama seperti sumber manga dan anime.

1. Buka <nav to="browse"> -> **Repo ekstensi novel**.
    > Anda juga dapat membuka tab **Ekstensi novel** di <nav to="main_browse"> lalu mengetuk tombol untuk menambahkan repositori.
1. Tempelkan URL repositori (biasanya berakhiran `index.min.json`).
1. Buka tab **Ekstensi novel** di <nav to="main_browse"> lalu pasang ekstensi yang Anda inginkan.
1. Sumber yang terpasang akan muncul di tab **Sumber novel**.

::: warning Format repositori
Nekoyomi menggunakan repositori novel dalam format **tsundoku / NovelSourcery** (`index.min.json` atau `index.pb`).
Repositori yang dibuat untuk aplikasi lain, seperti Mangayomi atau LNReader, menggunakan format yang berbeda dan tidak dapat ditambahkan.
:::

::: tip
Aksi **Filter** di tab sumber dan ekstensi novel hanya menampilkan bahasa novel.
:::

## Membaca {#reading}

Novel otomatis dibuka di pembaca teks.
Gulir untuk membaca di dalam sebuah bagian dan geser untuk berpindah antarbagian. Ilustrasi bab dan sampul ditampilkan langsung di dalam teks.
Sebuah bab ditandai sudah dibaca saat Anda mencapai akhir teksnya, bukan saat Anda membukanya.

### Pengaturan pembaca {#reader-settings}

Buka pengaturan pembaca (tombol ⚙ di menu pembaca) untuk menyesuaikan teks.

Di tab **Mode membaca**, Anda dapat mengubah:

- **Ukuran teks**.
- **Jenis huruf**: serif, sans, atau mono.
- **Spasi baris** dan **Margin**.
- **Ratakan teks**.

Di tab **Umum**, Anda dapat memilih warna latar, termasuk **Krem**, latar hangat menyerupai kertas dengan teks berwarna sepia.

### Gulir otomatis {#auto-scroll}

1. Ketuk tombol ▶ **Gulir otomatis** di menu pembaca.
1. Atur kecepatannya dengan **Kecepatan gulir otomatis** di tab **Mode membaca** pada pengaturan pembaca.

Selama gulir otomatis berjalan, layar akan tetap menyala.
Ketuk layar untuk menjedanya. Menggeser hanya menjedanya sesaat, lalu gulir otomatis akan berlanjut.
Saat sebuah bab berakhir, gulir otomatis berlanjut ke bab berikutnya, dan berhenti di akhir bab terakhir.

## Unduhan {#downloads}

Bab novel dapat diunduh seperti bab manga, dan bab yang sudah diunduh dapat dibaca secara offline.

## Novel lokal {#local-novels}

Untuk membaca file `.epub` milik Anda sendiri, gunakan **Sumber lokal novel** di tab **Sumber novel**.

### Mengimpor dari aplikasi {#importing-from-the-app}

1. Buka **Sumber lokal novel**.
1. Ketuk tombol **Impor** di bilah alat.
1. Masukkan judul, lalu tambahkan file `.epub` (atau seluruh folder) dan konfirmasi.

### Menambahkan file secara manual {#adding-files-manually}

Anda juga dapat meletakkan novel di folder `localnovel` di dalam lokasi penyimpanan Anda (misalnya `/Nekoyomi/localnovel/`), dengan satu folder untuk setiap novel:

```
Nekoyomi/
└── localnovel/
    └── Novel title/
        ├── Volume 1.epub
        └── Volume 2.epub
```

File epub di Sumber lokal novel dihitung sebagai novel: file tersebut masuk ke pustaka, pembaruan, dan riwayat novel, serta dibuka di pembaca teks.

## Mengatur novel Anda {#organizing-your-novels}

- **Kategori:** kategori novel terpisah dari kategori manga. Kelola kategori tersebut di <nav to="categories"> -> **Novel**.
- **Pengaturan pustaka:** filter, filter tag, pengelompokan, penyematan, jumlah kolom, dan [serial kustom](/docs/faq/library#how-do-i-group-several-entries-into-one-series) bekerja sama seperti di pustaka manga, tetapi disimpan secara terpisah.
- **Pembaruan dan riwayat:** novel memiliki subtab **Novel** sendiri di Pembaruan dan Riwayat.
- **Pembaruan pustaka:** memuat ulang pustaka novel hanya memperbarui novel. Untuk memilih kategori novel mana yang disertakan atau dikecualikan dari pembaruan otomatis, buka <nav to="library">.
- **Migrasi:** gunakan tab **Migrasi Novel** di <nav to="main_browse">. Novel hanya dicocokkan dengan sumber novel.
- **Cadangan:** novel beserta kategorinya disertakan dalam cadangan Anda.
