---
title: Lokální zdroj
titleTemplate: Návody
description: Pro uživatele, kteří si chtějí stahovat a uspořádávat vlastní média.
---

# Lokální zdroj {#local-source}

Pokud si rádi stahujete a uspořádáváte svá média, budete chtít vědět, jak v Nekoyomi spravovat vlastní série.

::: warning
Tato stránka popisuje některé pokročilé funkce.
:::

## Import z aplikace {#importing-from-the-app}

Nejjednodušší způsob, jak přidat série, je importovat je přímo v **Nekoyomi**, bez správce souborů.

1. Otevřete <nav to="sources"> a klepněte na **Lokální zdroj**.
1. Klepněte na tlačítko **Importovat** na panelu nástrojů.
1. Zadejte název série.
1. Klepněte na **Přidat soubory** nebo **Přidat složku** a vyberte, co chcete importovat. Podsložky kapitol se zachovají jako kapitoly.
1. Potvrďte a série se objeví v lokálním zdroji.

**Nekoyomi** zkopíruje soubory do své složky `local`, takže vaše původní soubory zůstanou nedotčené.

::: tip Smazání lokálních sérií
Podržte sérii v lokálním zdroji a zvolte **Smazat z lokálního zdroje**. Odstraníte tak sérii i její zkopírované soubory.
Pokud stejný titul později importujete znovu, začne se od nuly.
:::

::: tip Light novely
Pro textové novely ve formátu `.epub` použijte místo toho **Lokální zdroj novel**. Podívejte se do [návodu k light novelám](/docs/guides/novels#local-novels).
:::

## Vytvoření lokálních sérií {#creating-local-series}

1. V umístění, které jste zadali jako umístění úložiště (např. `/Nekoyomi/`), by měla být složka `local`. Do ní vložte správně strukturované série (např. `/Nekoyomi/local/`).

    > Pokud přidáváte série do složek, doporučujeme do lokální složky přidat soubor s názvem `.nomedia`, aby se obrázky nezobrazovaly v galerii.

1. Nyní byste měli mít k sériím přístup v <nav to="sources"> v části **Lokální zdroj**.

Pokud přidáte další kapitoly, budete muset seznam kapitol obnovit ručně (stažením seznamu dolů).

Podporované formáty kapitol jsou složky s obrázky (například `.jpg`, `.png` atd.) nebo archivní soubory (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` a `EPUB`).
Chcete-li číst light novely ve formátu `.epub` jako text, použijte místo toho [Lokální zdroj novel](/docs/guides/local-novel-source/).
Lepší výkon však můžete čekat u složek a souborů `ZIP`/`CBZ`.

Mějte na paměti, že jedna složka nebo jeden archivní soubor se považuje za jednu kapitolu. Nekoyomi například automaticky nerozdělí soubor `EPUB`, který obsahuje více kapitol, na samostatné kapitoly v aplikaci.

### Struktura složek {#folder-structure}

Aby Nekoyomi lokální série správně zpracovalo, vyžaduje konkrétní strukturu složek.
Lokální série se načítají ze složky `local`.
Každá série musí mít složku `Series` a složku `Chapter`.
Do složky kapitoly pak patří obrázky.
Další informace o archivních souborech najdete níže.
Můžete vycházet z následujícího příkladu:

:::info Příklad
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
    <span class="folder root">[vaše umístění úložiště]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
      <span class="folder main">[název série]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Soubor" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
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

Nekoyomi uvidí v jedné sérii tři kapitoly.
Cesta ke složce s obrázky musí obsahovat název série i název kapitoly (jak je vidět výše).

### Archivní soubory {#archive-files}

Archivní soubory, jako je `ZIP`/`CBZ`, jsou podporovány, struktura složek uvnitř nich však ne.
Všechny složky uvnitř archivního souboru se ignorují.
Archiv musíte umístit do složky `Series`, přičemž jeho název se stane názvem kapitoly (`Chapter`).
Všechny obrázky uvnitř archivu se bez ohledu na strukturu složek stanou stránkami dané kapitoly.

#### Příklad {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
    <span class="folder root">[vaše umístění úložiště]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
      <span class="folder main">[název série]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Soubor" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Komprimovaný soubor" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Soubor" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Soubor" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Komprimovaný soubor" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Soubor" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Soubor" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Komprimovaný soubor" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Soubor" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Soubor" class="tree-icon icon-jpeg">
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
