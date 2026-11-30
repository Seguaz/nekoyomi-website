---
title: 播放器高级设置
titleTemplate: 播放器设置
description: 视频播放器的高级设置。
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# 视频播放器高级设置 {#advanced-video-player-settings}

本部分介绍如何自定义应用中的观看体验。

::: warning
本页介绍的是一些高级功能。
:::

## 选项 {#options}

### 启用 MPV 脚本 <Badge text="关闭" type="info" /> {#enable-mpv-scripts}

启用 lua 脚本，脚本需放在存储位置下的 `mpv-config/scripts` 子目录中。<MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### 编辑 MPV 配置文件 <Badge text="无" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi 使用 [mpv-android](https://github.com/mpv-android/mpv-android) 播放器，可以通过专门的配置文件对其设置进行全面的自定义。借助此功能，你可以直接在应用内方便地编辑配置文件。<MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### 编辑 MPV 输入文件 <Badge text="无" type="info" /> {#edit-mpv-input-file}
Nekoyomi 还可以使用 mpv 的部分快捷键绑定，你可以在这里进行配置。<MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
