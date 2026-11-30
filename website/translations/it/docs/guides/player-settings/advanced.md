---
title: Impostazioni avanzate del player
titleTemplate: Impostazioni del player
description: Impostazioni avanzate per il player video.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Impostazioni avanzate del player video {#advanced-video-player-settings}

Questa sezione riguarda la personalizzazione dell'esperienza di visione nell'app.

::: warning
Questa pagina esplora alcune funzionalità avanzate.
:::

## Opzioni {#options}

### Abilita gli script MPV <Badge text="Disattivo" type="info" /> {#enable-mpv-scripts}

Abilita l'uso degli script lua, posizionati nella sottocartella `mpv-config/scripts` della tua posizione di archiviazione. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### Modifica il file di configurazione MPV <Badge text="Nessuno" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi utilizza il player [mpv-android](https://github.com/mpv-android/mpv-android), che permette di configurare in modo approfondito le sue impostazioni tramite un file di configurazione dedicato. Con questa funzione puoi modificare comodamente il file di configurazione direttamente dall'app. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### Modifica il file di input MPV <Badge text="Nessuno" type="info" /> {#edit-mpv-input-file}
Nekoyomi può anche usare alcune delle scorciatoie da tastiera di mpv, che puoi configurare qui. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
