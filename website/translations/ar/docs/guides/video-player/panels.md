---
title: لوحات المشغّل الجانبية
titleTemplate: مشغّل الفيديو - الأدلة
description: اللوحات الجانبية لمشغّل الفيديو.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# لوحات المشغّل الجانبية {#player-panels}

يشرح هذا القسم وظيفة اللوحات الجانبية المختلفة.

## إعدادات الترجمة {#subtitle-settings}

### إعدادات طباعة الترجمة {#subtitle-typography-settings}

إعدادات لتغيير تنسيق الترجمات.

![لوحة إعدادات طباعة الترجمة](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![لوحة إعدادات طباعة الترجمة](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> تبديل الخط العريض {#toggle-bold}

تفعيل الخط العريض أو تعطيله. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> تبديل الخط المائل {#toggle-italic}

تفعيل الخط المائل أو تعطيله. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### محاذاة الترجمة {#subtitle-justification}

طريقة محاذاة الترجمات متعددة الأسطر. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - محاذاة إلى اليسار
* <TitleIcon name="justify_center"/> - محاذاة إلى الوسط
* <TitleIcon name="justify_right"/> - محاذاة إلى اليمين
* بدون تحديد - محاذاة تلقائية

#### <TitleIcon name="typography_clear"/> إعادة تعيين {#reset}

إعادة تعيين جميع إعدادات طباعة الترجمة.

#### <TitleIcon name="font_family"/> عائلة الخط {#font-family}

اختر عائلة الخط. تشمل الخيارات "Sans Serif" (الافتراضي) وجميع الخطوط الموضوعة في المجلد الفرعي `mpv-config/fonts` داخل [موقع التخزين](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> حجم الخط {#font-size}

اختر حجم الخط. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> نمط الإطار {#border-style}

نمط إطار الترجمات. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> حجم الإطار {#border-size}

حجم إطار الترجمات. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> إزاحة الظل {#shadow-offset}

مقدار إزاحة ظل الترجمة. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### إعدادات ألوان الترجمة {#subtitle-colors-settings}

إعدادات لتغيير لون الترجمات.

![لوحة إعدادات ألوان الترجمة](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![لوحة إعدادات ألوان الترجمة](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

لتغيير لون، اختر أولًا إحدى الخصائص الثلاث التي يمكن تغيير لونها، ثم استخدم أشرطة التمرير لتغيير اللون. الخصائص كالتالي:

* <TitleIcon name="font_color"/>- لون النص. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- لون الخلفية/الحدود الخارجية. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- لون ظل النص. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> إعادة تعيين {#reset-1}

إعادة تعيين ألوان النص.

### إعدادات الترجمة المتنوعة {#subtitle-miscellaneous-settings}

![لوحة إعدادات الترجمة المتنوعة](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![لوحة إعدادات الترجمة المتنوعة](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### تجاوز ترجمة ASS/SSA {#override-ass-ssa-subtitles}

مفتاح لتحديد ما إذا كان سيتم تطبيق التنسيق على ترجمات ass/ssa. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> مقياس الترجمة {#subtitle-scale}

تغيير حجم الترجمات. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> موضع الترجمة {#subtitle-position}

الموضع العمودي للترجمات. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## تأخير الترجمة {#subtitle-delay}

![لوحة تأخير الترجمة](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![لوحة تأخير الترجمة](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

اضبط تأخير الترجمة. اضغط على القائمة المنسدلة لضبط التأخير للترجمة الأساسية أو الثانوية أو كلتيهما. لاحظ أنه لا يمكن ضبط سرعة الترجمة إلا للترجمة الأساسية. وبدلًا من محاولة ضبط التأخير يدويًا بدقة، يمكنك أيضًا استخدام زرّي **تم سماع الصوت** و**تم عرض النص**. إذا ظهر النص قبل موعده، فاضغط على زر **تم عرض النص** عند ظهور الترجمة، ثم على **تم سماع الصوت** عند سماع الصوت المقابل لتلك الترجمة.

### تعيين كافتراضي {#set-as-default}

تعيين التأخير والسرعة الحاليين كقيمتين افتراضيتين. اضغط على <TitleIcon name="delay_reset"/>لإعادة تعيين التأخير والسرعة معًا.

## تأخير الصوت {#audio-delay}

![لوحة تأخير الصوت](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![لوحة تأخير الصوت](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

اضبط تأخير الصوت. وبدلًا من محاولة ضبط التأخير يدويًا بدقة، يمكنك أيضًا استخدام **صوت مسموع** و**تم رصد الصوت**. إذا ظهر الصوت قبل موعده، فاضغط على زر **صوت مسموع** عند سماع صوت ما، ثم على **تم رصد الصوت** في اللحظة التي يجب أن يُسمع فيها ذلك الصوت.

<!-- markdownlint-disable MD024 -->
### تعيين كافتراضي {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

تعيين التأخير الحالي كقيمة افتراضية. اضغط على <TitleIcon name="delay_reset"/>لإعادة تعيين التأخير.

## فلاتر الفيديو {#video-filters}

![لوحة الفلاتر](/docs/guides/video-player/filters.light.webp#light =648x585)

![لوحة الفلاتر](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### السطوع {#brightness}

سطوع الفيديو. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### التشبع {#saturation}

تشبّع ألوان الفيديو. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### التباين {#contrast}

تباين الفيديو. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### جاما {#gamma}

قيمة جاما للفيديو. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### الصبغة {#hue}

صبغة ألوان الفيديو. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
