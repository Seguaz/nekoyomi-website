---
title: مصدر الروايات المحلي
titleTemplate: الأدلة
description: اقرأ رواياتك الخفيفة بصيغة EPUB في Nekoyomi باستخدام مصدر الروايات المحلي.
---

# مصدر الروايات المحلي {#local-novel-source}

إذا كانت لديك روايات خفيفة على شكل ملفات `.epub`، فيمكنك قراءتها في **Nekoyomi** باستخدام **مصدر الروايات المحلي**.
تُضاف إلى مكتبة الروايات وتحديثاتها وسجلها، وتُفتح في [قارئ النصوص](/docs/guides/novels#reading).

## الاستيراد من التطبيق {#importing-from-the-app}

أسهل طريقة لإضافة الروايات هي استيرادها من داخل **Nekoyomi** نفسه، دون الحاجة إلى مدير ملفات.

1. افتح علامة التبويب **مصادر الروايات** في <nav to="main_browse"> واضغط على **مصدر الروايات المحلي**.
1. اضغط على زر **استيراد** في شريط الأدوات.
1. أدخل عنوانًا للرواية.
1. اضغط على **إضافة ملفات** أو **إضافة مجلد** واختر ملفات `.epub` الخاصة بك. تُتخطّى أنواع الملفات الأخرى.
1. اضغط على **استيراد**، وستظهر الرواية في مصدر الروايات المحلي.

ينسخ **Nekoyomi** الملفات إلى مجلد `localnovel` الخاص به، لذلك لا تُمس ملفاتك الأصلية.
لإضافة مزيد من الأجزاء لاحقًا، استوردها بالعنوان نفسه.

::: tip حذف الروايات المحلية
اضغط مطولًا على رواية في مصدر الروايات المحلي واختر **حذف من المصدر المحلي** لإزالتها مع ملفاتها المنسوخة.
:::

## إنشاء روايات محلية {#creating-local-novels}

1. في مكان التخزين الخاص بك (مثل `/Nekoyomi/`)، من المفترض أن يوجد مجلد `localnovel`. ضع رواياتك داخله (مثل `/Nekoyomi/localnovel/`).
1. من المفترض أن تتمكن الآن من الوصول إلى الروايات في علامة التبويب **مصادر الروايات** في <nav to="main_browse"> ضمن **مصدر الروايات المحلي**.

إذا أضفت مزيدًا من الملفات لاحقًا، فاسحب قائمة الفصول لأسفل لتحديثها.

الصيغة المدعومة هي `.epub`.

### بنية المجلدات {#folder-structure}

تحتاج كل رواية إلى مجلد خاص بها داخل `localnovel`. اسم المجلد هو عنوان الرواية.
كل ملف `.epub` داخله يمثّل فصلًا واحدًا، لذلك يمكنك وضع ملف واحد لكل جزء من أجزاء الرواية.
تُرقَّم الفصول بناءً على أسماء ملفاتها.

:::info مثال
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
    <span class="folder root">[مكان التخزين الخاص بك]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
      <span class="folder main">[عنوان الرواية]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="ملف" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="ملف" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="ملف" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## الأغلفة والتفاصيل {#covers-and-details}

- **الغلاف:** تُستخدم صورة باسم `cover` (مثل `cover.jpg`) موجودة في مجلد الرواية كغلاف لها. وإن لم توجد، يستخدم **Nekoyomi** أول صورة في أول ملف `.epub` ويحفظها باسم `cover.jpg`.
- **المؤلف والوصف:** يُقرآن من ملفات `.epub`.
- **أسماء الفصول:** يأخذ كل فصل العنوان المخزَّن في ملف `.epub` الخاص به.

لتعيين التفاصيل بنفسك، أضف ملف `details.json` إلى مجلد الرواية (وملف `chapters.json` لأسماء الفصول)، كما هو موضَّح في [دليل التحرير المتقدم](/docs/guides/local-manga-source/advanced). تعمل هذه الطريقة بالشكل نفسه مع الروايات.

::: tip
يُفتح ملف `.epub` الذي يتكوّن في معظمه من صور (مثل جزء من مانغا) في قارئ المانغا بدلًا من قارئ النصوص.
لا يمكن تنزيل الروايات المحلية، لأنها موجودة بالفعل على جهازك.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
