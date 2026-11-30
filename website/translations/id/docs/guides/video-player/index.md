---
title: Pemutar video
titleTemplate: Panduan
description: Informasi tentang pemutar video.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Pemutar video {#video-player}

Bagian ini menjelaskan fungsi setiap tombol di pemutar beserta fitur-fitur lainnya. Setiap tombol dijelaskan dari kiri ke kanan, lalu dari atas ke bawah.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## Bagian atas {#top-section}

### <TitleIcon name="back_arrow"/> Panah kembali {#back-arrow}

Keluar dari pemutar.

### Teks judul dan episode {#title-and-episode-text}

Teks bagian atas adalah nama anime, dan teks bagian bawah adalah nama episode. Ketuk untuk membuka daftar episode sebagai pop-up di pemutar.

### <TitleIcon name="autoplay"/> Putar otomatis {#autoplay}

Jika diaktifkan, episode berikutnya akan otomatis diputar setelah video selesai.

### <TitleIcon name="subtitle_tracks"/> Subtitel {#subtitles}

Tekan untuk membuka lembar [Subtitel](/docs/guides/video-player/sheets#subtitle-tracks). Tekan lama untuk membuka panel [Pengaturan subtitel](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="audio_tracks"/> Audio {#audio}

Tekan untuk membuka lembar [Audio](/docs/guides/video-player/sheets#audio-tracks). Tekan lama untuk membuka panel [Penundaan audio](/docs/guides/video-player/panels#audio-delay).

### <TitleIcon name="video_tracks"/> Daftar video {#video-list}

Membuka lembar untuk memilih kualitas video. Tombol ini tidak tersedia untuk sumber lokal.

### <TitleIcon name="overflow"/> Pengaturan pemutar lainnya {#more-player-settings}

Tekan untuk membuka lembar [Lebih lanjut](/docs/guides/video-player/sheets#more-sheet).

### Otomatis memutar mati {#auto-play-is-off}

Di sini muncul pesan tambahan, seperti status [Putar otomatis](/docs/guides/video-player/#autoplay), [mode tampilan](/docs/guides/video-player/#cycle-view-mode) saat ini, dan [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text).

## Bagian tengah {#middle-section}

### <TitleIcon name="previous"/> Sebelumnya {#skip-previous}

Beralih ke episode sebelumnya dalam daftar episode.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> Putar / Jeda {#play-pause}

Beralih antara memutar dan menjeda video.

### <TitleIcon name="next"/> Berikutnya {#skip-next}

Beralih ke episode berikutnya dalam daftar episode.

## Bagian bawah {#bottom-section}

### <TitleIcon name="lock"/> Kunci pemutar {#lock-player}

Tekan untuk mengunci pemutar. Saat terkunci, Anda tidak dapat berinteraksi dengan pemutar; hanya ikon gembok yang akan muncul kembali, dan menekannya akan membuka kunci pemutar.

### <TitleIcon name="rotate"/> Putar layar pemutar {#rotate-player}

Tekan untuk memutar pemutar antara mode lanskap dan potret.

### Kecepatan pemutaran 1,00x {#_1-00x-playback-speed}

Tekan untuk menaikkan kecepatan pemutaran dengan kelipatan 0,25x. Tekan lama untuk membuka lembar [Pemutaran](/docs/guides/video-player/sheets#playback-sheet).

### <TitleIcon name="chapters"/> Bab {#chapter}

Menampilkan stempel waktu awal bab saat ini beserta namanya. Tekan untuk membuka lembar berisi bab-bab yang tersedia, lalu tekan sebuah bab untuk melompat ke sana.

::: warning Sebagai informasi
Ini hanya akan muncul jika video memiliki bab.
:::

### +85 s {#_85-s}

Menampilkan [tombol kustom](/docs/guides/player-settings/custom-buttons) utama jika sudah diatur.

### <TitleIcon name="pip"/> Picture-in-Picture {#picture-in-picture}

Tekan untuk mengaktifkan mode picture-in-picture.

::: warning Sebagai informasi
Tombol ini hanya akan muncul jika perangkat Anda mendukung PiP dan **Aktifkan penggunaan mode PiP** diaktifkan di <nav to="internal-player">
:::

### <TitleIcon name="aspect_ratio"/> Ganti mode tampilan {#cycle-view-mode}

Berganti di antara beberapa mode tampilan. Nilai yang tersedia antara lain:
- **Sesuaikan dengan layar** - Berusaha menampilkan video sebaik mungkin, dengan mempertahankan rasio aspek dan seluruh bagian video. Dapat menimbulkan bilah hitam di sekitar video.
- **Dipotong dengan layar** - Memotong video agar memenuhi seluruh layar. Menghilangkan bilah hitam dan mempertahankan rasio aspek, tetapi beberapa bagian video mungkin terpotong.
- **Perluas ke layar** - Meregangkan video agar memenuhi seluruh layar. Menghilangkan bilah hitam dan mempertahankan seluruh bagian video, tetapi rasio aspeknya mungkin berubah.

## Lainnya {#other}

### Tekan lama {#long-press}

Jika **Kecepatan saat ditahan** diaktifkan di <nav to="gestures">, tekan dan tahan pemutar (di mana saja selain di tombol) untuk memutar dengan kecepatan 2x.
Tanpa mengangkat jari, seret ke kiri atau ke kanan untuk mengubah kecepatan, dari 0.25x hingga 4x. Lepaskan untuk kembali ke kecepatan normal.

### Tekan dengan dua jari {#two-finger-press}

Tekan pemutar dengan dua jari untuk membuka lembar [Bagikan](/docs/guides/video-player/sheets#share-sheet), tempat Anda dapat menyimpan atau membagikan tangkapan layar dari frame saat ini.

### Geser horizontal {#horizontal-swiping}

Jika **Ubah gestur gerakan horisontal** diaktifkan di <nav to="gestures">, menggeser ke kiri/kanan akan memajukan atau memundurkan video.

### Geser vertikal {#vertical-swiping}

Jika **Ubah volume dan gestur kecerahan** diaktifkan di <nav to="gestures">, menggeser ke atas/bawah di bagian kanan pemutar akan mengatur volume, dan menggeser ke atas/bawah di bagian kiri akan mengatur kecerahan.
