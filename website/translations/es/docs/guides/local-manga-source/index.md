---
title: Fuente local
titleTemplate: Guías
description: Para quienes quieren descargar y organizar su propio contenido.
---

# Fuente local {#local-source}

Si te gusta descargar y organizar tu contenido, te interesa saber cómo gestionar tus propias series en Nekoyomi.

::: warning
Esta página trata algunas funciones avanzadas.
:::

## Importar desde la app {#importing-from-the-app}

La forma más sencilla de añadir series es importarlas desde el propio **Nekoyomi**, sin gestor de archivos.

1. Abre <nav to="sources"> y toca **Fuente local**.
1. Toca el botón **Importar** de la barra de herramientas.
1. Escribe un título para la serie.
1. Toca **Añadir archivos** o **Añadir carpeta** y elige lo que quieras importar. Las subcarpetas de capítulos se mantienen como capítulos.
1. Confirma y la serie aparecerá en la fuente local.

**Nekoyomi** copia los archivos en su carpeta `local`, así que tus archivos originales no se tocan.

::: tip Eliminar series locales
Mantén pulsada una serie en la fuente local y elige **Eliminar de local** para quitarla junto con sus archivos copiados.
Si más adelante vuelves a importar el mismo título, empezará de cero.
:::

::: tip Novelas ligeras
Para las novelas de texto en formato `.epub`, usa la **Fuente local de novelas**. Consulta la [guía de novelas ligeras](/docs/guides/novels#local-novels).
:::

## Crear series locales {#creating-local-series}

1. En la ubicación que indicaste como ubicación de almacenamiento (por ejemplo, `/Nekoyomi/`), debería haber una carpeta `local`. Coloca dentro las series con la estructura correcta (por ejemplo, `/Nekoyomi/local/`).

    > Si añades series en carpetas, se recomienda añadir un archivo llamado `.nomedia` a la carpeta local para que las imágenes no aparezcan en la galería.

1. Ahora deberías poder acceder a la serie en <nav to="sources">, en **Fuente local**.

Si añades más capítulos, tendrás que actualizar manualmente la lista de capítulos (deslizando la lista hacia abajo).

Los formatos de capítulo compatibles son carpetas con imágenes dentro (como `.jpg`, `.png`, etc.) o archivos comprimidos (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` y `EPUB`).
Para leer novelas ligeras en `.epub` como texto, usa la [Fuente local de novelas](/docs/guides/local-novel-source/).
Aun así, el rendimiento es mejor con carpetas y con `ZIP`/`CBZ`.

Ten en cuenta que cada carpeta o archivo comprimido se trata como un único capítulo. Por ejemplo, Nekoyomi no dividirá automáticamente en capítulos separados dentro de la app un archivo `EPUB` que contenga varios capítulos.

### Estructura de carpetas {#folder-structure}

Nekoyomi necesita una estructura de carpetas concreta para procesar correctamente las series locales.
Las series locales se leen desde la carpeta `local`.
Cada serie debe tener una carpeta `Series` y una carpeta `Chapter`.
Las imágenes van dentro de la carpeta del capítulo.
Consulta más abajo para saber más sobre los archivos comprimidos.
Puedes usar el siguiente ejemplo como referencia:

:::info Ejemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
    <span class="folder root">[tu ubicación de almacenamiento]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
      <span class="folder main">[el título de la serie]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Archivo" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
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

Nekoyomi verá tres capítulos en una sola serie.
La ruta de la carpeta con las imágenes debe contener tanto el título de la serie como el nombre del capítulo (como se ve arriba).

### Archivos comprimidos {#archive-files}

Los archivos comprimidos como `ZIP`/`CBZ` son compatibles, pero no la estructura de carpetas que tengan dentro.
Las carpetas que haya dentro del archivo comprimido se ignoran.
Debes colocar el archivo comprimido dentro de la carpeta `Series`, y su nombre pasará a ser el título del `Chapter`.
Todas las imágenes del archivo comprimido, sea cual sea su estructura de carpetas, se convertirán en páginas de ese capítulo.

#### Ejemplo {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
    <span class="folder root">[tu ubicación de almacenamiento]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
      <span class="folder main">[el título de la serie]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Archivo" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Archivo comprimido" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Archivo" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Archivo" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Archivo comprimido" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Archivo" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Archivo" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Archivo comprimido" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Archivo" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Archivo" class="tree-icon icon-jpeg">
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
