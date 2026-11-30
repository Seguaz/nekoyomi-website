---
title: Problemi comuni
titleTemplate: Risoluzione dei problemi - Guide
description: Hai problemi con una fonte o con l'app? Ecco come affrontare le difficoltà più comuni.
---

# Problemi comuni {#common-issues}

Hai problemi con una fonte o con l'app?
Ecco come affrontare le difficoltà più comuni.

## Problemi di base {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* Cambia temporaneamente la posizione di download dalla scheda SD, poi ripristinala e riavvia l'app.
* Questo errore è causato dai nomi di file troppo lunghi. Il file manager di Android non supporta più di **255** caratteri.
  * Se sai quale file o cartella è, accorcia il nome da un computer collegando la scheda SD.
* Altrimenti, elimina la cartella dei download di **Nekoyomi** sulla scheda SD.

### Problemi di archiviazione con Android 11+ {#storage-issues-with-android-11}
Consulta [questa](/docs/faq/storage) sezione delle FAQ per scoprire come lo Scoped Storage influisce su **Nekoyomi** in **Android 11+** e come risolvere il problema.

### Caricamento lento {#slow-loading}
La lentezza delle fonti può dipendere dalla lentezza del sito, dalla tua connessione internet, oppure da limiti di richieste o ban dell'IP imposti dalla fonte.

### La lettura è lenta {#reading-is-laggy}
* È causata da immagini troppo grandi nei capitoli.
* Libera un po' di RAM.
* Usa fonti con immagini più piccole.

### App non installata {#app-not-installed}
Consulta la sezione "[Impossibile installare l'app o le estensioni](/docs/guides/troubleshooting/#app-or-extension-installation-issues)".

## Errori avanzati {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
Questo errore indica che la fonte selezionata è protetta da **Cloudflare**.

Consulta la [guida su Cloudflare](/docs/guides/troubleshooting/#cloudflare) per le soluzioni.
Se i problemi persistono, la fonte potrebbe avere una protezione **Cloudflare** elevata.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
Questi errori indicano problemi di connessione. Le possibili cause sono:

* Connessione internet debole.
* L'app non ha accesso a internet.
* Il tuo provider internet ha bloccato il sito.
* Il sito non è raggiungibile.

Prova queste soluzioni:

* Attiva **DNS su HTTPS** in <nav to="advanced">.
* Cambia rete (Wi-Fi, dati mobili, VPN).
* Riavvia il router.

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
Problema di convalida del certificato della fonte.

Prova queste soluzioni:

* Controlla se il certificato è scaduto, usando un servizio di verifica SSL.
* Imposta la data e l'ora corrette sul dispositivo.
* In <nav to="advanced">, prova **Cancella cache** e **Cancella cookie**.
* Cambia rete (Wi-Fi, dati mobili, VPN).
* Riavvia il dispositivo.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

Cause di questo errore legato all'archiviazione:

* Memoria piena: controlla il dispositivo o la scheda SD.
* Concedi a **Nekoyomi** l'accesso alla scheda SD nelle impostazioni di Android.
* Problemi di accesso alla cartella dei download: verifica i percorsi.
* Unità di scrittura danneggiata o inaccessibile: verificala con un file manager.

## Errori HTTP {#http-errors}
Ti imbatti in errori HTTP? Ecco cosa significano e come risolverli.

### `HTTP Error: 403` - Accesso vietato {#http-error-403-forbidden}
Possibili motivi di questo errore:
* La fonte selezionata ha una protezione Cloudflare. Consulta la [guida su Cloudflare](/docs/guides/troubleshooting/#cloudflare) per le soluzioni.
* La fonte potrebbe non essere raggiungibile, aver rimosso la serie o aver bannato il tuo IP.
  > Apri la WebView per verificarlo.

### `HTTP Error: 404` - Non trovato {#http-error-404-not-found}
Questo errore indica probabilmente una fonte non raggiungibile o una serie rimossa.
* Usa la **WebView** per verificarlo.
  > Valuta di passare a un'altra fonte per la serie.

### `HTTP Error: 429` - Troppe richieste {#http-error-429-too-many-requests}
Questo errore indica che la fonte ha bannato temporaneamente il tuo IP a causa di download o letture troppo rapidi.

### `HTTP Error: 5xx` {#http-error-5xx}
Errori come `500`, `502` e così via indicano problemi lato server della fonte.

[Controlla la fonte nella WebView](/docs/guides/troubleshooting/#accessing-websites-via-webview) per verificare se non è raggiungibile.

### `HTTP Error: 1006` {#http-error-1006}
Questo errore indica un ban temporaneo dell'IP da parte della fonte.

### `HTTP Error: 1020` {#http-error-1020}
Questo errore indica la violazione di una regola del firewall impostata dal proprietario del sito.
Il proprietario potrebbe aver aumentato la protezione Cloudflare o bloccato gli IP provenienti da fuori dal suo paese.

::: warning
Per errori non elencati o se queste istruzioni non aiutano, consulta [Diagnosi](/docs/guides/troubleshooting/diagnosis).
:::
