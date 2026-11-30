---
title: استكشاف الأخطاء وإصلاحها
titleTemplate: الأدلة
description: هل تواجه مشكلات في المصادر أو التطبيق؟ إليك طريقة استكشافها وإصلاحها.
---

# استكشاف الأخطاء وإصلاحها {#troubleshooting}

هل تواجه مشكلات في المصادر أو التطبيق؟ إليك طريقة استكشافها وإصلاحها.

احرص أيضًا على مراجعة [الأسئلة الشائعة](/docs/faq/general) لمعرفة طرق حل المشكلات الشائعة.

## WebView {#webview}

### الوصول إلى المواقع عبر WebView {#accessing-websites-via-webview}
بعد دخولك إلى مصدر أو سلسلة، انتقل إلى <nav to="webview">، أو اضغط ببساطة على أيقونة <nav to="webview-single"> مباشرةً داخل السلسلة.

::: tabs
== من قسم التصفح
1. افتح **تصفَّح** من شريط التنقل السفلي.
2. اضغط على المصدر المطلوب.
3. اضغط على أيقونة **WebView** في شريط الأدوات العلوي.
4. أكمل اختبار **CAPTCHA** إذا ظهر لك.
5. أغلق بالضغط على `X` في الزاوية العلوية اليسرى.
== من سلسلة
1. افتح سلسلة.
2. اضغط على زر أيقونة **WebView**.
3. أكمل اختبار **CAPTCHA** إذا ظهر لك.
4. أغلق بالضغط على `X` في الزاوية العلوية اليسرى.
:::

### محو ملفات تعريف الارتباط وبيانات WebView {#clearing-cookies-and-webview-data}
يعيد هذا **WebView** إلى حالة نظيفة، بما في ذلك أي حالات تسجيل دخول.

1. انتقل إلى <nav to="advanced">.
1. اضغط على **محو ملفات تعريف الارتباط**.
1. اضغط على **احذف بيانات WebView**.

### تحديث WebView {#webview-update}
لتحديث **WebView**، عليك معرفة تطبيق **WebView** المستخدم على جهازك.

يعتمد التطبيق الافتراضي المعتاد على إصدار Android كما يلي:

::: tabs
== Android 10 وأحدث
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 وأقدم
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** وأحدث
يمكن لمستخدمي إصدارات Android الأحدث التحقق من WebView أو تغييره من [خيارات المطوّرين](https://developer.android.com/studio/debug/dev-options).
:::

::: warning تنبيه بشأن WebView غير القياسي
قد يتسبب استخدام **WebView** غير قياسي (مثل **Firefox**) في تعطّل **Nekoyomi** أو توقفه عن العمل.

من الأفضل استخدام [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) القياسي أو [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

**Cloudflare** آلية لمكافحة برامج الروبوت تستخدمها بعض المصادر.
وتعتمد بعض المصادر عمدًا حماية **Cloudflare** أعلى لصدّ تطبيقات مثل **Nekoyomi**.

### التعامل مع تكرار تحقق Cloudflare {#dealing-with-cloudflare-looping}
قد تستخدم بعض المصادر حماية **Cloudflare** أكثر تقدمًا، مما يؤدي إلى إعادة تحميل **WebView** باستمرار عند محاولة تجاوزها بالحل المذكور أعلاه.
إذا حدث ذلك، فجرّب [الوصول إلى الموقع عبر WebView](#accessing-websites-via-webview).

### تغيير وكيل المستخدم {#changing-your-user-agent}
تشارك سلسلة وكيل المستخدم معلومات عن الجهة الطالبة مع المواقع، وقد يؤثر ذلك في اكتشاف **Cloudflare** لبرامج الروبوت.
ورغم أن بعض المصادر تستخدم سلاسل وكيل مستخدم خاصة بها، فإن معظمها يعتمد على السلسلة الافتراضية للتطبيق.

::: info تغيير وكيل المستخدم
1. انتقل إلى <nav to="advanced">.
1. استبدل **وتر وكيل المستخدم الافتراضي** بسلسلة وكيل مستخدم مختلفة.
   >    [إليك موقعًا مرجعيًا](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * يمكنك استخدام أي سلسلة وكيل مستخدم متاحة في الموقع المرجعي أو بالبحث على الإنترنت.
   * قد تحتاج إلى تجربة وكلاء مستخدم مختلفين من أجهزة و/أو متصفحات و/أو أنظمة تشغيل مختلفة.
1. بعد تغيير سلسلة وكيل المستخدم، تذكّر إعادة تشغيل التطبيق والتحقق من WebView لمعرفة ما إذا كان يجتاز التحقق.
:::

::: tip ألم تنجح هذه الطرق؟
انتظر حتى يخفّض المصدر مستوى حمايته، أو انتقل إلى مصادر أخرى.
:::

## عام {#general}

### الحصول على سجلات الأعطال والأخطاء {#obtaining-crash-error-logs}
للتحقيق في الأعطال، انتقل إلى <nav to="advanced"> واضغط على **شارك سجلَّات الأعطال**.

![شارك سجلَّات الأعطال](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### الحصول على المزيد من السجلات {#obtaining-more-logs}
لتشخيص السلوك غير الطبيعي للتطبيق، سجّل سجلات الجهاز باستخدام [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### مشكلات تثبيت التطبيق أو الإضافات {#app-or-extension-installation-issues}
هل تواجه مشكلات أثناء محاولة تثبيت ملفات `.apk` الخاصة بالتطبيق أو الإضافات؟
اتبع الخطوات التالية:

1. ثبّت [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) من متجر Google Play.
1. جرّب تثبيت ملف `.apk` من خلال Split APK Installer.

::: warning
Split APK Installer غير مدعوم على Android 13 وأحدث
:::

يساعد **Split APK Installer** على عرض رسائل خطأ أوضح، وقد ينجح حتى في تثبيت ملف `.apk` دون مشكلات.
من الأخطاء الشائعة:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
ظهور هذا الخطأ أثناء تثبيت ملف `.apk` فوق نسخة موجودة من مصدر آخر (مثل نسخة غير رسمية) يشير إلى عدم تطابق التوقيعات.
يلزم عندها نسخ البيانات احتياطيًا، ثم إلغاء التثبيت، ثم التثبيت من جديد.
:::

::: details `DISPLAY_NAME column is null`
ظهور هذا الخطأ يشير إلى ملف `.apk` تالف.
جرّب تنزيل ملف `.apk` من جديد.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
ظهور هذا الخطأ يعني أن ملف `.apk` غير متوافق مع معمارية المعالج (CPU) في جهازك.
احصل على الإصدار المناسب أو على ملف `.apk` العام (أي الخيار ذو حجم الملف الأكبر على GitHub).
:::
