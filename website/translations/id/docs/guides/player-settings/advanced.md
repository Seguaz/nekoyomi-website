---
title: Pengaturan pemutar lanjutan
titleTemplate: Pengaturan pemutar
description: Pengaturan lanjutan untuk pemutar video.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Pengaturan pemutar video lanjutan {#advanced-video-player-settings}

Bagian ini berkaitan dengan penyesuaian pengalaman menonton di aplikasi.

::: warning
Halaman ini membahas beberapa fitur lanjutan.
:::

## Opsi {#options}

### Aktifkan skrip MPV <Badge text="Matikan" type="info" /> {#enable-mpv-scripts}

Mengaktifkan penggunaan skrip lua yang ditempatkan di subdirektori `mpv-config/scripts` pada lokasi penyimpanan Anda. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### Edit file konfigurasi MPV <Badge text="Kosong" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi menggunakan pemutar [mpv-android](https://github.com/mpv-android/mpv-android), yang pengaturannya dapat dikonfigurasi secara mendalam melalui file konfigurasi khusus. Dengan fitur ini, Anda dapat dengan mudah mengedit file konfigurasi tersebut langsung di dalam aplikasi. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### Edit file input MPV <Badge text="Kosong" type="info" /> {#edit-mpv-input-file}
Nekoyomi juga dapat menggunakan sebagian pintasan tombol mpv, yang dapat dikonfigurasi di sini. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
