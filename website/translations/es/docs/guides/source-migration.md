---
title: Migración de fuentes
titleTemplate: Guías
description: La migración es el proceso de trasladar series de una fuente a otra sin perder el progreso.
---

# Migración de fuentes {#source-migration}
La migración es el proceso de trasladar series de una fuente a otra sin perder el progreso. Se suele usar cuando una fuente deja de estar accesible o cuando otra fuente está más actualizada.

::: warning
Asegúrate siempre de tener una copia de seguridad por si ocurre algo inesperado.
:::

::: danger
Los episodios/capítulos descargados no se transfieren con las migraciones.

Las migraciones de series con episodios/capítulos descargados pueden dejar atrás las descargas.
Tendrás que borrarlas manualmente con un gestor de archivos.
:::

## Guía de migración {#migration-guide}

::::tabs
==Nekoyomi
### Migrar desde una serie {#migrating-from-series}

1. Entra en una **serie** de tu biblioteca.
1. Toca **Más opciones** -> **Migrar**.
    > **Nekoyomi** hará una búsqueda global en todas las fuentes que tengas instaladas y activadas.
1. Selecciona las **Fuentes** en las que quieras buscar y _a las_ que quieras migrar, y pulsa la flecha de abajo a la derecha.
1. Espera a que se encuentre y selecciona _hecho_ arriba a la derecha, y listo.

    > Si una serie no se encuentra o no es la correcta, puedes buscarla manualmente pulsando Más opciones -> **Buscar manualmente**

### Migrar desde una fuente {#migrating-from-source}

1. Entra en Explorar en la barra de navegación inferior.
1. Abre la pestaña **Migrar el anime**, **Migrar el manga** o **Migrar novelas** de la parte superior.
1. Selecciona la **fuente** _desde la_ que quieras migrar.
1. Toca la **serie** que quieras migrar _desde_ esa **fuente**.

    > **Nekoyomi** hará una búsqueda global en todas las fuentes que tengas instaladas y activadas.
1. Selecciona la **fuente** _a la_ que quieras migrar tocando la miniatura de la **serie**.
1. Elige qué datos quieres transferir, y listo.

### Migrar varias series a la vez {#migrating-several-series-at-once}

1. Entra en Explorar en la barra de navegación inferior y abre la pestaña **Migrar el anime**, **Migrar el manga** o **Migrar novelas**.
1. Selecciona la **fuente** _desde la_ que quieras migrar.
1. Mantén pulsada una **serie** para empezar a seleccionar y luego toca las demás series que quieras migrar (o usa **Seleccionar todo**).
1. Toca la flecha **Migrar** de la barra de herramientas. **Nekoyomi** busca cada serie en tus fuentes y muestra la mejor coincidencia que encuentra.
1. Revisa los resultados. Toca el menú <nav to="overflow"> de cualquier tarjeta para elegir a mano otra coincidencia o para omitir esa serie.
1. Toca **Migrar todo**.
1. En **Seleccionar datos para incluir**, elige qué quieres transferir (como **Capítulos** o **Episodios**, **Categorías** y **Portada personalizada**) y si quieres **Borrar los ya descargados** de la serie antigua.
1. Toca **Migrar** para sustituir la serie antigua, o **Copiar** para conservar ambas.

::::

## Prioridad de fuentes {#source-priority}

Puedes elegir el orden en que se buscan las fuentes al migrar.

1. En una pantalla de migración, abre **Prioridad de fuentes**.
1. Arrastra tus fuentes preferidas arriba del todo. Las coincidencias se buscan primero en ellas y luego en el resto.
1. Desmarca una fuente para omitirla y usa los chips de idioma para mostrar solo las fuentes de un idioma concreto.

El reproductor de vídeo usa el mismo orden para la [fuente alternativa automática](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback).

::: tip
La migración respeta los tipos de contenido: las novelas solo se emparejan con fuentes de novelas, y el manga solo con fuentes de manga.
:::
