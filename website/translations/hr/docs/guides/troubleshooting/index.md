---
title: Rješavanje problema
titleTemplate: Vodiči
description: Imate problema s izvorom ili aplikacijom? Evo kako ih riješiti.
---

# Rješavanje problema {#troubleshooting}

Imate problema s izvorom ili aplikacijom? Evo kako ih riješiti.

Svakako pogledajte i [Često postavljana pitanja](/docs/faq/general) kako biste saznali kako riješiti česte probleme.

## WebView {#webview}

### Pristup web-stranicama putem WebViewa {#accessing-websites-via-webview}
Nakon što otvorite izvor ili seriju, idite na <nav to="webview"> ili jednostavno pritisnite ikonu <nav to="webview-single"> izravno unutar serije.

::: tabs
== Iz odjeljka Pretraži
1. Otvorite **Pretraži** na donjoj navigacijskoj traci.
2. Dodirnite željeni izvor.
3. Dodirnite ikonu **WebView** na gornjoj alatnoj traci.
4. Riješite **CAPTCHA** ako se prikaže.
5. Zatvorite dodirom na `X` u gornjem lijevom kutu.
== Iz serije
1. Otvorite seriju.
2. Dodirnite gumb s ikonom **WebView**.
3. Riješite **CAPTCHA** ako se prikaže.
4. Zatvorite dodirom na `X` u gornjem lijevom kutu.
:::

### Brisanje kolačića i podataka WebViewa {#clearing-cookies-and-webview-data}
Time se **WebView** vraća u čisto stanje, uključujući sve prijave.

1. Idite na <nav to="advanced">.
1. Dodirnite **Ukloni kolačiće**.
1. Dodirnite **Izbriši WebView podatke**.

### Ažuriranje WebViewa {#webview-update}
Da biste ažurirali **WebView**, morate saznati koja se implementacija **WebViewa** koristi na vašem uređaju.

Uobičajena zadana implementacija ovisi o verziji Androida:

::: tabs
== Android 10 i noviji
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 i stariji
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** i noviji
Korisnici novijih verzija Androida mogu provjeriti ili promijeniti WebView u [Opcijama za razvojne programere](https://developer.android.com/studio/debug/dev-options).
:::

::: warning Oprez s nestandardnim WebViewom
Korištenje nestandardnog **WebViewa** (poput **Firefoxa**) može uzrokovati neispravan rad ili rušenje aplikacije **Nekoyomi**.

Najbolje je koristiti standardni [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) ili [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

**Cloudflare**, mehanizam za zaštitu od botova, koriste neki izvori.
Neki izvori namjerno imaju jaču **Cloudflare** zaštitu kako bi odvratili aplikacije poput **Nekoyomija**.

### Rješavanje Cloudflare petlje {#dealing-with-cloudflare-looping}
Određeni izvori mogu koristiti napredniju **Cloudflare** zaštitu, zbog čega se **WebView** neprestano ponovno učitava pri pokušaju zaobilaženja gore opisanim rješenjem.
Ako se to dogodi, pokušajte [pristupiti web-stranici putem WebViewa](#accessing-websites-via-webview).

### Promjena korisničkog agenta {#changing-your-user-agent}
Niz korisničkog agenta dijeli s web-stranicama podatke o tome tko šalje zahtjev, što može utjecati na **Cloudflareovo** otkrivanje botova.
Iako neki izvori imaju vlastite nizove korisničkog agenta, većina se oslanja na zadani niz aplikacije.

::: info Promjena korisničkog agenta
1. Idite na <nav to="advanced">.
1. Zamijenite **Zadani niz korisničkog agenta** nekim drugim nizom korisničkog agenta.
   >    [Ovdje je referentna stranica](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Možete koristiti bilo koji niz korisničkog agenta dostupan na referentnoj stranici ili pronađen pretraživanjem na internetu.
   * Možda ćete morati isprobati različite korisničke agente s različitih uređaja, preglednika i/ili operacijskih sustava.
1. Nakon promjene niza korisničkog agenta ne zaboravite ponovno pokrenuti aplikaciju i provjeriti u WebViewu prolazi li provjera.
:::

::: tip Ove metode nisu uspjele?
Pričekajte da izvor smanji zaštitu ili prijeđite na druge izvore.
:::

## Općenito {#general}

### Dobivanje zapisa o rušenju/pogreškama {#obtaining-crash-error-logs}
Za istraživanje rušenja idite na <nav to="advanced"> i dodirnite **Dijeli zapise prekida rada aplikacije**.

![Dijeljenje zapisa o rušenju](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Dobivanje dodatnih zapisa {#obtaining-more-logs}
Da biste dijagnosticirali neuobičajeno ponašanje aplikacije, snimite zapise uređaja pomoću aplikacije [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### Problemi s instalacijom aplikacije ili proširenja {#app-or-extension-installation-issues}
Imate problema pri pokušaju instalacije `.apk` datoteka aplikacije ili proširenja?
Slijedite ove korake:

1. Instalirajte [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) iz trgovine Google Play.
1. Pokušajte instalirati svoju `.apk` datoteku putem aplikacije Split APK Installer.

::: warning
Split APK Installer nije podržan na Androidu 13 i novijim verzijama
:::

**Split APK Installer** pomaže prikazati jasnije poruke o pogreškama, a može čak i uspješno instalirati vašu `.apk` datoteku bez problema.
Česte pogreške uključuju:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Ako se ova pogreška pojavi pri instalaciji `.apk` datoteke preko postojeće verzije nabavljene negdje drugdje (primjerice neslužbene verzije), potpisi se ne podudaraju.
Potrebni su sigurnosna kopija podataka, deinstalacija i nova instalacija.
:::

::: details `DISPLAY_NAME column is null`
Ova pogreška upućuje na oštećenu `.apk` datoteku.
Pokušajte ponovno preuzeti `.apk` datoteku.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Ova pogreška upućuje na to da `.apk` datoteka nije kompatibilna s arhitekturom vašeg procesora.
Nabavite odgovarajuću verziju ili univerzalnu `.apk` datoteku (tj. opciju s najvećom veličinom datoteke na GitHubu).
:::
