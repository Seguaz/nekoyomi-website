---
title: Knihovna
titleTemplate: Často kladené otázky
description: Často kladené otázky o knihovně.
---

# Knihovna {#library}
Často kladené otázky o knihovně.

## Proč globální aktualizace přeskakuje některé záznamy? {#why-is-global-update-skipping-entries}
Aplikace ve výchozím stavu přeskakuje aktualizace záznamů, které splňují tato kritéria:

* Mají nezhlédnuté epizody/nepřečtené kapitoly
* Ještě nebyly započaty
* Mají stav „**Dokončeno**“
* Zatím se u nich neočekávají nové kapitoly

Tato pravidla platí pouze pro automatické aktualizace, ne pro obnovení, které spustíte sami.

Tento postup zabraňuje zbytečné zátěži, která by mohla vést k tomu, že zdroje zavedou opatření proti **Nekoyomi**.
Záznamy, které se aktualizují zřídka nebo vůbec, můžete spravovat pomocí kategorií a vyloučit je z aktualizací.

Doporučujeme ponechat výchozí nastavení a přednostně sledovat nezhlédnuté epizody a číst nepřečtené kapitoly.

Pokud chcete vypnout oznámení o přeskočených položkách, můžete to udělat v <nav to="advanced"> a pak v **Spravovat oznámení** (vyžaduje Android 8 nebo novější).

## Proč dostávám varování u velkých hromadných aktualizací a stahování? {#why-am-i-warned-about-large-bulk-updates-and-downloads}
Nadměrná zátěž serverů může u zdrojů vyvolat opatření proti **Nekoyomi**. Více souvislostí najdete u předchozí otázky. Dlouho trvající kontroly aktualizací a stahování mohou také ovlivnit výdrž baterie vašeho zařízení.

Jak tyto problémy omezit:

* Rozdělte si knihovnu pomocí kategorií („Sleduji“, „Plánuji sledovat“, „Dokončeno“ atd.).
* Aktualizujte pouze kategorii „Sleduji“: přejděte do <nav to="library"> a klepněte na **Kategorie** v části **Globální aktualizace** (u novel na **Kategorie novel**).
* Pokud se varování stále zobrazuje, vytvořte novou kategorii pro záznamy, které se aktualizují zřídka (například měsíční série nebo série s přestávkou), a nastavte globální aktualizace jen na častěji aktualizovanou kategorii „Sleduji“.

## Proč nefungují aktualizace knihovny? {#why-aren-t-library-updates-working}
Některé nadstavby Androidu (např. **MIUI**) agresivně šetří baterii a mohou ukončovat aplikace na pozadí.

Přidejte **Nekoyomi** na seznam výjimek spořiče baterie: přejděte do <nav to="advanced"> a klepněte na **Vypnout optimalizaci baterie**.

