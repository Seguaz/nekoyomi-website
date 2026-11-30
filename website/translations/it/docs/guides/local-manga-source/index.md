---
title: Fonte locale
titleTemplate: Guide
description: Per chi vuole scaricare e organizzare i propri contenuti multimediali.
---

# Fonte locale {#local-source}

Se ti piace scaricare e organizzare i tuoi contenuti multimediali, ti conviene sapere come gestire le tue serie in Nekoyomi.

::: warning
Questa pagina approfondisce alcune funzioni avanzate.
:::

## Importare dall'app {#importing-from-the-app}

Il modo più semplice per aggiungere serie è importarle direttamente da **Nekoyomi**, senza un file manager.

1. Apri <nav to="sources"> e tocca **Fonte locale**.
1. Tocca il pulsante **Importa** nella barra degli strumenti.
1. Inserisci un titolo per la serie.
1. Tocca **Aggiungi file** o **Aggiungi cartella** e scegli cosa importare. Le sottocartelle dei capitoli vengono mantenute come capitoli.
1. Conferma e la serie comparirà nella fonte locale.

**Nekoyomi** copia i file nella sua cartella `local`, quindi i tuoi file originali non vengono toccati.

::: tip Eliminare serie locali
Tieni premuta una serie nella fonte locale e scegli **Elimina dalla fonte locale** per rimuoverla insieme ai file copiati.
Se in seguito importi di nuovo lo stesso titolo, ripartirà da zero.
:::

::: tip Light novel
Per i romanzi di testo in formato `.epub`, usa invece la **Sorgente romanzi locali**. Consulta la [guida alle light novel](/docs/guides/novels#local-novels).
:::

## Creare serie locali {#creating-local-series}

1. Nella posizione che hai indicato come posizione di archiviazione (ad es. `/Nekoyomi/`), dovrebbe esserci una cartella `local`. Inserisci al suo interno le serie strutturate correttamente (ad es. `/Nekoyomi/local/`).

    > Se aggiungi serie in cartelle, ti consigliamo di aggiungere un file chiamato `.nomedia` alla cartella locale, così le immagini non compariranno nella galleria.

1. Ora dovresti poter accedere alle serie in <nav to="sources">, sotto **Fonte locale**.

Se aggiungi altri capitoli, dovrai aggiornare manualmente l'elenco dei capitoli (trascinandolo verso il basso).

I formati di capitolo supportati sono cartelle contenenti immagini (come `.jpg`, `.png`, ecc.) o file di archivio (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` ed `EPUB`).
Per leggere le light novel in `.epub` come testo, usa invece la [Sorgente romanzi locali](/docs/guides/local-novel-source/).
Le prestazioni migliori si ottengono però con le cartelle e con i file `ZIP`/`CBZ`.

Tieni presente che una singola cartella o un singolo file di archivio viene trattato come un unico capitolo. Ad esempio, Nekoyomi non dividerà automaticamente un file `EPUB` che contiene più capitoli in capitoli separati all'interno dell'app.

### Struttura delle cartelle {#folder-structure}

Nekoyomi richiede una struttura di cartelle specifica perché le serie locali vengano elaborate correttamente.
Le serie locali vengono lette dalla cartella `local`.
Ogni serie deve avere una cartella `Series` e una cartella `Chapter`.
Le immagini vanno poi inserite nella cartella del capitolo.
Qui sotto trovi maggiori informazioni sui file di archivio.
Puoi fare riferimento al seguente esempio:

:::info Esempio
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
    <span class="folder root">[la tua posizione di archiviazione]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
      <span class="folder main">[il titolo della serie]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder">chapter_n</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Nekoyomi vedrà tre capitoli in un'unica serie.
Il percorso della cartella con le immagini deve contenere sia il titolo della serie sia il nome del capitolo (come mostrato sopra).

### File di archivio {#archive-files}

I file di archivio come `ZIP`/`CBZ` sono supportati, ma la struttura di cartelle al loro interno no.
Le eventuali cartelle all'interno del file di archivio vengono ignorate.
Devi mettere l'archivio all'interno della cartella `Series`: il suo nome diventerà il titolo del `Chapter`.
Tutte le immagini contenute nell'archivio, indipendentemente dalla struttura delle cartelle, diventeranno le pagine di quel capitolo.

#### Esempio {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
    <span class="folder root">[la tua posizione di archiviazione]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
      <span class="folder main">[il titolo della serie]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="File compresso" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="File compresso" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="File compresso" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
