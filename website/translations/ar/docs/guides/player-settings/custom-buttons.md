---
title: الأزرار المخصصة
titleTemplate: إعدادات المشغّل
description: تعديل الأزرار المخصصة وإنشاؤها.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# الأزرار المخصصة {#custom-buttons}

يتناول هذا القسم الأزرار المخصصة وطريقة عملها.

::: warning
تتناول هذه الصفحة بعض الميزات المتقدمة.
:::

## ما هي الأزرار المخصصة؟ {#what-are-custom-buttons}

توفّر الأزرار المخصصة طريقة لتنفيذ كود lua بالضغط على زر في المشغّل. كما يوفّر Nekoyomi واجهة للتفاعل مع بعض أجزاء المشغّل. افتراضيًا، يأتي Nekoyomi مع زر للتقديم 85 ثانية إلى الأمام، الغرض منه تخطي المقدمات. يمكن تغيير المدة بالضغط المطوّل على الزر.

## إضافة زر مخصص {#adding-a-custom-button}

لإضافة زر مخصص، اضغط على زر **أضف** في الزاوية السفلية اليمنى. يجب أن يكون للزر عنوان فريد، إلى جانب كود lua يُنفَّذ عند الضغط عليه. بالإضافة إلى ذلك، يمكن أن يتضمن الزر المخصص كودًا يُنفَّذ عند الضغط المطوّل، وكودًا يُنفَّذ مرة واحدة عند تشغيل المشغّل.

## تعديل زر مخصص {#editing-a-custom-button}

يحدد السهمان لأعلى ولأسفل ترتيب الأزرار المخصصة. اضغط على الزر <TitleIcon name="custom_button_star"/>لتعيين زر كزر أساسي، وعلى <TitleIcon name="custom_button_edit"/>لتعديل زر مخصص، وعلى <TitleIcon name="custom_button_delete"/>لحذف زر مخصص.

::: warning للعلم
يمكن تعيين زر واحد فقط كزر أساسي، وهو الذي سيظهر في المشغّل. أما بقية الأزرار فستظهر في اللوحة السفلية [المزيد](/docs/guides/video-player/sheets#more-sheet).
:::

## أمثلة {#examples}

::: details +85 s
يُضاف هذا الزر افتراضيًا. الضغط على الزر المخصص يقدّم الفيديو بمقدار مدة تخطي المقدمة، والضغط المطوّل يغيّر مدة المقدمة لهذا الأنمي.

**كود لوا (lua)**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**كود لوا (lua) (بالضغط المطول)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**عند التشغيل**:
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

::: details تبديل إزالة التشرّط
يفعّل هذا الزر إزالة التشرّط (debanding) أو يعطّلها عند الضغط عليه، ويفتح منتقيًا لاختيار عتبة إزالة التشرّط عند الضغط المطوّل.

**كود لوا (lua)**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**كود لوا (lua) (بالضغط المطول)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## متقدم {#advanced}

داخليًا، تُرسَل الأزرار عبر `mp.register_script_message()` بالاسمين `call_button_<id>` و`call_button_<id>_long`، حيث `<id>` هو معرّف الزر (يظهر في الزاوية العلوية اليمنى عند تعديل الزر). هذا يعني أنه يمكن استدعاؤها عبر اختصار مفاتيح مثلًا. إذا عُيّن `Double tap (center)` إلى `custom` ضمن <nav to="gestures">، فإن `0x10002 script-message call_button_1_long` سيستدعي الضغط المطوّل للزر المخصص ذي المعرّف 1.

بالإضافة إلى ذلك، يمكن استخدام `$id` في الزر المخصص كعنصر نائب لمعرّفه الخاص، وتُعطي `$isPrimary` قيمة منطقية تبيّن ما إذا كان الزر الحالي هو الزر الأساسي. يفيد ذلك إذا أردت تنفيذ كود ما عند التشغيل فقط إذا كان الزر هو الأساسي، راجع +85s كمثال.

## واجهة Lua {#lua-interface}

يوفّر Nekoyomi واجهة lua يمكن استخدامها في الأزرار المخصصة وفي سكربتات lua على حدٍّ سواء.

::: info
للتوافق مع السكربتات والأزرار المخصصة الموجودة، تحتفظ الواجهة باسمها الأصلي `aniyomi` (مثل `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

عرض [نص](/docs/guides/video-player/#auto-play-is-off) على المشغّل.

* `text` (string) - النص المراد عرضه.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

إخفاء واجهة المستخدم.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

إظهار واجهة المستخدم.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

تبديل ظهور واجهة المستخدم.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

إظهار اللوحة الجانبية [إعدادات الترجمة](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

إظهار اللوحة الجانبية [تأخير الترجمة](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

إظهار اللوحة الجانبية [تأخير الصوت](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

إظهار اللوحة الجانبية [فلاتر الفيديو](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

إظهار لوحة مفاتيح على الشاشة.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

إخفاء لوحة المفاتيح الظاهرة على الشاشة.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

تبديل ظهور لوحة المفاتيح على الشاشة.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

تعيين عنوان الزر المخصص.

* `text` (string) - النص المراد تعيينه للزر.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

إعادة تعيين عنوان الزر المخصص.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

إخفاء الزر الأساسي من المشغّل.

### `aniyomi.show_button()` {#aniyomi-show-button}

إظهار الزر الأساسي.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

تبديل ظهور الزر الأساسي.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

الانتقال إلى الحلقة السابقة.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

الانتقال إلى الحلقة التالية.

### `aniyomi.pause()` {#aniyomi-pause}

إيقاف المشغّل مؤقتًا.

### `aniyomi.unpause()` {#aniyomi-unpause}

استئناف المشغّل.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

تبديل الإيقاف المؤقت.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

التقديم أو الترجيع نسبيًا بمقدار قيمة. أدخل رقمًا سالبًا للرجوع إلى الخلف.

* `value` (integer) - عدد الثواني المراد التنقل بها.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

الانتقال إلى موضع معيّن.

* `value` (integer) - الموضع المراد الانتقال إليه (بالثواني).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

مثل [seek_by](#aniyomi-seek-by-value)، لكن مع عرض نص في تأثير التموّج الخاص بالتنقل.

* `value` (integer) - عدد الثواني المراد التنقل بها.
* `text` (string) - النص المراد عرضه.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

مثل [seek_to](#aniyomi-seek-to-value)، لكن مع عرض نص في تأثير التموّج الخاص بالتنقل.

* `value` (integer) - الموضع المراد الانتقال إليه (بالثواني).
* `text` (string) - النص المراد عرضه.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

فتح منتقٍ دوّار لتعيين قيمة عدد صحيح لخاصية ما.

* `title` (string) - عنوان مربع الحوار.
* `name_format` (string) - تنسيق كل عنصر. عيّنه إلى `%d` لعرض الرقم فقط.
* `start` (integer) - قيمة البداية لنطاق الأعداد الصحيحة.
* `stop` (integer) - قيمة النهاية لنطاق الأعداد الصحيحة.
* `step` (integer) - قيمة الخطوة لنطاق الأعداد الصحيحة.
* `property` (string) - خاصية mpv التي تُسند إليها القيمة.
