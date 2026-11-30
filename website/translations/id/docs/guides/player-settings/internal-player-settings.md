---
title: Pengaturan pemutar internal
titleTemplate: Pengaturan pemutar
description: Pengaturan pemutar internal untuk pemutar video.
---

# Pemutar internal {#internal-player}

Bagian ini berisi pengaturan untuk kontrol, tampilan, picture-in-picture, dan pengaturan lain yang tidak termasuk dalam kategori lainnya.

## Opsi {#options}

### Kapan menandai episode telah dilihat <Badge type="info" text="85%" /> {#at-what-point-to-mark-the-episode-as-seen}

Pengaturan ini memungkinkan Anda menentukan setelah berapa persen episode ditonton, episode tersebut akan otomatis ditandai telah dilihat.

#### 70% - 100% (kelipatan 5%) {#_70-100-5-increments}
- Opsi ini akan menandai episode telah dilihat setelah Anda menonton 70% - 100% pertama dari episode tersebut.

### Posisi menonton episode terlihat <Badge text="Aktif" type="info" /> {#preserve-watch-position-on-seen-episodes}
Opsi ini akan mempertahankan posisi menonton pada episode bahkan setelah episode ditandai telah dilihat.

### Orientasi/arah <Badge type="info" text="Sensor pemandangan" /> {#orientation}

Opsi ini memungkinkan Anda memilih orientasi bawaan pemutar.
- **Bebas** - Pemutar akan berputar mengikuti orientasi perangkat.
- **Video** - Pemutar akan berputar mengikuti rasio aspek video.
- **Layar tegak** - Pemutar akan selalu dalam mode potret.
- **Layar tegak terbalik** - Pemutar akan selalu dalam mode potret terbalik.
- **Layar mendatar** - Pemutar akan selalu dalam mode lanskap.
- **Lanskap terbalik** - Pemutar akan selalu dalam mode lanskap terbalik.
- **Sensor pemandangan** - Pemutar akan berputar antara mode lanskap dan lanskap terbalik mengikuti orientasi perangkat.

## Kontrol {#controls}

### Izinkan gerakan di panel <Badge text="Matikan" type="info" /> {#allow-gesture-in-panels}

Opsi untuk mengizinkan gestur saat sebuah panel sedang ditampilkan.

### Tampilkan lingkaran memuat <Badge text="Aktif" type="info" /> {#show-loading-circle}

Opsi untuk menampilkan lingkaran memuat saat video dan trek sedang dimuat.

### Tampilkan indikator bab saat ini <Badge text="Aktif" type="info" /> {#show-current-chapter-indicator}

