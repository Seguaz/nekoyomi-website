---
title: Backup
titleTemplate: Guide
description: I backup ti aiutano a non perdere la tua libreria se succede qualcosa.
---

# Backup {#backups}

I backup di **Nekoyomi** sono compatibili tra versioni diverse dell'app.

::: tip Come creare un backup
1. Vai in <nav to="data-and-storage">.
1. Seleziona **Crea backup** e scegli dove salvarlo.

![Backup e ripristino](/docs/guides/backups/backup.light.webp#light =414x194)

![Backup e ripristino](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## Informazioni generali sui backup {#general-backup-details}

### Cosa è incluso in un backup? {#what-s-included-in-a-backup}
- **Titoli** (anime, manga e romanzi)
- **Categorie**, comprese le categorie dei romanzi
- **Episodi visti / Capitoli letti** dei titoli nella libreria
- Contatori **Volte guardato / Volte letto**
- **Impostazioni di tracciamento**
- **Cronologia di visione/lettura**
- **Informazioni sulla serie**
  - Autore, Artista, Data di aggiunta alla libreria, Visualizzatore selezionato, Durata della lettura, ecc.
- **Estensioni** usate
- **Impostazioni**, comprese quelle dell'app e quelle specifiche delle fonti

### Cosa NON è incluso in un backup? {#what-s-not-included-in-a-backup}
- **Cronologia di visione/lettura** dei titoli NON presenti nella libreria
- Episodi/capitoli **scaricati**, compresi quelli della [fonte locale](/docs/faq/browse/local-source.md)
- **Copertine personalizzate**

## Ripristinare un backup {#restoring-a-backup}
Puoi ripristinare un backup dalle impostazioni "Dati e archiviazione".

Per un ripristino senza intoppi, ricordati di:

1. Accedere ai servizi di tracciamento che usavi in precedenza.
1. Scaricare tutte le estensioni usate nel tuo backup.

Prima di iniziare a importare il backup selezionato, l'app te lo ricorderà.

### Trasferire i download su una nuova installazione {#transferring-downloads-to-a-new-installation}
Puoi trasferire gli episodi/capitoli scaricati da una versione di **Nekoyomi** a un'altra
indicando correttamente la posizione dei download.

## Suggerimenti per i backup {#suggestions-for-backups}

### Attivare i backup automatici {#enabling-automatic-backups}
Ti consigliamo vivamente di attivare i backup automatici, così potrai recuperare i tuoi dati in caso di problemi.

::: tip Come attivare i backup automatici
1. Vai in <nav to="data-and-storage">.
1. Imposta la **frequenza dei backup automatici** per programmarli.
In questo modo potrai recuperare i dati anche dopo guasti gravi.

![Backup automatici](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![Backup automatici](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### Sincronizzare i backup con servizi cloud esterni {#syncing-backups-with-external-cloud-services}
La sincronizzazione tra dispositivi non è al momento disponibile in **Nekoyomi**, ma puoi usare
[Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)
per sincronizzare automaticamente i file di backup su Drive seguendo questi passaggi:

1. Installa l'app dal link qui sopra
2. Attiva i [backup automatici](/docs/guides/backups#enabling-automatic-backups) e imposta la frequenza e la posizione di archiviazione che preferisci.
3. Scarica l'ultimo backup da Google Drive e ripristinalo sul dispositivo che vuoi

Chi conosce [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
o [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) può configurare in modo simile la sincronizzazione automatica dei propri backup.

## Informazioni aggiuntive per i fork {#additional-information-for-forks}

::: warning
Questa sezione approfondisce alcuni dettagli aggiuntivi sui fork (versioni alternative dell'app).
:::

**Nekoyomi**, **Aniyomi**, **Mihon** e la maggior parte dei loro fork supportano il formato `.tachibk`/`.proto.gz` per il backup/ripristino della libreria.

Inoltre, alcuni fork hanno limitazioni specifiche per quanto riguarda il ripristino dei backup:

- Tutti i fork hanno impostazioni e modifiche proprie che potrebbero essere salvate nei backup.
  Queste impostazioni non vengono ripristinate in **Nekoyomi** e andranno perse quando crei un nuovo backup.
- I romanzi e le categorie dei romanzi sono una funzione di **Nekoyomi**, quindi le altre app non possono ripristinarli come romanzi.

Tieni presenti queste limitazioni quando gestisci backup tra diversi fork di **Aniyomi** e **Mihon**.
