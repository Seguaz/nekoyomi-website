---
title: কাষ্টম বাটন
titleTemplate: প্লেয়াৰ সংহতি
description: কাষ্টম বাটন সম্পাদনা আৰু সৃষ্টি কৰক।
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# কাষ্টম বাটন {#custom-buttons}

এই অংশটো কাষ্টম বাটন আৰু সেইবোৰে কেনেকৈ কাম কৰে তাৰ বিষয়ে।

::: warning
এই পৃষ্ঠাত কিছুমান উন্নত সুবিধাৰ বিষয়ে আলোচনা কৰা হৈছে।
:::

## কাষ্টম বাটন কি? {#what-are-custom-buttons}

কাষ্টম বাটনে প্লেয়াৰত এটা বাটন টিপি lua ক’ড চলোৱাৰ উপায় দিয়ে। Nekoyomi-এ প্লেয়াৰৰ কিছুমান অংশৰ সৈতে কাম কৰিবলৈ এটা ইণ্টাৰফেচো প্ৰদান কৰে। ডিফল্ট হিচাপে, Nekoyomi-ত ৮৫ ছেকেণ্ড আগলৈ যাবলৈ এটা বাটন থাকে, যিটো ইন্ট্ৰ’ এৰি দিয়াৰ বাবে। বাটনটো দীঘলীয়াকৈ টিপি সময়সীমাটো সলনি কৰিব পাৰি।

## কাষ্টম বাটন যোগ কৰা {#adding-a-custom-button}

কাষ্টম বাটন যোগ কৰিবলৈ, তলৰ সোঁফালে থকা **যোগ কৰক** বাটনটো টিপক। প্ৰতিটো বাটনৰ এটা অদ্বিতীয় শিৰোনাম থাকিব লাগিব, লগতে টিপিলে চলিবলগীয়া কিছু lua ক’ড থাকিব লাগিব। ইয়াৰ উপৰিও, কাষ্টম বাটনটোত দীঘলীয়াকৈ টিপিলে চলিবলগীয়া ক’ড, আৰু প্লেয়াৰ আৰম্ভ হোৱাৰ সময়ত এবাৰ চলিবলগীয়া ক’ডো থাকিব পাৰে।

## কাষ্টম বাটন সম্পাদনা কৰা {#editing-a-custom-button}

ওপৰ বা তলৰ কাঁড়চিহ্নই কাষ্টম বাটনসমূহৰ ক্ৰম নিৰ্ধাৰণ কৰে। এটা বাটনক মুখ্য বাটন হিচাপে ছেট কৰিবলৈ <TitleIcon name="custom_button_star"/>বাটনটো টিপক, কাষ্টম বাটন সম্পাদনা কৰিবলৈ <TitleIcon name="custom_button_edit"/>টিপক, আৰু কাষ্টম বাটন মচিবলৈ <TitleIcon name="custom_button_delete"/>টিপক।

