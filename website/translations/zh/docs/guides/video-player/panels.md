---
title: 播放器侧边面板
titleTemplate: 视频播放器 - 指南
description: 视频播放器的面板。
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# 播放器侧边面板 {#player-panels}

本部分介绍各个面板的作用。

## 字幕设置 {#subtitle-settings}

### 字幕字体设置 {#subtitle-typography-settings}

用于更改字幕样式的设置。

![字幕字体设置面板](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![字幕字体设置面板](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> 切换粗体 {#toggle-bold}

开启或关闭粗体。<MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> 切换斜体 {#toggle-italic}

开启或关闭斜体。<MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### 字幕对齐方式 {#subtitle-justification}

多行字幕的对齐方式。<MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - 左对齐
* <TitleIcon name="justify_center"/> - 居中对齐
* <TitleIcon name="justify_right"/> - 右对齐
* 未选择任何选项 - 自动对齐

#### <TitleIcon name="typography_clear"/> 重置 {#reset}

重置所有字幕字体设置。

#### <TitleIcon name="font_family"/> 字体 {#font-family}

选择字体。可选项包括“Sans Serif”（默认）以及放在[存储位置](/docs/faq/storage#storage-location)下 `mpv-config/fonts` 子目录中的所有字体。<MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> 字体大小 {#font-size}

选择字体大小。<MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> 边框样式 {#border-style}

字幕的边框样式。<MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> 边框大小 {#border-size}

字幕的边框大小。<MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> 阴影偏移 {#shadow-offset}

字幕阴影的偏移距离。<MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### 字幕颜色设置 {#subtitle-colors-settings}

用于更改字幕颜色的设置。

![字幕颜色设置面板](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![字幕颜色设置面板](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

要更改颜色，请先从三个属性中选择一个要更改颜色的属性，然后使用滑块调整颜色。这些属性如下：

* <TitleIcon name="font_color"/>- 文本颜色。<MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- 背景/轮廓颜色。<MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- 文本阴影颜色。<MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> 重置 {#reset-1}

重置文本颜色。

### 字幕杂项设置 {#subtitle-miscellaneous-settings}

![字幕杂项设置面板](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![字幕杂项设置面板](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### 覆盖 ASS/SSA 字幕 {#override-ass-ssa-subtitles}

用于切换是否对 ass/ssa 字幕应用样式的开关。<MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> 字幕缩放 {#subtitle-scale}

调整字幕的缩放比例。<MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> 字幕位置 {#subtitle-position}

字幕的垂直位置。<MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## 字幕延迟 {#subtitle-delay}

![字幕延迟面板](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![字幕延迟面板](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

设置字幕延迟。点击下拉菜单，可以为主字幕、副字幕或两者设置延迟。请注意，字幕速度只能为主字幕设置。除了手动微调延迟外，你还可以使用**听到的声音**和**看到的文本**按钮。如果文本出现得比应有的时间早，请在字幕出现时点击**看到的文本**按钮，然后在听到该字幕对应的语音时点击**听到的声音**。

### 设为默认值 {#set-as-default}

将当前的延迟和速度设为默认值。点击 <TitleIcon name="delay_reset"/>可同时重置延迟和速度。

## 音频延迟 {#audio-delay}

![音频延迟面板](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![音频延迟面板](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

设置音频延迟。除了手动微调延迟外，你还可以使用**听到声音**和**发现声音**。如果声音出现得比应有的时间早，请在听到某个声音时点击**听到声音**按钮，然后在该声音本应播放时点击**发现声音**。

<!-- markdownlint-disable MD024 -->
### 设为默认值 {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

将当前的延迟设为默认值。点击 <TitleIcon name="delay_reset"/>可重置延迟。

## 视频滤镜 {#video-filters}

![滤镜面板](/docs/guides/video-player/filters.light.webp#light =648x585)

![滤镜面板](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### 亮度 {#brightness}

视频亮度。<MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### 饱和 {#saturation}

视频饱和度。<MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### 反差 {#contrast}

视频对比度。<MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### 伽马 {#gamma}

视频伽马值。<MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### 色调 {#hue}

视频色调。<MpvLink link="https://mpv.io/manual/master/#options-hue"/>
