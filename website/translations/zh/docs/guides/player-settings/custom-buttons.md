---
title: 自定义按钮
titleTemplate: 播放器设置
description: 编辑和创建自定义按钮。
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# 自定义按钮 {#custom-buttons}

本部分介绍自定义按钮及其工作方式。

::: warning
本页介绍的是一些高级功能。
:::

## 什么是自定义按钮？ {#what-are-custom-buttons}

自定义按钮让你可以通过点击播放器中的按钮来执行 lua 代码。Nekoyomi 还提供了一个接口，可用于与播放器的部分功能进行交互。默认情况下，Nekoyomi 自带一个向前跳转 85 秒的按钮，用于跳过片头。长按该按钮即可更改时长。

## 添加自定义按钮 {#adding-a-custom-button}

要添加自定义按钮，请点击右下角的**添加**按钮。每个按钮都必须有一个唯一的标题，以及点击时要执行的 lua 代码。此外，自定义按钮还可以包含长按时执行的代码，以及在播放器启动时执行一次的代码。

## 编辑自定义按钮 {#editing-a-custom-button}

向上或向下箭头用于调整自定义按钮的顺序。点击 <TitleIcon name="custom_button_star"/>按钮可将该按钮设为主按钮，点击 <TitleIcon name="custom_button_edit"/>可编辑自定义按钮，点击 <TitleIcon name="custom_button_delete"/>可删除自定义按钮。

::: warning 须知
只能将一个按钮设为主按钮，主按钮会显示在播放器中。其余按钮会显示在[更多](/docs/guides/video-player/sheets#more-sheet)底部面板中。
:::

## 示例 {#examples}

::: details +85 s
这是默认添加的按钮。点击该自定义按钮会按跳过片头的时长向前跳转，长按则可以更改该动画的片头时长。

**Lua 代码**：
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Lua 代码（长按）**：
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**启动时**：
```lua
function update_button(_, length)
  if length ~= nil then
    if length == 0 then
      aniyomi.hide_button()
      return
    else
      aniyomi.show_button()
    end
    aniyomi.set_button_title("+" .. length .. " s")
  end
end

if $isPrimary then
  mp.observe_property("user-data/current-anime/intro-length", "number", update_button)
end
```
  :::

::: details 切换去除色带
点击此按钮会切换去除色带功能，长按则会打开一个选择器，用于选择去除色带的阈值。

**Lua 代码**：
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Lua 代码（长按）**：
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## 高级 {#advanced}

在内部，按钮通过 `mp.register_script_message()` 进行分发，名称为 `call_button_<id>` 和 `call_button_<id>_long`，其中 `<id>` 是按钮的 id（编辑按钮时显示在右上角）。这意味着它们可以通过快捷键绑定等方式调用。例如，如果在 <nav to="gestures"> 中将 `Double tap (center)` 设置为 `custom`，那么 `0x10002 script-message call_button_1_long` 将触发 id 为 1 的自定义按钮的长按操作。

此外，在自定义按钮中可以使用 `$id` 作为其自身 id 的占位符，而 `$isPrimary` 会得到一个布尔值，表示当前按钮是否为主按钮。如果你只想在该按钮为主按钮时才在启动时执行某些代码，这会很有用，示例请参见 +85s。

## Lua 接口 {#lua-interface}

Nekoyomi 提供了一个 lua 接口，既可以在自定义按钮中使用，也可以在 lua 脚本中使用。

::: info
为了与现有的脚本和自定义按钮兼容，该接口保留了原来的 `aniyomi` 名称（例如 `aniyomi.show_text`）。
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

在播放器上显示一段[文本](/docs/guides/video-player/#auto-play-is-off)。

* `text` (string) - 要显示的文本。

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

隐藏界面。

### `aniyomi.show_ui()` {#aniyomi-show-ui}

显示界面。

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

切换界面的显示状态。

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

显示[字幕设置](/docs/guides/video-player/panels#subtitle-settings)面板。

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

显示[字幕延迟](/docs/guides/video-player/panels#subtitle-delay)面板。

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

显示[音频延迟](/docs/guides/video-player/panels#audio-delay)面板。

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

显示[视频滤镜](/docs/guides/video-player/panels#video-filters)面板。

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

在屏幕上显示键盘。

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

隐藏屏幕键盘。

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

切换屏幕键盘的显示状态。

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

设置自定义按钮的标题。

* `text` (string) - 要设置为按钮标题的文本。

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

重置自定义按钮的标题。

### `aniyomi.hide_button()` {#aniyomi-hide-button}

在播放器中隐藏主按钮。

### `aniyomi.show_button()` {#aniyomi-show-button}

显示主按钮。

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

切换主按钮的显示状态。

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

切换到上一集。

### `aniyomi.next_episode()` {#aniyomi-next-episode}

切换到下一集。

### `aniyomi.pause()` {#aniyomi-pause}

暂停播放。

### `aniyomi.unpause()` {#aniyomi-unpause}

继续播放。

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

切换暂停/播放。

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

按指定值相对跳转。输入负数可向后跳转。

* `value` (integer) - 要跳转的秒数。

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

跳转到指定位置。

* `value` (integer) - 要跳转到的位置（以秒为单位）。

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

与 [seek_by](#aniyomi-seek-by-value) 相同，但会在跳转波纹中显示一段文本。

* `value` (integer) - 要跳转的秒数。
* `text` (string) - 要显示的文本。

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

与 [seek_to](#aniyomi-seek-to-value) 相同，但会在跳转波纹中显示一段文本。

* `value` (integer) - 要跳转到的位置（以秒为单位）。
* `text` (string) - 要显示的文本。

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

打开一个滚轮选择器，为某个属性设置整数值。

* `title` (string) - 对话框的标题。
* `name_format` (string) - 每个条目的格式。设置为 `%d` 即只显示数字。
* `start` (integer) - 整数范围的起始值。
* `stop` (integer) - 整数范围的结束值。
* `step` (integer) - 整数范围的步长。
* `property` (string) - 要赋值的 mpv 属性。
