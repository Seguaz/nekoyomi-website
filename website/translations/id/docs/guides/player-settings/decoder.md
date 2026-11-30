---
title: Pengaturan dekoder
titleTemplate: Pengaturan pemutar
description: Pengaturan dekoder untuk pemutar video.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Dekoder {#decoder}

Bagian ini berisi pengaturan untuk decoding/rendering.

## Opsi {#options}

### Coba dekoding hardware <Badge text="Aktif" type="info" /> {#try-hardware-decoding}

Aktifkan untuk menggunakan dekoder hardware apa pun, jika tersedia.

### Aktifkan gpu-next <Badge text="Matikan" type="info" /> {#enable-gpu-next}

Aktifkan untuk menggunakan gpu-next. Nonaktifkan jika video berubah menjadi ungu. <MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### Debanding <Badge text="Tidak ada" type="info" /> {#debanding}

Tergantung model ponsel, mpv terkadang tidak dapat memutar video dengan codec tertentu (kebanyakan h.264 10bit) dan akan menampilkan layar hitam. Gunakan salah satu opsi berikut jika Anda mengalami masalah ini.
- **Tidak ada** - Tanpa debanding, video akan diputar apa adanya.
- **CPU** - Menggunakan CPU untuk debanding. Opsi ini juga berefek samping mengubah video menjadi warna 8bit. Ini adalah opsi paling lambat, tetapi berfungsi di sebagian besar perangkat.
- **GPU** - Menggunakan akselerasi hardware untuk debanding. Opsi yang lebih cepat, tetapi mungkin tidak kompatibel dengan semua perangkat.

### Gunakan format piksel YUV420P <Badge text="Aktif" type="info" /> {#use-yuv420p-pixel-format}

Lihat deskripsi opsi.

### Kurangi screen tearing (eksperimental) <Badge text="Matikan" type="info" /> {#reduce-screen-tearing}

Menyelaraskan pemutaran dengan refresh rate layar Anda dan menginterpolasi frame untuk mengurangi tearing.
Fitur ini mungkin tidak menghilangkan tearing di setiap perangkat dan dapat lebih boros baterai.
