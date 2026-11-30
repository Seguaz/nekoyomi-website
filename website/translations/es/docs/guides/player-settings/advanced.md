---
title: Ajustes avanzados del reproductor
titleTemplate: Ajustes del reproductor
description: Ajustes avanzados del reproductor de vídeo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Ajustes avanzados del reproductor de vídeo {#advanced-video-player-settings}

Esta sección trata sobre cómo personalizar la experiencia de visionado en la app.

::: warning
Esta página explora algunas funciones avanzadas.
:::

## Opciones {#options}

### Activar scripts de MPV <Badge text="No" type="info" /> {#enable-mpv-scripts}

Permite usar scripts de lua colocados en la subcarpeta `mpv-config/scripts` de tu ubicación de almacenamiento. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### Editar el archivo de configuración MPV <Badge text="Ninguna" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi usa el reproductor [mpv-android](https://github.com/mpv-android/mpv-android), que permite configurar a fondo sus ajustes mediante un archivo de configuración específico. Con esta función puedes editar cómodamente ese archivo de configuración directamente desde la app. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### Editar el archivo de entrada MPV <Badge text="Ninguna" type="info" /> {#edit-mpv-input-file}
Nekoyomi también puede usar algunos de los atajos de teclado de mpv, que se pueden configurar aquí. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
