---
title: Edição avançada
titleTemplate: Fonte local de anime - Guias
description: Edição avançada dos metadados do anime local para uma melhor organização da biblioteca.
---

# Edição avançada {#advanced-editing}
Edição avançada dos metadados do anime local para uma melhor organização da biblioteca.

## Editar os detalhes do anime local {#editing-local-anime-details}

É possível adicionar detalhes ao anime local.
Tal como no anime de outras fontes, pode adicionar informações sobre a série, como as etiquetas `author`, `artist`, `description` e `genre`.

Para importar detalhes juntamente com o seu anime local, tem de criar um ficheiro JSON com o nome `details.json`.
Este tem de ser colocado dentro da pasta **Anime**.
Este ficheiro contém os detalhes alargados sobre a série no formato `JSON`.
Pode ver no exemplo abaixo como construir o ficheiro.
Quando o ficheiro estiver no sítio, a aplicação deverá carregar os dados na primeira vez que abrir o anime, ou pode deslizar para baixo para atualizar os detalhes.

Pode copiar o exemplo seguinte e editar os detalhes conforme necessário:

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
Se não quiser criar o ficheiro `details.json` manualmente, pode usar [este site](https://aniyomi-local.netlify.app)
:::

## Editar os detalhes dos episódios {#editing-episode-details}

Da mesma forma, os detalhes de cada episódio podem ser personalizados com um ficheiro JSON.

Para personalizar os detalhes, crie um ficheiro JSON com o nome `episodes.json`.
Este tem de ser colocado dentro da pasta **Anime**.
A estrutura deste ficheiro JSON é uma lista de objetos JSON.
Cada objeto JSON tem de conter uma chave `episode_number` e, opcionalmente, uma chave `name`, `date_upload` ou `scanlator`.

Eis um exemplo:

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
::: warning Para sua informação
Como o Nekoyomi usa a chave `episode_number` para fazer corresponder os episódios, a ordem dos objetos JSON na lista não importa.
:::

## Usar uma imagem de capa personalizada {#using-a-custom-cover-image}

Também é possível usar uma imagem personalizada como capa de cada série local.

Para isso, basta colocar o ficheiro de imagem, que tem de se chamar `cover.jpg`, na raiz da pasta do anime.
A aplicação passa então a usar a sua imagem personalizada na lista da fonte local de anime.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
