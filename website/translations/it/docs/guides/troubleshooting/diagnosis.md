---
title: Diagnosi
titleTemplate: Risoluzione dei problemi - Guide
description: Hai problemi con una fonte o con l'app? Segui questi passaggi per individuare il problema e trovare una soluzione.
---

# Diagnosi {#diagnosis}

Hai problemi con una fonte o con l'app?
Segui questi passaggi per individuare il problema e trovare una soluzione.

## Diagnosi di base {#primary-diagnosis}

1. **Aggiorna le estensioni**: controlla in <nav to="extensions"> che non ci siano aggiornamenti in sospeso.
1. **Aggiorna l'app**: vai in <nav to="about"> e tocca **Controlla aggiornamenti**.
1. **Aggiorna manualmente la serie**: trascina verso il basso per aggiornare manualmente la serie che dà problemi.
1. **Prova altre serie**: prova serie diverse della stessa fonte.
1. **Aggiorna la WebView**: assicurati che la tua WebView sia aggiornata.
1. **WebView pubblica**: prova ad aprire la serie nella WebView pubblica. Se necessario, attendi il CAPTCHA o la protezione Cloudflare.
1. **Cambia connessione**: cambia rete (Wi-Fi, dati mobili, VPN) e verifica che l'IP sia cambiato.
1. **Verifica con altri**: chiedi ad altre persone di provare a riprodurre l'errore.
1. **Stato della fonte**: verifica lo stato della fonte in un browser.
1. **Pulsante Riprova**: cerca un pulsante per riprovare nella pagina della serie.
1. **Impostazioni avanzate**: in <nav to="advanced">, prova queste opzioni:
   - Cancella cache
   - Cancella cookie
   - Pulisci database
   - DNS su HTTPS
1. **Problemi di download**: elimina la coda e riprova i download.
1. **Riavvia Nekoyomi**: forza la chiusura dell'app e riaprila.

Se una di queste soluzioni aiuta, vai a [Problema personale](#personalized-issue).
Se il problema non riguarda solo te, vai a [Problema diffuso](#widespread-issue).

Se nessuna di queste soluzioni aiuta, prova a chiedere nel nostro [server Discord](https://discord.gg/ZAUadQD5EM).

Controlla prima i canali Discord per vedere se il tuo problema è già noto.
Se non è segnalato, indica la versione dell'app e la fonte, l'anime e l'episodio che danno problemi.

::: tip Un aggiornamento dell'estensione potrebbe risolvere il problema
Attendi o controlla se c'è un aggiornamento dell'estensione, se non l'hai già fatto.
Non ci sono tempi previsti per gli aggiornamenti.
:::

## Problema personale {#personalized-issue}
Se sei l'unica persona ad avere un problema, potresti trovarti di fronte a una protezione [Cloudflare](/docs/guides/troubleshooting/#cloudflare), a un ban dell'IP o ad altre contromisure adottate dai proprietari dei siti contro programmi come **Nekoyomi**.

**Per ridurre i problemi in futuro:**
- Evita di usare i download con quella fonte.
- Riduci il numero di serie di quella fonte nella tua libreria.

::: warning
Queste sono indicazioni generali, perché ogni sito ha i propri limiti e meccanismi di blocco non dichiarati.
:::

## Problema diffuso {#widespread-issue}
Quando il problema riguarda tutti, potrebbe dipendere dall'estensione o dall'app:

1. Controlla le [segnalazioni aperte](https://github.com/Seguaz/Nekoyomi/issues)
2. Controlla le [segnalazioni chiuse](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed), nel caso il problema sia stato risolto ma la correzione non sia ancora stata rilasciata.
3. Se non trovi nulla, apri una nuova segnalazione.

::: warning
Se il problema è del sito stesso, l'unica soluzione è avere pazienza finché non torna a funzionare.
:::
