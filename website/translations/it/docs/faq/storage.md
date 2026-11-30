---
title: Archiviazione
titleTemplate: Domande frequenti
description: Comprendere i permessi di archiviazione.
---

# Posizione di archiviazione {#storage-location}

Nekoyomi gestisce diversi elementi all'interno di una posizione di archiviazione selezionata, tra cui i backup automatici, i capitoli scaricati e la fonte locale.

Ecco come è strutturata la cartella:

:::info Esempio
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
    <span class="folder root">[la posizione di archiviazione che hai selezionato]</span>
    <li>
      <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="File" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="File" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder dynamic">Nome della fonte (LANG)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
                <span class="folder dynamic">Titolo dell'anime</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="Video" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
                <span class="folder dynamic">Titolo della serie</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="File compresso" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="File compresso" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder dynamic">Titolo dell'anime</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder dynamic">Titolo di un altro anime</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder dynamic">Titolo della serie</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="File compresso" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="File compresso" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder dynamic">Titolo di un'altra serie</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="File compresso" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder dynamic">Titolo del romanzo</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="File" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="File" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="File del carattere" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="File del carattere" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="File di script" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Cartella" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="File di configurazione dello script" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

I prefissi dei nomi dei file di backup sono specifici dell'app, per evitare possibili conflitti tra i fork.

## Migrazione dalla v0.14.x o precedenti {#migrating-from-v0-14-x-or-earlier}

Se prima usavi le posizioni predefinite, seleziona semplicemente la cartella `Nekoyomi` esistente.

::: warning
Se hai già una cartella `downloads`, dovresti selezionare la sua cartella superiore (se possibile; evita di scegliere la radice della memoria) oppure spostare i tuoi download in una nuova posizione.

Nota che nell'esempio illustrato sopra `downloads` è una cartella _all'interno_ della posizione impostata, e le singole cartelle delle fonti sono _all'interno_ di quella cartella `downloads`.
:::

Se devi cambiare la posizione di archiviazione o hai spostato dei file dall'esterno dell'app, potrebbe essere necessario forzare l'app a ricontrollare i file andando in <nav to="data-and-storage"> (o in <nav to="advanced">) e toccando **Reindicizza i download**.

# Scoped Storage {#scoped-storage}

A partire da Android 11, la maggior parte delle app è obbligata a usare lo [Scoped Storage](https://developer.android.com/about/versions/11/privacy/storage) per offrire maggiore sicurezza agli utenti, così che le app non possano leggere tutto il contenuto del dispositivo.

L'introduzione dello **Scoped Storage** influisce su varie funzioni di **Nekoyomi** legate all'archiviazione.
Queste funzioni possono diventare più lente a causa della latenza intrinseca dello **Scoped Storage**, come spiegato nel dettaglio [qui](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

Questo può influire su operazioni come l'eliminazione dei capitoli, i tempi di caricamento della libreria, l'accesso ai file locali come i download o la fonte locale, e altro ancora. Come sempre, se la latenza è un problema, è consigliabile usare la memoria interna anziché le schede SD.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
