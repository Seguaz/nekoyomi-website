---
title: Light novely
titleTemplate: Návody
description: Jak v Nekoyomi přidat zdroje novel, číst light novely jako text a uspořádat svou knihovnu novel.
---

# Light novely {#light-novels}

**Nekoyomi** považuje light novely za samostatný typ obsahu vedle anime a mangy.
Novely mají oddělenou knihovnu, oddělené kategorie a vlastní sekce v Aktualizacích a Historii a otevírají se v textové čtečce určené pro dlouhé čtení.

## Zobrazení karty Novely {#show-the-novels-tab}

Nové i stávající instalace ve výchozím stavu nezobrazují kartu **Novely** na spodním panelu.
Dokud ji nepřidáte, můžete knihovnu novel otevřít z karty <nav to="main_more">.

Přidání na spodní panel:

1. Přejděte do <nav to="appearance"> -> **Styl navigace**.
1. Zaškrtněte **Novely** a přetáhněte je na požadované místo.

## Přidání zdrojů novel {#add-novel-sources}

Zdroje novel pocházejí z repozitářů rozšíření pro novely, stejně jako zdroje mangy a anime.

1. Přejděte do <nav to="browse"> -> **Repozitáře rozšíření novel**.
    > Můžete také otevřít kartu **Rozšíření novel** v <nav to="main_browse"> a klepnutím na tlačítko přidat repozitář.
1. Vložte adresu URL repozitáře (obvykle končí na `index.min.json`).
1. Otevřete kartu **Rozšíření novel** v <nav to="main_browse"> a nainstalujte požadovaná rozšíření.
1. Nainstalované zdroje se zobrazí na kartě **Zdroje novel**.

::: warning Formát repozitáře
Nekoyomi používá repozitáře novel ve formátu **tsundoku / NovelSourcery** (`index.min.json` nebo `index.pb`).
Repozitáře vytvořené pro jiné aplikace, jako je Mangayomi nebo LNReader, používají jiný formát a nelze je přidat.
:::

::: tip
Akce **Filtr** na kartách zdrojů a rozšíření novel zobrazuje pouze jazyky novel.
:::

## Čtení {#reading}

Novely se automaticky otevírají v textové čtečce.
V rámci sekce čtete posouváním a mezi sekcemi se přesouváte přejetím prstem. Ilustrace kapitol a obaly se zobrazují přímo v textu.
Kapitola se označí jako přečtená, až když dojdete na konec jejího textu, ne když ji otevřete.

### Nastavení čtečky {#reader-settings}

Otevřete nastavení čtečky (tlačítko ⚙ v nabídce čtečky) a přizpůsobte si text.

Na kartě **Režim čtení** můžete změnit:

- **Velikost textu**.
- **Písmo**: patkové, bezpatkové nebo neproporcionální.
- **Řádkování** a **Okraje**.
- **Zarovnat text do bloku**.

Na kartě **Obecné** můžete zvolit barvu pozadí, včetně **Béžové**, teplého pozadí připomínajícího papír se sépiovým textem.

### Automatické posouvání {#auto-scroll}

1. Klepněte na tlačítko ▶ **Automatické posouvání** v nabídce čtečky.
1. Rychlost upravíte pomocí **Rychlost automatického posouvání** na kartě **Režim čtení** v nastavení čtečky.

Během automatického posouvání zůstává obrazovka zapnutá.
Klepnutím na obrazovku ho pozastavíte. Přejetí prstem ho pozastaví jen na chvíli a pak pokračuje dál.
Když kapitola skončí, pokračuje do další a zastaví se na konci poslední kapitoly.

## Stahování {#downloads}

Kapitoly novel lze stahovat stejně jako kapitoly mangy a stažené kapitoly můžete číst offline.

## Lokální novely {#local-novels}

Chcete-li číst své vlastní soubory `.epub`, použijte **Lokální zdroj novel** na kartě **Zdroje novel**.

### Import z aplikace {#importing-from-the-app}

1. Otevřete **Lokální zdroj novel**.
1. Klepněte na tlačítko **Importovat** na panelu nástrojů.
1. Zadejte název, pak přidejte soubory `.epub` (nebo celou složku) a potvrďte.

### Ruční přidání souborů {#adding-files-manually}

Novely můžete také vložit do složky `localnovel` ve vašem umístění úložiště (např. `/Nekoyomi/localnovel/`), s jednou složkou pro každou novelu:

```
Nekoyomi/
└── localnovel/
    └── Novel title/
        ├── Volume 1.epub
        └── Volume 2.epub
```

Soubory EPUB v lokálním zdroji novel se počítají jako novely: patří do knihovny novel, aktualizací a historie a otevírají se v textové čtečce.

## Uspořádání novel {#organizing-your-novels}

- **Kategorie:** kategorie novel jsou oddělené od kategorií mangy. Spravujte je v <nav to="categories"> -> **Novely**.
- **Nastavení knihovny:** filtry, filtry štítků, seskupování, připnutí, počet sloupců a [vlastní série](/docs/faq/library#how-do-i-group-several-entries-into-one-series) fungují stejně jako v knihovně mangy, ale ukládají se zvlášť.
- **Aktualizace a historie:** novely mají v Aktualizacích a Historii vlastní podkartu **Novely**.
- **Aktualizace knihovny:** obnovení knihovny novel aktualizuje pouze novely. Které kategorie novel se zahrnou do automatických aktualizací nebo se z nich vyloučí, zvolíte v <nav to="library">.
- **Migrace:** použijte kartu **Přesunout novely** v <nav to="main_browse">. Novely se párují pouze se zdroji novel.
- **Zálohy:** novely a jejich kategorie jsou součástí vašich záloh.
