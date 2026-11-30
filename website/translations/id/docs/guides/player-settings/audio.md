---
title: Pengaturan suara
titleTemplate: Pengaturan pemutar
description: Pengaturan suara untuk pemutar video.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Suara {#audio}

Bagian ini berisi pengaturan yang berkaitan dengan audio.

## Opsi {#options}

### Bahasa pilihan {#preferred-languages}

Masukkan daftar bahasa audio pilihan yang dipisahkan dengan koma. Tulis setiap bahasa sebagai kode dua atau tiga huruf. Contoh: `ja,jpn`.

### Aktifkan koreksi nada audio <Badge text="Aktif" type="info" /> {#enable-audio-pitch-correction}

Mencegah audio menjadi bernada tinggi pada kecepatan yang lebih cepat dan bernada rendah pada kecepatan yang lebih lambat. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Saluran audio <Badge text="Otomatis-mengamankan" type="info" /> {#audio-channels}

Mengatur saluran audio mana yang dikeluarkan. Nilainya adalah sebagai berikut:

- **Otomatis-mengamankan** - Gunakan tata letak saluran pilihan sistem. Jika tidak ada, paksa stereo.
- **Otomatis** - Kirim ke perangkat audio apa pun yang diterimanya, dengan mengutamakan tata letak saluran asli audio.
- **Mono** - Paksa pemutar mengeluarkan audio pada satu saluran.
- **Stereo** - Paksa pemutar mengeluarkan audio pada dua saluran.
- **Stereo terbalik** - Stereo, tetapi salurannya ditukar.

### Batasan penguat volume <Badge text="30" type="info" /> {#volume-boost-cap}

Batas seberapa jauh volume dapat dinaikkan di atas 100%.
