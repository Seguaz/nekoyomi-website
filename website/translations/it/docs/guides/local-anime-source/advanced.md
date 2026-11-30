---
title: Modifica avanzata
titleTemplate: Fonte locale per anime - Guide
description: Modifica avanzata dei metadati degli anime locali per organizzare meglio la libreria.
---

# Modifica avanzata {#advanced-editing}
Modifica avanzata dei metadati degli anime locali per organizzare meglio la libreria.

## Modificare i dettagli degli anime locali {#editing-local-anime-details}

È possibile aggiungere dettagli agli anime locali.
Come per gli anime di altre fonti, puoi aggiungere informazioni sulla serie come i tag `author`, `artist`, `description` e `genre`.

Per importare i dettagli insieme ai tuoi anime locali, devi creare un file JSON chiamato `details.json`.
Deve trovarsi all'interno della cartella **Anime**.
Questo file conterrà i dettagli estesi della serie in formato `JSON`.
Puoi vedere nell'esempio qui sotto come strutturare il file.
Una volta inserito il file, l'app dovrebbe caricare i dati la prima volta che apri l'anime, oppure puoi trascinare verso il basso per aggiornare i dettagli.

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
Se non vuoi creare il file `details.json` a mano, puoi usare [questo sito web](https://aniyomi-local.netlify.app)
:::

## Modificare i dettagli degli episodi {#editing-episode-details}

Allo stesso modo, i dettagli di ogni episodio possono essere personalizzati con un file JSON.

Per personalizzare i dettagli, crea un file JSON chiamato `episodes.json`.
Deve trovarsi all'interno della cartella **Anime**.
La struttura di questo file JSON sarà un elenco di oggetti JSON.
Ogni oggetto JSON deve contenere una chiave `episode_number` e, facoltativamente, una chiave `name`, `date_upload` o `scanlator`.

Ecco un esempio:

```json
[
  {
    "episode_number": 1,
    "name": "Ep 1 - Good vs. Evil",
    "date_upload": "2023-01-26T00:00:00"
  },
  {
    "episode_number": 1.5,
    "name": "Ep 1.5 - Inori",
    "scanlator": "Ending"
  }
]
```
::: warning Per tua informazione
Poiché Nekoyomi usa la chiave `episode_number` per abbinare gli episodi, l'ordine degli oggetti JSON nell'elenco non ha importanza.
:::

## Usare un'immagine di copertina personalizzata {#using-a-custom-cover-image}

È anche possibile usare un'immagine personalizzata come copertina per ogni serie locale.

Per farlo, basta mettere il file dell'immagine, che deve chiamarsi `cover.jpg`, nella radice della cartella dell'anime.
L'app userà quindi la tua immagine personalizzata nell'elenco della fonte locale per anime.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
