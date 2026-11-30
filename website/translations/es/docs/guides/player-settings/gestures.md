---
title: Ajustes de gestos
titleTemplate: Ajustes del reproductor
description: Ajustes de gestos del reproductor de vídeo.
---

# Gestos {#gestures}

Esta sección trata sobre los ajustes de los gestos.

## Controles deslizantes {#sliders}

### Gestos para cambiar el volumen y el brillo <Badge text="Sí" type="info" /> {#enable-volume-and-brightness-gestures}

Opción para activar los controles deslizantes de volumen y brillo al deslizar hacia arriba o hacia abajo en el reproductor.

### Intercambiar el control deslizante de volumen y brillo <Badge text="No" type="info" /> {#swap-volume-and-brightness-slider}

Opción para intercambiar los controles deslizantes. De forma predeterminada (desactivado), se desliza en el lado derecho para el volumen y en el lado izquierdo para el brillo.

## En curso {#seeking}

### Alternar con el gesto de la búsqueda horizontal <Badge text="Sí" type="info" /> {#enable-horizontal-seek-gesture}

Esta opción activa o desactiva el gesto de avance horizontal, que te permite avanzar o retroceder en el vídeo deslizando a la izquierda o a la derecha en el reproductor.

### Mostrar barra de búsqueda al buscar <Badge text="No" type="info" /> {#show-seekbar-when-seeking}

Se explica por sí solo.

### Duración predeterminada de salto de introducción <Badge text="85s" type="info" /> {#default-skip-intro-length}

Duración predeterminada de la introducción. Tócalo para elegir un valor entre 1 y 255 segundos. Si estableces este valor en 0, el botón +85s se desactiva de forma predeterminada para todos los animes.

### Duración de salto con doble toque <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Al tocar dos veces en la parte izquierda o derecha del reproductor, el vídeo retrocede o avanza, respectivamente, el tiempo seleccionado.

### Activar búsqueda precisa <Badge text="No" type="info" /> {#enable-precise-seeking}

Si está activado, los saltos no se ajustarán a los fotogramas clave, lo que los hace más lentos pero más precisos. Esto puede afectar negativamente al rendimiento.

### Activar AniSkip <Badge text="No" type="info" /> {#enable-aniskip}

AniSkip es una función pensada para saltar automáticamente los segmentos de introducción y de cierre de un episodio.

::: warning Para tu información
Para que AniSkip funcione, la entrada debe tener seguimiento en AniList o en MyAnimeList.
:::

### Activar el salto automático <Badge text="No" type="info" /> {#enable-auto-skip}

Si está activado, todas las introducciones y los cierres se saltarán automáticamente.

### Activar el estilo Netflix <Badge text="No" type="info" /> {#enable-netflix-style}

Si está activado, al llegar a una introducción o un cierre aparece un aviso con el tiempo que falta para saltarlo, durante el cual puedes elegir no saltarlo.

### Tiempo de espera del botón <Badge text="5s" type="info" /> {#button-timeout}

El tiempo que pasa antes de que se salte una introducción o un cierre cuando el **estilo Netflix** está activado.

## Mantener pulsado {#press-and-hold}

### Velocidad al mantener <Badge text="Sí" type="info" /> {#hold-speed}

Mantén pulsado el vídeo para reproducirlo a velocidad 2x y, después, arrastra el dedo a la izquierda o a la derecha para cambiar la velocidad (de 0.25x a 4x). Suelta para volver a la velocidad normal.

## Pulsación doble {#double-tap}

Cambia lo que hace tocar dos veces en cada zona del reproductor. Si se elige **Personalizado**, la izquierda enviará el código de tecla `0x10001`, el centro enviará el código de tecla `0x10002` y la derecha enviará el código de tecla `0x10003`.

## Controles de medios {#media-controls}

Cambia lo que hacen los controles de medios. Si se elige **Personalizado**, anterior enviará el código de tecla `0x10004`, reproducir/pausar enviará el código de tecla `0x10005` y siguiente enviará el código de tecla `0x10006`.
