---
title: Fonte locale per romanzi
titleTemplate: Guide
description: Leggi le tue light novel in EPUB su Nekoyomi con la fonte locale per romanzi.
---

# Fonte locale per romanzi {#local-novel-source}

Se hai delle light novel in file `.epub`, puoi leggerle in **Nekoyomi** con la **Sorgente romanzi locali**.
Finiscono nella libreria, nelle novità e nella cronologia dei romanzi, e si aprono nel [lettore di testo](/docs/guides/novels#reading).

## Importare dall'app {#importing-from-the-app}

Il modo più semplice per aggiungere romanzi è importarli direttamente da **Nekoyomi**, senza un file manager.

1. Apri la scheda **Fonti Romanzi** in <nav to="main_browse"> e tocca **Sorgente romanzi locali**.
1. Tocca il pulsante **Importa** nella barra degli strumenti.
1. Inserisci un titolo per il romanzo.
1. Tocca **Aggiungi file** o **Aggiungi cartella** e scegli i tuoi file `.epub`. Gli altri tipi di file vengono ignorati.
1. Tocca **Importa** e il romanzo comparirà nella sorgente romanzi locali.

**Nekoyomi** copia i file nella sua cartella `localnovel`, quindi i tuoi file originali non vengono toccati.
Per aggiungere altri volumi in seguito, importali con lo stesso titolo.

::: tip Eliminare romanzi locali
Tieni premuto un romanzo nella sorgente romanzi locali e scegli **Elimina dalla fonte locale** per rimuoverlo insieme ai file copiati.
:::

## Creare romanzi locali {#creating-local-novels}

1. Nella tua posizione di archiviazione (ad es. `/Nekoyomi/`), dovrebbe esserci una cartella `localnovel`. Inserisci al suo interno i tuoi romanzi (ad es. `/Nekoyomi/localnovel/`).
1. Ora dovresti poter accedere ai romanzi nella scheda **Fonti Romanzi** di <nav to="main_browse">, sotto **Sorgente romanzi locali**.

Se in seguito aggiungi altri file, trascina verso il basso l'elenco dei capitoli per aggiornarlo.

Il formato supportato è `.epub`.

### Struttura delle cartelle {#folder-structure}

Ogni romanzo ha bisogno di una propria cartella all'interno di `localnovel`. Il nome della cartella è il titolo del romanzo.
Ogni file `.epub` al suo interno è un capitolo, quindi puoi avere un file per ogni volume.
I capitoli vengono numerati in base al nome dei file.

:::info Esempio
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
    <span class="folder root">[la tua posizione di archiviazione]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
      <span class="folder main">[il titolo del romanzo]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="File" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="File" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## Copertine e dettagli {#covers-and-details}

- **Copertina:** un'immagine chiamata `cover` (ad es. `cover.jpg`) nella cartella del romanzo viene usata come copertina. Se non c'è, **Nekoyomi** usa la prima immagine del primo `.epub` e la salva come `cover.jpg`.
- **Autore e descrizione:** vengono letti dai file `.epub`.
- **Nomi dei capitoli:** ogni capitolo prende il titolo salvato nel suo `.epub`.

Per impostare tu stesso i dettagli, aggiungi un file `details.json` alla cartella del romanzo (e un file `chapters.json` per i nomi dei capitoli), come spiegato nella [guida alla modifica avanzata](/docs/guides/local-manga-source/advanced). Per i romanzi funziona allo stesso modo.

::: tip
Un `.epub` composto soprattutto da immagini (come un volume di manga) si apre nel lettore di manga invece che nel lettore di testo.
I romanzi locali non si possono scaricare, perché sono già sul tuo dispositivo.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
