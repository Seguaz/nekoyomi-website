---
title: Nastavení zvuku
titleTemplate: Nastavení přehrávače
description: Nastavení zvuku přehrávače videa.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Zvuk {#audio}

Tato sekce se zabývá nastaveními souvisejícími se zvukem.

## Možnosti {#options}

### Preferované jazyky {#preferred-languages}

Zadejte čárkami oddělený seznam preferovaných jazyků zvuku. Každý jazyk zadejte jako dvou- nebo třípísmenný kód. Příklad: `ja,jpn`.

### Povolit korekci výšky tónu <Badge text="Zapnuto" type="info" /> {#enable-audio-pitch-correction}

Zabraňuje tomu, aby zvuk při vyšších rychlostech zněl příliš vysoko a při nižších rychlostech příliš hluboko. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Zvukové kanály <Badge text="Automatické uložení" type="info" /> {#audio-channels}

Určuje, které zvukové kanály se přehrávají. Možné hodnoty:

- **Automatické uložení** - Použije rozložení kanálů preferované systémem. Pokud žádné není, vynutí stereo.
- **Automatické** - Pošle zvukovému zařízení cokoli, co přijme, a upřednostní původní rozložení kanálů zvuku.
- **Mono** - Přehrávač vynutí výstup zvuku do jediného kanálu.
- **Stereo** - Přehrávač vynutí výstup do dvou kanálů.
- **Reverzní stereo** - Stereo, ale s prohozenými kanály.

### Limit zvýšení hlasitosti <Badge text="30" type="info" /> {#volume-boost-cap}

Určuje, o kolik může hlasitost překročit 100 %.
