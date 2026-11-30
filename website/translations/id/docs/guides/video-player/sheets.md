---
title: Lembar pemutar
titleTemplate: Pemutar video - Panduan
description: Lembar-lembar pada pemutar video.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Lembar pemutar {#player-sheets}

Bagian ini menjelaskan fungsi dari berbagai lembar di pemutar.

## Trek subtitel {#subtitle-tracks}

![Lembar trek subtitel](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Lembar trek subtitel](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Tambahkan subtitles eksternal {#add-external-subtitles}

Tambahkan subtitel dari file di perangkat Anda.

### Cari di OpenSubtitles {#search-opensubtitles}

Cari subtitel untuk episode saat ini di [OpenSubtitles](https://www.opensubtitles.com/) dan tambahkan salah satunya ke video, tanpa keluar dari pemutar. Tidak perlu akun.

### <TitleIcon name="subtitle_settings"/> Pengaturan subtitel {#subtitle-settings}

Membuka panel [Pengaturan subtitel](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Penundaan subtitle {#subtitle-delay}

Membuka panel [Penundaan subtitle](/docs/guides/video-player/panels#subtitle-delay).

### Daftar subtitel {#subtitle-list}

Pilih subtitel yang akan digunakan. #1 menandakan subtitel utama dan #2 menandakan subtitel kedua.

::: warning Sebagai informasi
Subtitel kedua memiliki beberapa batasan, misalnya penataan gaya dinonaktifkan. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Trek audio {#audio-tracks}

![Lembar trek audio](/docs/guides/video-player/audio.light.webp#light =648x194)

![Lembar trek audio](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Tambahkan audio eksternal {#add-external-audio}

Tambahkan audio dari file di perangkat Anda.

### <TitleIcon name="delay"/> Penundaan audio {#audio-delay}

Membuka panel [Penundaan audio](/docs/guides/video-player/panels#audio-delay).

### Daftar audio {#audio-list}

Pilih audio yang akan digunakan, atau "Mati" untuk tanpa audio.

## Lembar Lebih lanjut {#more-sheet}

![Lembar Lebih lanjut](/docs/guides/video-player/more.light.webp#light =648x437)

![Lembar Lebih lanjut](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Pengatur Waktu Tidur {#sleep-timer}

Membuka dialog untuk mengatur pengatur waktu tidur. Setelah waktunya habis, video akan dijeda.

### <TitleIcon name="filters"/> Filter video {#video-filters}

Membuka panel [Filter video](/docs/guides/video-player/panels#video-filters).

### Pengaturan standar mode decoding hardware {#hardware-decoding-mode}

Menentukan API decoding video hardware yang akan digunakan jika memungkinkan. Lihat [dokumentasi mpv](https://mpv.io/manual/master/#options-hwdec) untuk info lebih lanjut. Nilai yang tersedia adalah sebagai berikut:
- **Otomatis** - Memilih dekoder terbaik secara otomatis.
- **HW+** - Performa sedikit lebih baik daripada `HW`, tetapi beberapa filter tidak dapat digunakan.
- **HW** - Menggunakan hardware untuk men-decode video, memberikan performa dan efisiensi baterai yang lebih baik.
- **SW** - Menggunakan software untuk men-decode video, performanya lebih rendah daripada `HW` tetapi lebih kompatibel dengan ponsel lama.

### Halaman stastistik default {#default-statistics-page}

Menampilkan beberapa statistik tentang mpv; untuk informasi lebih lanjut, lihat [dokumentasi mpv](https://mpv.io/manual/master/#stats). Setiap halaman menampilkan:
- **Mati** - Tidak ada statistik yang ditampilkan.
- **Halaman 1** - Menampilkan statistik umum
- **Halaman 2** - Menampilkan waktu frame
- **Halaman 3** - Statistik cache input
- **Halaman 4** - Pintasan tombol yang aktif
- **Halaman 5** - Info trek yang dipilih

### Tombol kustom {#custom-buttons}

Di sini akan muncul daftar semua [tombol kustom](/docs/guides/player-settings/custom-buttons).

### Saluran audio {#audio-channels}

Lihat [Pengaturan pemutar](/docs/guides/player-settings/audio#audio-channels).

## Lembar Pemutaran {#playback-sheet}

![Lembar Pemutaran](/docs/guides/video-player/playback.light.webp#light =648x292)

![Lembar Pemutaran](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Kecepatan 1.00x {#speed-1-00x}

Kecepatan saat ini. Ubah kecepatan dengan lebih presisi menggunakan penggeser.

### Daftar kecepatan {#speed-list}

Tambahkan atau hapus kecepatan. Tekan <TitleIcon name="reset"/>untuk mengatur ulang daftar.

### Aktifkan koreksi nada audio {#enable-audio-pitch-correction}

Mencegah audio menjadi bernada tinggi pada kecepatan yang lebih cepat dan bernada rendah pada kecepatan yang lebih lambat. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Buat kecepatan default {#make-default-speed}

Jadikan kecepatan saat ini sebagai kecepatan bawaan. Tekan <TitleIcon name="reset"/>untuk mengembalikannya ke 1.00x.

## Lembar Bagikan {#share-sheet}

![Lembar Bagikan](/docs/guides/video-player/share.light.webp#light =648x162)

![Lembar Bagikan](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Terapkan sebagai sampul {#set-as-cover}

Jadikan frame saat ini sebagai sampul entri.

### <TitleIcon name="share"/> Bagikan {#share}

Bagikan frame saat ini sebagai gambar.

### <TitleIcon name="share_save"/> Simpan {#save}

Simpan frame saat ini sebagai gambar. Gambar disimpan di `Pictures/Nekoyomi/<anime name>/` pada ponsel Anda.
