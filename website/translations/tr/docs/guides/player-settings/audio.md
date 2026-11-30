---
title: Ses ayarları
titleTemplate: Oynatıcı ayarları
description: Video oynatıcı için ses ayarları.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Ses {#audio}

Bu bölüm sesle ilgili ayarları kapsar.

## Seçenekler {#options}

### Tercih edilen diller {#preferred-languages}

Tercih ettiğiniz ses dillerini virgülle ayrılmış bir liste olarak girin. Her dili iki veya üç harfli bir kodla girin. Örnek: `ja,jpn`.

### Ses yüksekliği düzeltmeyi kullan <Badge text="Açık" type="info" /> {#enable-audio-pitch-correction}

Sesin yüksek hızlarda incelmesini ve düşük hızlarda kalınlaşmasını önler. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Ses kanalları <Badge text="Oto-güvenli" type="info" /> {#audio-channels}

Hangi ses kanallarının çıkış olarak verileceğini belirler. Değerler şunlardır:

- **Oto-güvenli** - Sistemin tercih ettiği kanal düzenini kullanır. Yoksa stereoya zorlar.
- **Otomatik** - Ses cihazına kabul ettiği her şeyi gönderir; sesin orijinal kanal düzenini tercih eder.
- **Mono** - Oynatıcıyı sesi tek bir kanaldan vermeye zorlar.
- **Stereo** - Oynatıcıyı sesi çift kanaldan vermeye zorlar.
- **Ters stereo** - Stereo, ancak kanalların yeri ters çevrilmiş olarak.

### Ses güçlendirme sınırı <Badge text="30" type="info" /> {#volume-boost-cap}

Ses seviyesinin %100'ün ne kadar üzerine çıkabileceğinin sınırı.
