---
title: 视频播放器
titleTemplate: 指南
description: 关于视频播放器的信息。
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# 视频播放器 {#video-player}

本部分介绍播放器中每个按钮的作用以及其他功能。各个按钮按照从左到右、再从上到下的顺序进行介绍。

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## 顶部区域 {#top-section}

### <TitleIcon name="back_arrow"/> 返回箭头 {#back-arrow}

退出播放器。

### 标题和剧集文本 {#title-and-episode-text}

上方的文本是动画名称，下方的文本是剧集名称。点击即可在播放器中以弹窗形式打开剧集列表。

### <TitleIcon name="autoplay"/> 自动连播 {#autoplay}

启用后，视频播放完毕时会自动开始播放下一集。

### <TitleIcon name="subtitle_tracks"/> 字幕 {#subtitles}

点击可打开[字幕](/docs/guides/video-player/sheets#subtitle-tracks)底部面板。长按可打开[字幕设置](/docs/guides/video-player/panels#subtitle-settings)面板。

### <TitleIcon name="audio_tracks"/> 音频 {#audio}

点击可打开[音频](/docs/guides/video-player/sheets#audio-tracks)底部面板。长按可打开[音频延迟](/docs/guides/video-player/panels#audio-delay)面板。

### <TitleIcon name="video_tracks"/> 视频列表 {#video-list}

打开一个用于选择视频画质的底部面板。本地图源没有此按钮。

### <TitleIcon name="overflow"/> 更多播放器设置 {#more-player-settings}

点击可打开[更多](/docs/guides/video-player/sheets#more-sheet)底部面板。

### 自动连播已关闭 {#auto-play-is-off}

此处会显示其他提示信息，例如[自动连播](/docs/guides/video-player/#autoplay)状态、当前的[显示模式](/docs/guides/video-player/#cycle-view-mode)，以及 [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text) 显示的文本。

## 中间区域 {#middle-section}

### <TitleIcon name="previous"/> 上一集 {#skip-previous}

跳转到剧集列表中的上一集。

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> 播放 / 暂停 {#play-pause}

在播放和暂停视频之间切换。

### <TitleIcon name="next"/> 下一集 {#skip-next}

跳转到剧集列表中的下一集。

## 底部区域 {#bottom-section}

### <TitleIcon name="lock"/> 锁定播放器 {#lock-player}

点击可锁定播放器。处于锁定状态时，无法与播放器进行任何交互，只会再次显示锁定图标，点击该图标即可解锁播放器。

### <TitleIcon name="rotate"/> 旋转播放器 {#rotate-player}

点击可在横屏和竖屏模式之间旋转播放器。

### 1,00x 播放速度 {#_1-00x-playback-speed}

点击可按 0,25x 的幅度提高播放速度。长按可打开[播放](/docs/guides/video-player/sheets#playback-sheet)底部面板。

### <TitleIcon name="chapters"/> 章节 {#chapter}

显示当前章节的开始时间及其名称。点击可打开包含所有可用章节的底部面板，点击某个章节即可跳转到该章节。

::: warning 须知
仅当视频包含章节时才会显示。
:::

### +85 s {#_85-s}

如果设置了主[自定义按钮](/docs/guides/player-settings/custom-buttons)，则会在此处显示。

### <TitleIcon name="pip"/> 小窗模式 {#picture-in-picture}

点击可启用小窗模式。

::: warning 须知
仅当你的设备支持小窗模式，并且在 <nav to="internal-player"> 中开启了**开启小窗模式**时，才会显示此按钮
:::

### <TitleIcon name="aspect_ratio"/> 切换显示模式 {#cycle-view-mode}

在不同的显示模式之间循环切换。可选值包括：
- **适应** - 尽可能完整地显示视频，同时保留宽高比和视频的所有部分。视频周围可能会出现黑边。
- **裁剪** - 裁剪视频，使其占满整个屏幕。会去除黑边并保留宽高比，但视频的部分画面可能会被裁掉。
- **拉伸** - 拉伸视频，使其占满整个屏幕。会去除黑边并保留视频的所有部分，但宽高比可能会改变。

## 其他 {#other}

### 长按 {#long-press}

如果在 <nav to="gestures"> 中启用了**长按倍速**，长按播放器（按钮以外的任意位置）即可以 2 倍速播放。
手指不要松开，向左或向右拖动即可更改速度，范围从 0.25 倍到 4 倍。松开手指即可恢复正常速度。

### 双指按压 {#two-finger-press}

用两根手指按压播放器，即可打开[分享](/docs/guides/video-player/sheets#share-sheet)底部面板，你可以在其中保存或分享当前画面的截图。

### 左右滑动 {#horizontal-swiping}

如果在 <nav to="gestures"> 中启用了**开启左右滑动定位手势**，左右滑动即可调整视频进度。

### 上下滑动 {#vertical-swiping}

如果在 <nav to="gestures"> 中启用了**开启音量和亮度手势**，在播放器右侧上下滑动可调节音量，在左侧上下滑动可调节亮度。
