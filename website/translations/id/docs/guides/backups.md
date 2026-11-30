---
title: Cadangan
titleTemplate: Panduan
description: Cadangan membantu Anda agar tidak kehilangan pustaka jika terjadi sesuatu.
---

# Cadangan {#backups}

Cadangan di **Nekoyomi** kompatibel antarberbagai versi aplikasi.

::: tip Cara membuat cadangan
1. Buka <nav to="data-and-storage">.
1. Pilih **Buat cadangan** lalu pilih lokasi untuk menyimpannya.

![Cadangan dan Pemulihan](/docs/guides/backups/backup.light.webp#light =414x194)

![Cadangan dan Pemulihan](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## Detail umum cadangan {#general-backup-details}

### Apa saja yang disertakan dalam cadangan? {#what-s-included-in-a-backup}
- **Judul** (anime, manga, dan novel)
- **Kategori**, termasuk kategori novel
- **Episode yang sudah ditonton / Bab yang sudah dibaca** untuk judul di Pustaka
- Penghitung **Jumlah ditonton / Jumlah dibaca**
- **Pengaturan pelacakan**
- **Riwayat tonton/baca**
- **Informasi serial**
  - Pengarang, Ilustrator, Tanggal Ditambahkan ke Pustaka, Penampil yang Dipilih, Durasi Membaca, dll.
- **Ekstensi** yang digunakan
- **Pengaturan**, termasuk pengaturan aplikasi dan pengaturan khusus sumber

### Apa saja yang TIDAK disertakan dalam cadangan? {#what-s-not-included-in-a-backup}
- **Riwayat tonton/baca** dari judul yang TIDAK ada di pustaka
- Episode/bab yang **diunduh**, termasuk episode/bab dari [sumber lokal](/docs/faq/browse/local-source.md)
- **Sampul kustom**

## Memulihkan cadangan {#restoring-a-backup}
Pemulihan cadangan dapat dilakukan melalui pengaturan "Data dan penyimpanan".

Agar proses pemulihan berjalan lancar, ingatlah untuk:

1. Masuk ke layanan pelacakan yang sebelumnya Anda gunakan.
1. Mengunduh ekstensi apa pun yang Anda gunakan dalam cadangan Anda.

Sebelum mulai mengimpor cadangan yang dipilih, aplikasi akan mengingatkan pengguna tentang hal-hal ini.

### Memindahkan unduhan ke instalasi baru {#transferring-downloads-to-a-new-installation}
Anda dapat memindahkan episode/bab serial yang sudah diunduh dari satu versi **Nekoyomi** ke versi lainnya
dengan menentukan Lokasi Unduhan secara benar.

## Saran untuk cadangan {#suggestions-for-backups}

### Mengaktifkan pencadangan otomatis {#enabling-automatic-backups}
Sangat disarankan untuk mengaktifkan pencadangan otomatis agar Anda dapat memulihkan data jika terjadi masalah.

::: tip Cara mengaktifkan pencadangan otomatis
1. Buka <nav to="data-and-storage">.
1. Atur **frekuensi pencadangan** untuk menjadwalkan pencadangan otomatis.
Dengan begitu, Anda dapat memulihkan data dari kegagalan yang fatal.

![Pencadangan otomatis](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![Pencadangan otomatis](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### Menyinkronkan cadangan dengan layanan cloud eksternal {#syncing-backups-with-external-cloud-services}
Sinkronisasi antarperangkat di **Nekoyomi** saat ini belum tersedia, tetapi pengguna dapat menggunakan
[Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)
untuk menyinkronkan file cadangan ke Drive secara otomatis dengan langkah-langkah berikut:

1. Pasang aplikasi dari tautan di atas
2. Aktifkan [Pencadangan otomatis](/docs/guides/backups#enabling-automatic-backups) dan atur ke frekuensi serta lokasi penyimpanan yang Anda inginkan.
3. Unduh cadangan terbaru dari Google Drive dan pulihkan di perangkat mana pun yang Anda miliki

Pengguna yang sudah terbiasa dengan [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
atau [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) dapat mengatur sinkronisasi otomatis cadangan mereka dengan cara serupa.

## Informasi tambahan untuk fork {#additional-information-for-forks}

::: warning
Bagian ini membahas beberapa detail tambahan terkait fork (versi alternatif dari aplikasi).
:::

**Nekoyomi**, **Aniyomi**, **Mihon**, dan sebagian besar fork-nya mendukung format `.tachibk`/`.proto.gz` untuk mencadangkan/memulihkan pustaka Anda.

Selain itu, beberapa fork memiliki batasan khusus terkait pemulihan cadangan:

- Semua fork memiliki pengaturan dan perubahan khusus fork yang mungkin tersimpan di Cadangan.
  Pengaturan tersebut tidak dipulihkan di **Nekoyomi** dan akan hilang saat membuat cadangan baru.
- Novel dan kategori novel adalah fitur **Nekoyomi**, sehingga aplikasi lain tidak dapat memulihkannya sebagai novel.

Perhatikan batasan-batasan ini saat menangani cadangan di berbagai fork **Aniyomi** dan **Mihon**.
