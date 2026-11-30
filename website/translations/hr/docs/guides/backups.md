---
title: Sigurnosne kopije
titleTemplate: Vodiči
description: Sigurnosne kopije pomažu vam da ne izgubite biblioteku ako se nešto dogodi.
---

# Sigurnosne kopije {#backups}

Sigurnosne kopije u aplikaciji **Nekoyomi** kompatibilne su između različitih verzija aplikacije.

::: tip Kako stvoriti sigurnosnu kopiju
1. Idite na <nav to="data-and-storage">.
1. Odaberite **Stvori sigurnosnu kopiju** i odaberite lokaciju za spremanje.

![Sigurnosno kopiranje i obnova](/docs/guides/backups/backup.light.webp#light =414x194)

![Sigurnosno kopiranje i obnova](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## Općenito o sigurnosnim kopijama {#general-backup-details}

### Što je uključeno u sigurnosnu kopiju? {#what-s-included-in-a-backup}
- **Naslovi** (anime, manga i novele)
- **Kategorije**, uključujući kategorije novela
- **Pogledane epizode / pročitana poglavlja** za naslove u biblioteci
- **Broj gledanja / broj čitanja**
- **Postavke praćenja**
- **Povijest gledanja/čitanja**
- **Informacije o seriji**
  - Autor, ilustrator, datum dodavanja u biblioteku, odabrani preglednik, trajanje čitanja itd.
- Korištena **proširenja**
- **Postavke**, uključujući postavke aplikacije i postavke pojedinih izvora

### Što NIJE uključeno u sigurnosnu kopiju? {#what-s-not-included-in-a-backup}
- **Povijest gledanja/čitanja** naslova koji NISU u biblioteci
- **Preuzete** epizode/poglavlja, uključujući epizode/poglavlja iz [lokalnog izvora](/docs/faq/browse/local-source.md)
- **Prilagođene naslovnice**

## Obnova sigurnosne kopije {#restoring-a-backup}
Sigurnosnu kopiju možete obnoviti putem postavki "Podaci i spremište".

Kako bi obnova protekla bez problema, ne zaboravite:

1. Prijaviti se u servise za praćenje koje ste prije koristili.
1. Preuzeti sva proširenja koja ste koristili u sigurnosnoj kopiji.

Prije početka uvoza odabrane sigurnosne kopije aplikacija će korisnika podsjetiti na to.

### Prijenos preuzimanja na novu instalaciju {#transferring-downloads-to-a-new-installation}
Preuzete epizode/poglavlja serija možete prenijeti s jedne verzije aplikacije **Nekoyomi** na drugu
tako da ispravno odredite lokaciju preuzimanja.

## Preporuke za sigurnosne kopije {#suggestions-for-backups}

### Omogućavanje automatskih sigurnosnih kopija {#enabling-automatic-backups}
Toplo preporučujemo da omogućite automatske sigurnosne kopije kako biste se mogli oporaviti u slučaju bilo kakvih problema.

::: tip Kako omogućiti automatske sigurnosne kopije
1. Idite na <nav to="data-and-storage">.
1. Postavite **Učestalost automatskog spremanja sigurnosnih kopija** kako biste zakazali automatske sigurnosne kopije.
Tako se možete oporaviti i od ozbiljnih kvarova.

![Automatske sigurnosne kopije](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![Automatske sigurnosne kopije](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### Sinkronizacija sigurnosnih kopija s vanjskim servisima u oblaku {#syncing-backups-with-external-cloud-services}
Sinkronizacija između uređaja trenutačno nije dostupna u aplikaciji **Nekoyomi**, ali korisnici mogu koristiti
[Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)
kako bi automatski sinkronizirali datoteke sigurnosnih kopija s Driveom slijedeći ove korake:

1. Instalirajte aplikaciju s gornje poveznice
2. Omogućite [automatske sigurnosne kopije](/docs/guides/backups#enabling-automatic-backups) i postavite željenu učestalost i lokaciju pohrane.
3. Preuzmite najnoviju sigurnosnu kopiju s Google Drivea i obnovite je na bilo kojem uređaju

Korisnici koji poznaju [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
ili [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) mogu na sličan način postaviti automatsku sinkronizaciju sigurnosnih kopija.

## Dodatne informacije za forkove {#additional-information-for-forks}

::: warning
U ovom se odjeljku iznose neke dodatne pojedinosti o forkovima (alternativnim verzijama aplikacije).
:::

**Nekoyomi**, **Aniyomi**, **Mihon** i većina njihovih forkova podržavaju format `.tachibk`/`.proto.gz` za sigurnosno kopiranje i obnovu biblioteke.

Osim toga, neki forkovi imaju posebna ograničenja u vezi s obnovom sigurnosnih kopija:

- Svi forkovi imaju vlastite postavke i promjene koje se mogu spremiti u sigurnosne kopije.
  Takve se postavke ne obnavljaju u aplikaciji **Nekoyomi** i izgubit će se pri izradi nove sigurnosne kopije.
- Novele i kategorije novela značajka su aplikacije **Nekoyomi**, pa ih druge aplikacije ne mogu obnoviti kao novele.

Imajte na umu ta ograničenja kada radite sa sigurnosnim kopijama u različitim forkovima aplikacija **Aniyomi** i **Mihon**.
