---
title: Lokální zdroj novel
titleTemplate: Návody
description: Čtěte v Nekoyomi své vlastní light novely ve formátu EPUB pomocí lokálního zdroje novel.
---

# Lokální zdroj novel {#local-novel-source}

Pokud máte light novely jako soubory `.epub`, můžete je v **Nekoyomi** číst pomocí **Lokálního zdroje novel**.
Patří do vaší knihovny novel, aktualizací a historie a otevírají se v [textové čtečce](/docs/guides/novels#reading).

## Import z aplikace {#importing-from-the-app}

Nejjednodušší způsob, jak přidat novely, je importovat je přímo v **Nekoyomi**, bez správce souborů.

1. Otevřete kartu **Zdroje novel** v <nav to="main_browse"> a klepněte na **Lokální zdroj novel**.
1. Klepněte na tlačítko **Importovat** na panelu nástrojů.
1. Zadejte název novely.
1. Klepněte na **Přidat soubory** nebo **Přidat složku** a vyberte své soubory `.epub`. Jiné typy souborů se přeskočí.
1. Klepněte na **Importovat** a novela se objeví v lokálním zdroji novel.

**Nekoyomi** zkopíruje soubory do své složky `localnovel`, takže vaše původní soubory zůstanou nedotčené.
Chcete-li později přidat další svazky, importujte je pod stejným názvem.

::: tip Smazání lokálních novel
Podržte novelu v lokálním zdroji novel a zvolte **Smazat z lokálního zdroje**. Odstraníte tak novelu i její zkopírované soubory.
:::

## Vytvoření lokálních novel {#creating-local-novels}

1. Ve vašem umístění úložiště (např. `/Nekoyomi/`) by měla být složka `localnovel`. Do ní vložte své novely (např. `/Nekoyomi/localnovel/`).
1. Nyní byste měli mít k novelám přístup na kartě **Zdroje novel** v <nav to="main_browse"> v části **Lokální zdroj novel**.

Pokud později přidáte další soubory, obnovte seznam kapitol stažením dolů.

Podporovaný formát je `.epub`.

### Struktura složek {#folder-structure}

Každá novela potřebuje ve složce `localnovel` vlastní složku. Název složky je názvem novely.
Každý soubor `.epub` v ní představuje jednu kapitolu, takže můžete mít jeden soubor na svazek.
Kapitoly se číslují podle názvů souborů.

:::info Příklad
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
    <span class="folder root">[vaše umístění úložiště]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
      <span class="folder main">[název novely]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Soubor" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Soubor" class="tree-icon icon-file">
          <span class="file">Svazek 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Soubor" class="tree-icon icon-file">
          <span class="file">Svazek 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## Obaly a podrobnosti {#covers-and-details}

- **Obal:** jako obal se použije obrázek s názvem `cover` (např. `cover.jpg`) ve složce novely. Pokud tam žádný není, **Nekoyomi** použije první obrázek z prvního souboru `.epub` a uloží ho jako `cover.jpg`.
- **Autor a popis:** načítají se ze souborů `.epub`.
- **Názvy kapitol:** každá kapitola převezme název uložený v jejím souboru `.epub`.

Chcete-li podrobnosti nastavit sami, přidejte do složky novely soubor `details.json` (a pro názvy kapitol soubor `chapters.json`), jak je vysvětleno v [návodu k pokročilým úpravám](/docs/guides/local-manga-source/advanced). Pro novely to funguje stejně.

::: tip
Soubor `.epub`, který obsahuje převážně obrázky (například svazek mangy), se místo v textové čtečce otevře ve čtečce mangy.
Lokální novely nelze stahovat, protože už jsou ve vašem zařízení.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
