---
title: Tracking
titleTemplate: Anleitungen
description: Mit Tracking verfolgst du deine Bibliothek über verschiedene Online-Dienste.
---

# Tracking {#tracking}
Mit Tracking sendest du gelesene Kapitel automatisch an unterstützte Tracker, sodass du online festhalten kannst, was du wann gelesen hast.

## Dienste {#services}

[MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [MangaUpdates](https://www.mangaupdates.com/), [Shikimori](https://shikimori.one/), [Bangumi](https://bangumi.tv/) und [Kitsu](https://kitsu.io/).

- Tracking wird für jeden Eintrag manuell eingerichtet.
- Du musst einen bestimmten Prozentsatz (festgelegt in den Player-Einstellungen) einer Episode schauen, damit sie als gesehen markiert und getrackt wird, bzw. die letzte Seite eines Kapitels lesen, damit es als gelesen markiert und getrackt wird.
- Lege Kapitel/Episoden fest, indem du auf den Zähler tippst oder ihn ziehst.
- Offline-Fortschritt wird synchronisiert, sobald du online bist.
- Das Startdatum wird automatisch gesetzt.
- Der Abschlussstatus wird automatisch aktualisiert.
- Tracking funktioniert nur in eine Richtung: **Nekoyomi -> Tracker**.

## Erweiterte Dienste {#enhanced-services}

::::tabs
==Komga
- Keine separate Anmeldung erforderlich.
- Automatisches Tracking.
- Funktioniert nur mit **Komga**-Quellen.
- Zwei-Wege-Synchronisierung für lokale Kapitel.
- Manuell gelesene Kapitel werden mit Verzögerung synchronisiert.
- Automatisches Tracking beim Hinzufügen zur Bibliothek: <nav to="tracking">.

> Wie du es einrichtest, erfährst du auf der Website von [Komga](https://komga.org/).
==Kavita
> Wie du es einrichtest, erfährst du auf der Website von [Kavita](https://www.kavitareader.com/).
==Suwayomi
> Wie du es einrichtest, erfährst du auf der Website von [Suwayomi](https://suwayomi.org/).
::::

## Light Novels {#light-novels}

Auch Romane haben die Schaltfläche **Tracking** und nutzen dieselben Tracker wie Manga.
Die meisten Tracker lassen Light Novels jedoch aus ihren Suchergebnissen heraus, sodass du den Roman, den du liest, möglicherweise nicht findest.

## Allgemeine Fragen {#general-questions}

### Wie melde ich mich bei Trackern an? {#how-do-i-log-in-to-trackers}
1. Gehe zu <nav to="tracking">.
1. Tippe auf den gewünschten Tracker, um die Anmeldung zu starten.

### Wie richte ich Tracking für eine Serie ein? {#how-do-i-set-up-tracking-for-each-series}
1. Öffne die Serie.
1. Tippe auf **Tracking**.
1. Tippe beim gewünschten Dienst auf **Tracking hinzufügen**.

::: tip
Wenn es keinen Treffer gibt, kannst du auch den Suchbegriff ändern.
:::

### Wie melde ich mich bei Kitsu an? {#how-do-i-log-in-with-kitsu}
Um dich bei Kitsu anzumelden, musst du deine E-Mail-Adresse als Benutzernamen verwenden.

### Du findest eine Serie auf MyAnimeList nicht? {#can-t-find-a-series-on-myanimelist}
Wenn du eine Serie nicht über ihren Namen findest, kannst du sie auf MyAnimeList nachschlagen und dann in **Nekoyomi** in folgendem Format danach suchen: `id:<id from series URL>`.

Du kannst auch in der Liste deines MAL-Profils nach einer Serie suchen, indem du folgendes Format verwendest: `my:<series name>`.

::: warning Zur Information
Zugehöriges GitHub-Issue: [#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### Getrackte/nicht getrackte Serien in deiner Bibliothek finden {#finding-tracked-untracked-series-in-your-library}
Gehe zu <nav to="main_library">, dann zu **Filter (oben rechts) -> Tab „Filter“** und schalte dort **Getrackt** um.
Wenn du bei mehr als einem Tracker angemeldet bist, schalte den Tracker um, den du einbeziehen oder ausschließen möchtest.
