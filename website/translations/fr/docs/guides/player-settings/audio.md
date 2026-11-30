---
title: Paramètres audio
titleTemplate: Paramètres du player
description: Paramètres audio du lecteur vidéo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Audio {#audio}

Cette section regroupe les paramètres liés à l'audio.

## Options {#options}

### Langues préférées {#preferred-languages}

Saisissez une liste de langues audio préférées, séparées par des virgules. Saisissez chaque langue sous forme de code à deux ou trois lettres. Exemple : `ja,jpn`.

### Activer la correction de la hauteur de l'audio <Badge text="Activé" type="info" /> {#enable-audio-pitch-correction}

Empêche l'audio de devenir plus aigu à vitesse élevée et plus grave à vitesse réduite. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Chaînes audio <Badge text="Auto-safe" type="info" /> {#audio-channels}

Contrôle les canaux audio utilisés en sortie. Les valeurs possibles sont :

- **Auto-safe** - Utilise la disposition des canaux préférée du système. S'il n'y en a aucune, force la stéréo.
- **Auto** - Envoie au périphérique audio tout ce qu'il accepte, en privilégiant la disposition des canaux d'origine de l'audio.
- **Mono** - Force le player à diffuser l'audio sur un seul canal.
- **Stéréo** - Force le player à diffuser l'audio sur deux canaux.
- **Stéréo inversée** - Stéréo, mais avec les canaux inversés.

### Limite de l'amplification du volume <Badge text="30" type="info" /> {#volume-boost-cap}

Limite jusqu'où le volume peut dépasser 100 %.
