---
title: Postavke gesta
titleTemplate: Postavke playera
description: Postavke gesta za video player.
---

# Geste {#gestures}

Ovaj odjeljak obuhvaća postavke gesta.

## Klizači {#sliders}

### Aktiviraj geste za glasnoću i svjetlinu <Badge text="Uključeno" type="info" /> {#enable-volume-and-brightness-gestures}

Opcija za uključivanje klizača glasnoće i svjetline pri povlačenju prstom gore ili dolje po playeru.

### Zamijeni klizač za glasnoću i svjetlinu <Badge text="Isključeno" type="info" /> {#swap-volume-and-brightness-slider}

Opcija za zamjenu klizača. Standardno (isključeno) povlačenje na desnoj strani mijenja glasnoću, a povlačenje na lijevoj strani svjetlinu.

## Prematanje {#seeking}

### Aktiviraj geste za vodoravno prematanje <Badge text="Uključeno" type="info" /> {#enable-horizontal-seek-gesture}

Ova opcija uključuje ili isključuje gestu vodoravnog premotavanja, koja vam omogućuje premotavanje videa povlačenjem prstom lijevo ili desno po playeru.

### Prikaži traku prematanja tijekom prematanja <Badge text="Isključeno" type="info" /> {#show-seekbar-when-seeking}

Samo po sebi razumljivo.

### Standardno vrijeme preskakanja uvoda <Badge text="85s" type="info" /> {#default-skip-intro-length}

Standardna duljina uvoda. Dodirnite da biste odabrali vrijednost između 1 i 255 sekundi. Postavljanjem ove vrijednosti na 0 gumb +85s standardno se isključuje za sve anime.

### Dodirni dvaput za preskakanje vremena <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Dvostrukim dodirom lijevog ili desnog dijela playera video se premotava unatrag odnosno unaprijed za odabrano vrijeme.

### Aktiviraj točno prematanje <Badge text="Isključeno" type="info" /> {#enable-precise-seeking}

Kada je uključeno, premotavanje se neće usmjeravati na ključne sličice, pa je sporije, ali točnije. To može negativno utjecati na performanse.

### Aktiviraj AniSkip <Badge text="Isključeno" type="info" /> {#enable-aniskip}

AniSkip je funkcija osmišljena za automatsko preskakanje uvodnih i završnih dijelova epizode.

::: warning Imajte na umu
Da bi AniSkip radio, unos mora biti praćen putem AniList ili MyAnimeList.
:::

### Aktiviraj automatsko preskakanje <Badge text="Isključeno" type="info" /> {#enable-auto-skip}

Kada je uključeno, svi uvodi i završeci automatski se preskaču.

### Aktiviraj stil Netflixa <Badge text="Isključeno" type="info" /> {#enable-netflix-style}

Kada je uključeno, pri dolasku do uvoda ili završetka prikazuje se obavijest s preostalim vremenom do preskakanja, tijekom kojeg korisnik može odlučiti da ga ne preskoči.

### Gumb za istek vremena <Badge text="5s" type="info" /> {#button-timeout}

Vrijeme koje prođe prije preskakanja uvoda ili završetka kada je uključen **stil Netflixa**.

## Pritisak i držanje {#press-and-hold}

### Brzina pri držanju <Badge text="Uključeno" type="info" /> {#hold-speed}

Pritisnite i držite video za reprodukciju brzinom 2x, a zatim povucite prstom lijevo ili desno da biste promijenili brzinu (od 0.25x do 4x). Otpustite za povratak na normalnu brzinu.

## Dvostruki dodir {#double-tap}

Promijenite što radi dvostruki dodir na svakom području playera. Ako je postavljeno **Prilagođeno**, lijevo područje šalje kod tipke `0x10001`, središnje šalje kod tipke `0x10002`, a desno šalje kod tipke `0x10003`.

## Kontrole za medije {#media-controls}

Promijenite što rade kontrole za medije. Ako je postavljeno **Prilagođeno**, prethodno šalje kod tipke `0x10004`, reprodukcija/pauza šalje kod tipke `0x10005`, a sljedeće šalje kod tipke `0x10006`.
