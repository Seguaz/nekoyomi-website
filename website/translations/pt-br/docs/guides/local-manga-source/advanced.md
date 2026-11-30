---
title: Edição avançada
titleTemplate: Fonte local - Guias
description: Edição avançada de metadados de séries locais para organizar melhor a biblioteca.
---

# Edição avançada {#advanced-editing}
Edição avançada de metadados de séries locais para organizar melhor a biblioteca.

## Editando os detalhes de séries locais {#editing-local-series-details}

É possível adicionar detalhes às séries locais.
Assim como nas séries de outras fontes, você pode adicionar informações sobre a série, como as tags `author`, `artist`, `description` e `genre`.

Para importar detalhes junto com sua série local, você precisa criar um arquivo JSON com o nome `details.json`.
Ele deve ficar dentro da pasta da **Série**.
Esse arquivo conterá os detalhes completos da série no formato `JSON`.
Veja no exemplo abaixo como montar o arquivo.
Quando o arquivo estiver no lugar, o app deve carregar os dados na primeira vez que você abrir a série, ou você pode puxar a tela para baixo para atualizar os detalhes.

Você pode copiar o exemplo a seguir e editar os detalhes conforme necessário:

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
Se não quiser criar o arquivo `details.json` manualmente, você pode usar o app para Android [Koguma](https://github.com/ghostbear/koguma/releases/latest) ou [este site](https://aniyomi-local.netlify.app/manga)
:::

## Editando os detalhes dos capítulos {#editing-chapter-details}

Da mesma forma, os detalhes de cada capítulo podem ser personalizados com um arquivo JSON.

Para personalizar os detalhes, crie um arquivo JSON com o nome `chapters.json`.
Ele deve ficar dentro da pasta da **Série**.
A estrutura desse arquivo JSON será uma lista de objetos JSON.
Cada objeto JSON deve conter uma chave `chapter_number` e, opcionalmente, uma chave `name`, `date_upload` ou `scanlator`.

Veja um exemplo:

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
Como o Nekoyomi usa a chave `chapter_number` para identificar os capítulos, a ordem dos objetos JSON na lista não importa.
:::

## Usando uma imagem de capa personalizada {#using-a-custom-cover-image}

Também é possível usar uma imagem personalizada como capa de cada série local.

Para isso, basta colocar o arquivo de imagem, que precisa se chamar `cover.jpg`, na raiz da pasta da série.
O app passará a usar sua imagem personalizada na listagem da fonte local.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
