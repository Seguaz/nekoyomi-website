---
title: Ajustes de audio
titleTemplate: Ajustes del reproductor
description: Ajustes de audio del reproductor de vídeo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Audio {#audio}

Esta sección trata sobre los ajustes relacionados con el audio.

## Opciones {#options}

### Idiomas preferidos {#preferred-languages}

Introduce una lista separada por comas de los idiomas de audio que prefieras. Introduce cada idioma con un código de dos o tres letras. Ejemplo: `ja,jpn`.

### Activar la corrección del tono de audio <Badge text="Sí" type="info" /> {#enable-audio-pitch-correction}

Evita que el audio suene más agudo a velocidades altas y más grave a velocidades bajas. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Canales de audio <Badge text="Seguridad automática" type="info" /> {#audio-channels}

Controla qué canales de audio se emiten. Los valores son los siguientes:

- **Seguridad automática**: usa la distribución de canales preferida del sistema. Si no hay ninguna, fuerza el estéreo.
- **Automático**: envía al dispositivo de audio lo que acepte, dando preferencia a la distribución de canales original del audio.
- **Mono**: obliga al reproductor a emitir el audio por un solo canal.
- **Estéreo**: obliga al reproductor a emitir por dos canales.
- **Revertir estéreo**: estéreo, pero con los canales invertidos.

### Límite de aumento de volumen <Badge text="30" type="info" /> {#volume-boost-cap}

Límite de cuánto puede subir el volumen por encima del 100 %.
