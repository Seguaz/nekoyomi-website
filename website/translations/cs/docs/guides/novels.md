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

Tím se do Aktualizací a Historie přidá také podkarta **Novely**.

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
Zobrazují se na kartě **Manga** ve frontě stahování.

## Lokální novely {#local-novels}

Chcete-li číst své vlastní soubory `.epub`, použijte **Lokální zdroj novel** na kartě **Zdroje novel**.
Můžete je importovat z aplikace nebo vložit do složky `localnovel`. Jak na to, vysvětluje [návod k lokálnímu zdroji novel](/docs/guides/local-novel-source/).

## Uspořádání novel {#organizing-your-novels}

- **Kategorie:** kategorie novel jsou oddělené od kategorií mangy. Spravujte je v <nav to="categories"> -> **Novely**.
- **Nastavení knihovny:** filtry, filtry štítků, seskupování, připnutí, počet sloupců a [vlastní série](/docs/faq/library#how-do-i-group-several-entries-into-one-series) fungují stejně jako v knihovně mangy, ale ukládají se zvlášť.
- **Aktualizace a historie:** novely mají v Aktualizacích a Historii vlastní podkartu **Novely**, která se zobrazuje, pokud je karta **Novely** ve vašem navigačním panelu.
- **Aktualizace knihovny:** obnovení knihovny novel aktualizuje pouze novely. Které kategorie novel se zahrnou do automatických aktualizací nebo se z nich vyloučí, zvolíte v <nav to="library"> klepnutím na **Kategorie novel** v části **Globální aktualizace**.
- **Migrace:** použijte kartu **Přesunout novely** v <nav to="main_browse">. Novely se párují pouze se zdroji novel.
- **Sledování:** novely používají stejné služby pro sledování jako manga. Viz [Sledování](/docs/guides/tracking#light-novels).
- **Zálohy:** novely a jejich kategorie jsou součástí vašich záloh.
