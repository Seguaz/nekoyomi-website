---
title: Настраиваемые кнопки
titleTemplate: Настройки проигрывателя
description: Редактирование и создание настраиваемых кнопок.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Настраиваемые кнопки {#custom-buttons}

Этот раздел посвящён настраиваемым кнопкам и принципу их работы.

::: warning
На этой странице описаны некоторые продвинутые функции.
:::

## Что такое настраиваемые кнопки? {#what-are-custom-buttons}

Настраиваемые кнопки позволяют выполнять код на Lua нажатием кнопки в проигрывателе. Кроме того, Nekoyomi предоставляет интерфейс для взаимодействия с некоторыми частями проигрывателя. По умолчанию в Nekoyomi есть кнопка перемотки на 85 секунд вперёд, предназначенная для пропуска опенингов. Длительность можно изменить, нажав на кнопку и удерживая её.

## Добавление настраиваемой кнопки {#adding-a-custom-button}

Чтобы добавить настраиваемую кнопку, нажмите кнопку **Добавить** в правом нижнем углу. У кнопки должно быть уникальное название и код на Lua, который выполняется при нажатии. Дополнительно кнопка может содержать код, выполняемый при длительном нажатии, и код, который выполняется один раз при запуске проигрывателя.

## Редактирование настраиваемой кнопки {#editing-a-custom-button}

Стрелки вверх и вниз определяют порядок настраиваемых кнопок. Нажмите <TitleIcon name="custom_button_star"/>, чтобы сделать кнопку основной, <TitleIcon name="custom_button_edit"/>, чтобы изменить настраиваемую кнопку, и <TitleIcon name="custom_button_delete"/>, чтобы удалить её.

::: warning К вашему сведению
Основной может быть только одна кнопка — она отображается в проигрывателе. Остальные появятся в меню [Ещё](/docs/guides/video-player/sheets#more-sheet).
:::

## Примеры {#examples}

::: details +85 s
Эта кнопка добавлена по умолчанию. Нажатие на неё перематывает вперёд на длительность опенинга, а длительное нажатие позволяет изменить длительность опенинга для этого аниме.

**Lua-код**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Lua-код (при длительном нажатии)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**При запуске**:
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

::: details Переключение дебандинга
Эта кнопка включает или выключает дебандинг при нажатии, а при длительном нажатии открывает выбор порога дебандинга.

**Lua-код**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Lua-код (при длительном нажатии)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Дополнительно {#advanced}

Внутри приложения кнопки вызываются через `mp.register_script_message()` с именами `call_button_<id>` и `call_button_<id>_long`, где `<id>` — это идентификатор кнопки (он показан в правом верхнем углу при редактировании кнопки). Это значит, что их можно вызывать, например, сочетанием клавиш. Если для `Double tap (center)` в разделе <nav to="gestures"> выбрано значение `custom`, то `0x10002 script-message call_button_1_long` вызовет длительное нажатие настраиваемой кнопки с идентификатором 1.

Кроме того, в настраиваемой кнопке можно использовать `$id` как подстановку её собственного идентификатора, а `$isPrimary` возвращает логическое значение, показывающее, является ли текущая кнопка основной. Это удобно, если нужно выполнять код при запуске, только когда кнопка основная. Пример смотрите в кнопке +85s.

## Интерфейс Lua {#lua-interface}

Nekoyomi предоставляет интерфейс Lua, который можно использовать как в настраиваемых кнопках, так и в скриптах Lua.

::: info
Для совместимости с существующими скриптами и настраиваемыми кнопками интерфейс сохраняет исходное имя `aniyomi` (например, `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Показывает [текст](/docs/guides/video-player/#auto-play-is-off) в проигрывателе.

* `text` (string) — текст для отображения.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Скрывает интерфейс.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Показывает интерфейс.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Переключает видимость интерфейса.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Показывает панель [Настройки субтитров](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Показывает панель [Задержка субтитров](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Показывает панель [Звуковая задержка](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Показывает панель [Видеофильтры](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Показывает экранную клавиатуру.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Скрывает экранную клавиатуру.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Переключает видимость экранной клавиатуры.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Задаёт название настраиваемой кнопки.

* `text` (string) — текст, который будет установлен на кнопку.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Сбрасывает название настраиваемой кнопки.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Скрывает основную кнопку в проигрывателе.

### `aniyomi.show_button()` {#aniyomi-show-button}

Показывает основную кнопку.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Переключает видимость основной кнопки.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Переключает на предыдущий эпизод.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Переключает на следующий эпизод.

### `aniyomi.pause()` {#aniyomi-pause}

Ставит проигрыватель на паузу.

### `aniyomi.unpause()` {#aniyomi-unpause}

Возобновляет воспроизведение.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Переключает паузу.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Перематывает на заданное значение относительно текущей позиции. Укажите отрицательное число, чтобы перемотать назад.

* `value` (integer) — на сколько секунд перемотать.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Перематывает к указанной позиции.

* `value` (integer) — позиция, к которой нужно перемотать (в секундах).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Работает как [seek_by](#aniyomi-seek-by-value), но показывает текст в анимации перемотки.

* `value` (integer) — на сколько секунд перемотать.
* `text` (string) — текст для отображения.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Работает как [seek_to](#aniyomi-seek-to-value), но показывает текст в анимации перемотки.

* `value` (integer) — позиция, к которой нужно перемотать (в секундах).
* `text` (string) — текст для отображения.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Открывает колесо выбора, чтобы присвоить свойству целочисленное значение.

* `title` (string) — заголовок диалога.
* `name_format` (string) — формат каждого элемента. Укажите `%d`, чтобы просто показывать число.
* `start` (integer) — начальное значение диапазона.
* `stop` (integer) — конечное значение диапазона.
* `step` (integer) — шаг диапазона.
* `property` (string) — свойство mpv, которому присваивается значение.
