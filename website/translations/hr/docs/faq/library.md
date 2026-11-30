---
title: Biblioteka
titleTemplate: Često postavljana pitanja
description: Često postavljana pitanja o biblioteci.
---

# Biblioteka {#library}
Često postavljana pitanja o biblioteci.

## Zašto globalno aktualiziranje preskače unose? {#why-is-global-update-skipping-entries}
Aplikacija prema zadanim postavkama preskače aktualiziranje unosa koji ispunjavaju sljedeće uvjete:

* Imaju nepogledane epizode/nepročitana poglavlja
* Još nisu započeti
* Imaju status "**Završeno**"
* Još se ne očekuju nova poglavlja

Ova pravila vrijede samo za automatska aktualiziranja, a ne i za osvježavanje koje sami pokrenete.

Ovaj pristup sprječava nepotrebno opterećenje koje bi moglo navesti izvore da uvedu mjere protiv aplikacije **Nekoyomi**.
Za unose koji se rijetko ili nikad ne aktualiziraju razmislite o korištenju kategorija i njihovom isključivanju iz aktualiziranja.

Preporučujemo da koristite zadane postavke te da prednost date nepogledanim epizodama za gledanje i nepročitanim poglavljima za čitanje.

Ako želite isključiti obavijest o preskočenim stavkama, to možete učiniti u <nav to="advanced">, a zatim u **Upravljaj obavijestima** (za to je potreban Android 8 ili noviji).

## Zašto dobivam upozorenja o velikim skupnim aktualiziranjima i preuzimanjima? {#why-am-i-warned-about-large-bulk-updates-and-downloads}
Preveliko opterećenje poslužitelja može potaknuti izvore da uvedu mjere protiv aplikacije **Nekoyomi**. Više pojedinosti potražite u prethodnom pitanju. Dugotrajne provjere aktualiziranja i preuzimanja također mogu utjecati na trajanje baterije uređaja.

Da biste to ublažili:

* Podijelite biblioteku pomoću kategorija ("Gledam", "Planiram gledati", "Završeno" itd.).
* Aktualizirajte samo kategoriju "Gledam" tako da odete na <nav to="library">, a zatim dodirnete **Kategorije** pod **Globalno aktualiziranje** (ili **Kategorije novela** za novele).
* Ako se upozorenje i dalje pojavljuje, stvorite novu kategoriju za unose koji se rijetko aktualiziraju (poput mjesečnih serija ili onih na pauzi) i postavite globalno aktualiziranje tako da obuhvaća samo češće aktualiziranu kategoriju "Gledam".

## Zašto aktualiziranja biblioteke ne rade? {#why-aren-t-library-updates-working}
Neka Android sučelja proizvođača (npr. **MIUI**) agresivno štede bateriju i mogu zatvarati aplikacije u pozadini.

Dodajte **Nekoyomi** na bijelu listu uštede baterije tako da odete na <nav to="advanced"> i dodirnete **Deaktiviraj optimiranje baterije**.

