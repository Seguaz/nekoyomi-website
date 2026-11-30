---
title: Fuente local de anime
titleTemplate: Guías
description: Para quienes quieren descargar y organizar su propio contenido.
---

# Fuente local de anime {#local-anime-source}

Si te gusta descargar y organizar tu contenido, te interesa saber cómo gestionar tu propio anime en Nekoyomi.

::: warning
Esta página trata algunas funciones avanzadas.
:::

## Importar desde la app {#importing-from-the-app}

La forma más sencilla de añadir anime es importarlo desde el propio **Nekoyomi**, sin gestor de archivos.

1. Abre <nav to="sources"> y toca **Fuente local de anime**.
1. Toca el botón **Importar** de la barra de herramientas.
1. Escribe un título para el anime.
1. Toca **Añadir archivos** o **Añadir carpeta** y elige lo que quieras importar. Los vídeos que estén en subcarpetas por episodio se importan como episodios.
1. Confirma y el anime aparecerá en la fuente local de anime.

**Nekoyomi** copia los archivos en su carpeta `localanime`, así que tus archivos originales no se tocan.

::: tip Eliminar anime local
Mantén pulsado un anime en la fuente local de anime y elige **Eliminar de local** para quitarlo junto con sus archivos copiados.
Si más adelante vuelves a importar el mismo título, empezará de cero.
:::

## Crear series locales {#creating-local-series}

1. En la ubicación que indicaste como ubicación de almacenamiento (por ejemplo, `/Nekoyomi/`), debería haber una carpeta `localanime`. Coloca dentro las series con la estructura correcta (por ejemplo, `/Nekoyomi/localanime/`).

    > Si añades series en carpetas, se recomienda añadir un archivo llamado `.nomedia` a la carpeta local para que las imágenes y los vídeos no aparezcan en la galería.

1. Ahora deberías poder acceder a la serie en <nav to="sources">, en **Fuente local de anime**.

Si añades más episodios, tendrás que actualizar manualmente la lista de episodios (deslizando la lista hacia abajo).

Los formatos de episodio compatibles son los archivos de vídeo `.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.wmv` y `.flv`.

### Estructura de carpetas {#folder-structure}

Nekoyomi necesita una estructura de carpetas concreta para procesar correctamente las series locales.
El anime local se lee desde la carpeta `localanime`.
Cada serie debe tener una carpeta `Anime`.
Los vídeos van dentro de esa carpeta Anime.
Consulta más abajo para saber más sobre los archivos comprimidos.
Puedes usar el siguiente ejemplo como referencia:

:::info Ejemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
    <span class="folder root">[tu ubicación de almacenamiento]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="Carpeta" class="tree-icon icon-folder">
      <span class="folder main">[el título del anime]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Archivo" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-video">
          <span class="file jpg">ep01<span class="file-extension">.mp4</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-video">
          <span class="file jpg">ep02<span class="file-extension">.mkv</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
