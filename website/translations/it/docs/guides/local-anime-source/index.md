---
title: Fonte locale per anime
titleTemplate: Guide
description: Per chi vuole scaricare e organizzare i propri contenuti multimediali.
---

# Fonte locale per anime {#local-anime-source}

Se ti piace scaricare e organizzare i tuoi contenuti multimediali, ti conviene sapere come gestire i tuoi anime in Nekoyomi.

::: warning
Questa pagina approfondisce alcune funzioni avanzate.
:::

## Importare dall'app {#importing-from-the-app}

Il modo più semplice per aggiungere anime è importarli direttamente da **Nekoyomi**, senza un file manager.

1. Apri <nav to="sources"> e tocca **Sorgente anime locali**.
1. Tocca il pulsante **Importa** nella barra degli strumenti.
1. Inserisci un titolo per l'anime.
1. Tocca **Aggiungi file** o **Aggiungi cartella** e scegli cosa importare. I video contenuti in sottocartelle per episodio vengono importati come episodi.
1. Conferma e l'anime comparirà nella sorgente anime locali.

**Nekoyomi** copia i file nella sua cartella `localanime`, quindi i tuoi file originali non vengono toccati.

::: tip Eliminare anime locali
Tieni premuto un anime nella sorgente anime locali e scegli **Elimina dalla fonte locale** per rimuoverlo insieme ai file copiati.
Se in seguito importi di nuovo lo stesso titolo, ripartirà da zero.
:::

## Creare serie locali {#creating-local-series}

1. Nella posizione che hai indicato come posizione di archiviazione (ad es. `/Nekoyomi/`), dovrebbe esserci una cartella `localanime`. Inserisci al suo interno le serie strutturate correttamente (ad es. `/Nekoyomi/localanime/`).

    > Se aggiungi serie in cartelle, ti consigliamo di aggiungere un file chiamato `.nomedia` alla cartella locale, così immagini e video non compariranno nella galleria.

1. Ora dovresti poter accedere alle serie in <nav to="sources">, sotto **Sorgente anime locali**.

Se aggiungi altri episodi, dovrai aggiornare manualmente l'elenco degli episodi (trascinandolo verso il basso).

I formati di episodio supportati sono i file video `.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.wmv` e `.flv`.

### Struttura delle cartelle {#folder-structure}

Nekoyomi richiede una struttura di cartelle specifica perché le serie locali vengano elaborate correttamente.
Gli anime locali vengono letti dalla cartella `localanime`.
Ogni serie deve avere una cartella `Anime`.
I video vanno poi inseriti nella cartella Anime.
Qui sotto trovi maggiori informazioni sui file di archivio.
Puoi fare riferimento al seguente esempio:

:::info Esempio
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
    <span class="folder root">[la tua posizione di archiviazione]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
      <span class="folder main">[il titolo dell'anime]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="File" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
          <span class="file jpg">ep01<span class="file-extension">.mp4</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
          <span class="file jpg">ep02<span class="file-extension">.mkv</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