Pokud to nepomůže, podívejte se na [Don't Kill My App](https://dontkillmyapp.com/), kde zjistíte, jak vypnout konkrétní úsporné funkce baterie ve vašem zařízení.

## Jak zobrazit počet stažených epizod/kapitol? {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
Odznaky zapnete tak, že přejdete do <nav to="main_library">, otevřete **Filtr** a klepnete na kartu **Zobrazení**.
Pak dole zaškrtněte **Stažené epizody**/**Stažené kapitoly**.

## Jak seskupit několik záznamů do jedné série? {#how-do-i-group-several-entries-into-one-series}
Podržte záznamy, které chcete seskupit, stiskněte **Seskupit do série** a pojmenujte sérii.
Ze série se stane složka s odznakem počtu. Klepnutím na ni zobrazíte její záznamy.

V nabídce <nav to="overflow"> složky (nebo když ji podržíte) ji můžete přejmenovat, nastavit jí vlastní obal nebo koláž 2×2, případně seskupení zrušit.

## Jak seskupit knihovnu podle zdroje, stavu nebo štítku? {#how-do-i-group-my-library-by-source-status-or-tag}
Přejděte do <nav to="main_library">, otevřete **Filtr** a vyberte kartu **Seskupení**.
Seskupovat můžete podle zdroje, stavu, jazyka, štítku nebo stavu sledování. Vaše kategorie se nezmění.

## Jak filtrovat knihovnu podle štítků? {#how-do-i-filter-my-library-by-tags}
Přejděte do <nav to="main_library">, otevřete **Filtr** a rozbalte sekci **Štítky**.
Jedním klepnutím na štítek zobrazíte pouze záznamy s tímto štítkem, dalším klepnutím tyto záznamy naopak skryjete. Stisknutím **Resetovat** zrušíte všechny.

## Jak udržet záznamy na začátku kategorie? {#how-do-i-keep-entries-at-the-top-of-a-category}
Podržte záznamy a stiskněte **Připnout**.
Připnuté záznamy zůstávají vždy nad ostatními záznamy své kategorie a mají odznak se špendlíkem.

## Jak zjistím, kolikrát jsem něco zhlédl(a) nebo přečetl(a)? {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
Pokaždé, když dokončíte epizodu nebo kapitolu, započítá se to, včetně opakovaného sledování a čtení.
Jakmile je počet vyšší než jedna, zobrazí se v seznamu epizod nebo kapitol jako `×N`.

Knihovnu můžete také řadit podle možnosti **Počet zhlédnutí** nebo **Počet přečtení**.

## Mohu zobrazit epizody nebo kapitoly jako mřížku? {#can-i-show-episodes-or-chapters-as-a-grid}
Ano. V záznamu otevřete nabídku **Filtr** seznamu epizod nebo kapitol, přejděte na kartu **Zobrazení** a zapněte **Zobrazení mřížky (2 sloupce)**.

## Jak často se knihovna může automaticky aktualizovat? {#how-often-can-the-library-update-automatically}
V <nav to="library"> nastavte **Automatické aktualizace** v části **Globální aktualizace**.
Nejkratší interval je každých 12 hodin, aby zdroje nebyly příliš zatěžovány.

## Mohu si zvolit, v kolik hodin se knihovna aktualizuje? {#can-i-choose-what-time-the-library-updates}
Ano. V <nav to="library"> nastavte **Aktualizovat v určený čas** v části **Globální aktualizace**.
Tato možnost je k dispozici pro denní a delší intervaly aktualizací.

## Mohu synchronizovat více zařízení? {#can-i-sync-between-multiple-devices}
**Nekoyomi** neumí synchronizovat data mezi zařízeními.
K přenosu databáze sérií a obsahu do jiného zařízení použijte funkce [zálohování a obnovení](/docs/guides/backups), včetně [automatických záloh](/docs/guides/backups#enabling-automatic-backups).

## Jak ignorovat duplicitní epizody? {#how-can-i-ignore-duplicate-episodes}
Máte série, které překládá více skupin, takže vycházejí duplicitní epizody?

Nechtěné epizody si založte nebo je označte jako zhlédnuté, pak otevřete nabídku **Filtr**, ujistěte se, že jste na kartě **Filtr**, a dvakrát klepněte na **Založeno** nebo jednou na **Nezhlédnuto**.

Tím skryjete založené nebo zhlédnuté epizody a při sledování je můžete přeskakovat.
Ujistěte se, že je v <nav to="reader"> v sekci **Sledování** zapnuta možnost [Přeskakovat filtrované epizody](/docs/guides/reader-settings#skip-filtered-chapters).

Případně můžete přejít na zdroj bez duplicit.
Podrobný postup najdete v [návodu k migraci](/docs/guides/source-migration).

## Proč jsou některé náhledy obalů poškozené nebo prázdné? {#why-are-some-cover-thumbnails-corrupted-or-blank}
Pokud se náhledy obalů zobrazují poškozené, prázdné nebo rozbité, je to nejspíš kvůli nedokončenému stažení. Vyřešíte to obnovením obalů v nastavení.

Obaly obnovíte v <nav to="advanced"> klepnutím na **Obnovit přebaly v knihovně**.

## Proč byly některé epizody označeny jako nezhlédnuté? {#why-have-some-episodes-been-marked-as-unwatched}
Pokud se některé epizody sérií označí jako nezhlédnuté bez vašeho zásahu, může to být kvůli změněným adresám URL.
**Nekoyomi** tyto změny rozpozná a považuje takové epizody za nové.

## Jak pozastavit historii sledování? {#how-do-i-pause-watching-history}
Zapněte **Anonymní režim** v <nav to="incognito-mode">.
Když je zapnutý, zobrazuje se oznámení. Vypnete ho klepnutím na **Zakázat anonymní režim** v tomto oznámení.

## Mohu automaticky mazat starou historii? {#can-i-delete-old-history-automatically}
Ano. V <nav to="data-and-storage"> nastavte u možnosti **Automaticky mazat historii starší než** požadované období.
Historie čtení a sledování, která je starší, se automaticky odstraní.

## Jak číst jen stažené epizody? {#how-do-i-only-read-downloaded-episodes}
Zapněte **Pouze staženo** v <nav to="downloaded-only">.

## Proč nemohu vypnout filtr Staženo? {#why-can-t-i-disable-the-downloaded-filter}
Vypněte **Pouze staženo** v <nav to="downloaded-only">.
