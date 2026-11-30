---
title: Napredno uređivanje
titleTemplate: Lokalni izvor animea - Vodiči
description: Napredno uređivanje metapodataka lokalnog animea za bolju organizaciju biblioteke.
---

# Napredno uređivanje {#advanced-editing}
Napredno uređivanje metapodataka lokalnog animea za bolju organizaciju biblioteke.

## Uređivanje pojedinosti lokalnog animea {#editing-local-anime-details}

Lokalnom animeu moguće je dodati pojedinosti.
Kao i kod animea iz drugih izvora, dodajete informacije o seriji, poput oznaka `author`, `artist`, `description` i `genre`.

Da biste uz lokalni anime uvezli i pojedinosti, morate stvoriti JSON datoteku pod nazivom `details.json`.
Mora se nalaziti unutar mape **animea**.
Ova će datoteka sadržavati proširene pojedinosti o seriji u formatu `JSON`.
U primjeru u nastavku možete vidjeti kako izraditi datoteku.
Kada je datoteka na mjestu, aplikacija bi trebala učitati podatke kada prvi put otvorite anime, a pojedinosti možete osvježiti i povlačenjem prema dolje.

Možete kopirati sljedeći primjer i urediti pojedinosti po potrebi:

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
Ako ne želite ručno stvarati datoteku `details.json`, možete koristiti [ovu web-stranicu](https://aniyomi-local.netlify.app)
:::

## Uređivanje pojedinosti epizoda {#editing-episode-details}

Slično tome, pojedinosti svake epizode mogu se prilagoditi pomoću JSON datoteke.

Da biste prilagodili pojedinosti, stvorite JSON datoteku pod nazivom `episodes.json`.
Mora se nalaziti unutar mape **animea**.
Struktura ove JSON datoteke bit će popis JSON objekata.
Svaki JSON objekt mora sadržavati ključ `episode_number`, a po želji i ključ `name`, `date_upload` ili `scanlator`.

Primjer:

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
::: warning Na znanje
Budući da Nekoyomi koristi ključ `episode_number` za uparivanje epizoda, redoslijed JSON objekata na popisu nije važan.
:::

## Korištenje prilagođene naslovnice {#using-a-custom-cover-image}

Za svaku lokalnu seriju moguće je kao naslovnicu koristiti i prilagođenu sliku.

Da biste to učinili, samo stavite slikovnu datoteku, koja se mora zvati `cover.jpg`, u korijen mape animea.
Aplikacija će tada koristiti vašu prilagođenu sliku na popisu lokalnog izvora animea.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
