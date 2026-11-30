---
title: Download
titleTemplate: Domande frequenti
description: Domande frequenti sui download.
---

# Download {#downloads}
Domande frequenti sui download.

## Come scarico più capitoli/episodi o serie contemporaneamente? {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
L'app non supporta i download in parallelo da una singola fonte, per evitare possibili ban dell'IP dovuti a un numero eccessivo di richieste.
Anche se questo può incidere sulla velocità, è preferibile a rendere una fonte inaccessibile.

Tieni presente che Nekoyomi scarica in parallelo da un massimo di cinque fonti diverse.

## Perché i miei download si sono fermati a metà? {#why-did-my-downloads-stop-midway}
I download che si fermano a metà possono dipendere da problemi di connessione di rete o da problemi della fonte.
**Nekoyomi** ti avvisa con delle notifiche degli errori riscontrati durante i tentativi di download.

Se perdi la connessione, i download si mettono in pausa e riprendono da soli quando la connessione torna.

## Come posso vedere quanto spazio occupano i miei download? {#how-can-i-see-how-much-space-my-downloads-use}
Attiva **Mostra dimensione del download** in <nav to="appearance"> per vedere nel relativo elenco lo spazio occupato su disco da ogni capitolo o episodio scaricato.

## Perché non vedo i miei download? {#why-can-t-i-see-my-downloads}
I download potrebbero non essere rilevati per diversi motivi:

* La posizione dei download non è accessibile.
  > Se usi una scheda SD, assicurati che venga rilevata correttamente.
* Il nome della fonte è cambiato.
  > Rinomina la cartella della fonte in modo che corrisponda al nuovo nome.
* La fonte ha modificato il titolo della serie.
  > Adegua il nome della cartella al titolo aggiornato.
* L'app non ha rilevato i file che hai spostato tu.
  > Vai in <nav to="data-and-storage"> e tocca **Reindicizza i download**.

## Posso scaricare i romanzi? {#can-i-download-novels}
Sì. I capitoli dei romanzi provenienti dalle estensioni possono essere scaricati e letti offline nel lettore di testo.
Compaiono nella scheda **Manga** della coda dei download. Vengono salvati come testo, quindi **Salva come archivio CBZ** non si applica a loro.

## Come gestisco ciò che si sta scaricando? {#how-do-i-manage-what-s-downloading}
Vai in <nav to="download-queue"> per gestire i download in coda.

Annulla tutti gli elementi toccando il pulsante **Overflow** accanto al capitolo di una serie o nell'angolo in alto a destra.

Per riordinare la coda, tieni premuta e trascina l'icona `=` accanto a un elemento della coda.

## Posso usare sia la memoria interna sia una scheda SD esterna? {#can-i-use-both-internal-storage-and-external-sd-card-storage}
No, devi scegliere una sola posizione. La memoria interna offre prestazioni migliori rispetto alle schede SD esterne.

## Perché la galleria foto del mio dispositivo contiene miniature ed episodi delle serie? {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
Di norma **Nekoyomi** impedisce che immagini e video delle serie scaricate compaiano nella galleria foto del dispositivo, grazie a un file `.nomedia`.
In alcuni casi, però, questo potrebbe non funzionare come previsto.

Una soluzione rapida è creare tu stesso il file `.nomedia`, chiamandolo esattamente così, e metterlo nella cartella dei download. Se il problema riguarda la fonte locale, metti il file `.nomedia` nella rispettiva cartella locale.
