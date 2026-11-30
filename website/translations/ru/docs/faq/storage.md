---
title: Хранилище
titleTemplate: Часто задаваемые вопросы
description: Разбираемся с разрешениями на доступ к хранилищу.
---

# Место хранения {#storage-location}

Nekoyomi хранит в выбранном месте хранения несколько видов данных, в том числе автоматические резервные копии, загруженные главы и локальный источник.

Ниже показана структура папок:

:::info Пример
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
    <span class="folder root">[выбранное вами место хранения]</span>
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
          <span class="folder dynamic">Название источника (LANG)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
                <span class="folder dynamic">Название аниме</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="Видео" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="Видео" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
                <span class="folder dynamic">Название тайтла</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="Архив" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="Архив" class="tree-icon icon-cbz">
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
          <span class="folder dynamic">Название аниме</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Видео" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="Видео" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder dynamic">Название другого аниме</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Видео" class="tree-icon icon-video">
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
          <span class="folder dynamic">Название тайтла</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Архив" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Архив" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder dynamic">Название другого тайтла</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Архив" class="tree-icon icon-cbz">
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
          <span class="folder dynamic">Название новеллы</span>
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
              <img src="/img/zip.svg" alt="Файл шрифта" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Файл шрифта" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Файл скрипта" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Папка" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Файл настроек скрипта" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Префиксы имён файлов резервных копий уникальны для приложения, чтобы избежать возможных конфликтов между форками.

## Переход с версии v0.14.x или более ранней {#migrating-from-v0-14-x-or-earlier}

Если раньше вы использовали расположения по умолчанию, просто выберите существующую папку `Nekoyomi`.

::: warning
Если у вас уже есть папка `downloads`, выберите её родительскую папку (если это возможно; не выбирайте корень хранилища) или переместите загрузки в новое место.

Обратите внимание на пример выше: папка `downloads` находится _внутри_ выбранного места, а папки отдельных источников — _внутри_ папки `downloads`.
:::

Если вам нужно сменить место хранения или вы перемещали файлы вне приложения, возможно, придётся заставить приложение заново проверить файлы: перейдите в <nav to="data-and-storage"> (или <nav to="advanced">) и нажмите **Переиндексировать загрузки**.

# Ограниченное хранилище (Scoped Storage) {#scoped-storage}

Начиная с Android 11, большинство приложений обязаны использовать [ограниченное хранилище (Scoped Storage)](https://developer.android.com/about/versions/11/privacy/storage) — это повышает безопасность пользователей, так как приложения не могут читать всё, что есть на устройстве.

Появление **ограниченного хранилища** влияет на различные функции **Nekoyomi**, связанные с хранилищем.
Из-за задержек, присущих **ограниченному хранилищу**, эти функции могут работать медленнее; подробнее об этом рассказано [здесь](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

Это может сказаться на таких операциях, как удаление глав, загрузка библиотеки, доступ к локальным файлам (например, к загрузкам или локальному источнику) и многое другое. Как и всегда, если вам важна скорость, лучше использовать внутреннюю память, а не SD-карту.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
