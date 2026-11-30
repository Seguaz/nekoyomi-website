---
title: Migrazione delle fonti
titleTemplate: Guide
description: La migrazione è il processo che permette di spostare le serie da una fonte all'altra senza perdere i progressi.
---

# Migrazione delle fonti {#source-migration}
La migrazione è il processo che permette di spostare le serie da una fonte all'altra senza perdere i progressi. Si usa soprattutto quando una fonte non è più accessibile o quando un'altra fonte è più aggiornata.

::: warning
Assicurati sempre di avere un backup nel caso succeda qualcosa di imprevisto.
:::

::: danger
Gli episodi/capitoli scaricati non vengono trasferiti con le migrazioni.

Le migrazioni di serie con episodi/capitoli scaricati potrebbero lasciarsi dietro i download.
Dovrai rimuoverli manualmente con un file manager.
:::

## Guida alla migrazione {#migration-guide}

::::tabs
==Nekoyomi
### Migrare da una serie {#migrating-from-series}

1. Apri una **Serie** nella tua libreria.
1. Tocca **Overflow** -> **Migra**.
    > **Nekoyomi** effettuerà una ricerca globale in tutte le fonti che hai installato e attivato.
1. Seleziona le **Fonti** in cui vuoi cercare e _verso_ cui vuoi migrare, poi tocca la freccia in basso a destra.
1. Attendi che venga trovata, seleziona _fatto_ in alto a destra e hai finito.

    > Se una serie non viene trovata o è sbagliata, puoi cercarla manualmente toccando Overflow -> **Cerca manualmente**

### Migrare da una fonte {#migrating-from-source}

1. Tocca Sfoglia nella barra di navigazione in basso.
1. Apri la scheda **Migra Anime**, **Migra Manga** o **Migra Romanzi** in alto.
1. Seleziona la **Fonte** _da_ cui vuoi migrare.
1. Tocca la **Serie** che vuoi migrare _dalla_ **Fonte**.

    > **Nekoyomi** effettuerà una ricerca globale in tutte le fonti che hai installato e attivato.
1. Seleziona la **Fonte** _verso_ cui vuoi migrare toccando la miniatura della **Serie**.
1. Scegli quali dati vuoi trasferire e il gioco è fatto.

### Migrare più serie contemporaneamente {#migrating-several-series-at-once}

1. Tocca Sfoglia nella barra di navigazione in basso e apri la scheda **Migra Anime**, **Migra Manga** o **Migra Romanzi**.
1. Seleziona la **Fonte** _da_ cui vuoi migrare.
1. Tieni premuta una **Serie** per iniziare la selezione, poi tocca le altre serie che vuoi migrare (oppure usa **Seleziona tutto**).
1. Tocca la freccia **Migra** nella barra degli strumenti. **Nekoyomi** cerca ogni serie nelle tue fonti e mostra la corrispondenza migliore che trova.
1. Controlla i risultati. Tocca il menu <nav to="overflow"> su una scheda qualsiasi per scegliere a mano un'altra corrispondenza o per saltare quella serie.
1. Tocca **Migra tutto**.
1. In **Seleziona i dati da includere**, scegli cosa trasferire (come **Capitoli** o **Episodi**, **Categorie** e **Copertina personalizzata**) e se eliminare i file scaricati della vecchia serie con **Cancella scaricati**.
1. Tocca **Migra** per sostituire la vecchia serie, oppure **Copia** per mantenerle entrambe.

::::

## Priorità delle fonti {#source-priority}

Puoi scegliere l'ordine in cui vengono cercate le fonti durante la migrazione.

1. In una schermata di migrazione, apri **Priorità delle fonti**.
1. Trascina in cima le fonti che preferisci. Le corrispondenze vengono cercate prima lì, poi nelle altre.
1. Deseleziona una fonte per saltarla e usa i chip delle lingue per mostrare solo le fonti in una determinata lingua.

Lo stesso ordine viene usato dal [cambio automatico della fonte](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback) nel player video.

::: tip
La migrazione rispetta i tipi di contenuto: i romanzi vengono abbinati solo a fonti di romanzi e i manga solo a fonti di manga.
:::
