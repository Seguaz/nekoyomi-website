---
title: Menús del reproductor
titleTemplate: Reproductor de vídeo - Guías
description: Menús del reproductor de vídeo.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Menús del reproductor {#player-sheets}

Esta sección explica qué hacen los distintos menús.

## Pistas de subtítulos {#subtitle-tracks}

![Menú de pistas de subtítulos](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Menú de pistas de subtítulos](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Añadir subtítulos externos {#add-external-subtitles}

Añade subtítulos desde un archivo de tu dispositivo.

### Buscar en OpenSubtitles {#search-opensubtitles}

Busca en [OpenSubtitles](https://www.opensubtitles.com/) subtítulos para el episodio actual y añade uno al vídeo sin salir del reproductor. No necesitas ninguna cuenta.

### <TitleIcon name="subtitle_settings"/> Configuración de subtítulos {#subtitle-settings}

Abre el panel de [Configuración de subtítulos](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Retraso de subtítulos {#subtitle-delay}

Abre el panel de [Retraso de subtítulos](/docs/guides/video-player/panels#subtitle-delay).

### Lista de subtítulos {#subtitle-list}

Elige qué subtítulos usar. #1 indica el subtítulo principal y #2, el secundario.

::: warning Para tu información
El subtítulo secundario tiene algunas limitaciones; por ejemplo, no se le puede aplicar estilo. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Pistas de audio {#audio-tracks}

![Menú de pistas de audio](/docs/guides/video-player/audio.light.webp#light =648x194)

![Menú de pistas de audio](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Agregar pistas de audio externas {#add-external-audio}

Añade audio desde un archivo de tu dispositivo.

### <TitleIcon name="delay"/> Retraso de audio {#audio-delay}

Abre el panel de [Retraso de audio](/docs/guides/video-player/panels#audio-delay).

### Lista de audio {#audio-list}

Elige qué audio usar, o "Desactivado" para no tener audio.

## Menú Más {#more-sheet}

![Menú Más](/docs/guides/video-player/more.light.webp#light =648x437)

![Menú Más](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Temporizador de apagado {#sleep-timer}

Abre un diálogo para configurar un temporizador de apagado. Cuando el temporizador llegue a cero, el vídeo se pausará.

### <TitleIcon name="filters"/> Filtros de vídeo {#video-filters}

Abre el panel de [Filtros de vídeo](/docs/guides/video-player/panels#video-filters).

### Establecer el modo de descodificación por hardware por defecto {#hardware-decoding-mode}

Indica qué API de descodificación de vídeo por hardware se debe usar si es posible. Consulta la [documentación de mpv](https://mpv.io/manual/master/#options-hwdec) para más información. Los valores posibles son los siguientes:
- **Automático**: elige automáticamente el mejor descodificador.
- **HW+**: rendimiento ligeramente mejor que `HW`, a cambio de no permitir algunos filtros.
- **HW**: usa el hardware para descodificar el vídeo, lo que ofrece mejor rendimiento y menor consumo de batería.
- **SW**: usa el software para descodificar el vídeo; rinde menos que `HW`, pero ofrece mejor compatibilidad con teléfonos antiguos.

### Página de estadísticas predeterminada {#default-statistics-page}

Muestra algunas estadísticas sobre mpv; para más información, consulta la [documentación de mpv](https://mpv.io/manual/master/#stats). Las distintas páginas muestran:
- **Desactivado**: no se muestra ninguna estadística.
- **Página 1**: estadísticas habituales
- **Página 2**: tiempos de los fotogramas
- **Página 3**: estadísticas de la caché de entrada
- **Página 4**: atajos de teclado activos
- **Página 5**: información de las pistas seleccionadas

### Botones personalizados {#custom-buttons}

Aquí aparece una lista con todos los [botones personalizados](/docs/guides/player-settings/custom-buttons).

### Canales de audio {#audio-channels}

Consulta los [ajustes del reproductor](/docs/guides/player-settings/audio#audio-channels).

## Menú Reproducción {#playback-sheet}

![Menú Reproducción](/docs/guides/video-player/playback.light.webp#light =648x292)

![Menú Reproducción](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Velocidad 1.00x {#speed-1-00x}

La velocidad actual. Ajusta la velocidad con más precisión con el control deslizante.

### Lista de velocidades {#speed-list}

Añade o quita velocidades. Pulsa <TitleIcon name="reset"/>para restablecer la lista.

### Activar la corrección del tono de audio {#enable-audio-pitch-correction}

Evita que el audio suene más agudo a velocidades altas y más grave a velocidades bajas. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Marcar velocidad como predeterminada {#make-default-speed}

Convierte la velocidad actual en la velocidad predeterminada. Pulsa <TitleIcon name="reset"/>para volver a 1.00x.

## Menú Compartir {#share-sheet}

![Menú Compartir](/docs/guides/video-player/share.light.webp#light =648x162)

![Menú Compartir](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Poner como portada {#set-as-cover}

Establece el fotograma actual como portada de la entrada.

### <TitleIcon name="share"/> Compartir {#share}

Comparte el fotograma actual como imagen.

### <TitleIcon name="share_save"/> Guardar {#save}

Guarda el fotograma actual como imagen. Las imágenes se guardan en `Pictures/Nekoyomi/<anime name>/` en tu teléfono.
