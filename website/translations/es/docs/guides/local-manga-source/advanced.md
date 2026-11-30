---
title: Edición avanzada
titleTemplate: Fuente local - Guías
description: Edición avanzada de los metadatos de las series locales para organizar mejor tu biblioteca.
---

# Edición avanzada {#advanced-editing}
Edición avanzada de los metadatos de las series locales para organizar mejor tu biblioteca.

## Editar los detalles de las series locales {#editing-local-series-details}

Es posible añadir detalles a las series locales.
Como con las series de otras fuentes, puedes añadir información sobre la serie, como las etiquetas `author`, `artist`, `description` y `genre`.

Para importar los detalles junto con tus series locales, tienes que crear un archivo JSON llamado `details.json`.
Debe colocarse dentro de la carpeta **Series**.
Este archivo contendrá la información ampliada de la serie en formato `JSON`.
Puedes ver en el ejemplo de abajo cómo crear el archivo.
Una vez que el archivo esté ahí, la app debería cargar los datos la primera vez que abras la serie, o puedes deslizar hacia abajo para actualizar los detalles.

Puedes copiar el siguiente ejemplo y editar los detalles como necesites:

```json
{
  "title": "Example Title",
  "author": "Example Author",
  "artist": "Example Artist",
  "description": "Example Description",
  "genre": ["genre 1", "genre 2", "etc"],
  "status": "0",
  "_status values": ["0 = Unknown", "1 = Ongoing", "2 = Completed", "3 = Licensed", "4 = Publishing finished", "5 = Cancelled", "6 = On hiatus"]
}
```
::: tip
Si no quieres crear el archivo `details.json` a mano, puedes usar la app para Android [Koguma](https://github.com/ghostbear/koguma/releases/latest) o [este sitio web](https://aniyomi-local.netlify.app/manga)
:::

## Editar los detalles de los capítulos {#editing-chapter-details}

Del mismo modo, los detalles de cada capítulo se pueden personalizar con un archivo JSON.

Para personalizar los detalles, crea un archivo JSON llamado `chapters.json`.
Debe colocarse dentro de la carpeta **Series**.
La estructura de este archivo JSON será una lista de objetos JSON.
Cada objeto JSON debe contener una clave `chapter_number` y, de forma opcional, una clave `name`, `date_upload` o `scanlator`.

Este es un ejemplo:

```json
[
  {
    "chapter_number": 1,
    "name": "Ch 1 - His Name Is...",
    "date_upload": "2022-03-22T00:00:00"
  },
  {
    "chapter_number": 1.5,
    "name": "Ch 1.5 - Genius",
    "scanlator": "TranslatingTeam"
  }
]
```
::: warning Para tu información
Como Nekoyomi usa la clave `chapter_number` para asociar los capítulos, el orden de los objetos JSON en la lista no importa.
:::

## Usar una imagen de portada personalizada {#using-a-custom-cover-image}

También puedes usar una imagen personalizada como portada de cada serie local.

Para ello, solo tienes que colocar el archivo de imagen, que debe llamarse `cover.jpg`, en la raíz de la carpeta de la serie.
La app usará entonces tu imagen personalizada en el listado de la fuente local.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
