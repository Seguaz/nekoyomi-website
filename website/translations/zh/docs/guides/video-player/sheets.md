---
title: 播放器底部面板
titleTemplate: 视频播放器 - 指南
description: 视频播放器的底部面板。
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# 播放器底部面板 {#player-sheets}

本部分介绍各个底部面板的作用。

## 字幕轨道 {#subtitle-tracks}

![字幕轨道底部面板](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![字幕轨道底部面板](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### 添加外部字幕 {#add-external-subtitles}

从设备上的文件添加字幕。

### 搜索 OpenSubtitles {#search-opensubtitles}

无需离开播放器，即可在 [OpenSubtitles](https://www.opensubtitles.com/) 上搜索当前剧集的字幕，并将其中一个添加到视频中。无需注册账号。

### <TitleIcon name="subtitle_settings"/> 字幕设置 {#subtitle-settings}

打开[字幕设置](/docs/guides/video-player/panels#subtitle-settings)面板。

### <TitleIcon name="delay"/> 字幕延迟 {#subtitle-delay}

打开[字幕延迟](/docs/guides/video-player/panels#subtitle-delay)面板。

### 字幕列表 {#subtitle-list}

选择要使用的字幕。#1 表示主字幕，#2 表示副字幕。

::: warning 须知
副字幕有一些限制，例如无法应用样式。<MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## 音频轨道 {#audio-tracks}

![音频轨道底部面板](/docs/guides/video-player/audio.light.webp#light =648x194)

![音频轨道底部面板](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### 添加外部音轨 {#add-external-audio}

从设备上的文件添加音频。

### <TitleIcon name="delay"/> 音频延迟 {#audio-delay}

打开[音频延迟](/docs/guides/video-player/panels#audio-delay)面板。

### 音频列表 {#audio-list}

选择要使用的音频，或选择“关闭”以不播放音频。

## 更多底部面板 {#more-sheet}

![更多底部面板](/docs/guides/video-player/more.light.webp#light =648x437)

![更多底部面板](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> 休眠定时器 {#sleep-timer}

打开一个用于设置休眠定时器的对话框。定时器归零后，视频将会暂停。

### <TitleIcon name="filters"/> 视频滤镜 {#video-filters}

打开[视频滤镜](/docs/guides/video-player/panels#video-filters)面板。

### 解码模式 {#hardware-decoding-mode}

指定在可能的情况下应使用的硬件视频解码 API。更多信息请参阅 [mpv 的文档](https://mpv.io/manual/master/#options-hwdec)。可选值如下：
- **自动** - 自动选择最佳解码器。
- **HW+** - 性能比 `HW` 略好，但代价是无法使用部分滤镜。
- **HW** - 使用硬件解码视频，性能更好且更省电。
- **SW** - 使用软件解码视频，性能不如 `HW`，但对旧款手机的兼容性更好。

### 默认统计信息页面 {#default-statistics-page}

显示 mpv 的一些统计信息，更多信息请参阅 [mpv 的文档](https://mpv.io/manual/master/#stats)。各个页面显示的内容如下：
- **关闭** - 不显示统计信息。
- **页面 1** - 显示常规统计信息
- **页面 2** - 显示帧时间
- **页面 3** - 输入缓存统计信息
- **页面 4** - 当前生效的快捷键绑定
- **页面 5** - 所选轨道的信息

### 自定义按钮 {#custom-buttons}

此处会列出所有[自定义按钮](/docs/guides/player-settings/custom-buttons)。

### 音频声道 {#audio-channels}

请参阅[播放器设置](/docs/guides/player-settings/audio#audio-channels)。

## 播放底部面板 {#playback-sheet}

![播放底部面板](/docs/guides/video-player/playback.light.webp#light =648x292)

![播放底部面板](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### 速度 1.00x {#speed-1-00x}

当前的播放速度。使用滑块可以更精确地调整速度。

### 速度列表 {#speed-list}

添加或移除速度选项。点击 <TitleIcon name="reset"/>可重置列表。

### 启用音频音高校正 {#enable-audio-pitch-correction}

防止音频在加速播放时音调变高、在减速播放时音调变低。<MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### 设为默认速度 {#make-default-speed}

将当前速度设为默认速度。点击 <TitleIcon name="reset"/>可将其重置为 1.00x。

## 分享底部面板 {#share-sheet}

![分享底部面板](/docs/guides/video-player/share.light.webp#light =648x162)

![分享底部面板](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> 设为封面 {#set-as-cover}

将当前画面设为该作品的封面。

### <TitleIcon name="share"/> 分享 {#share}

将当前画面以图片形式分享。

### <TitleIcon name="share_save"/> 保存 {#save}

将当前画面保存为图片。图片会保存在手机的 `Pictures/Nekoyomi/<anime name>/` 中。
