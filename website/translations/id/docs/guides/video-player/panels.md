---
title: Panel pemutar
titleTemplate: Pemutar video - Panduan
description: Panel-panel pada pemutar video.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Panel pemutar {#player-panels}

Bagian ini menjelaskan fungsi dari berbagai panel di pemutar.

## Pengaturan subtitel {#subtitle-settings}

### Pengaturan tipografi subtitel {#subtitle-typography-settings}

Pengaturan untuk mengubah gaya tampilan subtitel.

![Panel pengaturan tipografi subtitel](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Panel pengaturan tipografi subtitel](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Huruf tebal {#toggle-bold}

Mengaktifkan atau menonaktifkan huruf tebal. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Huruf miring {#toggle-italic}

Mengaktifkan atau menonaktifkan huruf miring. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Perataan subtitel {#subtitle-justification}

Cara perataan subtitel yang terdiri dari beberapa baris. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - Rata kiri
* <TitleIcon name="justify_center"/> - Rata tengah
* <TitleIcon name="justify_right"/> - Rata kanan
* Tidak ada yang dipilih - Perataan otomatis

#### <TitleIcon name="typography_clear"/> Atur ulang {#reset}

Mengatur ulang semua pengaturan tipografi subtitel.

#### <TitleIcon name="font_family"/> Jenis huruf {#font-family}

Pilih jenis huruf. Pilihannya mencakup "Sans Serif" (bawaan) dan semua font yang ditempatkan di subdirektori `mpv-config/fonts` pada [lokasi penyimpanan](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Ukuran huruf {#font-size}

Pilih ukuran huruf. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Jenis border {#border-style}

Jenis border subtitel. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Ukuran border {#border-size}

Ukuran border subtitel. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Offset bayangan {#shadow-offset}

Pergeseran bayangan subtitel. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Pengaturan warna subtitel {#subtitle-colors-settings}

Pengaturan untuk mengubah warna subtitel.

![Panel pengaturan warna subtitel](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Panel pengaturan warna subtitel](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Untuk mengubah warna, pertama pilih salah satu dari tiga properti yang ingin diubah warnanya, lalu gunakan penggeser untuk mengubah warnanya. Propertinya adalah sebagai berikut:

* <TitleIcon name="font_color"/>- Warna teks. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- Warna latar/garis tepi. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- Warna bayangan teks. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Atur ulang {#reset-1}

Mengatur ulang warna teks.

### Pengaturan lain-lain subtitel {#subtitle-miscellaneous-settings}

![Panel pengaturan lain-lain subtitel](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Panel pengaturan lain-lain subtitel](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### Timpa ASS/SAA subtitles {#override-ass-ssa-subtitles}

Sakelar untuk menentukan apakah gaya subtitel ass/ssa akan ditimpa. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Skala subtitel {#subtitle-scale}

Menambahkan penskalaan subtitel. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Posisi subtitel {#subtitle-position}

Posisi vertikal subtitel. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Penundaan subtitle {#subtitle-delay}

![Panel penundaan subtitel](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Panel penundaan subtitel](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Atur penundaan subtitel. Ketuk menu tarik-turun untuk mengatur penundaan untuk subtitel utama, subtitel kedua, atau keduanya. Perlu diingat bahwa kecepatan subtitel hanya dapat diatur untuk subtitel utama. Alih-alih mencoba menyesuaikan penundaan secara manual, Anda juga dapat menggunakan tombol **Suara terdengar** dan **Teks terlihat**. Jika teks muncul lebih awal dari seharusnya, tekan tombol **Teks terlihat** saat subtitel muncul, lalu tekan **Suara terdengar** saat suara untuk subtitel tersebut terdengar.

### Tandai sebagai default {#set-as-default}

Jadikan penundaan dan kecepatan saat ini sebagai bawaan. Tekan <TitleIcon name="delay_reset"/>untuk mengatur ulang penundaan dan kecepatan.

## Penundaan audio {#audio-delay}

![Panel penundaan audio](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Panel penundaan audio](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Atur penundaan audio. Alih-alih mencoba menyesuaikan penundaan secara manual, Anda juga dapat menggunakan **Suara terdengar** dan **Suara terpantau**. Jika suara muncul lebih awal dari seharusnya, tekan tombol **Suara terdengar** saat suatu suara terdengar, lalu tekan **Suara terpantau** saat suara tersebut seharusnya diputar.

<!-- markdownlint-disable MD024 -->
### Tandai sebagai default {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Jadikan penundaan saat ini sebagai bawaan. Tekan <TitleIcon name="delay_reset"/>untuk mengatur ulang penundaan.

## Filter video {#video-filters}

![Panel filter](/docs/guides/video-player/filters.light.webp#light =648x585)

![Panel filter](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Pencahayaan {#brightness}

Kecerahan video. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Saturasi {#saturation}

Saturasi video. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Kontras {#contrast}

Kontras video. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Gamma {#gamma}

Gamma video. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Hue {#hue}

Hue video. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
