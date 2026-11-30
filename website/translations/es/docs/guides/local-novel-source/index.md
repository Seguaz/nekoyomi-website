---
title: Fuente local de novelas
titleTemplate: Guías
description: Lee tus propias novelas ligeras en EPUB en Nekoyomi con la fuente local de novelas.
---

# Fuente local de novelas {#local-novel-source}

Si tienes novelas ligeras en archivos `.epub`, puedes leerlas en **Nekoyomi** con la **Fuente local de novelas**.
Van a tu biblioteca, tus actualizaciones y tu historial de novelas, y se abren en el [lector de texto](/docs/guides/novels#reading).

## Importar desde la app {#importing-from-the-app}

La forma más sencilla de añadir novelas es importarlas desde el propio **Nekoyomi**, sin gestor de archivos.

1. Abre la pestaña **Fuentes de novela** en <nav to="main_browse"> y toca **Fuente local de novelas**.
1. Toca el botón **Importar** de la barra de herramientas.
1. Escribe un título para la novela.
1. Toca **Añadir archivos** o **Añadir carpeta** y elige tus archivos `.epub`. Los demás tipos de archivo se omiten.
1. Toca **Importar** y la novela aparecerá en la fuente local de novelas.

**Nekoyomi** copia los archivos en su carpeta `localnovel`, así que tus archivos originales no se tocan.
Para añadir más volúmenes más adelante, impórtalos con el mismo título.

::: tip Eliminar novelas locales
Mantén pulsada una novela en la fuente local de novelas y elige **Eliminar de local** para quitarla junto con sus archivos copiados.
:::

## Crear novelas locales {#creating-local-novels}

1. En tu ubicación de almacenamiento (por ejemplo, `/Nekoyomi/`), debería haber una carpeta `localnovel`. Coloca dentro tus novelas (por ejemplo, `/Nekoyomi/localnovel/`).
1. Ahora deberías poder acceder a las novelas en la pestaña **Fuentes de novela** de <nav to="main_browse">, en **Fuente local de novelas**.

Si añades más archivos más adelante, desliza hacia abajo la lista de capítulos para actualizarla.

El formato compatible es `.epub`.

### Estructura de carpetas {#folder-structure}

Cada novela necesita su propia carpeta dentro de `localnovel`. El nombre de la carpeta es el título de la novela.
Cada archivo `.epub` que contiene es un capítulo, así que puedes tener un archivo por volumen.
Los capítulos se numeran a partir de sus nombres de archivo.

:::info Ejemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
    <span class="folder root">[tu ubicación de almacenamiento]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
      <span class="folder main">[el título de la novela]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Archivo" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Archivo" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Archivo" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## Portadas y detalles {#covers-and-details}

- **Portada:** si en la carpeta de la novela hay una imagen llamada `cover` (por ejemplo, `cover.jpg`), se usa como portada. Si no la hay, **Nekoyomi** usa la primera imagen del primer `.epub` y la guarda como `cover.jpg`.
- **Autor y descripción:** se leen de los archivos `.epub`.
- **Nombres de los capítulos:** cada capítulo toma el título guardado en su `.epub`.

Para definir tú los detalles, añade un archivo `details.json` a la carpeta de la novela (y un archivo `chapters.json` para los nombres de los capítulos), como se explica en la [guía de edición avanzada](/docs/guides/local-manga-source/advanced). Funciona igual con las novelas.

::: tip
Un `.epub` que es sobre todo imágenes (como un tomo de manga) se abre en el visor de manga en lugar de en el lector de texto.
Las novelas locales no se pueden descargar, ya que ya están en tu dispositivo.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
