---
title: Pemecahan masalah
titleTemplate: Panduan
description: Mengalami masalah dengan sumber atau aplikasi? Berikut cara mengatasinya.
---

# Pemecahan masalah {#troubleshooting}

Mengalami masalah dengan sumber atau aplikasi? Berikut cara mengatasinya.

Jangan lupa juga untuk melihat [Pertanyaan yang Sering Diajukan](/docs/faq/general) untuk cara mengatasi masalah umum.

## WebView {#webview}

### Mengakses situs web melalui WebView {#accessing-websites-via-webview}
Setelah Anda membuka sebuah sumber/serial, buka <nav to="webview">, atau cukup tekan ikon <nav to="webview-single"> langsung di dalam serial.

::: tabs
== Dari Jelajahi
1. Buka **Jelajahi** dari bilah navigasi bawah.
2. Ketuk sumber yang diinginkan.
3. Ketuk ikon **WebView** di bilah alat atas.
4. Selesaikan **CAPTCHA** jika muncul.
5. Tutup dengan mengetuk `X` di kiri atas.
== Dari serial
1. Buka sebuah serial.
2. Ketuk tombol ikon **WebView**.
3. Selesaikan **CAPTCHA** jika muncul.
4. Tutup dengan mengetuk `X` di kiri atas.
:::

### Menghapus cookies dan data WebView {#clearing-cookies-and-webview-data}
Ini akan mengembalikan **WebView** Anda ke kondisi bersih, termasuk menghapus status login apa pun.

1. Buka <nav to="advanced">.
1. Ketuk **Hapus cookies**.
1. Ketuk **Membersihkan data WebView**.

### Pembaruan WebView {#webview-update}
Untuk memperbarui **WebView**, Anda perlu mengetahui implementasi **WebView** mana yang digunakan di perangkat Anda.

Implementasi bawaan biasanya bergantung pada versi Android sebagai berikut:

::: tabs
== Android 10 ke atas
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 ke bawah
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** ke atas
Pengguna Android versi yang lebih baru dapat memeriksa/mengubah WebView di [Opsi Developer](https://developer.android.com/studio/debug/dev-options).
:::

::: warning Hati-hati dengan WebView non-standar
Menggunakan **WebView** non-standar (seperti **Firefox**) dapat menyebabkan **Nekoyomi** tidak berfungsi dengan baik atau mengalami crash.

Sebaiknya gunakan [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) atau [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome) standar.
:::

## Cloudflare {#cloudflare}

**Cloudflare**, sebuah mekanisme anti-bot, digunakan oleh sebagian sumber.
Beberapa sumber sengaja menerapkan perlindungan **Cloudflare** yang lebih ketat untuk menghalangi aplikasi seperti **Nekoyomi**.

### Mengatasi Cloudflare yang terus berulang {#dealing-with-cloudflare-looping}
Sumber tertentu mungkin menggunakan perlindungan **Cloudflare** yang lebih canggih, sehingga **WebView** terus memuat ulang saat mencoba melewatinya dengan solusi di atas.
Jika ini terjadi, coba [akses situs web melalui WebView](#accessing-websites-via-webview).

### Mengubah agen pengguna Anda {#changing-your-user-agent}
String agen pengguna (user agent) membagikan informasi tentang peminta kepada situs web, yang dapat memengaruhi deteksi bot **Cloudflare**.
Meskipun beberapa sumber memiliki string agen pengguna tersendiri, sebagian besar mengandalkan string bawaan aplikasi.

::: info Mengubah agen pengguna Anda
1. Buka <nav to="advanced">.
1. Ganti **String agen pengguna default** dengan string agen pengguna yang lain.
   >    [Berikut situs referensinya](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Anda dapat menggunakan string agen pengguna mana pun yang tersedia di situs referensi tersebut atau dengan mencarinya secara online.
   * Anda mungkin perlu mencoba berbagai agen pengguna dari perangkat, browser, dan/atau sistem operasi yang berbeda.
1. Setelah mengubah string agen pengguna, jangan lupa memulai ulang aplikasi lalu periksa WebView untuk melihat apakah verifikasi berhasil dilewati.
:::

::: tip Cara-cara ini tidak berhasil?
Tunggu hingga sumber menurunkan perlindungannya, atau beralihlah ke sumber lain.
:::

## Umum {#general}

### Mendapatkan log crash/error {#obtaining-crash-error-logs}
Untuk menyelidiki crash, buka <nav to="advanced"> lalu ketuk **Bagikan log kerusakan**.

![Bagikan log kerusakan](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Mendapatkan log tambahan {#obtaining-more-logs}
Untuk mendiagnosis perilaku aplikasi yang tidak normal, rekam log perangkat menggunakan [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### Masalah instalasi aplikasi atau ekstensi {#app-or-extension-installation-issues}
Mengalami masalah saat mencoba memasang file `.apk` aplikasi atau ekstensi?
Ikuti langkah-langkah berikut:

1. Pasang [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) dari Google Play Store.
1. Coba pasang `.apk` Anda melalui Split APK Installer.

::: warning
Split APK Installer tidak didukung di Android 13+
:::

**Split APK Installer** membantu menampilkan pesan error yang lebih jelas, atau bahkan dapat berhasil memasang `.apk` Anda tanpa masalah.
Error yang umum meliputi:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Jika error ini muncul saat memasang `.apk` di atas build yang sudah ada dari sumber lain (misalnya build tidak resmi), artinya tanda tangannya tidak cocok.
Anda perlu mencadangkan data, mencopot pemasangan, lalu memasang ulang dari awal.
:::

::: details `DISPLAY_NAME column is null`
Error ini menandakan bahwa `.apk` rusak.
Coba unduh ulang `.apk` tersebut.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Error ini menandakan bahwa `.apk` tidak kompatibel dengan arsitektur CPU Anda.
Dapatkan versi yang sesuai atau `.apk` universal (yaitu pilihan dengan ukuran file terbesar di GitHub).
:::
