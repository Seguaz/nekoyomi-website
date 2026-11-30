---
title: Seguimiento
titleTemplate: Guías
description: El seguimiento te ayuda a llevar el control de tu biblioteca con distintos servicios en línea.
---

# Seguimiento {#tracking}
El seguimiento te ayuda a enviar automáticamente los capítulos leídos a los servicios de seguimiento compatibles, para que puedas llevar un registro en línea de qué has leído y cuándo.

## Servicios {#services}

[MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [MangaUpdates](https://www.mangaupdates.com/), [Shikimori](https://shikimori.one/), [Bangumi](https://bangumi.tv/) y [Kitsu](https://kitsu.io/).

- El seguimiento se configura manualmente para cada entrada.
- Para marcar un episodio como visto y registrarlo, tienes que ver el porcentaje indicado del episodio (se configura en los ajustes del reproductor); para marcar un capítulo como leído y registrarlo, tienes que leer su última página.
- Ajusta los capítulos/episodios tocando o arrastrando el contador.
- El progreso sin conexión se sincroniza cuando vuelves a estar en línea.
- La fecha de inicio se establece automáticamente.
- El estado de finalización se actualiza automáticamente.
- El seguimiento es unidireccional: **Nekoyomi -> servicio de seguimiento**.

## Servicios mejorados {#enhanced-services}

::::tabs
==Komga
- No hace falta iniciar sesión por separado.
- Seguimiento automático.
- Solo funciona con fuentes de **Komga**.
- Sincronización bidireccional de los capítulos locales.
- Los capítulos leídos manualmente se sincronizan con retraso.
- Seguimiento automático al añadir a la biblioteca: <nav to="tracking">.

> Aprende a configurarlo en el sitio web de [Komga](https://komga.org/).
==Kavita
> Aprende a configurarlo en el sitio web de [Kavita](https://www.kavitareader.com/).
==Suwayomi
> Aprende a configurarlo en el sitio web de [Suwayomi](https://suwayomi.org/).
::::

## Novelas ligeras {#light-novels}

Las novelas también tienen el botón **Seguimiento**, y usan los mismos servicios de seguimiento que el manga.
Sin embargo, la mayoría de los servicios de seguimiento excluyen las novelas ligeras de sus resultados de búsqueda, así que puede que no encuentres la novela que estás leyendo.

## Preguntas generales {#general-questions}

### ¿Cómo inicio sesión en los servicios de seguimiento? {#how-do-i-log-in-to-trackers}
1. Ve a <nav to="tracking">.
1. Toca el servicio que quieras para iniciar sesión.

### ¿Cómo configuro el seguimiento de cada serie? {#how-do-i-set-up-tracking-for-each-series}
1. Abre la serie.
1. Toca **Seguimiento**.
1. Toca **Añadir seguimiento** en el servicio que quieras.

::: tip
También puedes cambiar el texto de búsqueda si no hay coincidencias.
:::

### ¿Cómo inicio sesión en Kitsu? {#how-do-i-log-in-with-kitsu}
Para iniciar sesión en Kitsu, tienes que usar tu dirección de correo electrónico como nombre de usuario.

### ¿No encuentras una serie en MyAnimeList? {#can-t-find-a-series-on-myanimelist}
Si no encuentras una serie por su nombre, puedes buscarla en MyAnimeList y después buscarla en **Nekoyomi** con el siguiente formato: `id:<id from series URL>`.

También puedes buscar una serie de la lista de tu perfil de MAL con el siguiente formato: `my:<series name>`.

::: warning Para tu información
Issue relacionada en GitHub: [#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### Encontrar series con y sin seguimiento en tu biblioteca {#finding-tracked-untracked-series-in-your-library}
Ve a <nav to="main_library">, luego a **Filtrar (arriba a la derecha) -> pestaña Filtrar** y activa **En seguimiento**.
Si has iniciado sesión en más de un servicio de seguimiento, activa el servicio que quieras incluir o excluir.
