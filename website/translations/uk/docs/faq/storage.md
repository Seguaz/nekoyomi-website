---
title: Сховище
titleTemplate: Часті запитання
description: Як працюють дозволи на доступ до сховища.
---

# Місце зберігання {#storage-location}

Nekoyomi керує кількома речами у вибраному місці зберігання, зокрема автоматичними резервними копіями, завантаженнями розділів і локальним джерелом.

Нижче показано структуру папок:

:::info Приклад
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
    <span class="folder root">[вибране вами місце зберігання]</span>
    <li>
      <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Файл" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Файл" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder dynamic">Назва джерела (LANG)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
                <span class="folder dynamic">Назва аніме</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="Відео" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="Відео" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
                <span class="folder dynamic">Назва тайтлу</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="Архів" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="Архів" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder dynamic">Назва аніме</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Відео" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="Відео" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder dynamic">Назва іншого аніме</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Відео" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder dynamic">Назва тайтлу</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Архів" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Архів" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder dynamic">Назва іншого тайтлу</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Архів" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder dynamic">Назва новели</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Файл" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="Файл" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Файл шрифту" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Файл шрифту" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Файл скрипту" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Файл налаштувань скрипту" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Префікси назв файлів резервних копій унікальні для застосунку, щоб уникнути можливих конфліктів між форками.

## Міграція з v0.14.x або старіших версій {#migrating-from-v0-14-x-or-earlier}

Якщо раніше ви використовували розташування за замовчуванням, просто виберіть наявну папку `Nekoyomi`.

::: warning
Якщо у вас уже є папка `downloads`, виберіть її батьківську папку (якщо можливо; не вибирайте корінь сховища) або перемістіть свої завантаження в нове місце.

Зверніть увагу на наведений вище приклад, де `downloads` — це папка _всередині_ вибраного місця, а окремі папки джерел розташовані _всередині_ цієї папки `downloads`.
:::

Якщо вам потрібно змінити місце зберігання або ви переміщували файли поза застосунком, можливо, доведеться змусити застосунок повторно перевірити файли: перейдіть до <nav to="data-and-storage"> (або <nav to="advanced">) і натисніть **Недійсний індекс завантажень**.

# Обмежене сховище {#scoped-storage}

Починаючи з Android 11, більшість застосунків мусять використовувати [обмежене сховище (Scoped Storage)](https://developer.android.com/about/versions/11/privacy/storage) — це підвищує безпеку користувачів, адже застосунки не можуть читати все, що є на пристрої.

Запровадження **обмеженого сховища** впливає на різні функції **Nekoyomi**, пов’язані зі сховищем.
Ці функції можуть працювати повільніше через затримки, властиві **обмеженому сховищу**, про що докладно розповідається [тут](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

Це може позначитися на видаленні розділів, часі завантаження бібліотеки, доступі до локальних файлів, як-от завантажень чи локального джерела, тощо. Як завжди, якщо для вас важлива швидкість, рекомендуємо використовувати внутрішню пам’ять, а не SD-карти.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
