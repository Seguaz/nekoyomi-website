---
title: Izvor lokalnih novela
titleTemplate: Vodiči
description: Čitajte vlastite EPUB light novele u aplikaciji Nekoyomi pomoću izvora lokalnih novela.
---

# Izvor lokalnih novela {#local-novel-source}

Ako imate light novele u obliku datoteka `.epub`, možete ih čitati u aplikaciji **Nekoyomi** pomoću **Izvora lokalnih novela**.
Pojavljuju se u vašoj biblioteci novela, aktualiziranjima i povijesti, a otvaraju se u [čitaču teksta](/docs/guides/novels#reading).

## Uvoz iz aplikacije {#importing-from-the-app}

Novele najlakše dodajete tako da ih uvezete izravno iz aplikacije **Nekoyomi**, bez upravitelja datoteka.

1. Otvorite karticu **Izvori novela** u <nav to="main_browse"> i dodirnite **Izvor lokalnih novela**.
1. Dodirnite gumb **Uvezi** na alatnoj traci.
1. Unesite naslov novele.
1. Dodirnite **Dodaj datoteke** ili **Dodaj mapu** i odaberite svoje datoteke `.epub`. Ostale vrste datoteka preskaču se.
1. Dodirnite **Uvezi** i novela će se pojaviti u izvoru lokalnih novela.

**Nekoyomi** kopira datoteke u svoju mapu `localnovel`, tako da se vaše izvorne datoteke ne diraju.
Da biste kasnije dodali još svezaka, uvezite ih pod istim naslovom.

::: tip Brisanje lokalnih novela
Dugo pritisnite novelu u izvoru lokalnih novela i odaberite **Izbriši iz lokalnog** kako biste uklonili nju i njezine kopirane datoteke.
:::

## Stvaranje lokalnih novela {#creating-local-novels}

1. Na lokaciji pohrane (npr. `/Nekoyomi/`) trebala bi postojati mapa `localnovel`. U nju stavite svoje novele (npr. `/Nekoyomi/localnovel/`).
1. Novelama biste sada trebali moći pristupiti na kartici **Izvori novela** u <nav to="main_browse"> pod **Izvor lokalnih novela**.

Ako kasnije dodate još datoteka, povucite popis poglavlja prema dolje kako biste ga osvježili.

Podržani format je `.epub`.

### Struktura mapa {#folder-structure}

Svaka novela treba vlastitu mapu unutar mape `localnovel`. Naziv mape je naslov novele.
Svaka datoteka `.epub` u njoj jedno je poglavlje, pa možete imati po jednu datoteku za svaki svezak.
Poglavlja se numeriraju prema nazivima datoteka.

:::info Primjer
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
    <span class="folder root">[vaša lokacija pohrane]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Mapa" class="tree-icon icon-folder">
      <span class="folder main">[naslov novele]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Datoteka" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Datoteka" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Datoteka" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## Naslovnice i pojedinosti {#covers-and-details}

- **Naslovnica:** slika pod nazivom `cover` (npr. `cover.jpg`) u mapi novele koristi se kao naslovnica. Ako je nema, **Nekoyomi** koristi prvu sliku iz prve datoteke `.epub` i sprema je kao `cover.jpg`.
- **Autor i opis:** čitaju se iz datoteka `.epub`.
- **Nazivi poglavlja:** svako poglavlje dobiva naslov pohranjen u njegovoj datoteci `.epub`.

Da biste sami postavili pojedinosti, dodajte datoteku `details.json` u mapu novele (i datoteku `chapters.json` za nazive poglavlja), kao što je objašnjeno u [vodiču za napredno uređivanje](/docs/guides/local-manga-source/advanced). Za novele to funkcionira na isti način.

::: tip
Datoteka `.epub` koja se uglavnom sastoji od slika (poput sveska mange) otvara se u čitaču mange umjesto u čitaču teksta.
Lokalne novele ne mogu se preuzimati jer se već nalaze na vašem uređaju.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
