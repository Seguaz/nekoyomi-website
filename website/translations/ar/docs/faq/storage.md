---
title: التخزين
titleTemplate: الأسئلة الشائعة
description: فهم أذونات التخزين.
---

# مكان التخزين {#storage-location}

يدير Nekoyomi عدة أشياء داخل مكان التخزين الذي تختاره، منها النسخ الاحتياطية التلقائية وتنزيلات الفصول والمصدر المحلي.

يوضّح المثال التالي بنية المجلدات:

:::info مثال
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
    <span class="folder root">[مكان التخزين الذي اخترته]</span>
    <li>
      <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="ملف" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="ملف" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder dynamic">اسم المصدر (LANG)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
                <span class="folder dynamic">عنوان الأنمي</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="فيديو" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="فيديو" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
                <span class="folder dynamic">عنوان السلسلة</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="ملف مضغوط" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="ملف مضغوط" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder dynamic">عنوان الأنمي</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="فيديو" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="فيديو" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder dynamic">عنوان أنمي آخر</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="فيديو" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder dynamic">عنوان السلسلة</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="ملف مضغوط" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="ملف مضغوط" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder dynamic">عنوان سلسلة أخرى</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="ملف مضغوط" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder dynamic">عنوان الرواية</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="ملف" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="ملف" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="ملف خط" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="ملف خط" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="ملف برنامج نصي" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="مجلد" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="ملف إعدادات البرنامج النصي" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

بادئات أسماء ملفات النسخ الاحتياطية فريدة لهذا التطبيق، لتجنّب أي تعارض محتمل بين النسخ المتفرعة.

## الانتقال من الإصدار v0.14.x أو أقدم {#migrating-from-v0-14-x-or-earlier}

إذا كنت تستخدم المواقع الافتراضية سابقًا، فاختر ببساطة مجلد `Nekoyomi` الموجود.

::: warning
إذا كان لديك مجلد `downloads` موجود مسبقًا، فعليك اختيار المجلد الأب له (إن أمكن؛ وتجنّب اختيار جذر وحدة التخزين)، أو نقل تنزيلاتك إلى موقع جديد.

لاحظ في المثال الموضَّح أعلاه أن `downloads` مجلد _داخل_ الموقع الذي يُعيَّن، وأن مجلدات المصادر الفردية موجودة _داخل_ مجلد `downloads` ذلك.
:::

إذا احتجت إلى تغيير مكان التخزين أو نقلت الملفات من خارج التطبيق، فقد تحتاج إلى إجبار التطبيق على إعادة التحقق من الملفات بالانتقال إلى <nav to="data-and-storage"> (أو <nav to="advanced">) والضغط على **فهرس التنزيلات غير صالح**.

# التخزين المحدود النطاق (Scoped Storage) {#scoped-storage}

منذ Android 11، أصبحت معظم التطبيقات ملزمة باستخدام [التخزين المحدود النطاق](https://developer.android.com/about/versions/11/privacy/storage) لتعزيز أمان المستخدمين، بحيث لا تستطيع التطبيقات قراءة كل شيء على الجهاز.

يؤثر اعتماد **التخزين المحدود النطاق** في عدة وظائف متعلقة بالتخزين في **Nekoyomi**.
قد تصبح هذه الوظائف أبطأ بسبب التأخير المتأصل في **التخزين المحدود النطاق**، كما هو موضَّح بالتفصيل [هنا](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

قد يؤثر ذلك في مهام مثل حذف الفصول، وأوقات تحميل المكتبة، والوصول إلى الملفات المحلية مثل التنزيلات أو المصدر المحلي، وغير ذلك. وكما هو الحال دائمًا، يُنصح باستخدام التخزين الداخلي بدلًا من بطاقات SD إذا كان التأخير مصدر قلق لك.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
