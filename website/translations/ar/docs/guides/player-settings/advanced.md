---
title: إعدادات المشغّل المتقدمة
titleTemplate: إعدادات المشغّل
description: الإعدادات المتقدمة لمشغّل الفيديو.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# الإعدادات المتقدمة لمشغّل الفيديو {#advanced-video-player-settings}

يتعلق هذا القسم بتخصيص تجربة المشاهدة في التطبيق.

::: warning
تتناول هذه الصفحة بعض الميزات المتقدمة.
:::

## الخيارات {#options}

### تفعيل سكربتات MPV <Badge text="إيقاف" type="info" /> {#enable-mpv-scripts}

يتيح استخدام سكربتات lua الموضوعة في المجلد الفرعي `mpv-config/scripts` داخل موقع التخزين الخاص بك. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### تحرير ملف تكوين MPV <Badge text="لا شيء" type="info" /> {#edit-mpv-configuration-file}

يستخدم Nekoyomi مشغّل [mpv-android](https://github.com/mpv-android/mpv-android)، الذي يتيح ضبط إعداداته على نطاق واسع عبر ملف تكوين مخصص. وبفضل هذه الميزة، يمكنك تحرير ملف التكوين بسهولة مباشرةً من داخل التطبيق. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### تعديل ملف إدخال MPV <Badge text="لا شيء" type="info" /> {#edit-mpv-input-file}
يمكن لـ Nekoyomi أيضًا استخدام بعض اختصارات المفاتيح في mpv، ويمكن ضبطها من هنا. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
