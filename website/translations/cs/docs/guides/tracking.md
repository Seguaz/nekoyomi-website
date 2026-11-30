---
title: Sledování
titleTemplate: Návody
description: Sledování vám pomáhá sledovat knihovnu pomocí různých online služeb.
---

# Sledování {#tracking}
Sledování vám pomáhá automaticky odesílat přečtené kapitoly do podporovaných služeb pro sledování, takže máte online přehled o tom, co a kdy jste četli.

## Služby {#services}

[MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [MangaUpdates](https://www.mangaupdates.com/), [Shikimori](https://shikimori.one/), [Bangumi](https://bangumi.tv/) a [Kitsu](https://kitsu.io/).

- Sledování se nastavuje ručně pro každý záznam.
- Abyste epizodu označili jako zhlédnutou a zaznamenali ji, musíte zhlédnout určené procento epizody (nastavené v nastavení přehrávače); kapitolu označíte jako přečtenou a zaznamenáte ji přečtením poslední stránky kapitoly.
- Kapitoly/epizody nastavíte klepnutím na počítadlo nebo jeho přetažením.
- Postup offline se synchronizuje, jakmile budete online.
- Datum zahájení se nastaví automaticky.
- Stav dokončení se aktualizuje automaticky.
- Sledování je jednosměrné: **Nekoyomi -> služba pro sledování**.

## Rozšířené služby {#enhanced-services}

::::tabs
==Komga
- Není potřeba samostatné přihlášení.
- Automatické sledování.
- Funguje pouze se zdroji **Komga**.
- Obousměrná synchronizace lokálních kapitol.
- Ručně přečtené kapitoly se synchronizují se zpožděním.
- Automatické sledování po přidání do knihovny: <nav to="tracking">.

> Jak službu nastavit, zjistíte na webu [Komga](https://komga.org/).
==Kavita
> Jak službu nastavit, zjistíte na webu [Kavita](https://www.kavitareader.com/).
==Suwayomi
> Jak službu nastavit, zjistíte na webu [Suwayomi](https://suwayomi.org/).
::::

## Light novely {#light-novels}

Novely mají také tlačítko **Sledování** a používají stejné služby pro sledování jako manga.
Většina služeb pro sledování však light novely ve výsledcích vyhledávání vynechává, takže novelu, kterou čtete, nemusíte najít.

## Obecné otázky {#general-questions}

### Jak se přihlásit ke službám pro sledování? {#how-do-i-log-in-to-trackers}
1. Přejděte do <nav to="tracking">.
1. Klepnutím na požadovanou službu zahájíte přihlášení.

### Jak nastavit sledování pro jednotlivé série? {#how-do-i-set-up-tracking-for-each-series}
1. Otevřete sérii.
1. Klepněte na **Sledování**.
1. U požadované služby klepněte na **Přidat sledování**.

::: tip
Pokud se nenajde žádná shoda, můžete také změnit vyhledávací dotaz.
:::

### Jak se přihlásit ke Kitsu? {#how-do-i-log-in-with-kitsu}
Pro přihlášení ke Kitsu musíte jako uživatelské jméno použít svou e-mailovou adresu.

### Nemůžete najít sérii na MyAnimeList? {#can-t-find-a-series-on-myanimelist}
Pokud sérii nemůžete najít podle názvu, vyhledejte ji na MyAnimeList a pak ji v **Nekoyomi** hledejte v tomto formátu: `id:<id from series URL>`.

Sérii můžete hledat také ve svém seznamu na profilu MAL, a to v tomto formátu: `my:<series name>`.

::: warning Pro vaši informaci
Související issue na GitHubu: [#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### Vyhledání sledovaných/nesledovaných sérií v knihovně {#finding-tracked-untracked-series-in-your-library}
Přejděte do <nav to="main_library">, pak **Filtr (vpravo nahoře) -> karta Filtr** a přepněte **Sledováno**.
Pokud jste přihlášeni k více službám pro sledování, přepněte tu, kterou chcete zahrnout nebo vyloučit.
