---
title: Praćenje
titleTemplate: Vodiči
description: Praćenje vam pomaže pratiti biblioteku pomoću različitih online servisa.
---

# Praćenje {#tracking}
Praćenje vam pomaže automatski slati pročitana poglavlja podržanim servisima za praćenje, tako da online možete pratiti što ste i kada pročitali.

## Servisi {#services}

[MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [MangaUpdates](https://www.mangaupdates.com/), [Shikimori](https://shikimori.one/), [Bangumi](https://bangumi.tv/) i [Kitsu](https://kitsu.io/).

- Praćenje se ručno postavlja za svaki unos.
- Morate pogledati određeni postotak epizode (postavljen u postavkama playera) da bi se epizoda označila kao pogledana i pratila ili pročitati posljednju stranicu poglavlja da bi se poglavlje označilo kao pročitano i pratilo.
- Poglavlja/epizode postavljate dodirivanjem ili povlačenjem brojača.
- Napredak ostvaren izvanmrežno sinkronizira se kada ste ponovno na mreži.
- Datum početka postavlja se automatski.
- Status dovršenosti aktualizira se automatski.
- Praćenje je jednosmjerno: **Nekoyomi -> servis za praćenje**.

## Napredni servisi {#enhanced-services}

::::tabs
==Komga
- Nije potrebna zasebna prijava.
- Automatsko praćenje.
- Radi samo s izvorima **Komga**.
- Dvosmjerna sinkronizacija za lokalna poglavlja.
- Ručno pročitana poglavlja sinkroniziraju se s odgodom.
- Automatsko praćenje pri dodavanju u biblioteku: <nav to="tracking">.

> Saznajte kako ga postaviti na web-stranici [Komga](https://komga.org/).
==Kavita
> Saznajte kako ga postaviti na web-stranici [Kavita](https://www.kavitareader.com/).
==Suwayomi
> Saznajte kako ga postaviti na web-stranici [Suwayomi](https://suwayomi.org/).
::::

## Light novele {#light-novels}

I novele imaju gumb **Praćenje** te koriste iste servise za praćenje kao i manga.
Međutim, većina servisa za praćenje izostavlja light novele iz rezultata pretraživanja, pa možda nećete pronaći novelu koju čitate.

## Opća pitanja {#general-questions}

### Kako se prijaviti u servise za praćenje? {#how-do-i-log-in-to-trackers}
1. Idite na <nav to="tracking">.
1. Dodirnite željeni servis za praćenje kako biste započeli prijavu.

### Kako postaviti praćenje za svaku seriju? {#how-do-i-set-up-tracking-for-each-series}
1. Otvorite seriju.
1. Dodirnite **Praćenje**.
1. Dodirnite **Dodaj praćenje** za željeni servis.

::: tip
Ako nema podudaranja, možete promijeniti i upit za pretraživanje.
:::

### Kako se prijaviti u Kitsu? {#how-do-i-log-in-with-kitsu}
Da biste se prijavili u Kitsu, kao korisničko ime morate koristiti svoju adresu e-pošte.

### Ne možete pronaći seriju na MyAnimeListu? {#can-t-find-a-series-on-myanimelist}
Ako seriju ne možete pronaći po nazivu, potražite je na MyAnimeListu, a zatim je potražite u aplikaciji **Nekoyomi** u sljedećem formatu: `id:<id from series URL>`.

Seriju možete potražiti i na popisu u svom MAL profilu tako da pretražujete u sljedećem formatu: `my:<series name>`.

::: warning Na znanje
Povezani GitHub issue: [#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### Pronalaženje praćenih/nepraćenih serija u biblioteci {#finding-tracked-untracked-series-in-your-library}
Idite na <nav to="main_library">, zatim **Filtar (gore desno) -> kartica Filtar**, a zatim **uključite/isključite Praćeno**.
Ako ste prijavljeni u više servisa za praćenje, uključite ili isključite servis koji želite uključiti ili isključiti.
