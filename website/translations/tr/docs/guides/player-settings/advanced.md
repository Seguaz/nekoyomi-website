---
title: Gelişmiş oynatıcı ayarları
titleTemplate: Oynatıcı ayarları
description: Video oynatıcı için gelişmiş ayarlar.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Gelişmiş video oynatıcı ayarları {#advanced-video-player-settings}

Bu bölüm, uygulamadaki izleme deneyimini özelleştirmekle ilgilidir.

::: warning
Bu sayfa bazı gelişmiş özellikleri ele alır.
:::

## Seçenekler {#options}

### MPV betiklerini etkinleştir <Badge text="Kapalı" type="info" /> {#enable-mpv-scripts}

Depolama konumunuzdaki `mpv-config/scripts` alt dizinine yerleştirilen lua betiklerinin kullanımını etkinleştirir. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### MPV yapılandırma dosyasını düzenle <Badge text="Hiçbiri" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi, ayarlarını özel bir yapılandırma dosyası aracılığıyla kapsamlı biçimde yapılandırma imkânı sunan [mpv-android](https://github.com/mpv-android/mpv-android) oynatıcısını kullanır. Bu özellik sayesinde yapılandırma dosyasını doğrudan uygulamanın içinden kolayca düzenleyebilirsiniz. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### MPV giriş dosyasını düzenle <Badge text="Hiçbiri" type="info" /> {#edit-mpv-input-file}
Nekoyomi, mpv'nin bazı tuş atamalarını da kullanabilir; bunlar buradan yapılandırılabilir. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
