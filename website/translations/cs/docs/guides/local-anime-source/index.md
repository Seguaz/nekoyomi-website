---
title: Lokální zdroj anime
titleTemplate: Návody
description: Pro uživatele, kteří si chtějí stahovat a uspořádávat vlastní média.
---

# Lokální zdroj anime {#local-anime-source}

Pokud si rádi stahujete a uspořádáváte svá média, budete chtít vědět, jak v Nekoyomi spravovat vlastní anime.

::: warning
Tato stránka popisuje některé pokročilé funkce.
:::

## Import z aplikace {#importing-from-the-app}

Nejjednodušší způsob, jak přidat anime, je importovat ho přímo v **Nekoyomi**, bez správce souborů.

1. Otevřete <nav to="sources"> a klepněte na **Lokální zdroj anime**.
1. Klepněte na tlačítko **Importovat** na panelu nástrojů.
1. Zadejte název anime.
1. Klepněte na **Přidat soubory** nebo **Přidat složku** a vyberte, co chcete importovat. Videa v podsložkách jednotlivých epizod se importují jako epizody.
1. Potvrďte a anime se objeví v lokálním zdroji anime.

**Nekoyomi** zkopíruje soubory do své složky `localanime`, takže vaše původní soubory zůstanou nedotčené.

::: tip Smazání lokálního anime
Podržte anime v lokálním zdroji anime a zvolte **Smazat z lokálního zdroje**. Odstraníte tak anime i jeho zkopírované soubory.
Pokud stejný titul později importujete znovu, začne se od nuly.
:::

## Vytvoření lokálních sérií {#creating-local-series}

1. V umístění, které jste zadali jako umístění úložiště (např. `/Nekoyomi/`), by měla být složka `localanime`. Do ní vložte správně strukturované série (např. `/Nekoyomi/localanime/`).

    > Pokud přidáváte série do složek, doporučujeme do lokální složky přidat soubor s názvem `.nomedia`, aby se obrázky a videa nezobrazovaly v galerii.

1. Nyní byste měli mít k sériím přístup v <nav to="sources"> v části **Lokální zdroj anime**.

Pokud přidáte další epizody, budete muset seznam epizod obnovit ručně (stažením seznamu dolů).

Podporované formáty epizod jsou videosoubory `.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.wmv` a `.flv`.

### Struktura složek {#folder-structure}

Aby Nekoyomi lokální série správně zpracovalo, vyžaduje konkrétní strukturu složek.
Lokální anime se načítá ze složky `localanime`.
Každá série musí mít složku `Anime`.
Do složky Anime pak patří videa.
Další informace o archivních souborech najdete níže.
Můžete vycházet z následujícího příkladu:

:::info Příklad
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
    <span class="folder root">[vaše umístění úložiště]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="Složka" class="tree-icon icon-folder">
      <span class="folder main">[název anime]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Soubor" class="tree-icon icon-jpeg">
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
