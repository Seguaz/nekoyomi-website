---
title: Ajustes del descodificador
titleTemplate: Ajustes del reproductor
description: Ajustes del descodificador del reproductor de vídeo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Descodificador {#decoder}

Esta sección trata sobre los ajustes de descodificación y renderizado.

## Opciones {#options}

### Pruebe la decodificación de hardware <Badge text="Sí" type="info" /> {#try-hardware-decoding}

Actívalo para usar cualquier descodificador por hardware, si hay alguno disponible.

### Activar gpu-next <Badge text="No" type="info" /> {#enable-gpu-next}

Actívalo para usar gpu-next. Desactívalo si el vídeo se ve de color morado. <MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### Debanding <Badge text="Ninguna" type="info" /> {#debanding}

Según el modelo de teléfono, a veces mpv no puede reproducir vídeos con ciertos códecs (sobre todo h.264 de 10 bits) y muestra una pantalla negra en su lugar. Usa una de estas opciones si te has encontrado con este problema.
- **Ninguna**: sin debanding; el vídeo se reproduce tal cual.
- **CPU**: usa la CPU para el debanding. También tiene el efecto secundario de convertir el vídeo a color de 8 bits. Es la opción más lenta, pero funciona en la mayoría de los dispositivos.
- **GPU**: usa la aceleración por hardware para el debanding. Es una opción más rápida, pero puede no ser compatible con todos los dispositivos.

### Utilice el formato de píxeles YUV420P <Badge text="Sí" type="info" /> {#use-yuv420p-pixel-format}

Consulta la descripción de la opción.

### Reducir el screen tearing (experimental) <Badge text="No" type="info" /> {#reduce-screen-tearing}

Sincroniza la reproducción con la frecuencia de actualización de tu pantalla e interpola fotogramas para reducir el tearing.
Puede que no elimine el tearing en todos los dispositivos y puede consumir más batería.
