---
title: Edição avançada
titleTemplate: Fonte local - Guias
description: Edição avançada dos metadados das séries locais para uma melhor organização da biblioteca.
---

# Edição avançada {#advanced-editing}
Edição avançada dos metadados das séries locais para uma melhor organização da biblioteca.

## Editar os detalhes das séries locais {#editing-local-series-details}

É possível adicionar detalhes às séries locais.
Tal como nas séries de outras fontes, pode adicionar informações sobre a série, como as etiquetas `author`, `artist`, `description` e `genre`.

Para importar detalhes juntamente com as suas séries locais, tem de criar um ficheiro JSON com o nome `details.json`.
Este tem de ser colocado dentro da pasta **Series**.
Este ficheiro contém os detalhes alargados sobre a série no formato `JSON`.
Pode ver no exemplo abaixo como construir o ficheiro.
Quando o ficheiro estiver no sítio, a aplicação deverá carregar os dados na primeira vez que abrir a série, ou pode deslizar para baixo para atualizar os detalhes.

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
Se não quiser criar o ficheiro `details.json` manualmente, pode usar a aplicação Android [Koguma](https://github.com/ghostbear/koguma/releases/latest) ou [este site](https://aniyomi-local.netlify.app/manga)
:::

## Editar os detalhes dos capítulos {#editing-chapter-details}

Da mesma forma, os detalhes de cada capítulo podem ser personalizados com um ficheiro JSON.

Para personalizar os detalhes, crie um ficheiro JSON com o nome `chapters.json`.
Este tem de ser colocado dentro da pasta **Series**.
A estrutura deste ficheiro JSON é uma lista de objetos JSON.
Cada objeto JSON tem de conter uma chave `chapter_number` e, opcionalmente, uma chave `name`, `date_upload` ou `scanlator`.

Eis um exemplo:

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
::: warning Para sua informação
Como o Nekoyomi usa a chave `chapter_number` para fazer corresponder os capítulos, a ordem dos objetos JSON na lista não importa.
:::

## Usar uma imagem de capa personalizada {#using-a-custom-cover-image}

Também é possível usar uma imagem personalizada como capa de cada série local.

Para isso, basta colocar o ficheiro de imagem, que tem de se chamar `cover.jpg`, na raiz da pasta da série.
A aplicação passa então a usar a sua imagem personalizada na lista da fonte local.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
