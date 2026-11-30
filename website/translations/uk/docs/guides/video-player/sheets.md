---
title: Меню плеєра
titleTemplate: Відеоплеєр - Посібники
description: Меню відеоплеєра.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Меню плеєра {#player-sheets}

У цьому розділі пояснено, для чого призначені різні меню.

## Доріжки субтитрів {#subtitle-tracks}

![Меню доріжок субтитрів](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Меню доріжок субтитрів](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Додайте зовнішні субтитри {#add-external-subtitles}

Додає субтитри з файлу на вашому пристрої.

### Пошук на OpenSubtitles {#search-opensubtitles}

Шукає на [OpenSubtitles](https://www.opensubtitles.com/) субтитри до поточного епізоду та додає вибрані до відео, не виходячи з плеєра. Обліковий запис не потрібен.

### <TitleIcon name="subtitle_settings"/> Налаштування субтитрів {#subtitle-settings}

Відкриває панель [Налаштування субтитрів](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Затримка субтитрів {#subtitle-delay}

Відкриває панель [Затримка субтитрів](/docs/guides/video-player/panels#subtitle-delay).

### Список субтитрів {#subtitle-list}

Виберіть, які субтитри використовувати. #1 позначає основні субтитри, а #2 — додаткові.

::: warning До вашого відома
Додаткові субтитри мають певні обмеження, наприклад для них вимкнено стилі. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Аудіодоріжки {#audio-tracks}

![Меню аудіодоріжок](/docs/guides/video-player/audio.light.webp#light =648x194)

![Меню аудіодоріжок](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Додати зовнішні звукові доріжки {#add-external-audio}

Додає звук із файлу на вашому пристрої.

### <TitleIcon name="delay"/> Затримка звуку {#audio-delay}

Відкриває панель [Затримка звуку](/docs/guides/video-player/panels#audio-delay).

### Список аудіодоріжок {#audio-list}

Виберіть, яку аудіодоріжку використовувати, або «Вимкнено», щоб вимкнути звук.

## Меню «Більше» {#more-sheet}

![Меню «Більше»](/docs/guides/video-player/more.light.webp#light =648x437)

![Меню «Більше»](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Таймер сну {#sleep-timer}

Відкриває діалог для встановлення таймера сну. Коли таймер дійде до нуля, відео стане на паузу.

### <TitleIcon name="filters"/> Фільтри відео {#video-filters}

Відкриває панель [Фільтри відео](/docs/guides/video-player/panels#video-filters).

### Встановити режим апаратного декодування за замовчуванням {#hardware-decoding-mode}

Визначає API апаратного декодування відео, яке слід використовувати, якщо це можливо. Докладніше дивіться в [документації mpv](https://mpv.io/manual/master/#options-hwdec). Можливі значення:
- **Auto** — автоматичний вибір найкращого декодера.
- **HW+** — трохи краща продуктивність, ніж у `HW`, але деякі фільтри стають недоступними.
- **HW** — апаратне декодування відео, що забезпечує кращу продуктивність і економніше витрачає заряд батареї.
- **SW** — програмне декодування відео: продуктивність нижча, ніж у `HW`, зате краща сумісність зі старішими телефонами.

### Сторінка статистики за замовчуванням {#default-statistics-page}

Показує статистику mpv; докладніше дивіться в [документації mpv](https://mpv.io/manual/master/#stats). Різні сторінки показують:
- **Вимкнено** — статистика не показується.
- **Сторінка 1** — звичайна статистика
- **Сторінка 2** — таймінги кадрів
- **Сторінка 3** — статистика вхідного кешу
- **Сторінка 4** — активні сполучення клавіш
- **Сторінка 5** — інформація про вибрані доріжки

### Спеціальні кнопки {#custom-buttons}

Тут з’являється список усіх [спеціальних кнопок](/docs/guides/player-settings/custom-buttons).

### Аудіо канали {#audio-channels}

Дивіться [Налаштування плеєра](/docs/guides/player-settings/audio#audio-channels).

## Меню відтворення {#playback-sheet}

![Меню відтворення](/docs/guides/video-player/playback.light.webp#light =648x292)

![Меню відтворення](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Швидкість 1.00x {#speed-1-00x}

Поточна швидкість. Точніше змінити швидкість можна повзунком.

### Список швидкостей {#speed-list}

Додавайте або видаляйте швидкості. Натисніть <TitleIcon name="reset"/>, щоб скинути список.

### Увімкнути корекцію висоти звуку {#enable-audio-pitch-correction}

Запобігає тому, щоб звук ставав надто високим на більших швидкостях і надто низьким на менших. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Зробити швидкість за замовчуванням {#make-default-speed}

Робить поточну швидкість швидкістю за замовчуванням. Натисніть <TitleIcon name="reset"/>, щоб повернути її до 1.00x.

## Меню «Поділитись» {#share-sheet}

![Меню «Поділитись»](/docs/guides/video-player/share.light.webp#light =648x162)

![Меню «Поділитись»](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Встановити як обкладинку {#set-as-cover}

Встановлює поточний кадр як обкладинку запису.

### <TitleIcon name="share"/> Поділитись {#share}

Ділиться поточним кадром як зображенням.

### <TitleIcon name="share_save"/> Зберегти {#save}

Зберігає поточний кадр як зображення. Зображення зберігаються в теці `Pictures/Nekoyomi/<anime name>/` на вашому телефоні.
