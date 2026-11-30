---
title: Дополнительные настройки проигрывателя
titleTemplate: Настройки проигрывателя
description: Дополнительные настройки видеопроигрывателя.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Дополнительные настройки видеопроигрывателя {#advanced-video-player-settings}

Этот раздел посвящён настройке просмотра в приложении.

::: warning
На этой странице описаны некоторые продвинутые функции.
:::

## Параметры {#options}

### Включить скрипты MPV <Badge text="Выключено" type="info" /> {#enable-mpv-scripts}

Позволяет использовать скрипты Lua, размещённые в подпапке `mpv-config/scripts` в выбранном вами месте хранения. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### Редактировать файл конфигурации MPV <Badge text="Нет" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi использует проигрыватель [mpv-android](https://github.com/mpv-android/mpv-android), который можно подробно настроить с помощью отдельного файла конфигурации. Эта функция позволяет удобно редактировать файл конфигурации прямо в приложении. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### Редактировать входной файл MPV <Badge text="Нет" type="info" /> {#edit-mpv-input-file}
Nekoyomi также поддерживает некоторые сочетания клавиш mpv, которые можно настроить здесь. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
