---
title: Almacenamiento
titleTemplate: Preguntas frecuentes
description: Cómo funcionan los permisos de almacenamiento.
---

# Ubicación del almacenamiento {#storage-location}

Nekoyomi gestiona varias cosas dentro de la ubicación de almacenamiento que elijas, como las copias de seguridad automáticas, las descargas de capítulos y la fuente local.

Esta es la estructura de carpetas:

:::info Ejemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
    <span class="folder root">[la ubicación de almacenamiento que elijas]</span>
    <li>
      <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Archivo" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Archivo" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder dynamic">Nombre de la fuente (IDIOMA)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
                <span class="folder dynamic">Título del anime</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
                <span class="folder dynamic">Título de la serie</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="Archivo comprimido" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="Archivo comprimido" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder dynamic">Título del anime</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder dynamic">Título de otro anime</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder dynamic">Título de la serie</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Archivo comprimido" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Archivo comprimido" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder dynamic">Título de otra serie</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Archivo comprimido" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder dynamic">Título de la novela</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Archivo" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="Archivo" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Archivo de fuente" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Archivo de fuente" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Archivo de script" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Archivo de configuración de script" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Los prefijos de los nombres de las copias de seguridad son exclusivos de la app para evitar posibles conflictos entre forks.

## Migrar desde la v0.14.x o anteriores {#migrating-from-v0-14-x-or-earlier}

Si antes usabas las ubicaciones predeterminadas, basta con que selecciones la carpeta `Nekoyomi` que ya tienes.

::: warning
Si ya tienes una carpeta `downloads`, debes seleccionar su carpeta superior (si procede; evita elegir la raíz de tu almacenamiento) o mover tus descargas a una ubicación nueva.

Fíjate en el ejemplo de arriba: `downloads` es una carpeta _dentro_ de la ubicación que se establece, y las carpetas de cada fuente están _dentro_ de esa carpeta `downloads`.
:::

Si necesitas cambiar la ubicación del almacenamiento o has movido archivos desde fuera de la app, puede que tengas que obligar a la app a volver a comprobar los archivos: ve a <nav to="data-and-storage"> (o a <nav to="advanced">) y toca **Reconstruir el índice de descargas**.

# Almacenamiento específico {#scoped-storage}

Desde Android 11, la mayoría de las apps están obligadas a usar el [almacenamiento específico](https://developer.android.com/about/versions/11/privacy/storage) (Scoped Storage), que mejora la seguridad de los usuarios porque impide que las apps lean todo lo que hay en el dispositivo.

La llegada del **almacenamiento específico** afecta a varias funciones de **Nekoyomi** relacionadas con el almacenamiento.
Estas funciones pueden volverse más lentas por la latencia propia del **almacenamiento específico**, como se explica en detalle [aquí](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

Esto puede afectar a tareas como borrar capítulos, los tiempos de carga de la biblioteca, el acceso a archivos locales como las descargas o la fuente local, y más. Como siempre, si te preocupa la latencia, se recomienda usar el almacenamiento interno en lugar de tarjetas SD.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
