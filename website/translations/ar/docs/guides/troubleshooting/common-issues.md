---
title: المشكلات الشائعة
titleTemplate: استكشاف الأخطاء وإصلاحها - الأدلة
description: هل تواجه مشكلات في أحد المصادر أو في التطبيق؟ إليك طريقة التعامل مع المشكلات الشائعة.
---

# المشكلات الشائعة {#common-issues}

هل تواجه مشكلات في أحد المصادر أو في التطبيق؟
إليك طريقة التعامل مع المشكلات الشائعة.

## مشكلات أساسية {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* غيّر موقع التنزيل مؤقتًا بعيدًا عن بطاقة SD، ثم أعده كما كان وأعد تشغيل التطبيق.
* تتسبب أسماء الملفات الطويلة في هذه المشكلة، إذ لا يدعم مدير ملفات Android أكثر من **255** حرفًا.
  * إذا كنت تعرف الملف أو المجلد المعني، فاختصر اسمه عبر الكمبيوتر أثناء توصيل بطاقة SD.
* وإلا، فاحذف مجلد تنزيلات **Nekoyomi** من بطاقة SD.

### مشكلات التخزين في Android 11 وأحدث {#storage-issues-with-android-11}
راجع [هذا القسم](/docs/faq/storage) من الأسئلة الشائعة لمعرفة كيف يؤثر التخزين المحدود النطاق (Scoped Storage) في **Nekoyomi** على **Android 11 وأحدث**، وكيفية إصلاح ذلك.

### بطء التحميل {#slow-loading}
قد يرجع بطء المصادر إلى بطء الموقع نفسه، أو إلى اتصالك بالإنترنت، أو إلى حدود معدل الطلبات أو حظر عنوان IP الذي يفرضه المصدر.

### القراءة متقطعة {#reading-is-laggy}
* يحدث ذلك بسبب الصور كبيرة الحجم في الفصول.
* حرّر مساحة من ذاكرة الوصول العشوائي (RAM).
* استخدم مصادر ذات صور أصغر حجمًا.

### لم يتم تثبيت التطبيق {#app-not-installed}
راجع قسم "[تعذّر تثبيت التطبيق أو الإضافات](/docs/guides/troubleshooting/#app-or-extension-installation-issues)".

## أخطاء متقدمة {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
يشير هذا الخطأ إلى أن المصدر المحدد محمي بواسطة **Cloudflare**.

راجع [دليل Cloudflare](/docs/guides/troubleshooting/#cloudflare) للاطلاع على الحلول.
إذا استمرت المشكلة، فقد يكون المصدر محميًا بمستوى عالٍ من **Cloudflare**.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
تشير هذه الأخطاء إلى مشكلات في الاتصال. من الأسباب المحتملة:

* ضعف الاتصال بالإنترنت.
* عدم امتلاك التطبيق إذنًا بالوصول إلى الإنترنت.
* حجب مزوّد خدمة الإنترنت للموقع.
* توقّف الموقع عن العمل.

جرّب هذه الحلول:

* فعّل **DNS عبر HTTPS** من <nav to="advanced">.
* غيّر الشبكة (Wi-Fi، أو بيانات الجوال، أو VPN).
* أعد تشغيل جهاز التوجيه (الراوتر).

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
مشكلة في التحقق من شهادة المصدر.

جرّب هذه الحلول:

* تحقّق مما إذا كانت الشهادة منتهية الصلاحية باستخدام أداة لفحص SSL.
* اضبط تاريخ الجهاز ووقته بشكل صحيح.
* من <nav to="advanced">، جرّب **مسح الذاكرة المؤقتة** و**محو ملفات تعريف الارتباط**.
* غيّر الشبكة (Wi-Fi، أو بيانات الجوال، أو VPN).
* أعد تشغيل الجهاز.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

أسباب هذا الخطأ المتعلق بالتخزين:

* امتلاء مساحة التخزين، تحقّق من الجهاز أو بطاقة SD.
* امنح **Nekoyomi** إذن الوصول إلى بطاقة SD من إعدادات Android.
* مشكلات في الوصول إلى مجلد التنزيل، تحقّق من المسارات.
* تلف وحدة التخزين التي تتم الكتابة عليها أو تعذّر الوصول إليها، تحقّق من ذلك باستخدام مدير ملفات.

## أخطاء HTTP {#http-errors}
هل تواجه أخطاء HTTP؟ إليك ما تعنيه وكيفية التعامل معها.

### `HTTP Error: 403` - ممنوع {#http-error-403-forbidden}
الأسباب المحتملة لهذا الخطأ:
* المصدر المحدد محمي بواسطة Cloudflare. راجع [دليل Cloudflare](/docs/guides/troubleshooting/#cloudflare) للاطلاع على الحلول.
* قد يكون المصدر متوقفًا عن العمل، أو أزال السلسلة، أو حظر عنوان IP الخاص بك.
  > افتح WebView للتأكد.

### `HTTP Error: 404` - غير موجود {#http-error-404-not-found}
يشير هذا الخطأ غالبًا إلى أن المصدر متوقف عن العمل أو أن السلسلة قد أُزيلت.
* استخدم **WebView** للتحقق.
  > فكّر في الانتقال إلى مصدر آخر لهذه السلسلة.

### `HTTP Error: 429` - طلبات كثيرة جدًا {#http-error-429-too-many-requests}
يشير هذا الخطأ إلى أن المصدر حظر عنوان IP الخاص بك مؤقتًا بسبب سرعة التنزيل أو القراءة.

### `HTTP Error: 5xx` {#http-error-5xx}
تشير أخطاء مثل `500` و`502` وغيرها إلى مشكلات في خادم المصدر.

[تحقّق من المصدر عبر WebView](/docs/guides/troubleshooting/#accessing-websites-via-webview) للتأكد مما إذا كان متوقفًا عن العمل.

### `HTTP Error: 1006` {#http-error-1006}
يعني هذا الخطأ أن المصدر حظر عنوان IP الخاص بك مؤقتًا.

### `HTTP Error: 1020` {#http-error-1020}
يشير هذا الخطأ إلى انتهاك قاعدة جدار حماية وضعها مالك الموقع.
قد يرفع المالك مستوى حماية Cloudflare أو يحظر عناوين IP من خارج بلده.

::: warning
للأخطاء غير المذكورة هنا، أو إذا لم تساعدك هذه التعليمات، راجع [التشخيص](/docs/guides/troubleshooting/diagnosis).
:::
