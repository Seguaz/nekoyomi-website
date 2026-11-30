---
title: Migrace zdrojů
titleTemplate: Návody
description: Migrace je proces přesunu sérií mezi zdroji bez ztráty postupu.
---

# Migrace zdrojů {#source-migration}
Migrace je proces přesunu sérií mezi zdroji bez ztráty postupu. Nejčastěji se používá, když zdroj přestane být dostupný nebo když je jiný zdroj aktuálnější.

::: warning
Vždy se ujistěte, že máte zálohu pro případ, že se stane něco nečekaného.
:::

::: danger
Stažené epizody/kapitoly se při migraci nepřenášejí.

Při migraci se staženými epizodami/kapitolami mohou stažené soubory zůstat na původním místě.
Ty pak budete muset odstranit ručně pomocí správce souborů.
:::

## Návod k migraci {#migration-guide}

::::tabs
==Nekoyomi
### Migrace ze série {#migrating-from-series}

1. Otevřete **sérii** ve své knihovně.
1. Klepněte na **Další možnosti** -> **Přesunout**.
    > **Nekoyomi** provede globální vyhledávání ve všech zdrojích, které máte nainstalované a povolené.
1. Vyberte **zdroje**, ve kterých chcete hledat a _do_ kterých chcete migrovat, a klepněte na šipku vpravo dole.
1. Počkejte, až se série najde, vpravo nahoře zvolte _hotovo_ a máte hotovo.

    > Pokud se série nenajde nebo je nalezena špatně, můžete ji vyhledat ručně stisknutím Další možnosti -> **Hledat ručně**

### Migrace ze zdroje {#migrating-from-source}

1. Klepněte na Procházet na spodním navigačním panelu.
1. Otevřete nahoře kartu **Přenést anime**, **Přenést manga** nebo **Přesunout novely**.
1. Vyberte **zdroj**, _ze_ kterého chcete migrovat.
1. Klepněte na **sérii**, kterou chcete _ze_ **zdroje** migrovat.

    > **Nekoyomi** provede globální vyhledávání ve všech zdrojích, které máte nainstalované a povolené.
1. Klepnutím na náhled **série** vyberte **zdroj**, _do_ kterého chcete migrovat.
1. Zvolte, která data chcete přenést, a máte hotovo.

### Migrace několika sérií najednou {#migrating-several-series-at-once}

1. Klepněte na Procházet na spodním navigačním panelu a otevřete kartu **Přenést anime**, **Přenést manga** nebo **Přesunout novely**.
1. Vyberte **zdroj**, _ze_ kterého chcete migrovat.
1. Podržením **série** zahájíte výběr, pak klepněte na další série, které chcete migrovat (nebo použijte **Vybrat vše**).
1. Klepněte na šipku **Přesunout** na panelu nástrojů. **Nekoyomi** pro každou sérii prohledá vaše zdroje a zobrazí nejlepší nalezenou shodu.
1. Zkontrolujte výsledky. Klepnutím na nabídku <nav to="overflow"> na kterékoli kartě můžete ručně vybrat jinou shodu nebo danou sérii přeskočit.
1. Klepněte na **Přesunout vše**.
1. V okně **Vyberte data, která chcete zahrnout** zvolte, co se má přenést (například **Kapitoly** nebo **Epizody**, **Kategorie** a **Vlastní obal**), a zda se mají **Odstranit stažené** soubory staré série.
1. Klepnutím na **Přesunout** starou sérii nahradíte, klepnutím na **Kopírovat** ponecháte obě.

::::

## Priorita zdrojů {#source-priority}

Můžete si zvolit pořadí, ve kterém se při migraci prohledávají zdroje.

1. Na obrazovce migrace otevřete **Priorita zdrojů**.
1. Přetáhněte preferované zdroje nahoru. Shody se hledají nejprve v nich a pak ve zbývajících.
1. Zrušením zaškrtnutí zdroj přeskočíte a pomocí čipů jazyků můžete zobrazit pouze zdroje v daném jazyce.

Stejné pořadí používá i [automatické přepnutí zdroje](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback) v přehrávači videa.

::: tip
Migrace respektuje typy obsahu: novely se párují pouze se zdroji novel a manga pouze se zdroji mangy.
:::
