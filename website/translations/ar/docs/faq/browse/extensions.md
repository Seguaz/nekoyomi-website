---
title: الإضافات
titleTemplate: تصفَّح - الأسئلة الشائعة
description: الأسئلة الشائعة حول الإضافات.
---

# الإضافات {#extensions}
الأسئلة الشائعة حول الإضافات.

## ما الإضافات والمصادر الموصى بها؟ {#what-are-some-recommended-extensions-and-sources}
يعتمد Nekoyomi على المحتوى الذي تجلبه بنفسك، ولا يقدّم أي محتوى.

::: info إخلاء مسؤولية
**Nekoyomi** غير مسؤول عن بطء المصادر أو توقفها أو الفصول/الحلقات المفقودة أو تدنّي جودة الصور/الفيديو فيها، لأنه لا يستضيف أي محتوى.
:::

## تفعيل التثبيت من جهات خارجية {#enabling-third-party-installations}
::::tabs
== Android 8.0 والأحدث
عندما يُطلب منك ذلك أثناء تثبيت أول إضافة، اسمح بتثبيت التطبيقات غير المعروفة من ذلك المصدر. في إصدارات Android الأحدث، فعّل الخيار لكل تطبيق على حدة في **تثبيت التطبيقات غير المعروفة**.

::: details دليل مصوَّر - مسجَّل على Android 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip هل لا تزال لديك أسئلة؟
إذا احتجت إلى مزيد من المساعدة بهذا الشأن، فاقرأ [هذا المقال](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie").
:::
== Android 7.1 والأقدم
عندما يُطلب منك ذلك أثناء تثبيت أول إضافة، اسمح بتثبيت التطبيقات غير المعروفة من ذلك المصدر. في إصدارات Android الأقدم، فعّل الخيار بشكل عام في **مصادر غير معروفة**.

::: details دليل مصوَّر - مسجَّل على Android 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## ما المستودعات التي يمكنني إضافتها؟ {#which-repositories-can-i-add}
يعمل **Nekoyomi** مع مستودعات إضافات Aniyomi و Mihon، بما فيها تلك التي تستخدم صيغة إضافات المانغا الأحدث (tachiyomix 1.6)، مثل Keiyoushi.
يمكنك إضافة مستودع عبر رابطه الأساسي أو عبر أي من ملفات الفهرس الخاصة به (`index.min.json` أو `index.json` أو `index.pb`).
تعرض كل إضافة مثبّتة المستودع الذي جاءت منه.

بالنسبة إلى مستودعات الروايات، راجع [دليل الروايات الخفيفة](/docs/guides/novels#add-novel-sources).

## هل يمكنني تثبيت عدة إضافات دفعة واحدة؟ {#can-i-install-several-extensions-at-once}
نعم. تُوضع الإضافات في قائمة انتظار وتُثبَّت واحدة تلو الأخرى، حتى لا تتراكم نوافذ التثبيت الخاصة بالنظام.
تظهر الإضافات التي تنتظر دورها بعلامة **في قائمة الانتظار**.

## لماذا لا يمكنني تحديث إضافة؟ {#why-can-t-i-update-an-extension}
إذا كان الإصدار الجديد موقَّعًا بشهادة مختلفة (غالبًا لأنه يأتي من مستودع آخر)، فلن يسمح Android له بأن يحل محل الإصدار المثبّت.
يعرض **Nekoyomi** رسالة عند حدوث ذلك: ألغِ تثبيت الإضافة أولًا، ثم ثبّتها مرة أخرى.

## كيف ألغي تثبيت إضافة؟ {#how-do-i-uninstall-an-extension}
ألغِ تثبيت الإضافات كما تفعل مع التطبيقات العادية: من إعدادات الجهاز أو من داخل **Nekoyomi**.

::: tip إلغاء تثبيت إضافة
في **Nekoyomi**، ألغِ تثبيت الإضافة عبر <nav to="extensions">، ثم اضغط على **إلغاء التثبيت** في الإضافة التي اخترتها.
:::
