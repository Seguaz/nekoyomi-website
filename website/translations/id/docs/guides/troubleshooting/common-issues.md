---
title: Masalah umum
titleTemplate: Pemecahan masalah - Panduan
description: Mengalami masalah dengan sumber atau aplikasi? Berikut cara mengatasi kendala yang umum terjadi.
---

# Masalah umum {#common-issues}

Mengalami masalah dengan sumber atau aplikasi?
Berikut cara mengatasi kendala yang umum terjadi.

## Masalah dasar {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* Pindahkan sementara lokasi unduhan dari kartu SD, lalu kembalikan dan mulai ulang aplikasi.
* Nama file yang panjang dapat memicu masalah ini. Pengelola file Android tidak mendukung nama dengan **>255** karakter.
  * Jika Anda mengetahuinya, persingkat nama file/folder melalui komputer saat kartu SD terhubung.
* Jika tidak, hapus folder unduhan **Nekoyomi** di kartu SD.

### Masalah penyimpanan di Android 11+ {#storage-issues-with-android-11}
Lihat [bagian ini](/docs/faq/storage) di FAQ untuk mempelajari bagaimana Scoped Storage memengaruhi **Nekoyomi** di **Android 11+** dan cara memperbaikinya.

### Pemuatan lambat {#slow-loading}
Sumber yang lambat dapat disebabkan oleh situs yang lambat, koneksi internet Anda, atau pembatasan jumlah permintaan/pemblokiran IP yang diterapkan oleh sumber.

### Membaca terasa lambat {#reading-is-laggy}
* Disebabkan oleh gambar berukuran terlalu besar di dalam bab.
* Kosongkan RAM.
* Gunakan sumber dengan gambar yang lebih kecil.

### Aplikasi tidak terpasang {#app-not-installed}
Lihat bagian "[Tidak dapat memasang aplikasi atau ekstensi](/docs/guides/troubleshooting/#app-or-extension-installation-issues)".

## Error lanjutan {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
Error ini menandakan bahwa sumber yang dipilih dilindungi oleh **Cloudflare**.

Lihat [panduan Cloudflare](/docs/guides/troubleshooting/#cloudflare) untuk solusinya.
Jika masalah berlanjut, sumber tersebut mungkin memiliki perlindungan **Cloudflare** yang ketat.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
Error-error ini menandakan adanya masalah koneksi. Kemungkinan penyebabnya antara lain:

* Koneksi internet lemah.
* Aplikasi tidak memiliki akses internet.
* ISP Anda memblokir situs tersebut.
* Situs sedang tidak aktif.

Coba solusi berikut:

* Aktifkan **DNS melalui HTTPS (DoH)** di <nav to="advanced">.
* Ganti jaringan (Wi-Fi, data seluler, VPN).
* Mulai ulang router.

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
Masalah validasi pada sertifikat sumber.

Coba solusi berikut:

* Periksa apakah sertifikat sudah kedaluwarsa menggunakan SSL checker.
* Atur tanggal dan waktu perangkat dengan benar.
* Di <nav to="advanced">, coba **Hapus cache bab dan episode** dan **Hapus cookies**.
* Ganti jaringan (Wi-Fi, data seluler, VPN).
* Mulai ulang perangkat.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

Penyebab error yang berkaitan dengan penyimpanan:

* Penyimpanan penuh; periksa perangkat/kartu SD.
* Berikan **Nekoyomi** akses ke kartu SD di pengaturan Android.
* Masalah akses ke folder unduhan; periksa kembali jalurnya.
* Drive penyimpanan rusak atau tidak dapat diakses; periksa menggunakan pengelola file.

## Error HTTP {#http-errors}
Mengalami error HTTP? Berikut arti dan cara mengatasinya.

### `HTTP Error: 403` - Forbidden {#http-error-403-forbidden}
Kemungkinan penyebab error ini:
* Sumber yang dipilih memiliki perlindungan Cloudflare. Lihat [panduan Cloudflare](/docs/guides/troubleshooting/#cloudflare) untuk solusinya.
* Sumber mungkin sedang tidak aktif, telah menghapus serial tersebut, atau memblokir IP Anda.
  > Buka WebView untuk memastikannya.

### `HTTP Error: 404` - Not Found {#http-error-404-not-found}
Error ini kemungkinan menandakan sumber yang sedang tidak aktif atau serial yang telah dihapus.
* Gunakan **WebView** untuk memastikannya.
  > Pertimbangkan untuk beralih ke sumber lain untuk serial tersebut.

### `HTTP Error: 429` - Too Many Requests {#http-error-429-too-many-requests}
Error ini menandakan bahwa sumber untuk sementara memblokir IP Anda karena mengunduh/membaca terlalu cepat.

### `HTTP Error: 5xx` {#http-error-5xx}
Error seperti `500`, `502`, dan sebagainya menandakan adanya masalah di sisi server sumber.

[Periksa sumber di WebView](/docs/guides/troubleshooting/#accessing-websites-via-webview) untuk memastikan apakah sumber sedang tidak aktif.

### `HTTP Error: 1006` {#http-error-1006}
Error ini berarti IP Anda diblokir sementara oleh sumber.

### `HTTP Error: 1020` {#http-error-1020}
Error ini menandakan adanya pelanggaran aturan firewall yang ditetapkan oleh pemilik situs.
Pemilik situs mungkin meningkatkan perlindungan Cloudflare atau memblokir IP dari luar negaranya.

::: warning
Untuk error yang tidak tercantum atau jika petunjuk ini tidak membantu, lihat [Diagnosis](/docs/guides/troubleshooting/diagnosis).
:::
