---
title: مشغّل الفيديو
titleTemplate: الأدلة
description: معلومات عن مشغّل الفيديو.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# مشغّل الفيديو {#video-player}

يهدف هذا القسم إلى شرح وظيفة كل زر في المشغّل، إلى جانب ميزات أخرى. يُشرح كل زر من اليسار إلى اليمين ثم من الأعلى إلى الأسفل.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## القسم العلوي {#top-section}

### <TitleIcon name="back_arrow"/> سهم الرجوع {#back-arrow}

الخروج من المشغّل.

### نص العنوان والحلقة {#title-and-episode-text}

النص العلوي هو اسم الأنمي، والنص السفلي هو اسم الحلقة. اضغط لفتح قائمة الحلقات كنافذة منبثقة داخل المشغّل.

### <TitleIcon name="autoplay"/> التشغيل التلقائي {#autoplay}

عند تفعيله، تبدأ الحلقة التالية تلقائيًا عند انتهاء الفيديو.

### <TitleIcon name="subtitle_tracks"/> الترجمات {#subtitles}

اضغط لفتح اللوحة السفلية [الترجمات](/docs/guides/video-player/sheets#subtitle-tracks). اضغط مطولًا لفتح اللوحة الجانبية [إعدادات الترجمة](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="audio_tracks"/> الصوت {#audio}

اضغط لفتح اللوحة السفلية [الصوت](/docs/guides/video-player/sheets#audio-tracks). اضغط مطولًا لفتح اللوحة الجانبية [تأخير الصوت](/docs/guides/video-player/panels#audio-delay).

### <TitleIcon name="video_tracks"/> قائمة الفيديو {#video-list}

يفتح لوحة سفلية لاختيار جودة الفيديو. هذا الزر غير موجود في المصدر المحلي.

### <TitleIcon name="overflow"/> المزيد من إعدادات المشغّل {#more-player-settings}

اضغط لفتح اللوحة السفلية [المزيد](/docs/guides/video-player/sheets#more-sheet).

### التشغيل التلقائي متوقف {#auto-play-is-off}

هنا تظهر رسائل إضافية مثل حالة [التشغيل التلقائي](/docs/guides/video-player/#autoplay)، و[وضع العرض](/docs/guides/video-player/#cycle-view-mode) الحالي، و[`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text).

## القسم الأوسط {#middle-section}

### <TitleIcon name="previous"/> تخطٍّ إلى السابق {#skip-previous}

الانتقال إلى الحلقة السابقة في قائمة الحلقات.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> تشغيل / إيقاف مؤقت {#play-pause}

التبديل بين تشغيل الفيديو وإيقافه مؤقتًا.

### <TitleIcon name="next"/> تخطٍّ إلى التالي {#skip-next}

الانتقال إلى الحلقة التالية في قائمة الحلقات.

## القسم السفلي {#bottom-section}

### <TitleIcon name="lock"/> قفل المشغّل {#lock-player}

اضغط لقفل المشغّل. في حالة القفل، لا يمكن التفاعل مع المشغّل، بل تظهر أيقونة القفل فقط مرة أخرى، والضغط عليها يلغي قفل المشغّل.

### <TitleIcon name="rotate"/> تدوير المشغّل {#rotate-player}

اضغط لتدوير المشغّل بين الوضعين الأفقي والرأسي.

### سرعة التشغيل 1,00x {#_1-00x-playback-speed}

اضغط لزيادة سرعة التشغيل بمقدار 0,25x في كل مرة. اضغط مطولًا لإظهار اللوحة السفلية [التشغيل](/docs/guides/video-player/sheets#playback-sheet).

### <TitleIcon name="chapters"/> الفصل {#chapter}

يعرض التوقيت الذي يبدأ عنده الفصل الحالي، إلى جانب اسمه. اضغط لفتح لوحة سفلية بالفصول المتاحة، واضغط على فصل للانتقال إليه.

::: warning للعلم
لن يظهر هذا إلا إذا كان الفيديو يحتوي على فصول.
:::

### +85 s {#_85-s}

يعرض [الزر المخصص](/docs/guides/player-settings/custom-buttons) الأساسي إن كان معيّنًا.

### <TitleIcon name="pip"/> صورة داخل صورة {#picture-in-picture}

اضغط لتفعيل وضع صورة داخل صورة.

::: warning للعلم
لن يظهر هذا الزر إلا إذا كان جهازك يدعم PiP وكان خيار **تفعيل وضعية صورة داخل صورة (PiP)** مفعّلًا في <nav to="internal-player">
:::

### <TitleIcon name="aspect_ratio"/> التبديل بين أوضاع العرض {#cycle-view-mode}

التبديل بين أوضاع العرض المختلفة. تشمل القيم الممكنة:
- **ملائمة للشاشة** - يحاول عرض الفيديو بأفضل شكل، مع الحفاظ على نسبة الأبعاد وعلى كل أجزاء الفيديو. قد يؤدي ذلك إلى ظهور أشرطة سوداء حول الفيديو.
- **اقتصاص على الشاشة** - يقتص الفيديو ليملأ الشاشة بالكامل. يزيل أي أشرطة سوداء ويحافظ على نسبة الأبعاد، لكن قد يؤدي إلى اقتطاع بعض أجزاء الفيديو.
- **تمديد العرض لتسع الشاشة** - يمدّد الفيديو ليملأ الشاشة بالكامل. يزيل أي أشرطة سوداء ويحافظ على كل أجزاء الفيديو، لكن قد يؤدي إلى نسبة أبعاد مختلفة.

## أخرى {#other}

### الضغط المطوّل {#long-press}

إذا كان خيار **السرعة عند الضغط المطوّل** مفعّلًا في <nav to="gestures">، فاضغط مطولًا على المشغّل (في أي مكان عدا الأزرار) للتشغيل بسرعة 2x.
ودون أن ترفع إصبعك، اسحب يسارًا أو يمينًا لتغيير السرعة، من 0.25x حتى 4x. ارفع إصبعك للعودة إلى السرعة العادية.

### الضغط بإصبعين {#two-finger-press}

اضغط على المشغّل بإصبعين لإظهار اللوحة السفلية [المشاركة](/docs/guides/video-player/sheets#share-sheet)، حيث يمكنك حفظ لقطة شاشة للإطار الحالي أو مشاركتها.

### التمرير الأفقي {#horizontal-swiping}

إذا كان خيار **تبديل إيماءة البحث الأفقية** مفعّلًا في <nav to="gestures">، فإن التمرير يسارًا أو يمينًا يقدّم الفيديو أو يرجعه.

### التمرير العمودي {#vertical-swiping}

إذا كان خيار **تفعيل إيماءات الصوت والسطوع** مفعّلًا في <nav to="gestures">، فإن التمرير لأعلى أو لأسفل على الجزء الأيمن من المشغّل يضبط مستوى الصوت، والتمرير لأعلى أو لأسفل على الجزء الأيسر يضبط السطوع.