Opsi untuk menampilkan [indikator bab saat ini](/docs/guides/video-player/#chapter).

### Ingat dan beralih ke kecerahan terakhir yang digunakan <Badge text="Matikan" type="info" /> {#remember-and-switch-to-the-last-used-brightness}

Opsi ini mengaktifkan atau menonaktifkan kemampuan untuk mengingat tingkat kecerahan terakhir yang digunakan.

### Ingat dan beralih ke volume terakhir yang digunakan <Badge text="Matikan" type="info" /> {#remember-and-switch-to-the-last-used-volume}

Opsi ini mengaktifkan atau menonaktifkan kemampuan untuk mengingat tingkat volume terakhir yang digunakan.

## Tampilan {#display}

### Tampilkan konten di tampilan pemetikan <Badge text="Aktif" type="info" /> {#show-content-in-display-cutout}
Opsi ini mengaktifkan atau menonaktifkan margin di sisi kiri pemutar agar notch pada ponsel tidak menghalangi antarmuka pemutar.

::: tabs
=== Area cutout aktif
![Area cutout aktif](/docs/guides/player-settings/display-cutout-on.webp =512x788)
=== Area cutout nonaktif
![Area cutout nonaktif](/docs/guides/player-settings/display-cutout-off.webp =512x788)
:::

### Hilangkan kontrol saat membuka pemutaran <Badge text="Matikan" type="info" /> {#hide-player-controls-when-opening-the-player}

Opsi ini mengatur apakah kontrol pemutar terlihat saat pemutar sedang dibuka.

### Tampilkan volume sebagai presentase <Badge text="Aktif" type="info" /> {#display-volume-as-percentage}

Opsi untuk menampilkan volume sebagai persentase atau sebagai volume sistem.

### Tampilkan bilah status sistem dengan kontrol <Badge text="Matikan" type="info" /> {#show-system-status-bar-with-controls}

Opsi untuk menampilkan bilah sistem bersama kontrol pemutar.

### Kurangi animasi pemain <Badge text="Matikan" type="info" /> {#reduce-player-animation}

Opsi untuk memunculkan dan menghilangkan kontrol utama pemutar secara memudar, alih-alih menggesernya masuk secara horizontal.

### Sembunyikan kontrol waktu pemain <Badge type="info" text="4000 ms" /> {#hide-player-controls-time}

Waktu yang diperlukan sebelum kontrol disembunyikan jika tidak ada yang ditekan.

### Opasitas panel <Badge type="info" text="60%" /> {#panel-opacity}

Opasitas [panel](/docs/guides/video-player/panels) pemutar.

## Picture-in-Picture (PiP) {#picture-in-picture-pip}

### Aktifkan penggunaan mode PiP <Badge text="Matikan" type="info" /> {#enable-the-use-of-pip-mode}

Opsi ini mengaktifkan atau menonaktifkan mode Picture-in-Picture, sehingga Anda dapat menonton video di jendela mengambang sambil menggunakan aplikasi lain.

### Tampilkan episode timbul jika pergantian episode di mode PiP <Badge text="Aktif" type="info" /> {#show-episode-toasts-when-switching-episodes-in-pip-mode}

Opsi ini mengaktifkan atau menonaktifkan notifikasi singkat episode yang muncul setiap kali episode baru mulai diputar saat berada di mode PiP.

### Otomatis beralih ke mode PiP jika keluar pemutaran <Badge text="Matikan" type="info" /> {#automatically-switch-to-pip-mode-on-exiting-the-player}

Opsi ini mengaktifkan atau menonaktifkan peralihan otomatis ke mode PiP saat keluar dari pemutar.

### Mengganti opsi "Lewati 10 detik" dengan "Episode sebelumnya" <Badge text="Matikan" type="info" /> {#replaces-the-skip-10-seconds-option-with-previous-episode}

Sudah cukup jelas.

## Host {#hosters}

### Peralihan sumber otomatis <Badge text="Matikan" type="info" /> {#automatic-source-fallback}

Jika suatu sumber tidak memiliki video yang berfungsi untuk sebuah episode, mengembalikan galat (misalnya karena batas permintaan atau Cloudflare), atau videonya tidak dapat diputar, **Nekoyomi** akan mencari episode yang sama di sumber lain yang Anda pasang dan beralih ke sumber pertama yang dapat memutarnya.
Selama pencarian berlangsung, pemutar akan menampilkan *"Sumber tidak memiliki video, mencoba sumber lain…"*.

::: warning Eksperimental
Fitur ini masih diuji dan disempurnakan. Masukan sangat diterima di [Discord](https://discord.gg/ZAUadQD5EM).
:::

### Prioritas sumber {#source-priority}

Urutan sumber yang dicoba. Urutan ini sama dengan yang digunakan untuk [migrasi](/docs/guides/source-migration#source-priority).

## Pemutaran eksternal {#external-player}

### Selalu gunakan pemutaran eksternal <Badge text="Matikan" type="info" /> {#always-use-external-player}
Bagi Anda yang ingin menggunakan pemutar eksternal seperti MX Player, VLC, atau MPV sebagai pemutar bawaan, Anda dapat mengaktifkan opsi ini.

### Pemilihan pemutaran eksternal <Badge text="Kosong" type="info" /> {#external-player-preference}
Menampilkan daftar pemutar yang saat ini terpasang di ponsel Anda dan didukung oleh Nekoyomi sebagai pemutar eksternal, lalu memungkinkan Anda memilih pemutar favorit Anda.

#### Kosong {#none}
- Jika opsi 'Kosong' dipilih, Nekoyomi akan menampilkan semua pemutar eksternal yang didukung dan tersedia di ponsel Anda saat Anda mengetuk sebuah episode untuk memutarnya.

::: tip
Di bawah 'Kosong' terdapat semua pemutar eksternal yang tersedia di ponsel Anda, dan memilih salah satunya akan menjadikannya pemutar bawaan untuk Nekoyomi.
:::

<!-- markdownlint-disable MD004 -->
::: details Pemutar eksternal yang saat ini didukung
* [Just Player](https://play.google.com/store/apps/details?id=com.brouken.player)
* [mpv-android](https://play.google.com/store/apps/details?id=is.xyz.mpv)
* [MPV-Remote](https://github.com/husudosu/mpv-remote-app)
* [mpvKt](https://play.google.com/store/apps/details?id=live.mehiz.mpvkt) / [mpvKt Preview](https://github.com/abdallahmehiz/mpvKt)
* [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad) / [MX Player Pro](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.pro)
* [Next Player](https://play.google.com/store/apps/details?id=dev.anilbeesetti.nextplayer)
* [VLC](https://play.google.com/store/apps/details?id=org.videolan.vlc)
* [Web Video Cast](https://play.google.com/store/apps/details?id=com.instantbits.cast.webvideo)
* [XPlayer](https://play.google.com/store/apps/details?id=video.player.videoplayer)
  :::
<!-- markdownlint-enable MD004 -->
