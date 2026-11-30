---
title: Novelas ligeras
titleTemplate: Guías
description: Cómo añadir fuentes de novelas, leer novelas ligeras como texto y organizar tu biblioteca de novelas en Nekoyomi.
---

# Novelas ligeras {#light-novels}

**Nekoyomi** trata las novelas ligeras como un tipo de contenido propio, junto al anime y el manga.
Las novelas tienen una biblioteca aparte, categorías aparte y sus propias secciones en Actualizaciones e Historial, y se abren en un lector de texto pensado para sesiones de lectura largas.

## Mostrar la pestaña Novelas {#show-the-novels-tab}

Por defecto, ni las instalaciones nuevas ni las existentes muestran la pestaña **Novelas** en la barra inferior.
Hasta que la añadas, puedes abrir la biblioteca de novelas desde la pestaña <nav to="main_more">.

Para añadirla a la barra inferior:

1. Ve a <nav to="appearance"> -> **Estilo de navegación**.
1. Marca **Novelas** y arrástrala a la posición que quieras.

## Añadir fuentes de novelas {#add-novel-sources}

Las fuentes de novelas provienen de repositorios de extensiones de novelas, igual que las fuentes de manga y anime.

1. Ve a <nav to="browse"> -> **Repos de extensiones de novela**.
    > También puedes abrir la pestaña **Extensiones de novela** en <nav to="main_browse"> y tocar el botón para añadir un repositorio.
1. Pega la URL del repositorio (normalmente termina en `index.min.json`).
1. Abre la pestaña **Extensiones de novela** en <nav to="main_browse"> e instala las extensiones que quieras.
1. Las fuentes instaladas aparecen en la pestaña **Fuentes de novela**.

::: warning Formato del repositorio
Nekoyomi usa repositorios de novelas en formato **tsundoku / NovelSourcery** (`index.min.json` o `index.pb`).
Los repositorios creados para otras apps, como Mangayomi o LNReader, usan un formato distinto y no se pueden añadir.
:::

::: tip
La acción **Filtrar** de las pestañas de fuentes y extensiones de novelas solo muestra los idiomas de las novelas.
:::

## Lectura {#reading}

Las novelas se abren automáticamente en el lector de texto.
Desplázate para leer dentro de una sección y desliza para pasar de una sección a otra. Las ilustraciones y portadas de los capítulos se muestran dentro del texto.
Un capítulo se marca como leído cuando llegas al final de su texto, no cuando lo abres.

### Ajustes del lector {#reader-settings}

Abre los ajustes del lector (el botón ⚙ del menú del lector) para personalizar el texto.

En la pestaña **Modo de lectura** puedes cambiar:

- **Tamaño del texto**.
- **Fuente**: serif, sans o mono.
- **Interlineado** y **Márgenes**.
- **Justificar texto**.

En la pestaña **General** puedes elegir el color de fondo, incluido **Beige**, un fondo cálido parecido al papel con texto en sepia.

### Desplazamiento automático {#auto-scroll}

1. Toca el botón ▶ **Desplazamiento automático** del menú del lector.
1. Ajusta la velocidad con **Velocidad del desplazamiento** en la pestaña **Modo de lectura** de los ajustes del lector.

Mientras el desplazamiento automático está en marcha, la pantalla se mantiene encendida.
Toca la pantalla para pausarlo. Si deslizas, solo se pausa un momento y después continúa.
Cuando termina un capítulo, sigue con el siguiente, y se detiene al final del último capítulo.

## Descargas {#downloads}

Los capítulos de novelas se pueden descargar como los capítulos de manga, y los capítulos descargados se pueden leer sin conexión.

## Novelas locales {#local-novels}

Para leer tus propios archivos `.epub`, usa la **Fuente local de novelas** de la pestaña **Fuentes de novela**.

### Importar desde la app {#importing-from-the-app}

1. Abre la **Fuente local de novelas**.
1. Toca el botón **Importar** de la barra de herramientas.
1. Escribe un título, añade los archivos `.epub` (o una carpeta entera) y confirma.

### Añadir archivos manualmente {#adding-files-manually}

También puedes colocar las novelas en la carpeta `localnovel` dentro de tu ubicación de almacenamiento (por ejemplo, `/Nekoyomi/localnovel/`), con una carpeta por novela:

```
Nekoyomi/
└── localnovel/
    └── Novel title/
        ├── Volume 1.epub
        └── Volume 2.epub
```

Los epub de la fuente local de novelas cuentan como novelas: van a la biblioteca, las actualizaciones y el historial de novelas, y se abren en el lector de texto.

## Organizar tus novelas {#organizing-your-novels}

- **Categorías:** las categorías de novelas son independientes de las de manga. Gestiónalas en <nav to="categories"> -> **Novelas**.
- **Ajustes de la biblioteca:** los filtros, los filtros por etiquetas, la agrupación, las fijaciones, el número de columnas y las [series personalizadas](/docs/faq/library#how-do-i-group-several-entries-into-one-series) funcionan igual que en la biblioteca de manga, pero se guardan por separado.
- **Actualizaciones e historial:** las novelas tienen su propia subpestaña **Novelas** en Actualizaciones e Historial.
- **Actualizaciones de la biblioteca:** al actualizar la biblioteca de novelas solo se actualizan las novelas. Para elegir qué categorías de novelas se incluyen o se excluyen de las actualizaciones automáticas, ve a <nav to="library">.
- **Migración:** usa la pestaña **Migrar novelas** en <nav to="main_browse">. Las novelas solo se emparejan con fuentes de novelas.
- **Copias de seguridad:** las novelas y sus categorías se incluyen en tus copias de seguridad.
