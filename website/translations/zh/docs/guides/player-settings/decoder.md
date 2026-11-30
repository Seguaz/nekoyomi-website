---
title: 解码器设置
titleTemplate: 播放器设置
description: 视频播放器的解码器设置。
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# 解码器 {#decoder}

本部分介绍与解码/渲染相关的设置。

## 选项 {#options}

### 尝试硬解 <Badge text="开启" type="info" /> {#try-hardware-decoding}

启用后，会在可用时使用任意硬件解码器。

### 开启 GPU-Next <Badge text="关闭" type="info" /> {#enable-gpu-next}

启用后将使用 gpu-next。如果视频画面变成紫色，请关闭此选项。<MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### 去除色带 <Badge text="无" type="info" /> {#debanding}

根据手机型号的不同，mpv 有时可能无法播放某些编码格式的视频（主要是 h.264 10bit），而是显示黑屏。如果你遇到了这个问题，请使用以下选项之一。
- **无** - 不去除色带，视频将按原样播放。
- **CPU** - 使用 CPU 去除色带。副作用是会将视频转换为 8bit 色彩。这是最慢的选项，但适用于大多数设备。
- **GPU** - 使用硬件加速去除色带。速度更快，但可能并非与所有设备兼容。

### 使用 YUV420P 像素格式 <Badge text="开启" type="info" /> {#use-yuv420p-pixel-format}

请参阅该选项的说明。

### 减少画面撕裂（实验性） <Badge text="关闭" type="info" /> {#reduce-screen-tearing}

将播放与屏幕刷新率同步，并进行插帧以减少画面撕裂。
它不一定能在所有设备上消除撕裂，并且可能会更耗电。
