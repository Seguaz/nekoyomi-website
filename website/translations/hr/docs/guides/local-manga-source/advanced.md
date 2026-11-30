---
title: Napredno uređivanje
titleTemplate: Lokalni izvor - Vodiči
description: Napredno uređivanje metapodataka lokalnih serija za bolju organizaciju biblioteke.
---

# Napredno uređivanje {#advanced-editing}
Napredno uređivanje metapodataka lokalnih serija za bolju organizaciju biblioteke.

## Uređivanje pojedinosti lokalnih serija {#editing-local-series-details}

Lokalnim serijama moguće je dodati pojedinosti.
Kao i kod serija iz drugih izvora, dodajete informacije o seriji, poput oznaka `author`, `artist`, `description` i `genre`.

Da biste uz lokalnu seriju uvezli i pojedinosti, morate stvoriti JSON datoteku pod nazivom `details.json`.
Mora se nalaziti unutar mape **serije**.
Ova će datoteka sadržavati proširene pojedinosti o seriji u formatu `JSON`.
U primjeru u nastavku možete vidjeti kako izraditi datoteku.
Kada je datoteka na mjestu, aplikacija bi trebala učitati podatke kada prvi put otvorite seriju, a pojedinosti možete osvježiti i povlačenjem prema dolje.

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
Ako ne želite ručno stvarati datoteku `details.json`, možete koristiti Android aplikaciju [Koguma](https://github.com/ghostbear/koguma/releases/latest) ili [ovu web-stranicu](https://aniyomi-local.netlify.app/manga)
:::

## Uređivanje pojedinosti poglavlja {#editing-chapter-details}

Slično tome, pojedinosti svakog poglavlja mogu se prilagoditi pomoću JSON datoteke.

Da biste prilagodili pojedinosti, stvorite JSON datoteku pod nazivom `chapters.json`.
Mora se nalaziti unutar mape **serije**.
Struktura ove JSON datoteke bit će popis JSON objekata.
Svaki JSON objekt mora sadržavati ključ `chapter_number`, a po želji i ključ `name`, `date_upload` ili `scanlator`.

Primjer:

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
::: warning Na znanje
Budući da Nekoyomi koristi ključ `chapter_number` za uparivanje poglavlja, redoslijed JSON objekata na popisu nije važan.
:::

## Korištenje prilagođene naslovnice {#using-a-custom-cover-image}

Za svaku lokalnu seriju moguće je kao naslovnicu koristiti i prilagođenu sliku.

Da biste to učinili, samo stavite slikovnu datoteku, koja se mora zvati `cover.jpg`, u korijen mape serije.
Aplikacija će tada koristiti vašu prilagođenu sliku na popisu lokalnog izvora.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
