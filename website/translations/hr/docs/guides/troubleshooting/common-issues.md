---
title: Česti problemi
titleTemplate: Rješavanje problema - Vodiči
description: Imate problema s izvorom ili aplikacijom? Evo kako riješiti česte poteškoće.
---

# Česti problemi {#common-issues}

Imate problema s izvorom ili aplikacijom?
Evo kako riješiti česte poteškoće.

## Osnovni problemi {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* Privremeno promijenite lokaciju preuzimanja tako da nije na SD kartici, zatim je vratite i ponovno pokrenite aplikaciju.
* Uzrok mogu biti dugi nazivi datoteka. Androidov upravitelj datoteka ne podržava više od **255** znakova.
  * Ako znate o kojoj je datoteci ili mapi riječ, skratite joj naziv pomoću računala dok je SD kartica povezana.
* U suprotnom izbrišite mapu s preuzimanjima aplikacije **Nekoyomi** na SD kartici.

### Problemi s pohranom na Androidu 11+ {#storage-issues-with-android-11}
Pogledajte [ovaj](/docs/faq/storage) odjeljak čestih pitanja da biste saznali kako ograničena pohrana (Scoped Storage) utječe na **Nekoyomi** na **Androidu 11+** i kako to riješiti.

### Sporo učitavanje {#slow-loading}
Sporost izvora može biti posljedica sporosti web-stranice, vaše internetske veze ili ograničenja broja zahtjeva odnosno blokiranja IP adrese koje nameće izvor.

### Čitanje zapinje {#reading-is-laggy}
* Uzrok su prevelike slike u poglavljima.
* Oslobodite RAM.
* Koristite izvore s manjim slikama.

### Aplikacija nije instalirana {#app-not-installed}
Pogledajte odjeljak "[Nije moguće instalirati aplikaciju ili proširenja](/docs/guides/troubleshooting/#app-or-extension-installation-issues)".

## Napredne pogreške {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
Ova pogreška znači da je odabrani izvor zaštićen **Cloudflareom**.

Rješenja potražite u [vodiču za Cloudflare](/docs/guides/troubleshooting/#cloudflare).
Ako se problemi nastave, izvor možda ima jaku **Cloudflare** zaštitu.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
Ove pogreške upućuju na probleme s vezom. Mogući uzroci uključuju:

* Slabu internetsku vezu.
* Aplikacija nema pristup internetu.
* Vaš davatelj internetskih usluga blokirao je web-stranicu.
* Web-stranica ne radi.

Isprobajte ova rješenja:

* Uključite **DNS preko HTTPS-a** u <nav to="advanced">.
* Promijenite mrežu (Wi-Fi, mobilni podaci, VPN).
* Ponovno pokrenite usmjerivač.

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
Problem s provjerom certifikata izvora.

Isprobajte ova rješenja:

* Provjerite je li certifikat istekao pomoću alata za provjeru SSL-a.
* Postavite točan datum i vrijeme na uređaju.
* U <nav to="advanced"> isprobajte **Isprazni predmemoriju** i **Ukloni kolačiće**.
* Promijenite mrežu (Wi-Fi, mobilni podaci, VPN).
* Ponovno pokrenite uređaj.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

Uzroci pogreške povezane s pohranom:

* Pohrana je puna, provjerite uređaj/SD karticu.
* Dodijelite aplikaciji **Nekoyomi** pristup SD kartici u postavkama Androida.
* Problemi s pristupom mapi za preuzimanja, provjerite putanje.
* Oštećen ili nedostupan pogon za zapisivanje, provjerite ga pomoću upravitelja datoteka.

## HTTP pogreške {#http-errors}
Nailazite na HTTP pogreške? Evo što znače i kako ih riješiti.

### `HTTP Error: 403` - Zabranjeno {#http-error-403-forbidden}
Mogući razlozi ove pogreške:
* Odabrani izvor ima Cloudflare zaštitu. Rješenja potražite u [vodiču za Cloudflare](/docs/guides/troubleshooting/#cloudflare).
* Izvor možda ne radi, uklonio je seriju ili je blokirao vašu IP adresu.
  > Otvorite WebView da biste to potvrdili.

### `HTTP Error: 404` - Nije pronađeno {#http-error-404-not-found}
Ova pogreška vjerojatno znači da izvor ne radi ili da je serija uklonjena.
* Provjerite pomoću **WebViewa**.
  > Razmislite o prelasku na drugi izvor za tu seriju.

### `HTTP Error: 429` - Previše zahtjeva {#http-error-429-too-many-requests}
Ova pogreška upućuje na to da je izvor privremeno blokirao vašu IP adresu zbog prebrzog preuzimanja ili čitanja.

### `HTTP Error: 5xx` {#http-error-5xx}
Pogreške poput `500`, `502` itd. upućuju na probleme na poslužitelju izvora.

[Provjerite izvor u WebViewu](/docs/guides/troubleshooting/#accessing-websites-via-webview) da biste potvrdili ne radi li.

### `HTTP Error: 1006` {#http-error-1006}
Ova pogreška znači da je izvor privremeno blokirao vašu IP adresu.

### `HTTP Error: 1020` {#http-error-1020}
Ova pogreška upućuje na kršenje pravila vatrozida koje je postavio vlasnik web-stranice.
Vlasnik je možda pojačao Cloudflare zaštitu ili blokira IP adrese izvan svoje zemlje.

::: warning
Za pogreške koje nisu navedene ili ako upute ne pomognu, pogledajte [Dijagnostiku](/docs/guides/troubleshooting/diagnosis).
:::
