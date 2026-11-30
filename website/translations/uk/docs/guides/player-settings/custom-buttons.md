---
title: Спеціальні кнопки
titleTemplate: Налаштування плеєра
description: Редагування та створення спеціальних кнопок.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Спеціальні кнопки {#custom-buttons}

У цьому розділі описано спеціальні кнопки та те, як вони працюють.

::: warning
На цій сторінці описано деякі розширені функції.
:::

## Що таке спеціальні кнопки? {#what-are-custom-buttons}

Спеціальні кнопки дають змогу виконувати код Lua натисканням кнопки в плеєрі. Також Nekoyomi надає інтерфейс для взаємодії з деякими частинами плеєра. За замовчуванням у Nekoyomi є кнопка, яка перемотує на 85 секунд уперед, щоб пропустити інтро. Тривалість можна змінити, утримуючи цю кнопку.

## Додавання спеціальної кнопки {#adding-a-custom-button}

Щоб додати спеціальну кнопку, натисніть кнопку **Додати** у нижньому правому куті. Кнопка повинна мати унікальну назву, а також код Lua, який виконуватиметься під час натискання. Крім того, спеціальна кнопка може містити код, який виконується під час тривалого натискання, і код, який виконується один раз під час запуску плеєра.

## Редагування спеціальної кнопки {#editing-a-custom-button}

Стрілки вгору та вниз визначають порядок спеціальних кнопок. Натисніть кнопку <TitleIcon name="custom_button_star"/>, щоб зробити кнопку основною, <TitleIcon name="custom_button_edit"/>, щоб відредагувати спеціальну кнопку, і <TitleIcon name="custom_button_delete"/>, щоб видалити спеціальну кнопку.

::: warning До вашого відома
Основною може бути лише одна кнопка, і саме вона з’являтиметься в плеєрі. Решта з’являтиметься в меню [Більше](/docs/guides/video-player/sheets#more-sheet).
:::

## Приклади {#examples}

::: details +85 s
Ця кнопка додана за замовчуванням. Натискання спеціальної кнопки перемотує вперед на тривалість пропуску інтро, а тривале натискання змінює тривалість інтро для цього аніме.

**Код Lua**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Код Lua (при тривалому натисканні)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**При запуску**:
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

::: details Перемикання дебендингу
Ця кнопка вмикає або вимикає дебендинг під час натискання, а під час тривалого натискання відкриває вибір порогу дебендингу.

**Код Lua**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Код Lua (при тривалому натисканні)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Додатково {#advanced}

Усередині застосунку кнопки викликаються через `mp.register_script_message()` з назвами `call_button_<id>` і `call_button_<id>_long`, де `<id>` — ідентифікатор кнопки (його показано у верхньому правому куті під час редагування кнопки). Це означає, що їх можна викликати, наприклад, сполученням клавіш. Якщо в <nav to="gestures"> для `Double tap (center)` встановлено `custom`, то `0x10002 script-message call_button_1_long` викличе тривале натискання спеціальної кнопки з ідентифікатором 1.

Крім того, у спеціальній кнопці можна використовувати `$id` як заповнювач для її власного ідентифікатора, а `$isPrimary` дає логічне значення, що показує, чи є поточна кнопка основною. Це корисно, якщо ви хочете виконувати певний код під час запуску лише для основної кнопки; приклад дивіться в +85s.

## Інтерфейс Lua {#lua-interface}

Nekoyomi надає інтерфейс Lua, який можна використовувати як у спеціальних кнопках, так і в скриптах Lua.

::: info
Для сумісності з наявними скриптами та спеціальними кнопками інтерфейс зберігає свою початкову назву `aniyomi` (наприклад, `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Показує в плеєрі певний [текст](/docs/guides/video-player/#auto-play-is-off).

* `text` (string) — текст, який потрібно показати.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Приховує інтерфейс.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Показує інтерфейс.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Перемикає видимість інтерфейсу.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Показує панель [Налаштування субтитрів](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Показує панель [Затримка субтитрів](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Показує панель [Затримка звуку](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Показує панель [Фільтри відео](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Показує екранну клавіатуру.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Приховує екранну клавіатуру.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Перемикає видимість екранної клавіатури.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Задає назву спеціальної кнопки.

* `text` (string) — текст, який буде назвою кнопки.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Скидає назву спеціальної кнопки.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Приховує основну кнопку з плеєра.

### `aniyomi.show_button()` {#aniyomi-show-button}

Показує основну кнопку.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Перемикає видимість основної кнопки.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Перемикає на попередній епізод.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Перемикає на наступний епізод.

### `aniyomi.pause()` {#aniyomi-pause}

Ставить плеєр на паузу.

### `aniyomi.unpause()` {#aniyomi-unpause}

Відновлює відтворення.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Перемикає паузу.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Перемотує відносно поточної позиції на задане значення. Введіть від’ємне число, щоб перемотати назад.

* `value` (integer) — на скільки секунд перемотати.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Перемотує до певної позиції.

* `value` (integer) — позиція, до якої потрібно перемотати (у секундах).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Як [seek_by](#aniyomi-seek-by-value), але показує певний текст в анімації перемотування.

* `value` (integer) — на скільки секунд перемотати.
* `text` (string) — текст, який потрібно показати.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Як [seek_to](#aniyomi-seek-to-value), але показує певний текст в анімації перемотування.

* `value` (integer) — позиція, до якої потрібно перемотати (у секундах).
* `text` (string) — текст, який потрібно показати.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Відкриває колесо вибору, щоб присвоїти властивості ціле значення.

* `title` (string) — заголовок діалогу.
* `name_format` (string) — формат кожного елемента. Встановіть `%d`, щоб показувати лише число.
* `start` (integer) — початкове значення діапазону цілих чисел.
* `stop` (integer) — кінцеве значення діапазону цілих чисел.
* `step` (integer) — крок діапазону цілих чисел.
* `property` (string) — властивість mpv, якій присвоюється значення.
