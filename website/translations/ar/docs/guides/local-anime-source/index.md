---
title: مصدر الأنمي المحلي
titleTemplate: الأدلة
description: للمستخدمين الذين يرغبون في تنزيل الوسائط الخاصة بهم وتنظيمها.
---

# مصدر الأنمي المحلي {#local-anime-source}

إذا كنت تحب تنزيل وسائطك وتنظيمها، فستحتاج إلى معرفة كيفية إدارة الأنمي الخاص بك في Nekoyomi.

::: warning
تتناول هذه الصفحة بعض الميزات المتقدمة.
:::

## الاستيراد من التطبيق {#importing-from-the-app}

أسهل طريقة لإضافة الأنمي هي استيراده من داخل **Nekoyomi** نفسه، دون الحاجة إلى مدير ملفات.

1. افتح <nav to="sources"> واضغط على **مصادر الأنمي المحلية**.
1. اضغط على زر **استيراد** في شريط الأدوات.
1. أدخل عنوانًا للأنمي.
1. اضغط على **إضافة ملفات** أو **إضافة مجلد** واختر ما تريد استيراده. تُستورد مقاطع الفيديو الموجودة داخل مجلدات فرعية لكل حلقة على أنها حلقات.
1. أكّد العملية، وسيظهر الأنمي في مصدر الأنمي المحلي.

ينسخ **Nekoyomi** الملفات إلى مجلد `localanime` الخاص به، لذلك لا تُمس ملفاتك الأصلية.

::: tip حذف الأنمي المحلي
اضغط مطولًا على أنمي في مصدر الأنمي المحلي واختر **حذف من المصدر المحلي** لإزالته مع ملفاته المنسوخة.
إذا استوردت العنوان نفسه مجددًا لاحقًا، فسيبدأ من جديد.
:::

## إنشاء سلاسل محلية {#creating-local-series}

1. في الموقع الذي حدّدته كمكان للتخزين (مثل `/Nekoyomi/`)، من المفترض أن يوجد مجلد `localanime`. ضع داخله السلاسل ذات البنية الصحيحة (مثل `/Nekoyomi/localanime/`).

    > إذا كنت تضيف السلاسل في مجلدات، فيُنصح بإضافة ملف باسم `.nomedia` إلى المجلد المحلي حتى لا تظهر الصور ومقاطع الفيديو في المعرض.

1. من المفترض أن تتمكن الآن من الوصول إلى السلاسل في <nav to="sources"> ضمن **مصادر الأنمي المحلية**.

إذا أضفت المزيد من الحلقات، فسيتعيّن عليك تحديث قائمة الحلقات يدويًا (بسحب القائمة لأسفل).

صيغ الحلقات المدعومة هي ملفات الفيديو `.mp4` و `.mkv` و `.webm` و `.avi` و `.mov` و `.wmv` و `.flv`.

### بنية المجلدات {#folder-structure}

يتطلب Nekoyomi بنية مجلدات محددة لكي تُعالَج السلاسل المحلية بشكل صحيح.
يُقرأ الأنمي المحلي من مجلد `localanime`.
يجب أن يكون لكل سلسلة مجلد `Anime` خاص بها.
بعد ذلك توضع مقاطع الفيديو داخل مجلد الأنمي.
راجع ما يلي لمزيد من المعلومات حول ملفات الأرشيف.
يمكنك الرجوع إلى المثال التالي:

:::info مثال
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
    <span class="folder root">[مكان التخزين الخاص بك]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
      <span class="folder main">[عنوان الأنمي]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="ملف" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="فيديو" class="tree-icon icon-video">
          <span class="file jpg">ep01<span class="file-extension">.mp4</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="فيديو" class="tree-icon icon-video">
          <span class="file jpg">ep02<span class="file-extension">.mkv</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
