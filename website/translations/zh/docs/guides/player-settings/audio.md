---
title: 音频设置
titleTemplate: 播放器设置
description: 视频播放器的音频设置。
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# 音频 {#audio}

本部分介绍与音频相关的设置。

## 选项 {#options}

### 语言偏好 {#preferred-languages}

输入以逗号分隔的首选音频语言列表。每种语言请使用两个或三个字母的代码。示例：`ja,jpn`。

### 启用音频音高校正 <Badge text="开启" type="info" /> {#enable-audio-pitch-correction}

防止音频在加速播放时音调变高、在减速播放时音调变低。<MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### 音频声道 <Badge text="自动保护" type="info" /> {#audio-channels}

控制输出哪些音频声道。可选值如下：

- **自动保护** - 使用系统首选的声道布局。如果没有，则强制使用立体声。
- **自动选择** - 向音频设备发送其可接受的任何声道布局，优先使用音频的原始声道布局。
- **单声道** - 强制播放器以单声道输出音频。
- **立体声** - 强制播放器以双声道输出。
- **反转立体声** - 立体声，但左右声道互换。

### 音量提升上限 <Badge text="30" type="info" /> {#volume-boost-cap}

限制音量最多可以超过 100% 多少。
