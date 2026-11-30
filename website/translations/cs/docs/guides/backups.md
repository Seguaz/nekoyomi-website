---
title: Zálohy
titleTemplate: Návody
description: Zálohy vám pomohou nepřijít o knihovnu, pokud se něco stane.
---

# Zálohy {#backups}

Zálohy v **Nekoyomi** jsou kompatibilní mezi různými verzemi aplikace.

::: tip Jak vytvořit zálohu
1. Přejděte do <nav to="data-and-storage">.
1. Vyberte **Vytvořit zálohu** a zvolte umístění, kam ji chcete uložit.

![Zálohování a obnovení](/docs/guides/backups/backup.light.webp#light =414x194)

![Zálohování a obnovení](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## Obecné informace o zálohách {#general-backup-details}

### Co záloha obsahuje? {#what-s-included-in-a-backup}
- **Tituly** (anime, manga a novely)
- **Kategorie**, včetně kategorií novel
- **Zhlédnuté epizody / přečtené kapitoly** u titulů v knihovně
- Počítadla **Počet zhlédnutí / Počet přečtení**
- **Nastavení sledování**
- **Historii sledování/čtení**
- **Informace o sériích**
  - Autor, ilustrátor, datum přidání do knihovny, zvolený prohlížeč, doba čtení atd.
- Použitá **rozšíření**
- **Nastavení**, včetně nastavení aplikace a nastavení jednotlivých zdrojů

### Co záloha NEOBSAHUJE? {#what-s-not-included-in-a-backup}
- **Historii sledování/čtení** titulů, které NEJSOU v knihovně
- **Stažené** epizody/kapitoly, včetně epizod/kapitol z [lokálního zdroje](/docs/faq/browse/local-source.md)
- **Vlastní obaly**

## Obnovení zálohy {#restoring-a-backup}
Zálohu můžete obnovit v nastavení „Data a úložiště“.

Aby obnovení proběhlo bez problémů, nezapomeňte:

1. Přihlásit se ke službám sledování, které jste dříve používali.
1. Stáhnout všechna rozšíření, která jste v záloze používali.

Než aplikace začne importovat vybranou zálohu, na tyto kroky vás upozorní.

### Přenos stažených souborů do nové instalace {#transferring-downloads-to-a-new-installation}
Stažené epizody/kapitoly sérií můžete přenést z jedné verze **Nekoyomi** do jiné
tím, že správně nastavíte umístění pro stahování.

## Doporučení k zálohám {#suggestions-for-backups}

### Zapnutí automatických záloh {#enabling-automatic-backups}
Důrazně doporučujeme zapnout automatické zálohy, abyste se mohli zotavit, pokud nastanou jakékoli problémy.

::: tip Jak zapnout automatické zálohy
1. Přejděte do <nav to="data-and-storage">.
1. U možnosti **Frekvence automatických záloh** nastavte, jak často se mají zálohy vytvářet.
Díky tomu se můžete zotavit i z katastrofických selhání.

![Automatické zálohy](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![Automatické zálohy](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### Synchronizace záloh s externími cloudovými službami {#syncing-backups-with-external-cloud-services}
Synchronizace mezi zařízeními v **Nekoyomi** zatím není k dispozici, ale můžete použít
[Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)
a automaticky synchronizovat soubory záloh s Google Drive podle těchto kroků:

1. Nainstalujte aplikaci z odkazu výše
2. Zapněte [automatické zálohy](/docs/guides/backups#enabling-automatic-backups) a nastavte požadovanou frekvenci a umístění úložiště.
3. Stáhněte nejnovější zálohu z Google Drive a obnovte ji v jakémkoli zařízení

Pokud znáte [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
nebo [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm), můžete si automatickou synchronizaci záloh nastavit podobně.

## Další informace pro forky {#additional-information-for-forks}

::: warning
Tato sekce popisuje některé další podrobnosti týkající se forků (alternativních verzí aplikace).
:::

**Nekoyomi**, **Aniyomi**, **Mihon** a většina jejich forků podporují formát `.tachibk`/`.proto.gz` pro zálohování/obnovení knihovny.

Některé forky navíc mají specifická omezení týkající se obnovení záloh:

- Všechny forky mají vlastní nastavení a změny, které se mohou ukládat do záloh.
  Taková nastavení se v **Nekoyomi** neobnoví a při vytvoření nové zálohy se ztratí.
- Novely a kategorie novel jsou funkcí **Nekoyomi**, takže je jiné aplikace nedokážou obnovit jako novely.

Na tato omezení pamatujte při práci se zálohami v různých forcích **Aniyomi** a **Mihon**.
