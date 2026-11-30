---
title: Úložiště
titleTemplate: Často kladené otázky
description: Vysvětlení oprávnění k úložišti.
---

# Umístění úložiště {#storage-location}

Nekoyomi ve vybraném umístění úložiště spravuje několik věcí, včetně automatických záloh, stažených kapitol a lokálního zdroje.

Struktura složek vypadá takto:

:::info Příklad
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
    <span class="folder root">[vámi vybrané umístění úložiště]</span>
    <li>
      <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Soubor" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Soubor" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder dynamic">Název zdroje (LANG)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
                <span class="folder dynamic">Název anime</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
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
                <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
                <span class="folder dynamic">Název série</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="Komprimovaný soubor" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="Komprimovaný soubor" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder dynamic">Název anime</span>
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
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder dynamic">Název jiného anime</span>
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
      <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder dynamic">Název série</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Komprimovaný soubor" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Komprimovaný soubor" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder dynamic">Název jiné série</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Komprimovaný soubor" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder dynamic">Název novely</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Soubor" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="Soubor" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Soubor písma" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Soubor písma" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Soubor skriptu" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Konfigurační soubor skriptu" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Předpony názvů souborů záloh jsou pro aplikaci jedinečné, aby nedocházelo ke konfliktům mezi forky.

## Migrace z verze v0.14.x nebo starší {#migrating-from-v0-14-x-or-earlier}

Pokud jste dříve používali výchozí umístění, jednoduše vyberte existující složku `Nekoyomi`.

::: warning
Pokud už máte složku `downloads`, měli byste vybrat její nadřazenou složku (pokud je to možné; nevybírejte kořen úložiště), nebo byste měli stažené soubory přesunout do nového umístění.

Všimněte si, že ve výše uvedeném příkladu je `downloads` složka _uvnitř_ nastavovaného umístění a jednotlivé složky zdrojů jsou _uvnitř_ této složky `downloads`.
:::

Pokud potřebujete změnit umístění úložiště nebo jste přesouvali soubory mimo aplikaci, možná budete muset aplikaci přimět, aby soubory znovu zkontrolovala: přejděte do <nav to="data-and-storage"> (nebo <nav to="advanced">) a klepněte na **Znovu prohledat stažené**.

# Scoped Storage {#scoped-storage}

Od Androidu 11 musí většina aplikací používat [Scoped Storage](https://developer.android.com/about/versions/11/privacy/storage) (omezený přístup k úložišti), který zvyšuje bezpečnost uživatelů tím, že aplikace nemohou číst vše, co je v zařízení.

Zavedení **Scoped Storage** ovlivňuje různé funkce **Nekoyomi** související s úložištěm.
Tyto funkce mohou být pomalejší kvůli zpoždění, které je pro **Scoped Storage** typické, jak je podrobně popsáno [zde](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

To může ovlivnit například mazání kapitol, dobu načítání knihovny, přístup k lokálním souborům, jako jsou stažené soubory nebo lokální zdroj, a další. Pokud vám záleží na rychlosti odezvy, doporučujeme jako vždy používat místo SD karet vnitřní úložiště.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
