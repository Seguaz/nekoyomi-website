---
title: Pokročilé úpravy
titleTemplate: Lokální zdroj - Návody
description: Pokročilé úpravy metadat lokálních sérií pro lepší uspořádání knihovny.
---

# Pokročilé úpravy {#advanced-editing}
Pokročilé úpravy metadat lokálních sérií pro lepší uspořádání knihovny.

## Úprava podrobností lokální série {#editing-local-series-details}

K lokálním sériím můžete přidat podrobnosti.
Stejně jako u sérií z jiných zdrojů můžete o sérii doplnit informace, jako jsou štítky `author`, `artist`, `description` a `genre`.

Chcete-li spolu s lokální sérií importovat i podrobnosti, musíte vytvořit soubor JSON s názvem `details.json`.
Musí být umístěn ve složce **série**.
Tento soubor bude obsahovat rozšířené podrobnosti o sérii ve formátu `JSON`.
Jak soubor sestavit, ukazuje příklad níže.
Jakmile je soubor na místě, aplikace by měla data načíst při prvním otevření série, případně můžete podrobnosti obnovit stažením dolů.

Následující příklad si můžete zkopírovat a podrobnosti podle potřeby upravit:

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
Pokud nechcete soubor `details.json` vytvářet ručně, můžete použít aplikaci pro Android [Koguma](https://github.com/ghostbear/koguma/releases/latest) nebo [tento web](https://aniyomi-local.netlify.app/manga)
:::

## Úprava podrobností kapitol {#editing-chapter-details}

Podobně lze pomocí souboru JSON přizpůsobit i podrobnosti jednotlivých kapitol.

Chcete-li podrobnosti přizpůsobit, vytvořte soubor JSON s názvem `chapters.json`.
Musí být umístěn ve složce **série**.
Struktura tohoto souboru JSON bude seznam objektů JSON.
Každý objekt JSON musí obsahovat klíč `chapter_number` a volitelně klíč `name`, `date_upload` nebo `scanlator`.

Příklad:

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
::: warning Pro vaši informaci
Protože Nekoyomi páruje kapitoly podle klíče `chapter_number`, na pořadí objektů JSON v seznamu nezáleží.
:::

## Použití vlastního obrázku obalu {#using-a-custom-cover-image}

Pro každou lokální sérii můžete jako obal použít i vlastní obrázek.

Stačí do kořene složky série vložit soubor obrázku, který musí mít název `cover.jpg`.
Aplikace pak váš vlastní obrázek použije v seznamu lokálního zdroje.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
