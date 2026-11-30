---
title: Lokální zdroje
titleTemplate: Procházet - Často kladené otázky
description: Často kladené otázky o lokálních zdrojích anime, mangy a novel.
---

# Lokální zdroje {#local-anime-manga-source}
Často kladené otázky o lokálních zdrojích anime, mangy a novel.

## Jak mohu importovat své stažené série? {#how-can-i-import-my-downloaded-series}
Postup krok za krokem najdete v návodech k [lokálnímu zdroji mangy](/docs/guides/local-manga-source/), [lokálnímu zdroji anime](/docs/guides/local-anime-source/) a [lokálnímu zdroji novel](/docs/guides/local-novel-source/).

## Co dělat, když nemohu najít složku Nekoyomi? {#what-should-i-do-if-i-can-t-find-the-nekoyomi-folder}
Pokud složka **Nekoyomi** není vidět, vytvořte ji pomocí správce souborů.

## Jak vyřešit prázdné obaly? {#how-can-i-resolve-empty-blank-covers}
Občas se obaly lokálních sérií nemusí zobrazit.

1. Ověřte, že máte správně uspořádanou strukturu složek.
   * Pro kontrolu otevřete sérii s chybějícím obalem a zjistěte, zda v aplikaci můžete sledovat epizody/číst kapitoly.
   * Pokud ne, nejdříve postupujte podle [uvedeného návodu](/docs/guides/local-anime-source/#folder-structure).
1. Pořiďte snímek obrazovky zhlédnutých epizod/přečtených kapitol a pak sérii odeberte z knihovny.
1. Přejděte do <nav to="advanced"> a klepněte na **Vyčistit databázi**.
   * Tato akce ovlivní pouze série, které nejsou ve vaší knihovně.
2. Vraťte se do <nav to="sources">, otevřete **Lokální zdroj anime**, **Lokální zdroj mangy** nebo **Lokální zdroj novel** a najděte sérii.
   * Problém s obalem by nyní měl být vyřešen.
   * Znovu přidejte sérii do knihovny, označte zhlédnuté epizody/přečtené kapitoly a v případě potřeby znovu zapněte sledování.

Související issue na GitHubu: [#932](https://git.mihon.tech/tachiyomi/tachiyomi/issues/932)
