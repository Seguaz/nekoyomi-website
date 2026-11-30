---
title: Локальный источник
titleTemplate: Руководства
description: Для тех, кто хочет сам загружать и упорядочивать свои медиафайлы.
---

# Локальный источник {#local-source}

Если вы любите сами загружать и упорядочивать медиафайлы, вам стоит узнать, как управлять собственными тайтлами в Nekoyomi.

::: warning
На этой странице рассматриваются некоторые продвинутые функции.
:::

## Импорт из приложения {#importing-from-the-app}

Проще всего добавить тайтлы, импортировав их прямо из **Nekoyomi**, без файлового менеджера.

1. Откройте <nav to="sources"> и нажмите **Источник на устройстве**.
1. Нажмите кнопку **Импорт** на панели инструментов.
1. Введите название тайтла.
1. Нажмите **Добавить файлы** или **Добавить папку** и выберите, что хотите импортировать. Вложенные папки глав сохраняются как главы.
1. Подтвердите, и тайтл появится в локальном источнике.

**Nekoyomi** копирует файлы в свою папку `local`, поэтому ваши исходные файлы остаются нетронутыми.

::: tip Удаление локальных тайтлов
Нажмите и удерживайте тайтл в локальном источнике и выберите **Удалить из локального источника**, чтобы удалить его вместе со скопированными файлами.
Если позже вы снова импортируете тот же тайтл, он начнётся с чистого листа.
:::

::: tip Ранобэ
Для текстовых новелл в формате `.epub` используйте **Локальный источник новелл**. Подробнее читайте в [руководстве по ранобэ](/docs/guides/novels#local-novels).
:::

## Создание локальных тайтлов {#creating-local-series}

1. В месте, которое вы указали как место хранения (например, `/Nekoyomi/`), должна быть папка `local`. Поместите в неё тайтлы с правильной структурой (например, `/Nekoyomi/local/`).

    > Если вы добавляете тайтлы в папках, рекомендуется добавить в локальную папку файл с именем `.nomedia`, чтобы изображения не появлялись в галерее.

1. Теперь тайтлы должны быть доступны в <nav to="sources"> в разделе **Источник на устройстве**.

Если вы добавите новые главы, список глав нужно будет обновить вручную (потянув список вниз).

Поддерживаемые форматы глав — папки с изображениями (например, `.jpg`, `.png` и т. д.) или архивы (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` и `EPUB`).
Чтобы читать ранобэ в формате `.epub` как текст, используйте [Локальный источник новелл](/docs/guides/local-novel-source/).
Но лучшую производительность обеспечивают папки и `ZIP`/`CBZ`.

Учтите, что одна папка или один архив считается одной главой. Например, Nekoyomi не будет автоматически разделять файл `EPUB` с несколькими главами на отдельные главы в приложении.

### Структура папок {#folder-structure}

Чтобы локальные тайтлы правильно обрабатывались, Nekoyomi требует определённую структуру папок.
Локальные тайтлы считываются из папки `local`.
У каждого тайтла должны быть папка `Series` и папка `Chapter`.
Изображения помещаются в папку главы.
Подробнее об архивах читайте ниже.
Можете ориентироваться на следующий пример:

:::info Пример
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
    <span class="folder root">[ваше место хранения]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
      <span class="folder main">[название тайтла]</span>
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

Nekoyomi увидит три главы в одном тайтле.
Путь к папке с изображениями должен содержать и название тайтла, и название главы (как показано выше).

### Архивы {#archive-files}

Архивы, например `ZIP`/`CBZ`, поддерживаются, но структура папок внутри них — нет.
Все папки внутри архива игнорируются.
Архив нужно поместить в папку `Series`, и его имя станет названием главы (`Chapter`).
Все изображения внутри архива, независимо от структуры папок, станут страницами этой главы.

#### Пример {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
    <span class="folder root">[ваше место хранения]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
      <span class="folder main">[название тайтла]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Файл" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Архив" class="tree-icon icon-zip">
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
          <img src="/img/zip.svg" alt="Архив" class="tree-icon icon-zip">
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
          <img src="/img/zip.svg" alt="Архив" class="tree-icon icon-zip">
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
