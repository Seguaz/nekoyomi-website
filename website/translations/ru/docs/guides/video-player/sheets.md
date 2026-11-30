---
title: Меню проигрывателя
titleTemplate: Видеопроигрыватель - Руководства
description: Меню видеопроигрывателя.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Меню проигрывателя {#player-sheets}

В этом разделе объясняется, для чего нужны различные меню.

## Дорожки субтитров {#subtitle-tracks}

![Меню дорожек субтитров](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Меню дорожек субтитров](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Добавить внешние субтитры {#add-external-subtitles}

Добавляет субтитры из файла на вашем устройстве.

### Поиск на OpenSubtitles {#search-opensubtitles}

Ищет субтитры для текущего эпизода на [OpenSubtitles](https://www.opensubtitles.com/) и добавляет выбранные к видео, не выходя из проигрывателя. Учётная запись не нужна.

### <TitleIcon name="subtitle_settings"/> Настройки субтитров {#subtitle-settings}

Открывает панель [Настройки субтитров](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Задержка субтитров {#subtitle-delay}

Открывает панель [Задержка субтитров](/docs/guides/video-player/panels#subtitle-delay).

### Список субтитров {#subtitle-list}

Выберите, какие субтитры использовать. #1 обозначает основные субтитры, а #2 — дополнительные.

::: warning К вашему сведению
У дополнительных субтитров есть ограничения, например, для них отключено оформление. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Звуковые дорожки {#audio-tracks}

![Меню звуковых дорожек](/docs/guides/video-player/audio.light.webp#light =648x194)

![Меню звуковых дорожек](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Добавить внешние звуковые дорожки {#add-external-audio}

Добавляет звуковую дорожку из файла на вашем устройстве.

### <TitleIcon name="delay"/> Звуковая задержка {#audio-delay}

Открывает панель [Звуковая задержка](/docs/guides/video-player/panels#audio-delay).

### Список звуковых дорожек {#audio-list}

Выберите, какую звуковую дорожку использовать, или «Откл.», чтобы отключить звук.

## Меню «Ещё» {#more-sheet}

![Меню «Ещё»](/docs/guides/video-player/more.light.webp#light =648x437)

![Меню «Ещё»](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Автоотключение {#sleep-timer}

Открывает диалог для установки таймера автоотключения. Когда таймер дойдёт до нуля, видео встанет на паузу.

### <TitleIcon name="filters"/> Видеофильтры {#video-filters}

Открывает панель [Видеофильтры](/docs/guides/video-player/panels#video-filters).

### Режим аппаратного декодирования {#hardware-decoding-mode}

Задаёт API аппаратного декодирования видео, которое будет использоваться, если это возможно. Подробнее смотрите в [документации mpv](https://mpv.io/manual/master/#options-hwdec). Возможные значения:
- **Авто** — автоматический выбор лучшего декодера.
- **HW+** — немного более высокая производительность, чем у `HW`, но некоторые фильтры будут недоступны.
- **HW** — видео декодируется аппаратно, что обеспечивает лучшую производительность и экономию батареи.
- **SW** — видео декодируется программно. Производительность ниже, чем у `HW`, зато лучше совместимость со старыми телефонами.

### Страница статистики {#default-statistics-page}

Показывает статистику mpv. Подробнее смотрите в [документации mpv](https://mpv.io/manual/master/#stats). На разных страницах показано:
- **Откл.** — статистика не показывается.
- **Стр. 1** — обычная статистика
- **Стр. 2** — время отрисовки кадров
- **Стр. 3** — статистика входного кэша
- **Стр. 4** — активные сочетания клавиш
- **Стр. 5** — сведения о выбранных дорожках

### Настраиваемые кнопки {#custom-buttons}

Здесь появляется список всех [настраиваемых кнопок](/docs/guides/player-settings/custom-buttons).

### Звуковые каналы {#audio-channels}

Смотрите [Настройки проигрывателя](/docs/guides/player-settings/audio#audio-channels).

## Меню «Воспроизведение» {#playback-sheet}

![Меню «Воспроизведение»](/docs/guides/video-player/playback.light.webp#light =648x292)

![Меню «Воспроизведение»](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Скорость 1.00x {#speed-1-00x}

Текущая скорость. Ползунок позволяет менять скорость точнее.

### Список скоростей {#speed-list}

Добавляйте и удаляйте скорости. Нажмите <TitleIcon name="reset"/>, чтобы сбросить список.

### Включить коррекцию тональности звука {#enable-audio-pitch-correction}

Не даёт звуку становиться слишком высоким при ускорении и слишком низким при замедлении. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Задать нормальную скорость {#make-default-speed}

Делает текущую скорость скоростью по умолчанию. Нажмите <TitleIcon name="reset"/>, чтобы вернуть её к 1.00x.

## Меню «Поделиться» {#share-sheet}

![Меню «Поделиться»](/docs/guides/video-player/share.light.webp#light =648x162)

![Меню «Поделиться»](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Установить как обложку {#set-as-cover}

Делает текущий кадр обложкой тайтла.

### <TitleIcon name="share"/> Поделиться {#share}

Отправляет текущий кадр как изображение.

### <TitleIcon name="share_save"/> Сохранить {#save}

Сохраняет текущий кадр как изображение. Изображения сохраняются на телефоне в папку `Pictures/Nekoyomi/<anime name>/`.
