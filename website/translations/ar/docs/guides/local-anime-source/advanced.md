---
title: التحرير المتقدم
titleTemplate: مصدر الأنمي المحلي - الأدلة
description: تحرير متقدم لبيانات الأنمي المحلي الوصفية لتنظيم أفضل لمكتبتك.
---

# التحرير المتقدم {#advanced-editing}
تحرير متقدم لبيانات الأنمي المحلي الوصفية لتنظيم أفضل لمكتبتك.

## تحرير تفاصيل الأنمي المحلي {#editing-local-anime-details}

يمكنك إضافة تفاصيل إلى الأنمي المحلي.
كما هو الحال مع الأنمي من المصادر الأخرى، يمكنك إضافة معلومات عن السلسلة مثل `author` (المؤلف) و `artist` (الرسام) و `description` (الوصف) ووسوم `genre` (النوع).

لاستيراد التفاصيل مع الأنمي المحلي، عليك إنشاء ملف JSON باسم `details.json`.
يجب وضعه داخل مجلد **الأنمي**.
سيحتوي هذا الملف على التفاصيل الموسّعة للسلسلة بصيغة `JSON`.
يمكنك الاطلاع على المثال أدناه لمعرفة طريقة إنشاء الملف.
بعد وضع الملف، من المفترض أن يحمّل التطبيق البيانات عند فتح الأنمي لأول مرة، أو يمكنك السحب لأسفل لتحديث التفاصيل.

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
إذا كنت لا تريد إنشاء ملف `details.json` يدويًا، يمكنك استخدام [هذا الموقع](https://aniyomi-local.netlify.app)
:::

## تحرير تفاصيل الحلقات {#editing-episode-details}

وبالمثل، يمكن تخصيص تفاصيل كل حلقة باستخدام ملف JSON.

لتخصيص التفاصيل، أنشئ ملف JSON باسم `episodes.json`.
يجب وضعه داخل مجلد **الأنمي**.
ستكون بنية ملف JSON هذا قائمة من كائنات JSON.
يجب أن يحتوي كل كائن JSON على المفتاح `episode_number`، ويمكن أن يحتوي اختياريًا على المفتاح `name` أو `date_upload` أو `scanlator`.

إليك مثالًا على ذلك:

```json
[
  {
    "episode_number": 1,
    "name": "Ep 1 - Good vs. Evil",
    "date_upload": "2023-01-26T00:00:00"
  },
  {
    "episode_number": 1.5,
    "name": "Ep 1.5 - Inori",
    "scanlator": "Ending"
  }
]
```
::: warning للعلم
بما أن Nekoyomi يستخدم المفتاح `episode_number` لمطابقة الحلقات، فلا يهم ترتيب كائنات JSON في القائمة.
:::

## استخدام صورة غلاف مخصصة {#using-a-custom-cover-image}

يمكنك أيضًا استخدام صورة مخصصة كغلاف لكل سلسلة محلية.

للقيام بذلك، كل ما عليك هو وضع ملف الصورة، الذي يجب أن يكون اسمه `cover.jpg`، في جذر مجلد الأنمي.
بعد ذلك سيستخدم التطبيق صورتك المخصصة في قائمة مصدر الأنمي المحلي.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
