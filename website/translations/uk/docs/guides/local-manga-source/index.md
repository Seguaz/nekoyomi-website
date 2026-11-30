---
title: Локальне джерело
titleTemplate: Посібники
description: Для користувачів, які хочуть самостійно завантажувати й упорядковувати свої медіафайли.
---

# Локальне джерело {#local-source}

Якщо ви любите самостійно завантажувати й упорядковувати свої медіафайли, вам варто знати, як керувати власними тайтлами в Nekoyomi.

::: warning
На цій сторінці розглядаються деякі розширені можливості.
:::

## Імпорт із застосунку {#importing-from-the-app}

Найпростіший спосіб додати тайтли — імпортувати їх у самому **Nekoyomi**, без файлового менеджера.

1. Відкрийте <nav to="sources"> і натисніть **Локальне джерело**.
1. Натисніть кнопку **Імпорт** на панелі інструментів.
1. Введіть назву тайтлу.
1. Натисніть **Додати файли** або **Додати папку** й виберіть, що хочете імпортувати. Підпапки розділів зберігаються як розділи.
1. Підтвердьте, і тайтл з’явиться в локальному джерелі.

**Nekoyomi** копіює файли до своєї папки `local`, тож ваші оригінальні файли залишаються недоторканими.

::: tip Видалення локальних тайтлів
Утримуйте тайтл у локальному джерелі й виберіть **Видалити з локального**, щоб видалити його разом зі скопійованими файлами.
Якщо пізніше ви знову імпортуєте той самий тайтл, він почнеться з нуля.
:::

::: tip Ранобе
Для текстових новел у форматі `.epub` натомість використовуйте **Локальне джерело новел**. Дивіться [посібник щодо ранобе](/docs/guides/novels#local-novels).
:::

## Створення локальних тайтлів {#creating-local-series}

1. У місці, яке ви вказали як місце зберігання (наприклад, `/Nekoyomi/`), має бути папка `local`. Розмістіть у ній тайтли з правильною структурою (наприклад, `/Nekoyomi/local/`).

    > Якщо ви додаєте тайтли в папках, рекомендуємо додати до локальної папки файл із назвою `.nomedia`, щоб зображення не з’являлися в галереї.

1. Тепер тайтли мають бути доступні в <nav to="sources"> у розділі **Локальне джерело**.

Якщо ви додасте більше розділів, потрібно буде вручну оновити список розділів (потягнувши список донизу).

Підтримувані формати розділів — папки із зображеннями (як-от `.jpg`, `.png` тощо) або архівні файли (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` та `EPUB`).
Щоб читати ранобе у форматі `.epub` як текст, натомість використовуйте [Локальне джерело новел](/docs/guides/local-novel-source/).
Проте найкраща продуктивність — у папок і `ZIP`/`CBZ`.

Зауважте, що одна папка чи один архівний файл вважається одним розділом. Наприклад, Nekoyomi не розділить автоматично файл `EPUB`, що містить кілька розділів, на окремі розділи в застосунку.

### Структура папок {#folder-structure}

Щоб локальні тайтли правильно оброблялися, Nekoyomi потребує певної структури папок.
Локальні тайтли зчитуються з папки `local`.
Кожен тайтл повинен мати папку `Series` і папку `Chapter`.
Зображення потім розміщуються в папці розділу.
Докладніше про архівні файли читайте нижче.
Можете орієнтуватися на такий приклад:

:::info Приклад
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
    <span class="folder root">[ваше місце зберігання]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
      <span class="folder main">[назва тайтлу]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Файл" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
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

Nekoyomi побачить три розділи в одному тайтлі.
Шлях до папки із зображеннями має містити і назву тайтлу, і назву розділу (як показано вище).

### Архівні файли {#archive-files}

Архівні файли, як-от `ZIP`/`CBZ`, підтримуються, але структура папок усередині них — ні.
Будь-які папки всередині архіву ігноруються.
Архів потрібно помістити в папку `Series`, і його назва стане назвою розділу (`Chapter`).
Усі зображення всередині архіву, незалежно від структури папок, стануть сторінками цього розділу.

#### Приклад {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
    <span class="folder root">[ваше місце зберігання]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
      <span class="folder main">[назва тайтлу]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Файл" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Архів" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Файл" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Файл" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Архів" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Файл" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Файл" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Архів" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Файл" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Файл" class="tree-icon icon-jpeg">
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
