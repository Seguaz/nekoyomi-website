---
title: Estensioni
titleTemplate: Sfoglia - Domande frequenti
description: Domande frequenti sulle estensioni.
---

# Estensioni {#extensions}
Domande frequenti sulle estensioni.

## Quali estensioni e fonti sono consigliate? {#what-are-some-recommended-extensions-and-sources}
Con Nekoyomi porti i tuoi contenuti: l'app non offre nulla di suo.

::: info Avvertenza
**Nekoyomi** non è responsabile di fonti lente o non disponibili, di capitoli/episodi mancanti o della scarsa qualità di immagini/video delle fonti, poiché non ospita alcun contenuto.
:::

## Abilitare le installazioni di terze parti {#enabling-third-party-installations}
::::tabs
== Android 8.0 e successivi
Quando ti viene chiesto durante l'installazione della tua prima estensione, consenti l'installazione di app sconosciute da quella fonte. Sulle versioni di Android più recenti, abilitala app per app in **Installa app sconosciute**.

::: details Video guida - Registrata su Android 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip Hai ancora domande?
Se ti serve altro aiuto a riguardo, leggi [questo articolo](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie").
:::
== Android 7.1 e precedenti
Quando ti viene chiesto durante l'installazione della tua prima estensione, consenti l'installazione di app sconosciute da quella fonte. Sulle versioni di Android più vecchie, abilitala a livello globale in **Origini sconosciute**.

::: details Video guida - Registrata su Android 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## Quali repository posso aggiungere? {#which-repositories-can-i-add}
**Nekoyomi** funziona con i repository di estensioni di Aniyomi e Mihon, compresi quelli che usano il formato più recente delle estensioni manga (tachiyomix 1.6), come Keiyoushi.
Puoi aggiungere un repository tramite il suo URL di base o tramite uno qualsiasi dei suoi file di indice (`index.min.json`, `index.json` o `index.pb`).
Ogni estensione installata mostra da quale repository proviene.

Per i repository di romanzi, consulta la [guida alle light novel](/docs/guides/novels#add-novel-sources).

## Posso installare più estensioni contemporaneamente? {#can-i-install-several-extensions-at-once}
Sì. Le estensioni vengono messe in coda e installate una alla volta, così le richieste di installazione del sistema non si accumulano.
Le estensioni in attesa del loro turno mostrano **In coda**.

## Perché non riesco ad aggiornare un'estensione? {#why-can-t-i-update-an-extension}
Se la nuova versione è firmata con un certificato diverso (di solito perché proviene da un altro repository), Android non le permette di sostituire quella installata.
**Nekoyomi** mostra un messaggio quando succede: disinstalla prima l'estensione, poi installala di nuovo.

## Come disinstallo un'estensione? {#how-do-i-uninstall-an-extension}
Le estensioni si disinstallano come normali app: dalle impostazioni del dispositivo o da **Nekoyomi**.

::: tip Disinstallare un'estensione
In **Nekoyomi**, disinstalla un'estensione da <nav to="extensions">, poi tocca **Disinstalla** sull'estensione scelta.
:::
