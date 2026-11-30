---
title: Preuzimanja
titleTemplate: Često postavljana pitanja
description: Često postavljana pitanja o preuzimanjima.
---

# Preuzimanja {#downloads}
Često postavljana pitanja o preuzimanjima.

## Kako preuzeti više poglavlja/epizoda ili serija istodobno? {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
Aplikacija ne podržava paralelna preuzimanja iz jednog izvora kako bi se spriječile moguće IP zabrane zbog prevelikog broja zahtjeva.
Iako to može utjecati na brzinu, bolje je nego da izvor postane nedostupan.

Imajte na umu da Nekoyomi paralelno preuzima iz najviše pet različitih izvora.

## Zašto su mi se preuzimanja zaustavila na pola? {#why-did-my-downloads-stop-midway}
Preuzimanja koja se zaustave na pola mogu biti povezana s problemima s mrežnom vezom ili s izvorom.
**Nekoyomi** će vas obavijestima upozoriti na pogreške do kojih dođe tijekom preuzimanja.

Ako izgubite vezu, preuzimanja se pauziraju i sama nastavljaju kada se veza vrati.

## Kako vidjeti koliko prostora zauzimaju moja preuzimanja? {#how-can-i-see-how-much-space-my-downloads-use}
Uključite **Prikaži veličinu preuzimanja** u <nav to="appearance"> kako biste na popisu vidjeli veličinu svakog preuzetog poglavlja ili epizode na disku.

## Zašto ne vidim svoja preuzimanja? {#why-can-t-i-see-my-downloads}
Preuzimanja možda neće biti prepoznata zbog više čimbenika:

* Lokacija preuzimanja nije dostupna.
  > Ako koristite SD karticu, provjerite je li ispravno prepoznata.
* Promijenjen je naziv izvora.
  > Preimenujte mapu izvora tako da odgovara novom nazivu.
* Izvor je promijenio naslov serije.
  > Prilagodite naziv mape novom naslovu.
* Aplikacija nije primijetila datoteke koje ste sami premjestili.
  > Idite na <nav to="data-and-storage"> i dodirnite **Ponovo indeksiraj preuzimanja**.

## Mogu li preuzimati novele? {#can-i-download-novels}
Da. Poglavlja novela iz proširenja mogu se preuzeti i čitati izvanmrežno u čitaču teksta.
Prikazuju se na kartici **Manga** u redu čekanja za preuzimanje. Spremaju se kao tekst, pa se opcija **Spremi kao CBZ arhivu** na njih ne odnosi.

## Kako upravljati onim što se preuzima? {#how-do-i-manage-what-s-downloading}
Idite na <nav to="download-queue"> kako biste upravljali preuzimanjima u redu čekanja.

Sve stavke otkažite dodirom na gumb **Više opcija** pokraj poglavlja serije ili u gornjem desnom kutu.

Da biste promijenili redoslijed u redu čekanja, dugo pritisnite i povucite ikonu `=` pokraj stavke u redu.

## Mogu li koristiti i internu pohranu i vanjsku SD karticu? {#can-i-use-both-internal-storage-and-external-sd-card-storage}
Ne, morate odabrati jednu lokaciju. Interna pohrana radi bolje od vanjskih SD kartica.

## Zašto se u galeriji fotografija na uređaju nalaze sličice serija i epizode? {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
**Nekoyomi** prema zadanim postavkama pomoću datoteke `.nomedia` obično sprječava da se slike/videozapisi serija iz preuzimanja pojavljuju u galeriji fotografija na uređaju.
Međutim, u nekim slučajevima to možda neće raditi kako je predviđeno.

Brzo rješenje je da sami stvorite datoteku `.nomedia`, nazovete je upravo tako i stavite je u mapu za preuzimanja. Ako se problem odnosi na lokalni izvor, stavite datoteku `.nomedia` u odgovarajuću lokalnu mapu.
