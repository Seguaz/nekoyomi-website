---
title: Quellenmigration
titleTemplate: Anleitungen
description: Bei der Migration verschiebst du Serien zwischen Quellen, ohne deinen Fortschritt zu verlieren.
---

# Quellenmigration {#source-migration}
Bei der Migration verschiebst du Serien zwischen Quellen, ohne deinen Fortschritt zu verlieren. Das wird meist genutzt, wenn eine Quelle nicht mehr erreichbar ist oder eine andere Quelle aktueller ist.

::: warning
Sorge immer dafür, dass du ein Backup hast, falls etwas Unerwartetes passiert.
:::

::: danger
Heruntergeladene Episoden/Kapitel werden bei Migrationen nicht übertragen.

Bei Migrationen mit heruntergeladenen Episoden/Kapiteln können die Downloads zurückbleiben.
Diese musst du manuell mit einem Dateimanager entfernen.
:::

## Anleitung zur Migration {#migration-guide}

::::tabs
==Nekoyomi
### Migration aus einer Serie {#migrating-from-series}

1. Tippe in deiner Bibliothek auf eine **Serie**.
1. Tippe auf **Überlauf** -> **Migrieren**.
    > **Nekoyomi** führt eine globale Suche in allen installierten und aktivierten Quellen durch.
1. Wähle die **Quellen** aus, die durchsucht werden sollen und _zu_ denen du migrieren möchtest, und tippe unten rechts auf den Pfeil.
1. Warte, bis die Serie gefunden wurde, wähle oben rechts _Fertig_, und schon bist du fertig.

    > Wenn eine Serie nicht oder falsch gefunden wird, kannst du sie manuell suchen, indem du auf Überlauf -> **Manuell suchen** tippst

### Migration aus einer Quelle {#migrating-from-source}

1. Tippe in der unteren Navigationsleiste auf „Stöbern“.
1. Öffne oben den Tab **Anime migrieren**, **Manga migrieren** oder **Romane migrieren**.
1. Wähle die **Quelle** aus, _von_ der du migrieren möchtest.
1. Tippe auf die **Serie**, die du _aus_ dieser **Quelle** migrieren möchtest.

    > **Nekoyomi** führt eine globale Suche in allen installierten und aktivierten Quellen durch.
1. Wähle die **Quelle** aus, _zu_ der du migrieren möchtest, indem du auf das Vorschaubild der **Serie** tippst.
1. Lege fest, welche Daten übertragen werden sollen, und schon bist du fertig.

### Mehrere Serien auf einmal migrieren {#migrating-several-series-at-once}

1. Tippe in der unteren Navigationsleiste auf „Stöbern“ und öffne den Tab **Anime migrieren**, **Manga migrieren** oder **Romane migrieren**.
1. Wähle die **Quelle** aus, _von_ der du migrieren möchtest.
1. Halte eine **Serie** gedrückt, um die Auswahl zu starten, und tippe dann auf die weiteren Serien, die du migrieren möchtest (oder nutze **Alle auswählen**).
1. Tippe in der Symbolleiste auf den Pfeil **Migrieren**. **Nekoyomi** durchsucht deine Quellen nach jeder Serie und zeigt den besten gefundenen Treffer an.
1. Prüfe die Ergebnisse. Tippe auf das Menü <nav to="overflow"> einer Karte, um von Hand einen anderen Treffer zu wählen oder diese Serie zu überspringen.
1. Tippe auf **Alle migrieren**.
1. Wähle unter **Wähle zu beinhaltende Daten** aus, was übernommen werden soll (etwa **Kapitel** bzw. **Folgen**, **Kategorien** und **Benutzerdefiniertes Cover**), und ob die heruntergeladenen Dateien der alten Serie mit **Heruntergeladenes löschen** entfernt werden sollen.
1. Tippe auf **Migrieren**, um die alte Serie zu ersetzen, oder auf **Kopieren**, um beide zu behalten.

::::

## Quellenpriorität {#source-priority}

Du kannst festlegen, in welcher Reihenfolge Quellen bei der Migration durchsucht werden.

1. Öffne auf einem Migrationsbildschirm **Quellenpriorität**.
1. Ziehe deine bevorzugten Quellen nach oben. Dort wird zuerst nach Treffern gesucht, danach in den übrigen.
1. Wähle eine Quelle ab, um sie zu überspringen, und nutze die Sprach-Chips, um nur die Quellen einer bestimmten Sprache anzuzeigen.

Dieselbe Reihenfolge verwendet auch der [automatische Quellenwechsel](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback) im Videoplayer.

::: tip
Die Migration berücksichtigt die Inhaltstypen: Romane werden nur mit Romanquellen abgeglichen und Manga nur mit Manga-Quellen.
:::
