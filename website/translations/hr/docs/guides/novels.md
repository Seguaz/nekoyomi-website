---
title: Light novele
titleTemplate: Vodiči
description: Kako dodati izvore novela, čitati light novele kao tekst i organizirati biblioteku novela u aplikaciji Nekoyomi.
---

# Light novele {#light-novels}

**Nekoyomi** light novele tretira kao zasebnu vrstu sadržaja, uz anime i mangu.
Novele imaju zasebnu biblioteku, zasebne kategorije i vlastite odjeljke u Aktualiziranjima i Povijesti, a otvaraju se u čitaču teksta napravljenom za duga čitanja.

## Prikaz kartice Novele {#show-the-novels-tab}

Nove i postojeće instalacije prema zadanim postavkama ne prikazuju karticu **Novele** u donjoj traci.
Dok je ne dodate, biblioteku novela možete otvoriti s kartice <nav to="main_more">.

Da biste je dodali u donju traku:

1. Idite na <nav to="appearance"> -> **Stil navigacije**.
1. Označite **Novele** i povucite je na željeno mjesto.

## Dodavanje izvora novela {#add-novel-sources}

Izvori novela dolaze iz repozitorija proširenja za novele, baš kao i izvori mange i animea.

1. Idite na <nav to="browse"> -> **Repozitoriji proširenja za novele**.
    > Možete i otvoriti karticu **Proširenja za novele** u <nav to="main_browse"> i dodirnuti gumb za dodavanje repozitorija.
1. Zalijepite URL repozitorija (obično završava s `index.min.json`).
1. Otvorite karticu **Proširenja za novele** u <nav to="main_browse"> i instalirajte proširenja koja želite.
1. Instalirani izvori pojavljuju se na kartici **Izvori novela**.

::: warning Format repozitorija
Nekoyomi koristi repozitorije novela u formatu **tsundoku / NovelSourcery** (`index.min.json` ili `index.pb`).
Repozitoriji izrađeni za druge aplikacije, poput Mangayomija ili LNReadera, koriste drukčiji format i ne mogu se dodati.
:::

::: tip
Radnja **Filtar** na karticama izvora i proširenja za novele prikazuje samo jezike novela.
:::

## Čitanje {#reading}

Novele se automatski otvaraju u čitaču teksta.
Pomičite se za čitanje unutar odjeljka i povucite prstom za prelazak između odjeljaka. Ilustracije poglavlja i naslovnice prikazuju se unutar teksta.
Poglavlje se označava kao pročitano kada dođete do kraja njegova teksta, a ne kada ga otvorite.

### Postavke čitača {#reader-settings}

Otvorite postavke čitača (gumb ⚙ u izborniku čitača) kako biste prilagodili tekst.

Na kartici **Modus čitanja** možete promijeniti:

- **Veličinu teksta**.
- **Font**: serif, sans ili mono.
- **Prored** i **Margine**.
- **Obostrano poravnanje teksta**.

Na kartici **Opće** možete odabrati boju pozadine, uključujući **Bež**, toplu pozadinu nalik papiru sa sepija tekstom.

### Automatsko pomicanje {#auto-scroll}

1. Dodirnite gumb ▶ **Automatsko pomicanje** u izborniku čitača.
1. Prilagodite brzinu pomoću opcije **Brzina automatskog pomicanja** na kartici **Modus čitanja** u postavkama čitača.

Dok je automatsko pomicanje aktivno, zaslon ostaje uključen.
Dodirnite zaslon da biste ga pauzirali. Povlačenje prstom pauzira ga samo na trenutak, nakon čega se nastavlja.
Kada poglavlje završi, nastavlja se u sljedeće, a zaustavlja se na kraju posljednjeg poglavlja.

## Preuzimanja {#downloads}

Poglavlja novela mogu se preuzimati kao i poglavlja mange, a preuzeta poglavlja mogu se čitati izvanmrežno.

## Lokalne novele {#local-novels}

Da biste čitali vlastite datoteke `.epub`, koristite **Izvor lokalnih novela** na kartici **Izvori novela**.

### Uvoz iz aplikacije {#importing-from-the-app}

1. Otvorite **Izvor lokalnih novela**.
1. Dodirnite gumb **Uvezi** na alatnoj traci.
1. Unesite naslov, zatim dodajte datoteke `.epub` (ili cijelu mapu) i potvrdite.

### Ručno dodavanje datoteka {#adding-files-manually}

Novele možete staviti i u mapu `localnovel` unutar lokacije pohrane (npr. `/Nekoyomi/localnovel/`), s po jednom mapom za svaku novelu:

```
Nekoyomi/
└── localnovel/
    └── Novel title/
        ├── Volume 1.epub
        └── Volume 2.epub
```

Epub datoteke u izvoru lokalnih novela smatraju se novelama: idu u biblioteku, aktualiziranja i povijest novela te se otvaraju u čitaču teksta.

## Organiziranje novela {#organizing-your-novels}

- **Kategorije:** kategorije novela odvojene su od kategorija mange. Upravljajte njima u <nav to="categories"> -> **Novele**.
- **Postavke biblioteke:** filtri, filtri oznaka, grupiranje, prikvačivanje, broj stupaca i [prilagođene serije](/docs/faq/library#how-do-i-group-several-entries-into-one-series) rade isto kao u biblioteci mange, ali se spremaju zasebno.
- **Aktualiziranja i povijest:** novele imaju vlastitu podkarticu **Novele** u Aktualiziranjima i Povijesti.
- **Aktualiziranja biblioteke:** osvježavanje biblioteke novela aktualizira samo novele. Da biste odabrali koje su kategorije novela uključene u automatska aktualiziranja ili isključene iz njih, idite na <nav to="library">.
- **Migracija:** koristite karticu **Migracija novela** u <nav to="main_browse">. Novele se uparuju samo s izvorima novela.
- **Sigurnosne kopije:** novele i njihove kategorije uključene su u vaše sigurnosne kopije.