Ako to ne pomogne, na stranici [Don't Kill My App](https://dontkillmyapp.com/) saznajte kako isključiti određene opcije uštede baterije za svoj uređaj.

## Kako vidjeti broj preuzetih epizoda/poglavlja? {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
Oznake možete omogućiti tako da odete na <nav to="main_library">, zatim otvorite **Filtar** i dodirnete karticu **Prikaz**.
Zatim pri dnu odaberite **Oznake preuzimanja**.

## Kako grupirati više unosa u jednu seriju? {#how-do-i-group-several-entries-into-one-series}
Dugo pritisnite unose koje želite grupirati, pritisnite **Grupiraj u seriju** i dajte seriji naziv.
Serija postaje mapa s oznakom broja unosa. Dodirnite je da biste vidjeli njezine unose.

Iz izbornika <nav to="overflow"> mape (ili dugim pritiskom na nju) možete je preimenovati, postaviti prilagođenu naslovnicu ili kolaž 2×2 ili razgrupirati.

## Kako grupirati biblioteku po izvoru, statusu ili oznaci? {#how-do-i-group-my-library-by-source-status-or-tag}
Idite na <nav to="main_library">, otvorite **Filtar** i odaberite karticu **Grupiraj**.
Možete grupirati po izvoru, statusu, jeziku, oznaci ili statusu praćenja. Vaše se kategorije ne mijenjaju.

## Kako filtrirati biblioteku prema oznakama? {#how-do-i-filter-my-library-by-tags}
Idite na <nav to="main_library">, otvorite **Filtar** i proširite odjeljak **Oznake**.
Dodirnite oznaku jednom da biste prikazali samo unose s njom, a ponovno da biste umjesto toga sakrili te unose. Pritisnite **Obnovi** da biste ih sve poništili.

## Kako zadržati unose na vrhu kategorije? {#how-do-i-keep-entries-at-the-top-of-a-category}
Dugo pritisnite unose i pritisnite **Prikvači**.
Prikvačeni unosi uvijek ostaju iznad ostatka kategorije i prikazuju oznaku pribadače.

## Kako vidjeti koliko sam puta nešto pogledao ili pročitao? {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
Svaki put kada dovršite epizodu ili poglavlje, to se broji, uključujući ponovna gledanja i čitanja.
Kada broj prijeđe jedan, prikazuje se kao `×N` na popisu epizoda ili poglavlja.

Biblioteku možete i sortirati prema opciji **Broj gledanja** ili **Broj čitanja**.

## Mogu li prikazati epizode ili poglavlja kao mrežu? {#can-i-show-episodes-or-chapters-as-a-grid}
Da. U unosu otvorite izbornik **Filtar** popisa epizoda ili poglavlja, idite na karticu **Prikaz** i uključite **Prikaz mreže (2 stupca)**.

## Koliko se često biblioteka može automatski aktualizirati? {#how-often-can-the-library-update-automatically}
U <nav to="library"> postavite **Automatska aktualiziranja** pod **Globalno aktualiziranje**.
Najkraći je interval svakih 12 sati, kako izvori ne bi bili previše opterećeni.

## Mogu li odabrati u koje se vrijeme biblioteka aktualizira? {#can-i-choose-what-time-the-library-updates}
Da. U <nav to="library"> postavite **Aktualiziraj u određeno vrijeme** pod **Globalno aktualiziranje**.
Dostupno je za dnevne i dulje intervale aktualiziranja.

## Mogu li sinkronizirati podatke između više uređaja? {#can-i-sync-between-multiple-devices}
**Nekoyomi** ne može sinkronizirati podatke između uređaja.
Za prijenos baze podataka serija i sadržaja na drugi uređaj koristite značajke [sigurnosnog kopiranja i obnove](/docs/guides/backups), uključujući [automatske sigurnosne kopije](/docs/guides/backups#enabling-automatic-backups).

## Kako zanemariti duplicirane epizode? {#how-can-i-ignore-duplicate-episodes}
Imate serije koje prevodi više grupa, zbog čega se iste epizode pojavljuju više puta?

Zabilježite neželjene epizode ili ih označite kao pogledane, zatim otvorite izbornik **Filtar**, provjerite jeste li na kartici **Filtar** i dvaput dodirnite **Zabilježeno** ili jednom dodirnite **Nepogledano**.

Time se skrivaju zabilježene ili pogledane epizode pa ih možete preskočiti tijekom gledanja.
Provjerite je li opcija [Preskoči filtrirane epizode](/docs/guides/reader-settings#skip-filtered-chapters) omogućena u <nav to="reader"> u odjeljku **Gledanje**.

Druga je mogućnost migracija na izvor bez duplikata.
Detaljne upute potražite u [vodiču za migraciju](/docs/guides/source-migration).

## Zašto su neke sličice naslovnica oštećene ili prazne? {#why-are-some-cover-thumbnails-corrupted-or-blank}
Ako se sličice naslovnica čine oštećenima, praznima ili neispravnima, vjerojatno je riječ o nedovršenom preuzimanju. To ćete popraviti osvježavanjem naslovnica u postavkama.

Osvježite naslovnice u <nav to="advanced">, a zatim dodirnite **Aktualiziraj naslovnice biblioteke**.

## Zašto su neke epizode označene kao nepogledane? {#why-have-some-episodes-been-marked-as-unwatched}
Ako su određene epizode serije označene kao nepogledane bez vaše intervencije, razlog mogu biti promijenjeni URL-ovi.
**Nekoyomi** prepoznaje te promjene i tumači epizode kao nove.

## Kako pauzirati povijest gledanja? {#how-do-i-pause-watching-history}
Omogućite **Anonimni modus** putem <nav to="incognito-mode">.
Dok je uključen, prikazuje se obavijest. Dodirnite **Deaktiviraj anonimni modus** u njoj da biste ga isključili.

## Mogu li automatski brisati staru povijest? {#can-i-delete-old-history-automatically}
Da. U <nav to="data-and-storage"> postavite **Automatski izbriši povijest stariju od** na željeno razdoblje.
Povijest čitanja i gledanja starija od toga automatski se uklanja.

## Kako čitati samo preuzete epizode? {#how-do-i-only-read-downloaded-episodes}
Omogućite **Samo preuzeto** putem <nav to="downloaded-only">.

## Zašto ne mogu isključiti filtar Preuzeto? {#why-can-t-i-disable-the-downloaded-filter}
Isključite **Samo preuzeto** putem <nav to="downloaded-only">.
