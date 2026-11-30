---
title: المصدر المحلي
titleTemplate: الأدلة
description: للمستخدمين الذين يرغبون في تنزيل الوسائط الخاصة بهم وتنظيمها.
---

# المصدر المحلي {#local-source}

إذا كنت تحب تنزيل وسائطك وتنظيمها، فستحتاج إلى معرفة كيفية إدارة سلاسلك الخاصة في Nekoyomi.

::: warning
تتناول هذه الصفحة بعض الميزات المتقدمة.
:::

## الاستيراد من التطبيق {#importing-from-the-app}

أسهل طريقة لإضافة السلاسل هي استيرادها من داخل **Nekoyomi** نفسه، دون الحاجة إلى مدير ملفات.

1. افتح <nav to="sources"> واضغط على **مصدر محلّي**.
1. اضغط على زر **استيراد** في شريط الأدوات.
1. أدخل عنوانًا للسلسلة.
1. اضغط على **إضافة ملفات** أو **إضافة مجلد** واختر ما تريد استيراده. تبقى المجلدات الفرعية للفصول فصولًا كما هي.
1. أكّد العملية، وستظهر السلسلة في المصدر المحلي.

ينسخ **Nekoyomi** الملفات إلى مجلد `local` الخاص به، لذلك لا تُمس ملفاتك الأصلية.

::: tip حذف السلاسل المحلية
اضغط مطولًا على سلسلة في المصدر المحلي واختر **حذف من المصدر المحلي** لإزالتها مع ملفاتها المنسوخة.
إذا استوردت العنوان نفسه مجددًا لاحقًا، فسيبدأ من جديد.
:::

::: tip الروايات الخفيفة
بالنسبة إلى الروايات النصية بصيغة `.epub`، استخدم **مصدر الروايات المحلي** بدلًا من ذلك. راجع [دليل الروايات الخفيفة](/docs/guides/novels#local-novels).
:::

## إنشاء سلاسل محلية {#creating-local-series}

1. في الموقع الذي حدّدته كمكان للتخزين (مثل `/Nekoyomi/`)، من المفترض أن يوجد مجلد `local`. ضع داخله السلاسل ذات البنية الصحيحة (مثل `/Nekoyomi/local/`).

    > إذا كنت تضيف السلاسل في مجلدات، فيُنصح بإضافة ملف باسم `.nomedia` إلى المجلد المحلي حتى لا تظهر الصور في المعرض.

1. من المفترض أن تتمكن الآن من الوصول إلى السلاسل في <nav to="sources"> ضمن **مصدر محلّي**.

إذا أضفت المزيد من الفصول، فسيتعيّن عليك تحديث قائمة الفصول يدويًا (بسحب القائمة لأسفل).

صيغ الفصول المدعومة هي المجلدات التي تحتوي على صور (مثل `.jpg` و `.png` وغيرها) أو ملفات الأرشيف (`ZIP`/`CBZ` و `RAR`/`CBR` و `7Z`/`CB7` و `TAR`/`CBT` و `EPUB`).
لقراءة الروايات الخفيفة بصيغة `.epub` كنصوص، استخدم [مصدر الروايات المحلي](/docs/guides/local-novel-source/) بدلًا من ذلك.
لكن توقّع أداءً أفضل مع المجلدات وملفات `ZIP`/`CBZ`.

لاحظ أن المجلد الواحد أو ملف الأرشيف الواحد يُعامَل على أنه فصل واحد. على سبيل المثال، لن يقسّم Nekoyomi تلقائيًا ملف `EPUB` يحتوي على عدة فصول إلى فصول منفصلة داخل التطبيق.

### بنية المجلدات {#folder-structure}

يتطلب Nekoyomi بنية مجلدات محددة لكي تُعالَج السلاسل المحلية بشكل صحيح.
تُقرأ السلاسل المحلية من مجلد `local`.
يجب أن يكون لكل سلسلة مجلد `Series` ومجلد `Chapter`.
بعد ذلك توضع الصور داخل مجلد الفصل.
راجع ما يلي لمزيد من المعلومات حول ملفات الأرشيف.
يمكنك الرجوع إلى المثال التالي:

:::info مثال
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
    <span class="folder root">[مكان التخزين الخاص بك]/local</span>
    <li>
      <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
      <span class="folder main">[عنوان السلسلة]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="ملف" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder">chapter_n</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

سيرى Nekoyomi ثلاثة فصول في سلسلة واحدة.
يجب أن يتضمن مسار المجلد الذي يحتوي على الصور عنوان السلسلة واسم الفصل معًا (كما هو موضَّح أعلاه).

### ملفات الأرشيف {#archive-files}

ملفات الأرشيف مثل `ZIP`/`CBZ` مدعومة، لكن بنية المجلدات داخلها غير مدعومة.
تُتجاهل أي مجلدات موجودة داخل ملف الأرشيف.
يجب أن تضع ملف الأرشيف داخل مجلد `Series`، وسيصبح اسمه عنوان `Chapter`.
ستصبح جميع الصور داخل ملف الأرشيف، بغض النظر عن بنية المجلدات، صفحات لذلك الفصل.

#### مثال {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
    <span class="folder root">[مكان التخزين الخاص بك]/local</span>
    <li>
      <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
      <span class="folder main">[عنوان السلسلة]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="ملف" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="ملف مضغوط" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="ملف" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="ملف" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="ملف مضغوط" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="ملف" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="ملف" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="ملف مضغوط" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="ملف" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="ملف" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
