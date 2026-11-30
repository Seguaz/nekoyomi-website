---
title: Botones personalizados
titleTemplate: Ajustes del reproductor
description: Edita y crea botones personalizados.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Botones personalizados {#custom-buttons}

Esta sección trata sobre los botones personalizados y cómo funcionan.

::: warning
Esta página explora algunas funciones avanzadas.
:::

## ¿Qué son los botones personalizados? {#what-are-custom-buttons}

Los botones personalizados permiten ejecutar código lua al pulsar un botón en el reproductor. Nekoyomi también ofrece una interfaz para interactuar con algunas partes del reproductor. De forma predeterminada, Nekoyomi incluye un botón para avanzar 85 segundos, pensado para saltar las introducciones. La duración se puede cambiar manteniendo pulsado el botón.

## Añadir un botón personalizado {#adding-a-custom-button}

Para añadir un botón personalizado, pulsa el botón **Añadir** de la esquina inferior derecha. Cada botón debe tener un título único, junto con algo de código lua que se ejecutará al pulsarlo. Además, el botón personalizado puede incluir código que se ejecutará al mantenerlo pulsado y código que se ejecutará una vez al iniciar el reproductor.

## Editar un botón personalizado {#editing-a-custom-button}

Las flechas arriba y abajo determinan el orden de los botones personalizados. Pulsa el botón <TitleIcon name="custom_button_star"/>para establecer un botón como principal, <TitleIcon name="custom_button_edit"/>para editar un botón personalizado y <TitleIcon name="custom_button_delete"/>para eliminarlo.

::: warning Para tu información
Solo se puede establecer un botón como principal, y será el que aparezca en el reproductor. El resto aparecerán en el menú [Más](/docs/guides/video-player/sheets#more-sheet).
:::

## Ejemplos {#examples}

::: details +85 s
Este viene añadido de forma predeterminada. Al tocar el botón personalizado se avanza la duración de la introducción, y al mantenerlo pulsado se cambia la duración de la introducción de ese anime.

**Código Lua**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Código Lua (al presionar prolongadamente)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**Al iniciar**:
```lua
function update_button(_, length)
  if length ~= nil then
    if length == 0 then
      aniyomi.hide_button()
      return
    else
      aniyomi.show_button()
    end
    aniyomi.set_button_title("+" .. length .. " s")
  end
end

if $isPrimary then
  mp.observe_property("user-data/current-anime/intro-length", "number", update_button)
end
```
  :::

::: details Activar o desactivar el debanding
Este botón activa o desactiva el debanding al pulsarlo, y al mantenerlo pulsado abre un selector para elegir el umbral de debanding.

**Código Lua**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Código Lua (al presionar prolongadamente)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Avanzado {#advanced}

Internamente, los botones se invocan mediante `mp.register_script_message()` con los nombres `call_button_<id>` y `call_button_<id>_long`, donde `<id>` es el id del botón (se muestra en la esquina superior derecha al editar un botón). Esto significa que se pueden invocar, por ejemplo, mediante un atajo de teclado. Si `Double tap (center)` está configurado como `custom` en <nav to="gestures">, entonces `0x10002 script-message call_button_1_long` invocará la pulsación prolongada del botón personalizado con id 1.

Además, `$id` se puede usar en un botón personalizado como marcador de posición de su propio id, y `$isPrimary` devolverá un booleano que indica si el botón actual es el principal. Esto puede ser útil si solo quieres ejecutar código al iniciar cuando es el botón principal; consulta +85s como ejemplo.

## Interfaz de Lua {#lua-interface}

Nekoyomi ofrece una interfaz de lua que se puede usar tanto en botones personalizados como en scripts de lua.

::: info
Por compatibilidad con los scripts y botones personalizados existentes, la interfaz mantiene su nombre original `aniyomi` (p. ej., `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Muestra un [texto](/docs/guides/video-player/#auto-play-is-off) en el reproductor.

* `text` (string): el texto que se mostrará.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Oculta la interfaz.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Muestra la interfaz.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Alterna la visibilidad de la interfaz.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Muestra el panel [Configuración de subtítulos](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Muestra el panel [Retraso de subtítulos](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Muestra el panel [Retraso de audio](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Muestra el panel [Filtros de vídeo](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Muestra un teclado en pantalla.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Oculta el teclado en pantalla.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Alterna la visibilidad del teclado en pantalla.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Establece el título del botón personalizado.

* `text` (string): el texto que se asignará al botón.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Restablece el título del botón personalizado.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Oculta el botón principal del reproductor.

### `aniyomi.show_button()` {#aniyomi-show-button}

Muestra el botón principal.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Alterna la visibilidad del botón principal.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Cambia al episodio anterior.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Cambia al episodio siguiente.

### `aniyomi.pause()` {#aniyomi-pause}

Pausa el reproductor.

### `aniyomi.unpause()` {#aniyomi-unpause}

Reanuda el reproductor.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Alterna entre pausar y reanudar.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Avanza o retrocede de forma relativa según un valor. Introduce un número negativo para retroceder.

* `value` (integer): segundos que se avanzarán o retrocederán.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Salta a una posición.

* `value` (integer): posición a la que saltar (en segundos).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Igual que [seek_by](#aniyomi-seek-by-value), pero muestra un texto en la animación de salto.

* `value` (integer): segundos que se avanzarán o retrocederán.
* `text` (string): texto que se mostrará.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Igual que [seek_to](#aniyomi-seek-to-value), pero muestra un texto en la animación de salto.

* `value` (integer): posición a la que saltar (en segundos).
* `text` (string): texto que se mostrará.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Abre un selector de rueda para asignar un valor entero a una propiedad.

* `title` (string): título del diálogo.
* `name_format` (string): formato de cada entrada. Usa `%d` para mostrar solo el número.
* `start` (integer): valor inicial del rango de enteros.
* `stop` (integer): valor final del rango de enteros.
* `step` (integer): incremento del rango de enteros.
* `property` (string): propiedad de mpv a la que se asignará el valor.
