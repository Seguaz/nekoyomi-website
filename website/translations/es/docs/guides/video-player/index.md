---
title: Reproductor de vídeo
titleTemplate: Guías
description: Información sobre el reproductor de vídeo.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Reproductor de vídeo {#video-player}

Esta sección explica qué hace cada botón del reproductor, además de otras funciones. Los botones se explican de izquierda a derecha y de arriba abajo.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## Sección superior {#top-section}

### <TitleIcon name="back_arrow"/> Flecha atrás {#back-arrow}

Sale del reproductor.

### Título y texto del episodio {#title-and-episode-text}

El texto de arriba es el nombre del anime y el de abajo es el nombre del episodio. Tócalo para abrir la lista de episodios como ventana emergente dentro del reproductor.

### <TitleIcon name="autoplay"/> Reproducción automática {#autoplay}

Si está activada, el siguiente episodio empezará a reproducirse automáticamente cuando termine el vídeo.

### <TitleIcon name="subtitle_tracks"/> Subtítulos {#subtitles}

Púlsalo para abrir el menú [Subtítulos](/docs/guides/video-player/sheets#subtitle-tracks). Mantenlo pulsado para abrir el panel [Configuración de subtítulos](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="audio_tracks"/> Audio {#audio}

Púlsalo para abrir el menú [Audio](/docs/guides/video-player/sheets#audio-tracks). Mantenlo pulsado para abrir el panel [Retraso de audio](/docs/guides/video-player/panels#audio-delay).

### <TitleIcon name="video_tracks"/> Lista de vídeos {#video-list}

Abre un menú para elegir la calidad del vídeo. Este botón no aparece en la fuente local.

### <TitleIcon name="overflow"/> Más ajustes del reproductor {#more-player-settings}

Púlsalo para abrir el menú [Más](/docs/guides/video-player/sheets#more-sheet).

### Reproducción automática desactivada {#auto-play-is-off}

Aquí aparecen mensajes adicionales, como el estado de la [reproducción automática](/docs/guides/video-player/#autoplay), el [modo de vista](/docs/guides/video-player/#cycle-view-mode) actual y [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text).

## Sección central {#middle-section}

### <TitleIcon name="previous"/> Saltar al anterior {#skip-previous}

Va al episodio anterior de la lista de episodios.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> Reproducir / Pausar {#play-pause}

Alterna entre reproducir y pausar el vídeo.

### <TitleIcon name="next"/> Saltar al siguiente {#skip-next}

Va al episodio siguiente de la lista de episodios.

## Sección inferior {#bottom-section}

### <TitleIcon name="lock"/> Bloquear el reproductor {#lock-player}

Púlsalo para bloquear el reproductor. Mientras está bloqueado no se puede interactuar con el reproductor; solo se mostrará de nuevo el icono del candado, que desbloqueará el reproductor al pulsarlo.

### <TitleIcon name="rotate"/> Girar el reproductor {#rotate-player}

Púlsalo para girar el reproductor entre el modo horizontal y el vertical.

### Velocidad de reproducción 1,00x {#_1-00x-playback-speed}

Púlsalo para aumentar la velocidad de reproducción en incrementos de 0,25x. Mantenlo pulsado para abrir el menú [Reproducción](/docs/guides/video-player/sheets#playback-sheet).

### <TitleIcon name="chapters"/> Capítulo {#chapter}

Muestra la marca de tiempo del inicio del capítulo actual, junto con su nombre. Púlsalo para abrir un menú con los capítulos disponibles y pulsa un capítulo para saltar a él.

::: warning Para tu información
Solo aparece si el vídeo contiene capítulos.
:::

### +85 s {#_85-s}

Muestra el [botón personalizado](/docs/guides/player-settings/custom-buttons) principal, si hay uno establecido.

### <TitleIcon name="pip"/> Imagen en imagen {#picture-in-picture}

Púlsalo para activar el modo imagen en imagen.

::: warning Para tu información
Este botón solo aparece si tu dispositivo admite PiP y **Habilitar el uso del modo PiP** está activado en <nav to="internal-player">
:::

### <TitleIcon name="aspect_ratio"/> Cambiar el modo de vista {#cycle-view-mode}

Alterna entre los distintos modos de vista. Los valores posibles son:
- **Ajustar a la pantalla**: intenta mostrar el vídeo de la mejor forma posible, conservando tanto la relación de aspecto como todas las partes del vídeo. Puede dejar barras negras alrededor del vídeo.
- **Recortado a la pantalla**: recorta el vídeo para que ocupe toda la pantalla. Elimina las barras negras y conserva la relación de aspecto, pero puede que se corten algunas partes del vídeo.
- **Extender a la pantalla**: estira el vídeo para que ocupe toda la pantalla. Elimina las barras negras y conserva todas las partes del vídeo, pero puede cambiar la relación de aspecto.

## Otros {#other}

### Pulsación prolongada {#long-press}

Si **Velocidad al mantener** está activado en <nav to="gestures">, mantén pulsado el reproductor (en cualquier sitio que no sea un botón) para reproducir a velocidad 2x.
Sin levantar el dedo, arrastra a la izquierda o a la derecha para cambiar la velocidad, de 0.25x hasta 4x. Suelta para volver a la velocidad normal.

### Pulsación con dos dedos {#two-finger-press}

Pulsa el reproductor con dos dedos para abrir el menú [Compartir](/docs/guides/video-player/sheets#share-sheet), desde el que puedes guardar o compartir una captura del fotograma actual.

### Deslizar en horizontal {#horizontal-swiping}

Si **Alternar con el gesto de la búsqueda horizontal** está activado en <nav to="gestures">, al deslizar a la izquierda o a la derecha avanzarás o retrocederás en el vídeo.

### Deslizar en vertical {#vertical-swiping}

Si **Gestos para cambiar el volumen y el brillo** está activado en <nav to="gestures">, al deslizar hacia arriba o hacia abajo en la parte derecha del reproductor se ajusta el volumen, y al hacerlo en la parte izquierda se ajusta el brillo.
