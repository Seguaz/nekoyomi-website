---
title: Lokalni izvor
titleTemplate: Vodiči
description: Za korisnike koji žele sami preuzimati i organizirati svoje medije.
---

# Lokalni izvor {#local-source}

Ako volite sami preuzimati i organizirati svoje medije, saznajte kako upravljati vlastitim serijama u aplikaciji Nekoyomi.

::: warning
Na ovoj se stranici opisuju neke napredne značajke.
:::

## Uvoz iz aplikacije {#importing-from-the-app}

Serije najlakše dodajete tako da ih uvezete izravno iz aplikacije **Nekoyomi**, bez upravitelja datoteka.

1. Otvorite <nav to="sources"> i dodirnite **Lokalni izvor**.
1. Dodirnite gumb **Uvezi** na alatnoj traci.
1. Unesite naslov serije.
1. Dodirnite **Dodaj datoteke** ili **Dodaj mapu** i odaberite što želite uvesti. Podmape poglavlja zadržavaju se kao poglavlja.
1. Potvrdite i serija će se pojaviti u lokalnom izvoru.

**Nekoyomi** kopira datoteke u svoju mapu `local`, tako da se vaše izvorne datoteke ne diraju.

::: tip Brisanje lokalnih serija
Dugo pritisnite seriju u lokalnom izvoru i odaberite **Izbriši iz lokalnog** kako biste uklonili nju i njezine kopirane datoteke.
Ako kasnije ponovno uvezete isti naslov, kreće se ispočetka.
:::

::: tip Light novele
Za tekstualne novele u formatu `.epub` umjesto toga koristite **Izvor lokalnih novela**. Pogledajte [vodič za light novele](/docs/guides/novels#local-novels).
:::

## Stvaranje lokalnih serija {#creating-local-series}

1. Na lokaciji koju ste odredili kao lokaciju pohrane (npr. `/Nekoyomi/`) trebala bi postojati mapa `local`. U nju stavite ispravno strukturirane serije (npr. `/Nekoyomi/local/`).

    > Ako serije dodajete u mapama, preporučuje se u lokalnu mapu dodati datoteku pod nazivom `.nomedia` kako se slike ne bi prikazivale u galeriji.

1. Seriji biste sada trebali moći pristupiti u <nav to="sources"> pod **Lokalni izvor**.

Ako dodate još poglavlja, morat ćete ručno osvježiti popis poglavlja (povlačenjem popisa prema dolje).

Podržani formati poglavlja su mape sa slikama (poput `.jpg`, `.png` itd.) ili arhivske datoteke (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` i `EPUB`).
Da biste light novele u formatu `.epub` čitali kao tekst, umjesto toga koristite [Izvor lokalnih novela](/docs/guides/local-novel-source/).
Ipak, očekujte bolje performanse s mapama i datotekama `ZIP`/`CBZ`.

Imajte na umu da se jedna mapa ili arhivska datoteka smatra jednim poglavljem. Primjerice, Nekoyomi neće automatski podijeliti datoteku `EPUB` koja sadrži više poglavlja na zasebna poglavlja u aplikaciji.

### Struktura mapa {#folder-structure}

Nekoyomi zahtijeva određenu strukturu mapa kako bi se lokalne serije ispravno obradile.
Lokalne serije čitaju se iz mape `local`.
Svaka serija mora imati mapu `Series` i mapu `Chapter`.
Slike se zatim stavljaju u mapu poglavlja.
U nastavku potražite više informacija o arhivskim datotekama.
Možete se poslužiti sljedećim primjerom:

:::info Primjer
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
    <span class="folder root">[vaša lokacija pohrane]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
      <span class="folder main">[naslov serije]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Datoteka" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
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

Nekoyomi će vidjeti tri poglavlja u jednoj seriji.
Putanja do mape sa slikama mora sadržavati i naslov serije i naziv poglavlja (kao što je prikazano gore).

### Arhivske datoteke {#archive-files}

Arhivske datoteke poput `ZIP`/`CBZ` podržane su, ali struktura mapa unutar njih nije.
Sve mape unutar arhivske datoteke zanemaruju se.
Arhivu morate staviti unutar mape `Series`, a njezin naziv postaje naslov `Chapter`.
Sve slike unutar arhive, bez obzira na strukturu mapa, postaju stranice tog poglavlja.

#### Primjer {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
    <span class="folder root">[vaša lokacija pohrane]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
      <span class="folder main">[naslov serije]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Datoteka" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Komprimirana datoteka" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Datoteka" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Datoteka" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Komprimirana datoteka" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Datoteka" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Datoteka" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Komprimirana datoteka" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Datoteka" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Datoteka" class="tree-icon icon-jpeg">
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
