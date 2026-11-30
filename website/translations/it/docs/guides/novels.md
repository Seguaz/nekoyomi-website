---
title: Light novel
titleTemplate: Guide
description: Come aggiungere fonti di romanzi, leggere light novel in formato testo e organizzare la tua libreria di romanzi in Nekoyomi.
---

# Light novel {#light-novels}

**Nekoyomi** tratta le light novel come un tipo di contenuto a sé, accanto ad anime e manga.
I romanzi hanno una libreria separata, categorie separate e sezioni proprie in Novità e Cronologia, e si aprono in un lettore di testo pensato per le lunghe sessioni di lettura.

## Mostrare la scheda Romanzi {#show-the-novels-tab}

Sia nelle nuove installazioni sia in quelle esistenti, la scheda **Romanzi** non compare nella barra inferiore per impostazione predefinita.
Finché non la aggiungi, puoi aprire la libreria dei romanzi dalla scheda <nav to="main_more">.

Per aggiungerla alla barra inferiore:

1. Vai in <nav to="appearance"> -> **Stile di navigazione**.
1. Seleziona **Romanzi** e trascinala nella posizione che preferisci.

In questo modo si aggiunge anche una sottoscheda **Romanzi** in Novità e Cronologia.

## Aggiungere fonti di romanzi {#add-novel-sources}

Le fonti di romanzi provengono dai repository di estensioni per romanzi, proprio come le fonti di manga e anime.

1. Vai in <nav to="browse"> -> **Repo delle estensioni romanzi**.
    > Puoi anche aprire la scheda **Estensioni Romanzi** in <nav to="main_browse"> e toccare il pulsante per aggiungere un repository.
1. Incolla l'URL del repository (di solito termina con `index.min.json`).
1. Apri la scheda **Estensioni Romanzi** in <nav to="main_browse"> e installa le estensioni che vuoi.
1. Le fonti installate compaiono nella scheda **Fonti Romanzi**.

::: warning Formato del repository
Nekoyomi usa repository di romanzi nel formato **tsundoku / NovelSourcery** (`index.min.json` o `index.pb`).
I repository creati per altre app, come Mangayomi o LNReader, usano un formato diverso e non possono essere aggiunti.
:::

::: tip
L'azione **Filtro** nelle schede delle fonti e delle estensioni di romanzi elenca solo le lingue dei romanzi.
:::

## Lettura {#reading}

I romanzi si aprono automaticamente nel lettore di testo.
Scorri per leggere all'interno di una sezione e scorri lateralmente per passare da una sezione all'altra. Le illustrazioni e le copertine dei capitoli vengono mostrate all'interno del testo.
Un capitolo viene segnato come letto quando arrivi alla fine del suo testo, non quando lo apri.

### Impostazioni del lettore {#reader-settings}

Apri le impostazioni del lettore (il pulsante ⚙ nel menu del lettore) per personalizzare il testo.

Nella scheda **Modalità di lettura** puoi modificare:

- **Dimensione del testo**.
- **Carattere**: serif, sans o mono.
- **Interlinea** e **Margini**.
- **Giustifica il testo**.

Nella scheda **Generale** puoi scegliere il colore di sfondo, incluso **Beige**, uno sfondo caldo simile alla carta con testo color seppia.

### Scorrimento automatico {#auto-scroll}

1. Tocca il pulsante ▶ **Scorrimento automatico** nel menu del lettore.
1. Regola la velocità con **Velocità di scorrimento automatico** nella scheda **Modalità di lettura** delle impostazioni del lettore.

Mentre lo scorrimento automatico è in corso, lo schermo resta acceso.
Tocca lo schermo per metterlo in pausa. Scorrere lo mette in pausa solo per un attimo, poi riprende.
Quando un capitolo finisce, prosegue nel successivo e si ferma alla fine dell'ultimo capitolo.

## Download {#downloads}

I capitoli dei romanzi possono essere scaricati come quelli dei manga, e i capitoli scaricati si possono leggere offline.
Compaiono nella scheda **Manga** della coda dei download.

## Romanzi locali {#local-novels}

Per leggere i tuoi file `.epub`, usa la **Sorgente romanzi locali** nella scheda **Fonti Romanzi**.
Puoi importarli dall'app o metterli nella cartella `localnovel`. La [guida alla fonte locale per romanzi](/docs/guides/local-novel-source/) spiega come fare.

## Organizzare i tuoi romanzi {#organizing-your-novels}

- **Categorie:** le categorie dei romanzi sono separate da quelle dei manga. Gestiscile in <nav to="categories"> -> **Romanzi**.
- **Impostazioni della libreria:** filtri, filtri per tag, raggruppamento, voci fissate, numero di colonne e [serie personalizzate](/docs/faq/library#how-do-i-group-several-entries-into-one-series) funzionano come nella libreria dei manga, ma vengono salvati separatamente.
- **Novità e cronologia:** i romanzi hanno una propria sottoscheda **Romanzi** in Novità e Cronologia, visibile quando la scheda **Romanzi** è nella barra di navigazione.
- **Aggiornamenti della libreria:** aggiornando la libreria dei romanzi si aggiornano solo i romanzi. Per scegliere quali categorie di romanzi includere o escludere dagli aggiornamenti automatici, vai in <nav to="library"> e tocca **Categorie dei romanzi** sotto **Aggiornamenti globali**.
- **Migrazione:** usa la scheda **Migra Romanzi** in <nav to="main_browse">. I romanzi vengono abbinati solo a fonti di romanzi.
- **Tracciamento:** i romanzi usano gli stessi tracker dei manga. Consulta [Tracciamento](/docs/guides/tracking#light-novels).
- **Backup:** i romanzi e le loro categorie sono inclusi nei tuoi backup.
