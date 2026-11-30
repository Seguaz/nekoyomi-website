---
title: التحرير المتقدم
titleTemplate: المصدر المحلي - الأدلة
description: تحرير متقدم لبيانات السلاسل المحلية الوصفية لتنظيم أفضل لمكتبتك.
---

# التحرير المتقدم {#advanced-editing}
تحرير متقدم لبيانات السلاسل المحلية الوصفية لتنظيم أفضل لمكتبتك.

## تحرير تفاصيل السلاسل المحلية {#editing-local-series-details}

يمكنك إضافة تفاصيل إلى السلاسل المحلية.
كما هو الحال مع السلاسل من المصادر الأخرى، يمكنك إضافة معلومات عن السلسلة مثل `author` (المؤلف) و `artist` (الرسام) و `description` (الوصف) ووسوم `genre` (النوع).

لاستيراد التفاصيل مع سلاسلك المحلية، عليك إنشاء ملف JSON باسم `details.json`.
يجب وضعه داخل مجلد **السلسلة**.
سيحتوي هذا الملف على التفاصيل الموسّعة للسلسلة بصيغة `JSON`.
يمكنك الاطلاع على المثال أدناه لمعرفة طريقة إنشاء الملف.
بعد وضع الملف، من المفترض أن يحمّل التطبيق البيانات عند فتح السلسلة لأول مرة، أو يمكنك السحب لأسفل لتحديث التفاصيل.

يمكنك نسخ المثال التالي وتعديل التفاصيل حسب الحاجة:

```json
{
  "title": "Example Title",
  "author": "Example Author",
  "artist": "Example Artist",
  "description": "Example Description",
  "genre": ["genre 1", "genre 2", "etc"],
  "status": "0",
  "_status values": ["0 = Unknown", "1 = Ongoing", "2 = Completed", "3 = Licensed", "4 = Publishing finished", "5 = Cancelled", "6 = On hiatus"]
}
```
::: tip
إذا كنت لا تريد إنشاء ملف `details.json` يدويًا، يمكنك استخدام تطبيق Android المسمّى [Koguma](https://github.com/ghostbear/koguma/releases/latest) أو [هذا الموقع](https://aniyomi-local.netlify.app/manga)
:::

## تحرير تفاصيل الفصول {#editing-chapter-details}

وبالمثل، يمكن تخصيص تفاصيل كل فصل باستخدام ملف JSON.

لتخصيص التفاصيل، أنشئ ملف JSON باسم `chapters.json`.
يجب وضعه داخل مجلد **السلسلة**.
ستكون بنية ملف JSON هذا قائمة من كائنات JSON.
يجب أن يحتوي كل كائن JSON على المفتاح `chapter_number`، ويمكن أن يحتوي اختياريًا على المفتاح `name` أو `date_upload` أو `scanlator`.

إليك مثالًا على ذلك:

```json
[
  {
    "chapter_number": 1,
    "name": "Ch 1 - His Name Is...",
    "date_upload": "2022-03-22T00:00:00"
  },
  {
    "chapter_number": 1.5,
    "name": "Ch 1.5 - Genius",
    "scanlator": "TranslatingTeam"
  }
]
```
::: warning للعلم
بما أن Nekoyomi يستخدم المفتاح `chapter_number` لمطابقة الفصول، فلا يهم ترتيب كائنات JSON في القائمة.
:::

## استخدام صورة غلاف مخصصة {#using-a-custom-cover-image}

يمكنك أيضًا استخدام صورة مخصصة كغلاف لكل سلسلة محلية.

للقيام بذلك، كل ما عليك هو وضع ملف الصورة، الذي يجب أن يكون اسمه `cover.jpg`، في جذر مجلد السلسلة.
بعد ذلك سيستخدم التطبيق صورتك المخصصة في قائمة المصدر المحلي.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
