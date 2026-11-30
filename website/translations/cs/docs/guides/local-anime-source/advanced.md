---
title: Pokročilé úpravy
titleTemplate: Lokální zdroj anime - Návody
description: Pokročilé úpravy metadat lokálního anime pro lepší uspořádání knihovny.
---

# Pokročilé úpravy {#advanced-editing}
Pokročilé úpravy metadat lokálního anime pro lepší uspořádání knihovny.

## Úprava podrobností lokálního anime {#editing-local-anime-details}

K lokálnímu anime můžete přidat podrobnosti.
Stejně jako u anime z jiných zdrojů můžete o sérii doplnit informace, jako jsou štítky `author`, `artist`, `description` a `genre`.

Chcete-li spolu s lokálním anime importovat i podrobnosti, musíte vytvořit soubor JSON s názvem `details.json`.
Musí být umístěn ve složce **Anime**.
Tento soubor bude obsahovat rozšířené podrobnosti o sérii ve formátu `JSON`.
Jak soubor sestavit, ukazuje příklad níže.
Jakmile je soubor na místě, aplikace by měla data načíst při prvním otevření anime, případně můžete podrobnosti obnovit stažením dolů.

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
Pokud nechcete soubor `details.json` vytvářet ručně, můžete použít [tento web](https://aniyomi-local.netlify.app)
:::

## Úprava podrobností epizod {#editing-episode-details}

Podobně lze pomocí souboru JSON přizpůsobit i podrobnosti jednotlivých epizod.

Chcete-li podrobnosti přizpůsobit, vytvořte soubor JSON s názvem `episodes.json`.
Musí být umístěn ve složce **Anime**.
Struktura tohoto souboru JSON bude seznam objektů JSON.
Každý objekt JSON musí obsahovat klíč `episode_number` a volitelně klíč `name`, `date_upload` nebo `scanlator`.

Příklad:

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
::: warning Pro vaši informaci
Protože Nekoyomi páruje epizody podle klíče `episode_number`, na pořadí objektů JSON v seznamu nezáleží.
:::

## Použití vlastního obrázku obalu {#using-a-custom-cover-image}

Pro každou lokální sérii můžete jako obal použít i vlastní obrázek.

Stačí do kořene složky anime vložit soubor obrázku, který musí mít název `cover.jpg`.
Aplikace pak váš vlastní obrázek použije v seznamu lokálního zdroje anime.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
