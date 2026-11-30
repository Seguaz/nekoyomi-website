---
title: Pokročilá nastavení přehrávače
titleTemplate: Nastavení přehrávače
description: Pokročilá nastavení přehrávače videa.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Pokročilá nastavení přehrávače videa {#advanced-video-player-settings}

Tato sekce se týká přizpůsobení sledování v aplikaci.

::: warning
Tato stránka se zabývá některými pokročilými funkcemi.
:::

## Možnosti {#options}

### Povolit skripty MPV <Badge text="Vypnuto" type="info" /> {#enable-mpv-scripts}

Povolí používání skriptů lua umístěných v podadresáři `mpv-config/scripts` ve vašem umístění úložiště. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### Upravit konfigurační soubor MPV <Badge text="Žádné" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi používá přehrávač [mpv-android](https://github.com/mpv-android/mpv-android), jehož nastavení lze podrobně upravit pomocí vyhrazeného konfiguračního souboru. Díky této funkci můžete konfigurační soubor pohodlně upravovat přímo v aplikaci. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### Upravit vstupní soubor MPV <Badge text="Žádné" type="info" /> {#edit-mpv-input-file}
Nekoyomi umí používat také některé klávesové zkratky mpv, které můžete nastavit zde. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
