---
title: Risoluzione dei problemi
titleTemplate: Guide
description: Hai problemi con una fonte o con l'app? Ecco come risolverli.
---

# Risoluzione dei problemi {#troubleshooting}

Hai problemi con una fonte o con l'app? Ecco come risolverli.

Consulta anche le [Domande frequenti](/docs/faq/general) per scoprire come affrontare i problemi più comuni.

## WebView {#webview}

### Accedere ai siti web tramite WebView {#accessing-websites-via-webview}
Dopo essere entrato in una fonte o in una serie, vai in <nav to="webview">, oppure premi direttamente l'icona <nav to="webview-single"> all'interno di una serie.

::: tabs
== Da Sfoglia
1. Apri **Sfoglia** dalla barra di navigazione in basso.
2. Tocca la fonte desiderata.
3. Tocca l'icona **WebView** nella barra degli strumenti in alto.
4. Completa il **CAPTCHA**, se ne viene mostrato uno.
5. Chiudi toccando `X` in alto a sinistra.
== Da una serie
1. Apri una serie.
2. Tocca il pulsante con l'icona **WebView**.
3. Completa il **CAPTCHA**, se ne viene mostrato uno.
4. Chiudi toccando `X` in alto a sinistra.
:::

### Cancellare i cookie e i dati della WebView {#clearing-cookies-and-webview-data}
In questo modo la **WebView** torna a uno stato pulito, compresi eventuali accessi effettuati.

1. Vai in <nav to="advanced">.
1. Tocca **Cancella cookie**.
1. Tocca **Cancella dati WebView**.

### Aggiornare la WebView {#webview-update}
Per aggiornare la **WebView**, devi scoprire quale implementazione di **WebView** viene usata sul tuo dispositivo.

L'implementazione predefinita tipica dipende dalla versione di Android, come segue:

::: tabs
== Android 10 e versioni successive
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 e versioni precedenti
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** e versioni successive
Chi usa versioni più recenti di Android può controllare o cambiare la WebView nelle [Opzioni sviluppatore](https://developer.android.com/studio/debug/dev-options).
:::

::: warning Attenzione alle WebView non standard
Usare una **WebView** non standard (come **Firefox**) potrebbe causare malfunzionamenti o arresti anomali di **Nekoyomi**.

È meglio usare la [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) standard o [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

**Cloudflare**, un meccanismo anti-bot, è usato da alcune fonti.
Alcune fonti hanno intenzionalmente una protezione **Cloudflare** più alta per scoraggiare app come **Nekoyomi**.

### Gestire il loop di Cloudflare {#dealing-with-cloudflare-looping}
Alcune fonti possono usare una protezione **Cloudflare** più avanzata, per cui la **WebView** continua a ricaricarsi quando provi a superarla con la soluzione indicata sopra.
Se succede, prova ad [accedere al sito web tramite WebView](#accessing-websites-via-webview).

### Cambiare lo user agent {#changing-your-user-agent}
Una stringa user agent comunica ai siti web informazioni su chi effettua la richiesta e può influire sul rilevamento dei bot di **Cloudflare**.
Anche se alcune fonti hanno stringhe user agent specifiche, la maggior parte si affida a quella predefinita dell'app.

::: info Cambiare lo user agent
1. Vai in <nav to="advanced">.
1. Sostituisci la **Stringa «user agent» del browser** con una stringa user agent diversa.
   >    [Ecco un sito di riferimento](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Puoi usare qualsiasi stringa user agent disponibile nel sito di riferimento o cercandone online.
   * Potresti dover provare user agent diversi di dispositivi, browser e/o sistemi operativi differenti.
1. Dopo aver cambiato la stringa user agent, ricordati di riavviare l'app e di controllare nella WebView se la verifica viene superata.
:::

::: tip Questi metodi non hanno funzionato?
Attendi che la fonte abbassi la sua protezione o passa ad altre fonti.
:::

## Generale {#general}

### Ottenere i log di crash ed errori {#obtaining-crash-error-logs}
Per analizzare un crash, vai in <nav to="advanced"> e tocca **Condividi il registro dei crash**.

![Condividi il registro dei crash](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Ottenere più log {#obtaining-more-logs}
Per diagnosticare comportamenti anomali dell'app, registra i log del dispositivo usando [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### Problemi di installazione dell'app o delle estensioni {#app-or-extension-installation-issues}
Hai problemi a installare i file `.apk` dell'app o delle estensioni?
Segui questi passaggi:

1. Installa [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) dal Google Play Store.
1. Prova a installare il tuo `.apk` da Split APK Installer.

::: warning
Split APK Installer non è supportato su Android 13+
:::

**Split APK Installer** aiuta a mostrare messaggi di errore più chiari e potrebbe persino installare il tuo `.apk` senza problemi.
Gli errori più comuni sono:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Se vedi questo errore installando l'`.apk` sopra una build esistente ottenuta altrove (ad esempio una build non ufficiale), significa che le firme non corrispondono.
È necessario fare un backup dei dati, disinstallare l'app ed eseguire una nuova installazione.
:::

::: details `DISPLAY_NAME column is null`
Questo errore indica un `.apk` danneggiato.
Prova a scaricare di nuovo l'`.apk`.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Questo errore indica che l'`.apk` non è compatibile con l'architettura della CPU del tuo dispositivo.
Scarica la versione adatta o un `.apk` universale (cioè l'opzione con il file più grande su GitHub).
:::
