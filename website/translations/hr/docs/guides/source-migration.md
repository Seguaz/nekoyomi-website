---
title: Migracija izvora
titleTemplate: Vodiči
description: Migracija je postupak premještanja serija između izvora bez gubitka napretka.
---

# Migracija izvora {#source-migration}
Migracija je postupak premještanja serija između izvora bez gubitka napretka. Najčešće se koristi kada izvor više nije dostupan ili je neki drugi izvor ažurniji.

::: warning
Uvijek imajte sigurnosnu kopiju za slučaj da se dogodi nešto neočekivano.
:::

::: danger
Preuzete epizode/poglavlja ne prenose se migracijom.

Migracije serija s preuzetim epizodama/poglavljima mogu ostaviti preuzimanja za sobom.
Morat ćete ih ručno ukloniti pomoću upravitelja datoteka.
:::

## Vodič za migraciju {#migration-guide}

::::tabs
==Nekoyomi
### Migracija iz serije {#migrating-from-series}

1. Otvorite **seriju** u svojoj biblioteci.
1. Dodirnite **Više opcija** -> **Migriraj**.
    > **Nekoyomi** će provesti globalnu pretragu svih izvora koje ste instalirali i omogućili.
1. Odaberite **izvore** koje želite pretražiti i _na_ koje želite migrirati te dodirnite strelicu u donjem desnom kutu.
1. Pričekajte da se serija pronađe, odaberite _gotovo_ u gornjem desnom kutu i to je to.

    > Ako serija nije pronađena ili je pogrešna, možete je ručno potražiti dodirom na Više opcija -> **Ručno pretraži**

### Migracija iz izvora {#migrating-from-source}

1. Dodirnite Pretraži na donjoj navigacijskoj traci.
1. Otvorite karticu **Migriraj anime**, **Migriraj manga** ili **Migracija novela** na vrhu.
1. Odaberite **izvor** _s_ kojeg želite migrirati.
1. Dodirnite **seriju** koju želite migrirati _s_ tog **izvora**.

    > **Nekoyomi** će provesti globalnu pretragu svih izvora koje ste instalirali i omogućili.
1. Odaberite **izvor** _na_ koji želite migrirati dodirom na sličicu **serije**.
1. Odaberite koje podatke želite prenijeti i to je to.

### Migracija više serija odjednom {#migrating-several-series-at-once}

1. Dodirnite Pretraži na donjoj navigacijskoj traci i otvorite karticu **Migriraj anime**, **Migriraj manga** ili **Migracija novela**.
1. Odaberite **izvor** _s_ kojeg želite migrirati.
1. Dugo pritisnite **seriju** da biste započeli odabir, a zatim dodirnite ostale serije koje želite migrirati (ili upotrijebite **Odaberi sve**).
1. Dodirnite strelicu **Migriraj** na alatnoj traci. **Nekoyomi** pretražuje vaše izvore za svaku seriju i prikazuje najbolje pronađeno podudaranje.
1. Pregledajte rezultate. Dodirnite izbornik <nav to="overflow"> na bilo kojoj kartici kako biste ručno odabrali drugo podudaranje ili preskočili tu seriju.
1. Dodirnite **Migriraj sve**.
1. U prozoru **Odaberi podatke koje želiš uključiti** odaberite što želite prenijeti (poput opcija **Poglavlja** ili **Epizode**, **Kategorije** i **Prilagođena naslovnica**) te želite li opcijom **Izbriši preuzete** ukloniti preuzete datoteke stare serije.
1. Dodirnite **Migracija** da biste zamijenili staru seriju ili **Kopiraj** da biste zadržali obje.

::::

## Prioritet izvora {#source-priority}

Možete odabrati redoslijed kojim se izvori pretražuju tijekom migracije.

1. Na zaslonu migracije otvorite **Prioritet izvora**.
1. Povucite željene izvore na vrh. Podudaranja se najprije traže ondje, a zatim u ostalima.
1. Odznačite izvor da biste ga preskočili, a pomoću oznaka jezika prikažite samo izvore na određenom jeziku.

Isti redoslijed koristi i [automatski prelazak na drugi izvor](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback) u video playeru.

::: tip
Migracija poštuje vrste sadržaja: novele se uparuju samo s izvorima novela, a manga samo s izvorima mange.
:::