::: warning আপোনাৰ জ্ঞাতাৰ্থে
কেৱল এটা বাটনহে মুখ্য হিচাপে ছেট কৰিব পাৰি, যিটো প্লেয়াৰত দেখা যাব। বাকীবোৰ [অধিক](/docs/guides/video-player/sheets#more-sheet) শ্বীটত দেখা যাব।
:::

## উদাহৰণ {#examples}

::: details +85 s
এইটো ডিফল্ট হিচাপে যোগ কৰা থাকে। কাষ্টম বাটনটো টিপিলে ইন্ট্ৰ’ এৰি দিয়াৰ দৈৰ্ঘ্যৰ সমান আগলৈ যায়, আৰু দীঘলীয়াকৈ টিপিলে এনিমেটোৰ ইন্ট্ৰ’ৰ দৈৰ্ঘ্য সলনি কৰে।

**Lua ক’ড**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Lua ক’ড (দীঘলীয়া টিপাৰ সময়ত)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**আৰম্ভণিত**:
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

::: details ডিবেণ্ডিং অন/অফ কৰক
এই বাটনটো টিপিলে ডিবেণ্ডিং অন বা অফ হয়, আৰু দীঘলীয়াকৈ টিপিলে ডিবেণ্ড থ্ৰেশ্বহ’ল্ড বাছিবলৈ এটা পিকাৰ খোল খায়।

**Lua ক’ড**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Lua ক’ড (দীঘলীয়া টিপাৰ সময়ত)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## উন্নত {#advanced}

ভিতৰুৱাভাৱে, বাটনসমূহ `mp.register_script_message()`-ৰ জৰিয়তে `call_button_<id>` আৰু `call_button_<id>_long` নামেৰে প্ৰেৰণ কৰা হয়, য’ত `<id>` হৈছে বাটনটোৰ id (বাটন সম্পাদনা কৰোঁতে ই ওপৰৰ সোঁফালে দেখা যায়)। ইয়াৰ অৰ্থ হৈছে, উদাহৰণস্বৰূপে, সেইবোৰ এটা কী-বাইণ্ডৰ জৰিয়তে চলাব পাৰি। যদি <nav to="gestures">-ৰ অধীনত `Double tap (center)` `custom`-লৈ ছেট কৰা থাকে, তেন্তে `0x10002 script-message call_button_1_long`-এ id 1 থকা কাষ্টম বাটনটোৰ দীঘলীয়া টিপা চলাব।

ইয়াৰ উপৰিও, কাষ্টম বাটনত তাৰ নিজৰ id-ৰ বাবে প্লেচহ’ল্ডাৰ হিচাপে `$id` ব্যৱহাৰ কৰিব পাৰি, আৰু `$isPrimary`-এ বৰ্তমানৰ বাটনটো মুখ্য হয়নে নহয় তাৰ এটা boolean মান দিয়ে। যদি আপুনি কেৱল মুখ্য বাটন হ’লেহে আৰম্ভণিত কিছু ক’ড চলাব বিচাৰে, তেন্তে ই উপযোগী হ’ব পাৰে; উদাহৰণৰ বাবে +85s চাওক।

## Lua ইণ্টাৰফেচ {#lua-interface}

Nekoyomi-এ এটা lua ইণ্টাৰফেচ প্ৰদান কৰে, যিটো কাষ্টম বাটন আৰু lua স্ক্ৰিপ্ট দুয়োটাতে ব্যৱহাৰ কৰিব পাৰি।

::: info
বৰ্তমানৰ স্ক্ৰিপ্ট আৰু কাষ্টম বাটনৰ সৈতে সামঞ্জস্য ৰাখিবলৈ, ইণ্টাৰফেচটোৱে ইয়াৰ মূল `aniyomi` নামটো ৰাখিছে (যেনে `aniyomi.show_text`)।
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

প্লেয়াৰত কিছু [টেক্সট](/docs/guides/video-player/#auto-play-is-off) দেখুৱায়।

* `text` (string) - দেখুৱাবলগীয়া টেক্সট।

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

UI লুকুৱায়।

### `aniyomi.show_ui()` {#aniyomi-show-ui}

UI দেখুৱায়।

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

UI-ৰ দৃশ্যমানতা অন/অফ কৰে।

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

[উপশিৰোনামাৰ ছেটিংছ](/docs/guides/video-player/panels#subtitle-settings) পেনেলটো দেখুৱায়।

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

[উপশিৰোনামাৰ বিলম্ব](/docs/guides/video-player/panels#subtitle-delay) পেনেলটো দেখুৱায়।

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

[শব্দৰ বিলম্ব](/docs/guides/video-player/panels#audio-delay) পেনেলটো দেখুৱায়।

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

[ভিডিঅ’ ফিল্টাৰ](/docs/guides/video-player/panels#video-filters) পেনেলটো দেখুৱায়।

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

স্ক্ৰীণত এখন কীব’ৰ্ড দেখুৱায়।

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

স্ক্ৰীণৰ কীব’ৰ্ডখন লুকুৱায়।

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

স্ক্ৰীণৰ কীব’ৰ্ডখনৰ দৃশ্যমানতা অন/অফ কৰে।

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

কাষ্টম বাটনটোৰ শিৰোনাম ছেট কৰে।

* `text` (string) - বাটনটোত ছেট কৰিবলগীয়া টেক্সট।

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

কাষ্টম বাটনটোৰ শিৰোনাম ৰিছেট কৰে।

### `aniyomi.hide_button()` {#aniyomi-hide-button}

প্লেয়াৰৰ পৰা মুখ্য বাটনটো লুকুৱায়।

### `aniyomi.show_button()` {#aniyomi-show-button}

মুখ্য বাটনটো দেখুৱায়।

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

মুখ্য বাটনটোৰ দৃশ্যমানতা অন/অফ কৰে।

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

আগৰ পৰ্বলৈ যায়।

### `aniyomi.next_episode()` {#aniyomi-next-episode}

পৰৱৰ্তী পৰ্বলৈ যায়।

### `aniyomi.pause()` {#aniyomi-pause}

প্লেয়াৰ ৰখায়।

### `aniyomi.unpause()` {#aniyomi-unpause}

প্লেয়াৰ পুনৰ চলায়।

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

ৰখোৱা আৰু চলোৱাৰ মাজত সলনি কৰে।

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

বৰ্তমানৰ অৱস্থানৰ পৰা এটা মানৰ সমান আগুৱাই বা পিছুৱাই যায়। পিছলৈ যাবলৈ এটা ঋণাত্মক সংখ্যা দিয়ক।

* `value` (integer) - কিমান ছেকেণ্ড আগুৱাব বা পিছুৱাব।

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

এটা নিৰ্দিষ্ট অৱস্থানলৈ যায়।

* `value` (integer) - যোৱাৰ অৱস্থান (ছেকেণ্ডত)।

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

[seek_by](#aniyomi-seek-by-value)-ৰ দৰে, কিন্তু seek ৰিপলত কিছু টেক্সট দেখুৱায়।

* `value` (integer) - কিমান ছেকেণ্ড আগুৱাব বা পিছুৱাব।
* `text` (string) - দেখুৱাবলগীয়া টেক্সট।

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

[seek_to](#aniyomi-seek-to-value)-ৰ দৰে, কিন্তু seek ৰিপলত কিছু টেক্সট দেখুৱায়।

* `value` (integer) - যোৱাৰ অৱস্থান (ছেকেণ্ডত)।
* `text` (string) - দেখুৱাবলগীয়া টেক্সট।

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

এটা property-ত পূৰ্ণসংখ্যাৰ মান ছেট কৰিবলৈ এটা হুইল পিকাৰ খোলে।

* `title` (string) - ডায়েলগৰ শিৰোনাম।
* `name_format` (string) - প্ৰতিটো এণ্ট্ৰিৰ ফৰ্মেট। কেৱল সংখ্যাটো দেখুৱাবলৈ `%d` ছেট কৰক।
* `start` (integer) - পূৰ্ণসংখ্যাৰ পৰিসৰৰ আৰম্ভণি মান।
* `stop` (integer) - পূৰ্ণসংখ্যাৰ পৰিসৰৰ শেষ মান।
* `step` (integer) - পূৰ্ণসংখ্যাৰ পৰিসৰৰ পদক্ষেপৰ মান।
* `property` (string) - মান নিযুক্ত কৰিবলগীয়া mpv property।
