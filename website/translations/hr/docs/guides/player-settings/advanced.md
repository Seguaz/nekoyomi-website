---
title: Napredne postavke playera
titleTemplate: Postavke playera
description: Napredne postavke video playera.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Napredne postavke video playera {#advanced-video-player-settings}

Ovaj se odjeljak odnosi na prilagodbu gledanja u aplikaciji.

::: warning
Ova stranica opisuje neke napredne značajke.
:::

## Opcije {#options}

### Aktiviraj MPV skripte <Badge text="Isključeno" type="info" /> {#enable-mpv-scripts}

Omogućuje korištenje Lua skripti smještenih u podmapi `mpv-config/scripts` unutar vaše lokacije za pohranu. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### Uredi MPV konfiguracijsku datoteku <Badge text="Ništa" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi koristi player [mpv-android](https://github.com/mpv-android/mpv-android), čije se postavke mogu opširno konfigurirati putem posebne konfiguracijske datoteke. Pomoću ove značajke konfiguracijsku datoteku možete jednostavno urediti izravno u aplikaciji. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### Uredi MPV ulaznu datoteku <Badge text="Ništa" type="info" /> {#edit-mpv-input-file}
Nekoyomi može koristiti i neke od mpv-ovih tipkovničkih prečaca, koji se mogu konfigurirati ovdje. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
