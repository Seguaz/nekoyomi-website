---
title: Pohrana
titleTemplate: Često postavljana pitanja
description: Razumijevanje dopuštenja za pohranu.
---

# Lokacija pohrane {#storage-location}

Nekoyomi unutar odabrane lokacije pohrane upravlja s nekoliko stvari, uključujući automatske sigurnosne kopije, preuzimanja poglavlja i lokalni izvor.

U nastavku je prikazana struktura mapa:

:::info Primjer
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
    <span class="folder root">[vaša odabrana lokacija pohrane]</span>
    <li>
      <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Datoteka" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Datoteka" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder dynamic">Naziv izvora (LANG)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
                <span class="folder dynamic">Naslov animea</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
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
                <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
                <span class="folder dynamic">Naslov serije</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="Komprimirana datoteka" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="Komprimirana datoteka" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder dynamic">Naslov animea</span>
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
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder dynamic">Naslov drugog animea</span>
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
      <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder dynamic">Naslov serije</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Komprimirana datoteka" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Komprimirana datoteka" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder dynamic">Naslov druge serije</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Komprimirana datoteka" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder dynamic">Naslov novele</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Datoteka" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="Datoteka" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Datoteka fonta" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Datoteka fonta" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Datoteka skripte" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Konfiguracijska datoteka skripte" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Prefiksi naziva datoteka sigurnosnih kopija jedinstveni su za aplikaciju kako bi se izbjegli mogući sukobi između forkova.

## Migracija s verzije v0.14.x ili starije {#migrating-from-v0-14-x-or-earlier}

Ako ste prije koristili zadane lokacije, jednostavno odaberite postojeću mapu `Nekoyomi`.

::: warning
Ako imate postojeću mapu `downloads`, trebali biste odabrati njezinu nadređenu mapu (ako je primjenjivo; izbjegavajte odabir korijena pohrane) ili premjestiti preuzimanja na novu lokaciju.

Obratite pozornost na gornji primjer, u kojem je `downloads` mapa _unutar_ lokacije koja se postavlja, a pojedinačne mape izvora nalaze se _unutar_ te mape `downloads`.
:::

Ako trebate promijeniti lokaciju pohrane ili ste premještali datoteke izvan aplikacije, možda ćete morati prisiliti aplikaciju da ponovno provjeri datoteke tako da odete na <nav to="data-and-storage"> (ili <nav to="advanced">) i dodirnete **Ponovo indeksiraj preuzimanja**.

# Ograničena pohrana (Scoped Storage) {#scoped-storage}

Od Androida 11 većina aplikacija mora koristiti [ograničenu pohranu (Scoped Storage)](https://developer.android.com/about/versions/11/privacy/storage) radi veće sigurnosti korisnika, tako da aplikacije ne mogu čitati sve što je na uređaju.

Uvođenje **ograničene pohrane** utječe na razne funkcije aplikacije **Nekoyomi** povezane s pohranom.
Te funkcije mogu postati sporije zbog kašnjenja svojstvenog **ograničenoj pohrani**, o čemu se detaljno govori [ovdje](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

To može utjecati na zadatke poput brisanja poglavlja, vremena učitavanja biblioteke, pristupa lokalnim datotekama poput preuzimanja ili lokalnog izvora i drugo. Kao i uvijek, ako vam je kašnjenje važno, preporučuje se interna pohrana umjesto SD kartica.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
