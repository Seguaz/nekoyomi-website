---
title: Ajustes del reproductor interno
titleTemplate: Ajustes del reproductor
description: Ajustes del reproductor interno de vídeo.
---

# Reproductor interno {#internal-player}

Esta sección trata sobre los ajustes de los controles, la visualización, la imagen en imagen y otros ajustes que no encajan en ninguna otra categoría.

## Opciones {#options}

### A qué punto marcar el episodio como visto <Badge type="info" text="85%" /> {#at-what-point-to-mark-the-episode-as-seen}

Este ajuste te permite configurar qué porcentaje del episodio tienes que ver para que se marque automáticamente como visto.

#### 70 % - 100 % (en incrementos del 5 %) {#_70-100-5-increments}
- Esta opción marcará el episodio como visto cuando hayas visto el primer 70 % - 100 % del episodio.

### Obtener la posición de reproducción en los episodios vistos <Badge text="Sí" type="info" /> {#preserve-watch-position-on-seen-episodes}
Esta opción conserva la posición de reproducción de los episodios incluso después de marcarlos como vistos.

### Orientación <Badge type="info" text="Paisaje de sensores" /> {#orientation}

Esta opción te permite elegir la orientación predeterminada del reproductor.
- **Cualquier dirección**: el reproductor girará según la orientación del dispositivo.
- **Video**: el reproductor girará según la relación de aspecto del vídeo.
- **En vertical**: el reproductor estará siempre en modo vertical.
- **En vertical, al revés**: el reproductor estará siempre en modo vertical invertido.
- **En horizontal**: el reproductor estará siempre en modo horizontal.
- **Paisaje invertido**: el reproductor estará siempre en modo horizontal invertido.
- **Paisaje de sensores**: el reproductor alternará entre el modo horizontal y el horizontal invertido según la orientación del dispositivo.

## Controles {#controls}

### Permitir gestos en paneles <Badge text="No" type="info" /> {#allow-gesture-in-panels}

Opción para permitir los gestos mientras se muestra un panel.

### Mostrar círculo de carga <Badge text="Sí" type="info" /> {#show-loading-circle}

Opción para mostrar un círculo de carga mientras se cargan el vídeo y las pistas.

### Mostrar indicador de capítulo actual <Badge text="Sí" type="info" /> {#show-current-chapter-indicator}

