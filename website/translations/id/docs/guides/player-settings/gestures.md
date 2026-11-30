---
title: Pengaturan gestur
titleTemplate: Pengaturan pemutar
description: Pengaturan gestur untuk pemutar video.
---

# Gestur {#gestures}

Bagian ini berisi pengaturan untuk gestur.

## Penggeser {#sliders}

### Ubah volume dan gestur kecerahan <Badge text="Aktif" type="info" /> {#enable-volume-and-brightness-gestures}

Opsi untuk mengaktifkan penggeser volume dan kecerahan saat menggeser ke atas atau ke bawah pada pemutar.

### Tukar penggeser volume dan kecerahan <Badge text="Matikan" type="info" /> {#swap-volume-and-brightness-slider}

Opsi untuk menukar posisi penggeser. Secara bawaan (nonaktif), geser di sisi kanan untuk volume dan geser di sisi kiri untuk kecerahan.

## Pencarian {#seeking}

### Ubah gestur gerakan horisontal <Badge text="Aktif" type="info" /> {#enable-horizontal-seek-gesture}

Opsi ini mengaktifkan atau menonaktifkan gestur pencarian horizontal, sehingga Anda dapat memajukan atau memundurkan video dengan menggeser ke kiri atau ke kanan pada pemutar.

### Tampilkan bar pencarian ketika pencari <Badge text="Matikan" type="info" /> {#show-seekbar-when-seeking}

Sudah cukup jelas.

### Standar lewati intro <Badge text="85s" type="info" /> {#default-skip-intro-length}

Durasi intro bawaan. Ketuk untuk mengubahnya ke nilai antara 1 dan 255 detik. Mengatur nilai ini ke 0 akan menonaktifkan tombol +85s untuk semua anime secara bawaan.

### Tekan dua kali untuk skip <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Mengetuk dua kali bagian kiri atau kanan pemutar akan memundurkan atau memajukan video sesuai durasi yang dipilih.

### Aktifkan pencarian akurat <Badge text="Matikan" type="info" /> {#enable-precise-seeking}

Jika diaktifkan, pencarian tidak akan berfokus pada keyframe, sehingga pencarian menjadi lebih lambat tetapi lebih akurat. Hal ini dapat berdampak negatif pada performa.

### Aktifkan AniSkip <Badge text="Matikan" type="info" /> {#enable-aniskip}

AniSkip adalah fitur yang dirancang untuk melewati bagian intro dan ending suatu episode secara otomatis.

::: warning Sebagai informasi
Agar AniSkip berfungsi, entri harus dilacak dengan AniList atau MyAnimeList.
:::

### Aktifkan otomatis skip <Badge text="Matikan" type="info" /> {#enable-auto-skip}

Jika diaktifkan, semua intro dan ending akan dilewati secara otomatis.

### Aktifkan tampilan Netflix <Badge text="Matikan" type="info" /> {#enable-netflix-style}

Jika diaktifkan dan intro atau ending tercapai, sebuah notifikasi singkat akan menampilkan sisa waktu sebelum bagian tersebut dilewati, dan selama waktu itu pengguna dapat memilih untuk tidak melewatinya.

### Tombol waktu habis <Badge text="5s" type="info" /> {#button-timeout}

Waktu yang diperlukan sebelum intro atau ending dilewati saat **tampilan Netflix** diaktifkan.

## Tekan dan tahan {#press-and-hold}

### Kecepatan saat ditahan <Badge text="Aktif" type="info" /> {#hold-speed}

Tekan dan tahan video untuk memutarnya dengan kecepatan 2x, lalu seret jari Anda ke kiri atau ke kanan untuk mengubah kecepatan (dari 0.25x hingga 4x). Lepaskan untuk kembali ke kecepatan normal.

## Ketuk dua kali {#double-tap}

Ubah fungsi ketuk dua kali di setiap area pemutar. Jika diatur ke **Kustom**, bagian kiri akan mengirim kode tombol `0x10001`, bagian tengah akan mengirim kode tombol `0x10002`, dan bagian kanan akan mengirim kode tombol `0x10003`.

## Kontrol media {#media-controls}

Ubah fungsi kontrol media. Jika diatur ke **Kustom**, tombol sebelumnya akan mengirim kode tombol `0x10004`, putar/jeda akan mengirim kode tombol `0x10005`, dan berikutnya akan mengirim kode tombol `0x10006`.
