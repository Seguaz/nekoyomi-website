---
title: Lokalni izvor animea
titleTemplate: Vodiči
description: Za korisnike koji žele sami preuzimati i organizirati svoje medije.
---

# Lokalni izvor animea {#local-anime-source}

Ako volite sami preuzimati i organizirati svoje medije, saznajte kako upravljati vlastitim animeom u aplikaciji Nekoyomi.

::: warning
Na ovoj se stranici opisuju neke napredne značajke.
:::

## Uvoz iz aplikacije {#importing-from-the-app}

Anime najlakše dodajete tako da ga uvezete izravno iz aplikacije **Nekoyomi**, bez upravitelja datoteka.

1. Otvorite <nav to="sources"> i dodirnite **Izvor lokalnog animea**.
1. Dodirnite gumb **Uvezi** na alatnoj traci.
1. Unesite naslov animea.
1. Dodirnite **Dodaj datoteke** ili **Dodaj mapu** i odaberite što želite uvesti. Videozapisi u podmapama pojedinih epizoda uvoze se kao epizode.
1. Potvrdite i anime će se pojaviti u izvoru lokalnog animea.

**Nekoyomi** kopira datoteke u svoju mapu `localanime`, tako da se vaše izvorne datoteke ne diraju.

::: tip Brisanje lokalnog animea
Dugo pritisnite anime u izvoru lokalnog animea i odaberite **Izbriši iz lokalnog** kako biste uklonili njega i njegove kopirane datoteke.
Ako kasnije ponovno uvezete isti naslov, kreće se ispočetka.
:::

## Stvaranje lokalnih serija {#creating-local-series}

1. Na lokaciji koju ste odredili kao lokaciju pohrane (npr. `/Nekoyomi/`) trebala bi postojati mapa `localanime`. U nju stavite ispravno strukturirane serije (npr. `/Nekoyomi/localanime/`).

    > Ako serije dodajete u mapama, preporučuje se u lokalnu mapu dodati datoteku pod nazivom `.nomedia` kako se slike i videozapisi ne bi prikazivali u galeriji.

1. Seriji biste sada trebali moći pristupiti u <nav to="sources"> pod **Izvor lokalnog animea**.

Ako dodate još epizoda, morat ćete ručno osvježiti popis epizoda (povlačenjem popisa prema dolje).

Podržani formati epizoda su videodatoteke `.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.wmv` i `.flv`.

### Struktura mapa {#folder-structure}

Nekoyomi zahtijeva određenu strukturu mapa kako bi se lokalne serije ispravno obradile.
Lokalni anime čita se iz mape `localanime`.
Svaka serija mora imati mapu `Anime`.
Videozapisi se zatim stavljaju u tu mapu animea.
U nastavku potražite više informacija o arhivskim datotekama.
Možete se poslužiti sljedećim primjerom:

:::info Primjer
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
    <span class="folder root">[vaša lokacija pohrane]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
      <span class="folder main">[naslov animea]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Datoteka" class="tree-icon icon-jpeg">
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
