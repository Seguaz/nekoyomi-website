---
title: Панели проигрывателя
titleTemplate: Видеопроигрыватель - Руководства
description: Панели видеопроигрывателя.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Панели проигрывателя {#player-panels}

В этом разделе объясняется, для чего нужны различные панели.

## Настройки субтитров {#subtitle-settings}

### Настройки оформления субтитров {#subtitle-typography-settings}

Настройки для изменения стиля субтитров.

![Панель настроек оформления субтитров](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Панель настроек оформления субтитров](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Жирный шрифт {#toggle-bold}

Включает или выключает жирный шрифт. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Курсив {#toggle-italic}

Включает или выключает курсив. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Выравнивание субтитров {#subtitle-justification}

Как выравниваются многострочные субтитры. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> — выравнивание по левому краю
* <TitleIcon name="justify_center"/> — выравнивание по центру
* <TitleIcon name="justify_right"/> — выравнивание по правому краю
* Ничего не выбрано — автоматическое выравнивание

#### <TitleIcon name="typography_clear"/> Сбросить {#reset}

Сбрасывает все настройки оформления субтитров.

#### <TitleIcon name="font_family"/> Семейство шрифтов {#font-family}

Выбор семейства шрифтов. Доступны «Sans Serif» (по умолчанию) и все шрифты, помещённые в подпапку `mpv-config/fonts` в [месте хранения](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Размер шрифта {#font-size}

Выбор размера шрифта. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Стиль краёв {#border-style}

Стиль краёв субтитров. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Размер краёв {#border-size}

Размер краёв субтитров. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Смещение тени {#shadow-offset}

Смещение тени субтитров. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Настройки цвета субтитров {#subtitle-colors-settings}

Настройки для изменения цвета субтитров.

![Панель настроек цвета субтитров](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Панель настроек цвета субтитров](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Чтобы изменить цвет, сначала выберите одно из трёх свойств, цвет которого нужно изменить, а затем настройте цвет ползунками. Свойства:

* <TitleIcon name="font_color"/>— цвет текста. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>— цвет фона или контура. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>— цвет тени текста. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Сбросить {#reset-1}

Сбрасывает цвета текста.

### Прочие настройки субтитров {#subtitle-miscellaneous-settings}

![Панель прочих настроек субтитров](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Панель прочих настроек субтитров](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### Заменить субтитры ASS/SSA {#override-ass-ssa-subtitles}

Переключатель, определяющий, применять ли свой стиль к субтитрам ASS/SSA. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Масштаб субтитров {#subtitle-scale}

Масштабирование субтитров. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Положение субтитров {#subtitle-position}

Положение субтитров по вертикали. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Задержка субтитров {#subtitle-delay}

![Панель задержки субтитров](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Панель задержки субтитров](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Задаёт задержку субтитров. Нажмите на выпадающий список, чтобы задать задержку для основных, дополнительных или обоих субтитров. Учтите, что скорость можно задать только для основных субтитров. Вместо того чтобы подбирать задержку вручную, можно воспользоваться кнопками **Услышанный голос** и **Увиденный текст**. Если текст появляется раньше, чем нужно, нажмите кнопку **Увиденный текст**, когда появятся субтитры, а затем **Услышанный голос**, когда прозвучит реплика, соответствующая этим субтитрам.

### Установить по умолчанию {#set-as-default}

Делает текущие задержку и скорость значениями по умолчанию. Нажмите <TitleIcon name="delay_reset"/>, чтобы сбросить и задержку, и скорость.

## Звуковая задержка {#audio-delay}

![Панель звуковой задержки](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Панель звуковой задержки](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Задаёт задержку звука. Вместо того чтобы подбирать задержку вручную, можно воспользоваться кнопками **Услышанный звук** и **Замеченный звук**. Если звук раздаётся раньше, чем нужно, нажмите кнопку **Услышанный звук**, когда услышите звук, а затем **Замеченный звук** в момент, когда этот звук должен прозвучать.

<!-- markdownlint-disable MD024 -->
### Установить по умолчанию {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Делает текущую задержку значением по умолчанию. Нажмите <TitleIcon name="delay_reset"/>, чтобы сбросить задержку.

## Видеофильтры {#video-filters}

![Панель фильтров](/docs/guides/video-player/filters.light.webp#light =648x585)

![Панель фильтров](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Яркость {#brightness}

Яркость видео. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Насыщенность {#saturation}

Насыщенность видео. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Контрастность {#contrast}

Контрастность видео. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Гамма {#gamma}

Гамма видео. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Оттенок {#hue}

Оттенок видео. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
