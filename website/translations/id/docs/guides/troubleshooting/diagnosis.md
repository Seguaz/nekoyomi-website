---
title: Diagnosis
titleTemplate: Pemecahan masalah - Panduan
description: Mengalami masalah dengan sumber atau aplikasi? Ikuti langkah-langkah berikut untuk mengatasi masalah dan menemukan solusinya.
---

# Diagnosis {#diagnosis}

Mengalami masalah dengan sumber atau aplikasi?
Ikuti langkah-langkah berikut untuk mengatasi masalah dan menemukan solusinya.

## Diagnosis utama {#primary-diagnosis}

1. **Perbarui ekstensi**: Periksa pembaruan di <nav to="extensions">; seharusnya tidak ada pembaruan yang tertunda.
1. **Perbarui aplikasi**: Buka <nav to="about"> lalu ketuk **Periksa pembaruan**.
1. **Segarkan serial secara manual**: Tarik ke bawah untuk menyegarkan serial yang bermasalah secara manual.
1. **Uji serial lain**: Coba serial lain dari sumber yang sama.
1. **Perbarui WebView**: Pastikan WebView Anda versi terbaru.
1. **WebView publik**: Coba buka serial di WebView publik. Tunggu CAPTCHA atau perlindungan Cloudflare jika diperlukan.
1. **Ganti koneksi**: Beralih jaringan (Wi-Fi, data seluler, VPN) dan pastikan IP Anda berubah.
1. **Periksa bersama orang lain**: Minta orang lain untuk mereproduksi error tersebut.
1. **Status sumber**: Periksa status sumber di browser.
1. **Tombol coba lagi**: Cari tombol coba lagi di halaman serial.
1. **Pengaturan lanjutan**: Di <nav to="advanced">, coba opsi-opsi berikut:
   - Hapus cache bab dan episode
   - Hapus cookies
   - Hapus database
   - DNS melalui HTTPS
1. **Masalah unduhan**: Hapus antrean lalu coba unduh lagi.
1. **Mulai ulang Nekoyomi**: Tutup paksa aplikasi lalu buka kembali.

Jika salah satu solusi ini membantu, lihat [Masalah pribadi](#personalized-issue).
Jika masalahnya tidak hanya dialami oleh Anda, lihat [Masalah yang meluas](#widespread-issue).

Jika tidak ada solusi yang membantu, coba bertanya di [server Discord](https://discord.gg/ZAUadQD5EM) kami.

Periksa kanal-kanal Discord terlebih dahulu untuk melihat apakah masalah Anda sudah diketahui.
Jika belum tercantum, sebutkan versi aplikasi Anda serta sumber, anime, dan episode yang bermasalah.

::: tip Pembaruan ekstensi mungkin dapat memperbaiki masalah Anda
Tunggu atau periksa pembaruan ekstensi jika Anda belum melakukannya.
Tidak ada perkiraan waktu untuk pembaruan.
:::

## Masalah pribadi {#personalized-issue}
Jika hanya Anda yang mengalami suatu masalah, Anda mungkin terkena perlindungan [Cloudflare](/docs/guides/troubleshooting/#cloudflare), pemblokiran IP, atau tindakan pencegahan lain yang dipasang pemilik situs web terhadap program seperti **Nekoyomi**.

**Untuk meminimalkan masalah di kemudian hari:**
- Hindari menggunakan fitur unduhan dengan sumber tersebut.
- Kurangi jumlah serial di pustaka Anda yang berasal dari sumber tersebut.

::: warning
Ini adalah pedoman umum, karena setiap situs memiliki batasan dan pemicu tersendiri yang tidak diungkapkan.
:::

## Masalah yang meluas {#widespread-issue}
Jika semua orang mengalami masalah yang sama, masalahnya mungkin ada pada ekstensi atau aplikasi:

1. Periksa [issue yang terbuka](https://github.com/Seguaz/Nekoyomi/issues)
2. Periksa [issue yang sudah ditutup](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed), siapa tahu masalahnya sudah diperbaiki tetapi belum dirilis.
3. Jika tidak ditemukan, buat issue baru.

::: warning
Jika situsnya sendiri yang bermasalah, satu-satunya solusi adalah bersabar hingga situs tersebut berfungsi kembali.
:::
