---
title: Stahování
titleTemplate: Často kladené otázky
description: Často kladené otázky o stahování.
---

# Stahování {#downloads}
Často kladené otázky o stahování.

## Jak stáhnout více kapitol/epizod nebo sérií současně? {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
Aplikace nepodporuje souběžné stahování z jednoho zdroje, aby nedošlo k zablokování IP adresy kvůli příliš velkému počtu požadavků.
I když to může mít vliv na rychlost, je to lepší než způsobit, že zdroj přestane být dostupný.

Mějte na paměti, že Nekoyomi stahuje souběžně až z pěti různých zdrojů.

## Proč se moje stahování zastavilo uprostřed? {#why-did-my-downloads-stop-midway}
Zastavení stahování uprostřed může souviset s problémy se síťovým připojením nebo se zdrojem.
**Nekoyomi** vás na chyby, ke kterým při pokusech o stažení dojde, upozorní oznámením.

Pokud ztratíte připojení, stahování se pozastaví a po obnovení připojení samo pokračuje.

## Jak zjistím, kolik místa zabírají moje stažené soubory? {#how-can-i-see-how-much-space-my-downloads-use}
Zapněte **Zobrazit velikost stažených souborů** v <nav to="appearance"> a v seznamu uvidíte, kolik místa na disku zabírá každá stažená kapitola nebo epizoda.

## Proč nevidím svá stažení? {#why-can-t-i-see-my-downloads}
Stažené soubory nemusí být rozpoznány z několika důvodů:

* Umístění pro stahování není přístupné.
  > Pokud používáte SD kartu, ujistěte se, že je správně rozpoznána.
* Změnil se název zdroje.
  > Přejmenujte složku zdroje tak, aby odpovídala novému názvu.
* Zdroj změnil název série.
  > Upravte název složky podle aktualizovaného názvu.
* Aplikace nezaznamenala soubory, které jste přesunuli sami.
  > Přejděte do <nav to="data-and-storage"> a klepněte na **Znovu prohledat stažené**.

## Mohu stahovat novely? {#can-i-download-novels}
Ano. Kapitoly novel z rozšíření lze stáhnout a číst offline v textové čtečce.
Zobrazují se na kartě **Manga** ve frontě stahování. Ukládají se jako text, takže se na ně **Uložit jako CBZ archiv** nevztahuje.

## Jak spravovat to, co se stahuje? {#how-do-i-manage-what-s-downloading}
Se staženími ve frontě můžete pracovat v <nav to="download-queue">.

Všechny položky zrušíte klepnutím na tlačítko **Další možnosti** vedle kapitoly série nebo v pravém horním rohu.

Pořadí ve frontě změníte tak, že podržíte ikonu `=` vedle položky ve frontě a přetáhnete ji.

## Mohu používat zároveň vnitřní úložiště i externí SD kartu? {#can-i-use-both-internal-storage-and-external-sd-card-storage}
Ne, musíte si vybrat jedno umístění. Vnitřní úložiště je výkonnější než externí SD karty.

## Proč jsou v galerii fotek v mém zařízení náhledy sérií a epizody? {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
**Nekoyomi** ve výchozím stavu obvykle pomocí souboru `.nomedia` zabraňuje tomu, aby se obrázky/videa sérií ze stažených souborů zobrazovaly v galerii fotek vašeho zařízení.
V některých případech to však nemusí fungovat, jak má.

Rychlým řešením je vytvořit soubor `.nomedia` sami, pojmenovat ho přesně takto a umístit ho do složky se staženými soubory. Pokud se problém týká lokálního zdroje, vložte soubor `.nomedia` do příslušné lokální složky.
