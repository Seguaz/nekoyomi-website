---
title: 内置播放器设置
titleTemplate: 播放器设置
description: 视频播放器的内置播放器设置。
---

# 内置播放器 {#internal-player}

本部分介绍控制、显示、小窗模式的设置，以及其他不属于任何分类的设置。

## 选项 {#options}

### 在观看进度为多少时将剧集标记为已看 <Badge type="info" text="85%" /> {#at-what-point-to-mark-the-episode-as-seen}

此设置用于配置剧集观看到百分之多少后自动标记为已看。

#### 70% - 100%（以 5% 递增） {#_70-100-5-increments}
- 此选项会在你看完剧集的前 70% - 100% 后将其标记为已看。

### 记住已看剧集的上次观看位置 <Badge text="开启" type="info" /> {#preserve-watch-position-on-seen-episodes}
此选项会在剧集被标记为已看后，仍然保留其观看位置。

### 播放器方向 <Badge type="info" text="感应横屏" /> {#orientation}

此选项用于选择播放器的默认方向。
- **跟随系统** - 播放器会根据设备的方向旋转。
- **视频** - 播放器会根据视频的宽高比旋转。
- **竖屏** - 播放器始终保持竖屏模式。
- **反向竖屏** - 播放器始终保持反向竖屏模式。
- **横屏** - 播放器始终保持横屏模式。
- **翻转横屏** - 播放器始终保持翻转横屏模式。
- **感应横屏** - 播放器会根据设备的方向在横屏和翻转横屏模式之间旋转。

## 控制 {#controls}

### 允许在面板中使用手势 <Badge text="关闭" type="info" /> {#allow-gesture-in-panels}

允许在显示面板时使用手势。

### 显示加载圆圈 <Badge text="开启" type="info" /> {#show-loading-circle}

在加载视频和轨道时显示加载圆圈。

### 显示当前章节指示器 <Badge text="开启" type="info" /> {#show-current-chapter-indicator}

显示[当前章节指示器](/docs/guides/video-player/#chapter)。

### 保持并切换到最近使用的亮度 <Badge text="关闭" type="info" /> {#remember-and-switch-to-the-last-used-brightness}

此选项用于开关记住上次使用的亮度级别的功能。

### 保持并切换到最近使用的音量 <Badge text="关闭" type="info" /> {#remember-and-switch-to-the-last-used-volume}

此选项用于开关记住上次使用的音量级别的功能。

## 显示 {#display}

### 在屏幕边栏中显示内容 <Badge text="开启" type="info" /> {#show-content-in-display-cutout}
此选项用于开关播放器左侧的边距，避免带刘海的手机遮挡播放器界面。

::: tabs
=== 开启屏幕刘海区域显示
![开启屏幕刘海区域显示](/docs/guides/player-settings/display-cutout-on.webp =512x788)
=== 关闭屏幕刘海区域显示
![关闭屏幕刘海区域显示](/docs/guides/player-settings/display-cutout-off.webp =512x788)
:::

### 在启动播放器时隐藏播放器控制界面 <Badge text="关闭" type="info" /> {#hide-player-controls-when-opening-the-player}

此选项用于设置打开播放器时是否显示播放器控制界面。

### 以百分比形式显示音量 <Badge text="开启" type="info" /> {#display-volume-as-percentage}

选择以百分比形式还是以系统音量的形式显示音量。

### 显示带控件的系统状态栏 <Badge text="关闭" type="info" /> {#show-system-status-bar-with-controls}

在显示播放器控制界面的同时显示系统状态栏。

### 减少播放器动画 <Badge text="关闭" type="info" /> {#reduce-player-animation}

让播放器的主要控制界面以淡入淡出的方式显示和隐藏，而不是水平滑入。

### 隐藏播放器控制时间 <Badge type="info" text="4000 ms" /> {#hide-player-controls-time}

在没有任何操作的情况下，控制界面自动隐藏前等待的时间。

### 面板不透明度 <Badge type="info" text="60%" /> {#panel-opacity}

播放器[面板](/docs/guides/video-player/panels)的不透明度。

## 小窗模式 {#picture-in-picture-pip}

### 开启小窗模式 <Badge text="关闭" type="info" /> {#enable-the-use-of-pip-mode}

此选项用于开关小窗模式，开启后你可以在使用其他应用的同时，在悬浮窗口中观看视频。

### 小窗模式下切换剧集时显示剧集信息 <Badge text="开启" type="info" /> {#show-episode-toasts-when-switching-episodes-in-pip-mode}

此选项用于开关在小窗模式下开始播放新剧集时弹出的剧集提示。

### 在退出播放器时自动使用小窗播放 <Badge text="关闭" type="info" /> {#automatically-switch-to-pip-mode-on-exiting-the-player}

此选项用于开关退出播放器时自动进入小窗模式的功能。

### 将快进 10 秒选项替换为上一集 <Badge text="关闭" type="info" /> {#replaces-the-skip-10-seconds-option-with-previous-episode}

顾名思义。

## 主机提供商 {#hosters}

### 自动切换备用图源 <Badge text="关闭" type="info" /> {#automatic-source-fallback}

当某个图源中的某一集没有可用的视频、返回错误（例如因为请求频率限制或 Cloudflare），或者其视频无法播放时，**Nekoyomi** 会在你已安装的其他图源中查找同一集，并切换到第一个可以播放的图源。
在查找期间，播放器会显示 *“该图源没有视频，正在尝试其他图源…”*。

::: warning 实验性
此功能仍在测试和完善中。欢迎在 [Discord](https://discord.gg/ZAUadQD5EM) 上提供反馈。
:::

### 图源优先级 {#source-priority}

尝试图源的顺序。此设置与[迁移](/docs/guides/source-migration#source-priority)共用。

## 外置播放器 {#external-player}

### 总是使用外部播放器 <Badge text="关闭" type="info" /> {#always-use-external-player}
如果你想将 MX Player、VLC 或 MPV 等外部播放器作为默认播放器，可以开启此选项。

### 外部播放器首选项 <Badge text="无" type="info" /> {#external-player-preference}
显示手机上当前已安装、且 Nekoyomi 支持作为外部播放器使用的播放器列表，你可以从中选择首选的播放器。

#### 无 {#none}
- 如果选择了“无”选项，那么当你点击某一集进行播放时，Nekoyomi 会列出你手机上所有受支持的外部播放器供你选择。

::: tip
“无”下方会显示你手机上所有可用的外部播放器，选择其中一个即可将其设为 Nekoyomi 的默认播放器。
:::

<!-- markdownlint-disable MD004 -->
::: details 目前支持的外部播放器
* [Just Player](https://play.google.com/store/apps/details?id=com.brouken.player)
* [mpv-android](https://play.google.com/store/apps/details?id=is.xyz.mpv)
* [MPV-Remote](https://github.com/husudosu/mpv-remote-app)
* [mpvKt](https://play.google.com/store/apps/details?id=live.mehiz.mpvkt) / [mpvKt Preview](https://github.com/abdallahmehiz/mpvKt)
* [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad) / [MX Player Pro](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.pro)
* [Next Player](https://play.google.com/store/apps/details?id=dev.anilbeesetti.nextplayer)
* [VLC](https://play.google.com/store/apps/details?id=org.videolan.vlc)
* [Web Video Cast](https://play.google.com/store/apps/details?id=com.instantbits.cast.webvideo)
* [XPlayer](https://play.google.com/store/apps/details?id=video.player.videoplayer)
  :::
<!-- markdownlint-enable MD004 -->