Opción para mostrar el [indicador de capítulo actual](/docs/guides/video-player/#chapter).

### Recordar y cambiar al último brillo utilizado <Badge text="No" type="info" /> {#remember-and-switch-to-the-last-used-brightness}

Esta opción activa o desactiva la posibilidad de recordar el último nivel de brillo utilizado.

### Recordar y cambiar al último volumen utilizado <Badge text="No" type="info" /> {#remember-and-switch-to-the-last-used-volume}

Esta opción activa o desactiva la posibilidad de recordar el último nivel de volumen utilizado.

## Visualización {#display}

### Mostrar contenido en el área recortada de la pantalla <Badge text="Sí" type="info" /> {#show-content-in-display-cutout}
Esta opción activa o desactiva el margen en el lado izquierdo del reproductor para que, en los teléfonos con notch, este no tape la interfaz del reproductor.

::: tabs
=== Área recortada activada
![Área recortada activada](/docs/guides/player-settings/display-cutout-on.webp =512x788)
=== Área recortada desactivada
![Área recortada desactivada](/docs/guides/player-settings/display-cutout-off.webp =512x788)
:::

### Ocultar los controles de reproducción cuando se abre el reproductor <Badge text="No" type="info" /> {#hide-player-controls-when-opening-the-player}

Esta opción activa o desactiva la visibilidad de los controles del reproductor mientras este se abre.

### Mostrar el volumen como porcentaje <Badge text="Sí" type="info" /> {#display-volume-as-percentage}

Opción para mostrar el volumen como porcentaje o como el volumen del sistema.

### Mostrar la barra de estado del sistema con controles <Badge text="No" type="info" /> {#show-system-status-bar-with-controls}

Opción para mostrar la barra del sistema junto con los controles del reproductor.

### Reducir la animación del reproductor <Badge text="No" type="info" /> {#reduce-player-animation}

Opción para que los controles principales del reproductor aparezcan y desaparezcan con un fundido en lugar de deslizarse horizontalmente.

### Ocultar los controles de tiempo del reproductor <Badge type="info" text="4000 ms" /> {#hide-player-controls-time}

Tiempo que tardan en ocultarse los controles si no se pulsa nada.

### Opacidad del panel <Badge type="info" text="60%" /> {#panel-opacity}

Opacidad de los [paneles](/docs/guides/video-player/panels) del reproductor.

## Imagen en imagen (PiP) {#picture-in-picture-pip}

### Habilitar el uso del modo PiP <Badge text="No" type="info" /> {#enable-the-use-of-pip-mode}

Esta opción activa o desactiva el modo imagen en imagen, que te permite ver el vídeo en una ventana flotante mientras usas otras apps.

### Mostrar una notificación emergente al cambiar de episodio en el modo PiP <Badge text="Sí" type="info" /> {#show-episode-toasts-when-switching-episodes-in-pip-mode}

Esta opción activa o desactiva los avisos de episodio que aparecen cada vez que empieza a reproducirse un nuevo episodio en PiP.

### Automáticamente cambiar al modo PIP al salir del reproductor <Badge text="No" type="info" /> {#automatically-switch-to-pip-mode-on-exiting-the-player}

Esta opción activa o desactiva la entrada automática en el modo PiP al salir del reproductor.

### Sustituir la opción saltar 10 segundos por episodio anterior <Badge text="No" type="info" /> {#replaces-the-skip-10-seconds-option-with-previous-episode}

Se explica por sí solo.

## Hosters {#hosters}

### Fuente alternativa automática <Badge text="No" type="info" /> {#automatic-source-fallback}

Cuando una fuente no tiene ningún vídeo que funcione para un episodio, devuelve un error (por ejemplo, por límites de peticiones o por Cloudflare) o su vídeo no se reproduce, **Nekoyomi** busca ese mismo episodio en tus otras fuentes instaladas y cambia a la primera que lo reproduzca.
Mientras busca, el reproductor muestra *"Esta fuente no reproduce, buscando otra…"*.

::: warning Experimental
Esta función todavía se está probando y puliendo. Tus comentarios son bienvenidos en [Discord](https://discord.gg/ZAUadQD5EM).
:::

### Prioridad de fuentes {#source-priority}

El orden en que se prueban las fuentes. Se comparte con la [migración](/docs/guides/source-migration#source-priority).

## Reproductor externo {#external-player}

### Siempre usar reproductor externo <Badge text="No" type="info" /> {#always-use-external-player}
Si quieres usar reproductores externos como MX Player, VLC o MPV como reproductor predeterminado, puedes activar esta opción.

### Preferencia de reproductor externo <Badge text="Ninguna" type="info" /> {#external-player-preference}
Te muestra una lista de los reproductores instalados en tu teléfono que Nekoyomi admite como reproductor externo y te permite elegir tu preferido.

#### Ninguna {#none}
- Si se selecciona la opción 'Ninguna', Nekoyomi te mostrará todos los reproductores externos compatibles disponibles en tu teléfono cuando toques un episodio para reproducirlo.

::: tip
Debajo de 'Ninguna' se muestran todos los reproductores externos disponibles en tu teléfono; si seleccionas uno de ellos, pasará a ser el predeterminado de Nekoyomi.
:::

<!-- markdownlint-disable MD004 -->
::: details Reproductores externos compatibles actualmente
* [Just Player](https://play.google.com/store/apps/details?id=com.brouken.player)
* [mpv-android](https://play.google.com/store/apps/details?id=is.xyz.mpv)
* [MPV-Remote](https://github.com/husudosu/mpv-remote-app)
* [mpvKt](https://play.google.com/store/apps/details?id=live.mehiz.mpvkt) / [mpvKt Preview](https://github.com/abdallahmehiz/mpvKt)
* [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad) / [MX Player Pro](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.pro)
* [Next Player](https://play.google.com/store/apps/details?id=dev.anilbeesetti.nextplayer)
* [VLC](https://play.google.com/store/apps/details?id=org.videolan.vlc)
* [Web Video Cast](https://play.google.com/store/apps/details?id=com.instantbits.cast.webvideo)
* [XPlayer](https://play.google.com/store/apps/details?id=video.player.videoplayer)
  :::
<!-- markdownlint-enable MD004 -->
