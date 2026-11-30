---
title: 手势设置
titleTemplate: 播放器设置
description: 视频播放器的手势设置。
---

# 手势 {#gestures}

本部分介绍与手势相关的设置。

## 滑块 {#sliders}

### 开启音量和亮度手势 <Badge text="开启" type="info" /> {#enable-volume-and-brightness-gestures}

在播放器上向上或向下滑动时，启用音量和亮度滑块。

### 交换音量和亮度滑块 <Badge text="关闭" type="info" /> {#swap-volume-and-brightness-slider}

交换两个滑块的位置。默认（关闭）情况下，在右侧滑动调节音量，在左侧滑动调节亮度。

## 定位 {#seeking}

### 开启左右滑动定位手势 <Badge text="开启" type="info" /> {#enable-horizontal-seek-gesture}

此选项用于开关水平定位手势，开启后可以在播放器上左右滑动来调整视频进度。

### 搜索时显示搜索栏 <Badge text="关闭" type="info" /> {#show-seekbar-when-seeking}

顾名思义。

### 默认跳过开头的时长 <Badge text="85s" type="info" /> {#default-skip-intro-length}

默认的片头时长。点击即可在 1 到 255 秒之间更改数值。将此值设为 0 会默认对所有动画禁用 +85s 按钮。

### 双击时快进的时长 <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

双击播放器的左侧或右侧区域，视频会分别按所选时长后退或前进。

### 开启进度条精准调节 <Badge text="关闭" type="info" /> {#enable-precise-seeking}

启用后，定位时将不再对齐关键帧，因此定位速度会变慢，但更加精准。这可能会对性能产生负面影响。

### 开启 AniSkip <Badge text="关闭" type="info" /> {#enable-aniskip}

AniSkip 是一项用于自动跳过剧集片头和片尾的功能。

::: warning 须知
要使用 AniSkip，该作品必须通过 AniList 或 MyAnimeList 进行进度记录。
:::

### 开启自动跳过 <Badge text="关闭" type="info" /> {#enable-auto-skip}

启用后，所有片头和片尾都会被自动跳过。

### 开启奈飞风格 <Badge text="关闭" type="info" /> {#enable-netflix-style}

启用后，当播放到片头或片尾时，会弹出一条提示，显示距离跳过还剩多少时间，在此期间用户可以选择不跳过。

### 按钮延时 <Badge text="5s" type="info" /> {#button-timeout}

启用**奈飞风格**时，跳过片头或片尾前等待的时间。

## 长按 {#press-and-hold}

### 长按倍速 <Badge text="开启" type="info" /> {#hold-speed}

长按视频即可以 2 倍速播放，然后向左或向右拖动手指可以更改速度（从 0.25 倍到 4 倍）。松开手指即可恢复正常速度。

## 双击 {#double-tap}

更改双击播放器各个区域时执行的操作。如果设置为**自定义**，双击左侧将发送键码 `0x10001`，中间将发送键码 `0x10002`，右侧将发送键码 `0x10003`。

## 媒体控制 {#media-controls}

更改使用媒体控制时执行的操作。如果设置为**自定义**，上一个将发送键码 `0x10004`，播放/暂停将发送键码 `0x10005`，下一个将发送键码 `0x10006`。
