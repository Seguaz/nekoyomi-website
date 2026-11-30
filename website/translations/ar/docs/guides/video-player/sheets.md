---
title: لوحات المشغّل السفلية
titleTemplate: مشغّل الفيديو - الأدلة
description: اللوحات السفلية لمشغّل الفيديو.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# لوحات المشغّل السفلية {#player-sheets}

يشرح هذا القسم وظيفة اللوحات السفلية المختلفة.

## مسارات الترجمة {#subtitle-tracks}

![لوحة مسارات الترجمة](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![لوحة مسارات الترجمة](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### إضافة ترجمة خارجية {#add-external-subtitles}

أضف ترجمة من ملف على جهازك.

### البحث في OpenSubtitles {#search-opensubtitles}

ابحث في [OpenSubtitles](https://www.opensubtitles.com/) عن ترجمات للحلقة الحالية وأضف إحداها إلى الفيديو، دون مغادرة المشغّل. لا حاجة إلى حساب.

### <TitleIcon name="subtitle_settings"/> إعدادات الترجمة {#subtitle-settings}

يفتح اللوحة الجانبية [إعدادات الترجمة](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> تأخير الترجمة {#subtitle-delay}

يفتح اللوحة الجانبية [تأخير الترجمة](/docs/guides/video-player/panels#subtitle-delay).

### قائمة الترجمات {#subtitle-list}

اختر الترجمة أو الترجمات التي تريد استخدامها. يشير #1 إلى الترجمة الأساسية، و#2 إلى الترجمة الثانوية.

::: warning للعلم
للترجمة الثانوية بعض القيود، مثل تعطيل التنسيق. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## مسارات الصوت {#audio-tracks}

![لوحة مسارات الصوت](/docs/guides/video-player/audio.light.webp#light =648x194)

![لوحة مسارات الصوت](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### إضافة صوت خارجي {#add-external-audio}

أضف صوتًا من ملف على جهازك.

### <TitleIcon name="delay"/> تأخير الصوت {#audio-delay}

يفتح اللوحة الجانبية [تأخير الصوت](/docs/guides/video-player/panels#audio-delay).

### قائمة الصوت {#audio-list}

اختر مسار الصوت الذي تريد استخدامه، أو "إيقاف المسارات" لتشغيل الفيديو بلا صوت.

## لوحة المزيد {#more-sheet}

![لوحة المزيد](/docs/guides/video-player/more.light.webp#light =648x437)

![لوحة المزيد](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> المؤقت {#sleep-timer}

يفتح مربع حوار لضبط مؤقت النوم. عندما يصل المؤقت إلى الصفر، يتوقف الفيديو مؤقتًا.

### <TitleIcon name="filters"/> فلاتر الفيديو {#video-filters}

يفتح اللوحة الجانبية [فلاتر الفيديو](/docs/guides/video-player/panels#video-filters).

### تعيين وضع فك تشفير الأجهزة الافتراضي {#hardware-decoding-mode}

حدّد واجهة برمجة فك ترميز الفيديو بالعتاد التي يجب استخدامها إن أمكن. راجع [توثيق mpv](https://mpv.io/manual/master/#options-hwdec) لمزيد من المعلومات. القيم الممكنة كالتالي:
- **تلقائيًّا** - اختيار أفضل مفكّك ترميز تلقائيًا.
- **HW+** - أداء أفضل قليلًا من `HW`، لكن على حساب عدم السماح ببعض الفلاتر.
- **HW** - يستخدم العتاد لفك ترميز الفيديو، مما يوفر أداءً أفضل وكفاءة أعلى في استهلاك البطارية.
- **SW** - يستخدم البرمجيات لفك ترميز الفيديو، وأداؤه أقل من `HW`، لكنه يوفر توافقًا أفضل مع الهواتف القديمة.

### صفحة الإحصائيات الافتراضية {#default-statistics-page}

يعرض بعض الإحصائيات عن mpv، ولمزيد من المعلومات راجع [توثيق mpv](https://mpv.io/manual/master/#stats). تعرض الصفحات المختلفة ما يلي:
- **إيقاف** - لا تُعرض أي إحصائيات.
- **الصفحة 1** - عرض الإحصائيات المعتادة
- **الصفحة 2** - عرض توقيتات الإطارات
- **الصفحة 3** - إحصائيات ذاكرة التخزين المؤقت للإدخال
- **الصفحة 4** - اختصارات المفاتيح النشطة
- **الصفحة 5** - معلومات المسارات المحددة

### أزرار مخصصة {#custom-buttons}

هنا تظهر قائمة بجميع [الأزرار المخصصة](/docs/guides/player-settings/custom-buttons).

### قنوات الصوت {#audio-channels}

راجع [إعدادات المشغّل](/docs/guides/player-settings/audio#audio-channels).

## لوحة التشغيل {#playback-sheet}

![لوحة التشغيل](/docs/guides/video-player/playback.light.webp#light =648x292)

![لوحة التشغيل](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### السرعة 1.00x {#speed-1-00x}

السرعة الحالية. غيّر السرعة بدقة أكبر باستخدام شريط التمرير.

### قائمة السرعات {#speed-list}

أضف سرعات أو أزلها. اضغط على <TitleIcon name="reset"/>لإعادة تعيين القائمة.

### تصحيح طبقة الصوت {#enable-audio-pitch-correction}

يمنع الصوت من أن يصبح حادًّا عند السرعات الأعلى وغليظًا عند السرعات الأبطأ. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### تعيين كسرعة افتراضية {#make-default-speed}

جعل السرعة الحالية هي السرعة الافتراضية. اضغط على <TitleIcon name="reset"/>لإعادتها إلى 1.00x.

## لوحة المشاركة {#share-sheet}

![لوحة المشاركة](/docs/guides/video-player/share.light.webp#light =648x162)

![لوحة المشاركة](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> عيِّنها غلافًا {#set-as-cover}

تعيين الإطار الحالي غلافًا للإدخال.

### <TitleIcon name="share"/> مشاركة {#share}

مشاركة الإطار الحالي كصورة.

### <TitleIcon name="share_save"/> حفظ {#save}

حفظ الإطار الحالي كصورة. تُحفظ الصور في `Pictures/Nekoyomi/<anime name>/` على هاتفك.
