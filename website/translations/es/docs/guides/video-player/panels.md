---
title: Paneles del reproductor
titleTemplate: Reproductor de vídeo - Guías
description: Paneles del reproductor de vídeo.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Paneles del reproductor {#player-panels}

Esta sección explica qué hacen los distintos paneles.

## Configuración de subtítulos {#subtitle-settings}

### Ajustes de tipografía de los subtítulos {#subtitle-typography-settings}

Ajustes para cambiar el estilo de los subtítulos.

![Panel de ajustes de tipografía de los subtítulos](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Panel de ajustes de tipografía de los subtítulos](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Activar o desactivar la negrita {#toggle-bold}

Activa o desactiva la negrita. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Activar o desactivar la cursiva {#toggle-italic}

Activa o desactiva la cursiva. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Alineación de los subtítulos {#subtitle-justification}

Cómo se alinean los subtítulos de varias líneas. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - Alineación a la izquierda
* <TitleIcon name="justify_center"/> - Alineación centrada
* <TitleIcon name="justify_right"/> - Alineación a la derecha
* Ninguna seleccionada - Alineación automática

#### <TitleIcon name="typography_clear"/> Restablecer {#reset}

Restablece todos los ajustes de tipografía de los subtítulos.

#### <TitleIcon name="font_family"/> Familia de fuente {#font-family}

Elige la familia de fuente. Las opciones incluyen "Sans Serif" (predeterminada) y todas las fuentes que coloques en la subcarpeta `mpv-config/fonts` de la [ubicación de almacenamiento](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Tamaño de fuente {#font-size}

Elige el tamaño de fuente. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Estilo de borde {#border-style}

Estilo del borde de los subtítulos. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Tamaño del borde {#border-size}

Tamaño del borde de los subtítulos. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Desplazamiento de sombra {#shadow-offset}

Desplazamiento de la sombra de los subtítulos. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Ajustes de color de los subtítulos {#subtitle-colors-settings}

Ajustes para cambiar el color de los subtítulos.

![Panel de ajustes de color de los subtítulos](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Panel de ajustes de color de los subtítulos](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Para cambiar un color, primero selecciona una de las tres propiedades cuyo color quieres cambiar y, después, usa los controles deslizantes para cambiarlo. Las propiedades son las siguientes:

* <TitleIcon name="font_color"/>- Color del texto. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- Color del fondo o del contorno. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- Color de la sombra del texto. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Restablecer {#reset-1}

Restablece los colores del texto.

### Ajustes varios de los subtítulos {#subtitle-miscellaneous-settings}

![Panel de ajustes varios de los subtítulos](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Panel de ajustes varios de los subtítulos](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### Sobreescribir subtítulos ASS/SSA {#override-ass-ssa-subtitles}

Interruptor para elegir si se aplica estilo a los subtítulos ass/ssa. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Escala de los subtítulos {#subtitle-scale}

Cambia la escala de los subtítulos. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Posición de los subtítulos {#subtitle-position}

Posición vertical de los subtítulos. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Retraso de subtítulos {#subtitle-delay}

![Panel de retraso de subtítulos](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Panel de retraso de subtítulos](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Establece el retraso de los subtítulos. Toca el menú desplegable para aplicar el retraso al subtítulo principal, al secundario o a ambos. Ten en cuenta que la velocidad de los subtítulos solo se puede ajustar para el subtítulo principal. En lugar de intentar ajustar el retraso a mano, también puedes usar los botones **Voz escuchada** y **Texto visto**. Si el texto aparece antes de tiempo, pulsa el botón **Texto visto** cuando aparezca el subtítulo y, después, **Voz escuchada** cuando oigas la voz correspondiente a ese subtítulo.

### Establecer como predeterminado {#set-as-default}

Establece el retraso y la velocidad actuales como predeterminados. Pulsa <TitleIcon name="delay_reset"/>para restablecer tanto el retraso como la velocidad.

## Retraso de audio {#audio-delay}

![Panel de retraso de audio](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Panel de retraso de audio](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Establece el retraso del audio. En lugar de intentar ajustar el retraso a mano, también puedes usar **Sonido escuchado** y **Sonido detectado**. Si el sonido se oye antes de tiempo, pulsa el botón **Sonido escuchado** cuando oigas un sonido y, después, **Sonido detectado** en el momento en que ese sonido debería reproducirse.

<!-- markdownlint-disable MD024 -->
### Establecer como predeterminado {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Establece el retraso actual como predeterminado. Pulsa <TitleIcon name="delay_reset"/>para restablecer el retraso.

## Filtros de vídeo {#video-filters}

![Panel de filtros](/docs/guides/video-player/filters.light.webp#light =648x585)

![Panel de filtros](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Brillo {#brightness}

Brillo del vídeo. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Saturación {#saturation}

Saturación del vídeo. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Contraste {#contrast}

Contraste del vídeo. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Gama {#gamma}

Gama del vídeo. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Matiz {#hue}

Matiz del vídeo. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
