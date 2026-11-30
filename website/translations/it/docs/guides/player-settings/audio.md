---
title: Impostazioni audio
titleTemplate: Impostazioni del player
description: Impostazioni audio per il player video.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Audio {#audio}

Questa sezione riguarda le impostazioni relative all'audio.

## Opzioni {#options}

### Lingue preferite {#preferred-languages}

Inserisci un elenco di lingue audio preferite, separate da virgole. Inserisci ogni lingua con un codice di due o tre lettere. Esempio: `ja,jpn`.

### Abilita correzione pitch audio <Badge text="Attivo" type="info" /> {#enable-audio-pitch-correction}

Evita che l'audio diventi troppo acuto alle velocità più alte e troppo grave a quelle più basse. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Canali audio <Badge text="Protezione automatica" type="info" /> {#audio-channels}

Controlla quali canali audio vengono riprodotti. I valori sono i seguenti:

- **Protezione automatica** - Usa la disposizione dei canali preferita dal sistema. Se non ce n'è una, forza lo stereo.
- **Automatico** - Invia al dispositivo audio tutto ciò che accetta, preferendo la disposizione dei canali originale dell'audio.
- **Mono** - Forza il player a riprodurre l'audio su un solo canale.
- **Stereo** - Forza il player a riprodurre l'audio su due canali.
- **Stereo invertito** - Stereo, ma con i canali invertiti.

### Limite aumento del volume <Badge text="30" type="info" /> {#volume-boost-cap}

Limite di quanto il volume può superare il 100%.
