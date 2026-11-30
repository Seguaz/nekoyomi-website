---
title: Edición avanzada
titleTemplate: Fuente local de anime - Guías
description: Edición avanzada de los metadatos del anime local para organizar mejor tu biblioteca.
---

# Edición avanzada {#advanced-editing}
Edición avanzada de los metadatos del anime local para organizar mejor tu biblioteca.

## Editar los detalles del anime local {#editing-local-anime-details}

Es posible añadir detalles al anime local.
Como con el anime de otras fuentes, puedes añadir información sobre la serie, como las etiquetas `author`, `artist`, `description` y `genre`.

Para importar los detalles junto con tu anime local, tienes que crear un archivo JSON llamado `details.json`.
Debe colocarse dentro de la carpeta **Anime**.
Este archivo contendrá la información ampliada de la serie en formato `JSON`.
Puedes ver en el ejemplo de abajo cómo crear el archivo.
Una vez que el archivo esté ahí, la app debería cargar los datos la primera vez que abras el anime, o puedes deslizar hacia abajo para actualizar los detalles.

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
Si no quieres crear el archivo `details.json` a mano, puedes usar [este sitio web](https://aniyomi-local.netlify.app)
:::

## Editar los detalles de los episodios {#editing-episode-details}

Del mismo modo, los detalles de cada episodio se pueden personalizar con un archivo JSON.

Para personalizar los detalles, crea un archivo JSON llamado `episodes.json`.
Debe colocarse dentro de la carpeta **Anime**.
La estructura de este archivo JSON será una lista de objetos JSON.
Cada objeto JSON debe contener una clave `episode_number` y, de forma opcional, una clave `name`, `date_upload` o `scanlator`.

Este es un ejemplo:

```json
[
  {
    "episode_number": 1,
    "name": "Ep 1 - Good vs. Evil",
    "date_upload": "2023-01-26T00:00:00"
  },
  {
    "episode_number": 1.5,
    "name": "Ep 1.5 - Inori",
    "scanlator": "Ending"
  }
]
```
::: warning Para tu información
Como Nekoyomi usa la clave `episode_number` para asociar los episodios, el orden de los objetos JSON en la lista no importa.
:::

## Usar una imagen de portada personalizada {#using-a-custom-cover-image}

También puedes usar una imagen personalizada como portada de cada serie local.

Para ello, solo tienes que colocar el archivo de imagen, que debe llamarse `cover.jpg`, en la raíz de la carpeta del anime.
La app usará entonces tu imagen personalizada en el listado de la fuente local de anime.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
