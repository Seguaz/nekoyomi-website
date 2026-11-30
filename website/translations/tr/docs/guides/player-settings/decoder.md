---
title: Kod çözücü ayarları
titleTemplate: Oynatıcı ayarları
description: Video oynatıcı için kod çözücü ayarları.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Kod çözücü {#decoder}

Bu bölüm kod çözme/işleme ayarlarını kapsar.

## Seçenekler {#options}

### Donanım kod çözmeyi dene <Badge text="Açık" type="info" /> {#try-hardware-decoding}

Varsa herhangi bir donanım kod çözücüsünü kullanmak için etkinleştirin.

### gpu-next'i etkinleştir <Badge text="Kapalı" type="info" /> {#enable-gpu-next}

gpu-next'i kullanmak için etkinleştirin. Video mora dönerse devre dışı bırakın. <MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### Debanding <Badge text="Hiçbiri" type="info" /> {#debanding}

Telefon modeline bağlı olarak mpv bazen belirli codec'lere (çoğunlukla h.264 10bit) sahip videoları oynatamayabilir ve bunun yerine siyah ekran gösterir. Bu sorunla karşılaştıysanız bu seçeneklerden birini kullanın.
- **Hiçbiri** - Debanding yapılmaz, video olduğu gibi oynatılır.
- **CPU** - Debanding için CPU'yu kullanır. Ayrıca videoyu 8bit renge dönüştürme gibi bir yan etkisi de vardır. En yavaş seçenektir ancak çoğu cihazda çalışır.
- **GPU** - Debanding için donanım hızlandırmayı kullanır. Daha hızlı bir seçenektir ancak her cihazla uyumlu olmayabilir.

### YUV420P piksel biçimi kullan <Badge text="Açık" type="info" /> {#use-yuv420p-pixel-format}

Seçeneğin açıklamasına bakın.

### Ekran yırtılmasını azalt (deneysel) <Badge text="Kapalı" type="info" /> {#reduce-screen-tearing}

Oynatmayı ekranınızın yenileme hızıyla senkronize eder ve yırtılmayı azaltmak için kareler arası enterpolasyon yapar.
Yırtılmayı her cihazda gidermeyebilir ve daha fazla pil tüketebilir.
