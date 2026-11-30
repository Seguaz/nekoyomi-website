---
title: Modifica avanzata
titleTemplate: Fonte locale - Guide
description: Modifica avanzata dei metadati delle serie locali per organizzare meglio la libreria.
---

# Modifica avanzata {#advanced-editing}
Modifica avanzata dei metadati delle serie locali per organizzare meglio la libreria.

## Modificare i dettagli delle serie locali {#editing-local-series-details}

È possibile aggiungere dettagli alle serie locali.
Come per le serie di altre fonti, puoi aggiungere informazioni sulla serie come i tag `author`, `artist`, `description` e `genre`.

Per importare i dettagli insieme alle tue serie locali, devi creare un file JSON chiamato `details.json`.
Deve trovarsi all'interno della cartella **Serie**.
Questo file conterrà i dettagli estesi della serie in formato `JSON`.
Puoi vedere nell'esempio qui sotto come strutturare il file.
Una volta inserito il file, l'app dovrebbe caricare i dati la prima volta che apri la serie, oppure puoi trascinare verso il basso per aggiornare i dettagli.

Puoi copiare il seguente esempio e modificare i dettagli come preferisci:

```json
{
  "title": "Example Title",
  "author": "Example Author",
  "artist": "Example Artist",
  "description": "Example Description",
  "genre": ["genre 1", "genre 2", "etc"],
  "status": "0",
  "_status values": ["0 = Unknown", "1 = Ongoing", "2 = Completed", "3 = Licensed", "4 = Publishing finished", "5 = Cancelled", "6 = On hiatus"]
}
```
::: tip
Se non vuoi creare il file `details.json` a mano, puoi usare l'app Android [Koguma](https://github.com/ghostbear/koguma/releases/latest) o [questo sito web](https://aniyomi-local.netlify.app/manga)
:::

## Modificare i dettagli dei capitoli {#editing-chapter-details}

Allo stesso modo, i dettagli di ogni capitolo possono essere personalizzati con un file JSON.

Per personalizzare i dettagli, crea un file JSON chiamato `chapters.json`.
Deve trovarsi all'interno della cartella **Serie**.
La struttura di questo file JSON sarà un elenco di oggetti JSON.
Ogni oggetto JSON deve contenere una chiave `chapter_number` e, facoltativamente, una chiave `name`, `date_upload` o `scanlator`.

Ecco un esempio:

```json
[
  {
    "chapter_number": 1,
    "name": "Ch 1 - His Name Is...",
    "date_upload": "2022-03-22T00:00:00"
  },
  {
    "chapter_number": 1.5,
    "name": "Ch 1.5 - Genius",
    "scanlator": "TranslatingTeam"
  }
]
```
::: warning Per tua informazione
Poiché Nekoyomi usa la chiave `chapter_number` per abbinare i capitoli, l'ordine degli oggetti JSON nell'elenco non ha importanza.
:::

## Usare un'immagine di copertina personalizzata {#using-a-custom-cover-image}

È anche possibile usare un'immagine personalizzata come copertina per ogni serie locale.

Per farlo, basta mettere il file dell'immagine, che deve chiamarsi `cover.jpg`, nella radice della cartella della serie.
L'app userà quindi la tua immagine personalizzata nell'elenco della fonte locale.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
