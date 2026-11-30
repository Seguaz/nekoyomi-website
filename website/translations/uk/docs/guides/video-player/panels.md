---
title: Панелі плеєра
titleTemplate: Відеоплеєр - Посібники
description: Панелі відеоплеєра.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Панелі плеєра {#player-panels}

У цьому розділі пояснено, для чого призначені різні панелі.

## Налаштування субтитрів {#subtitle-settings}

### Налаштування типографіки субтитрів {#subtitle-typography-settings}

Налаштування для зміни стилю субтитрів.

![Панель налаштувань типографіки субтитрів](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Панель налаштувань типографіки субтитрів](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Жирний шрифт {#toggle-bold}

Вмикає або вимикає жирний шрифт. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Курсив {#toggle-italic}

Вмикає або вимикає курсив. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Вирівнювання субтитрів {#subtitle-justification}

Як вирівнюються багаторядкові субтитри. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> — вирівнювання ліворуч
* <TitleIcon name="justify_center"/> — вирівнювання по центру
* <TitleIcon name="justify_right"/> — вирівнювання праворуч
* Нічого не вибрано — автоматичне вирівнювання

#### <TitleIcon name="typography_clear"/> Скинути {#reset}

Скидає всі налаштування типографіки субтитрів.

#### <TitleIcon name="font_family"/> Сімейство шрифтів {#font-family}

Вибір сімейства шрифтів. Доступні "Sans Serif" (за замовчуванням) і всі шрифти, розміщені в підкаталозі `mpv-config/fonts` у [місці зберігання](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Розмір шрифту {#font-size}

Вибір розміру шрифту. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Стиль кордону {#border-style}

Стиль рамки субтитрів. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Розмір рамки {#border-size}

Розмір рамки субтитрів. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Зсув тіні {#shadow-offset}

Зміщення тіні субтитрів. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Налаштування кольорів субтитрів {#subtitle-colors-settings}

Налаштування для зміни кольору субтитрів.

![Панель налаштувань кольорів субтитрів](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Панель налаштувань кольорів субтитрів](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Щоб змінити колір, спершу виберіть одну з трьох властивостей, для якої потрібно змінити колір, а потім змініть колір повзунками. Властивості такі:

* <TitleIcon name="font_color"/>— колір тексту. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>— колір фону/контуру. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>— колір тіні тексту. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Скинути {#reset-1}

Скидає кольори тексту.

### Інші налаштування субтитрів {#subtitle-miscellaneous-settings}

![Панель інших налаштувань субтитрів](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Панель інших налаштувань субтитрів](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### Заміна субтитрів ASS/SSA {#override-ass-ssa-subtitles}

Перемикач, який визначає, чи застосовувати власний стиль до субтитрів ass/ssa. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Масштаб субтитрів {#subtitle-scale}

Додає масштабування субтитрів. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Позиція субтитрів {#subtitle-position}

Вертикальна позиція субтитрів. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Затримка субтитрів {#subtitle-delay}

![Панель затримки субтитрів](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Панель затримки субтитрів](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Задає затримку субтитрів. Натисніть на випадний список, щоб задати затримку для основних, додаткових або обох субтитрів. Зверніть увагу, що швидкість субтитрів можна задати лише для основних субтитрів. Замість того щоб точно налаштовувати затримку вручну, можна скористатися кнопками **Чути голос** і **Текст побачено**. Якщо текст з’являється раніше, ніж потрібно, натисніть кнопку **Текст побачено**, коли з’являться субтитри, а потім **Чути голос**, коли пролунає відповідна репліка.

### Встановити за умовчанням {#set-as-default}

Робить поточні затримку та швидкість значеннями за замовчуванням. Натисніть <TitleIcon name="delay_reset"/>, щоб скинути і затримку, і швидкість.

## Затримка звуку {#audio-delay}

![Панель затримки звуку](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Панель затримки звуку](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Задає затримку звуку. Замість того щоб точно налаштовувати затримку вручну, можна скористатися кнопками **Чути звук** і **Звук помічений**. Якщо звук лунає раніше, ніж потрібно, натисніть кнопку **Чути звук**, коли почуєте певний звук, а потім **Звук помічений**, коли цей звук мав би прозвучати.

<!-- markdownlint-disable MD024 -->
### Встановити за умовчанням {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Робить поточну затримку значенням за замовчуванням. Натисніть <TitleIcon name="delay_reset"/>, щоб скинути затримку.

## Фільтри відео {#video-filters}

![Панель фільтрів](/docs/guides/video-player/filters.light.webp#light =648x585)

![Панель фільтрів](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Яскравість {#brightness}

Яскравість відео. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Насиченість {#saturation}

Насиченість відео. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Контраст {#contrast}

Контраст відео. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Гамма {#gamma}

Гамма відео. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Відтінок {#hue}

Відтінок відео. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
