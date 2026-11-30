---
title: Розширені налаштування плеєра
titleTemplate: Налаштування плеєра
description: Розширені налаштування відеоплеєра.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Розширені налаштування відеоплеєра {#advanced-video-player-settings}

Цей розділ стосується налаштування перегляду в застосунку.

::: warning
На цій сторінці описано деякі розширені функції.
:::

## Параметри {#options}

### Увімкнути скрипти MPV <Badge text="Вимкнено" type="info" /> {#enable-mpv-scripts}

Дозволяє використовувати скрипти Lua, розміщені в підкаталозі `mpv-config/scripts` у вашому місці зберігання. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### Редагувати файл конфігурації MPV <Badge text="Немає" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi використовує плеєр [mpv-android](https://github.com/mpv-android/mpv-android), параметри якого можна докладно налаштовувати через окремий файл конфігурації. Завдяки цій функції ви можете зручно редагувати файл конфігурації просто в застосунку. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### Редагувати вхідний файл MPV <Badge text="Немає" type="info" /> {#edit-mpv-input-file}
Nekoyomi також може використовувати деякі сполучення клавіш mpv, які налаштовуються тут. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
