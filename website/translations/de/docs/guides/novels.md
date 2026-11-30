---
title: Light Novels
titleTemplate: Anleitungen
description: So fügst du Romanquellen hinzu, liest Light Novels als Text und organisierst deine Romanbibliothek in Nekoyomi.
---

# Light Novels {#light-novels}

**Nekoyomi** behandelt Light Novels als eigenen Inhaltstyp, neben Anime und Manga.
Romane haben eine separate Bibliothek, separate Kategorien und eigene Bereiche in „Neues“ und „Verlauf“, und sie werden in einem Textleser geöffnet, der für lange Lesesitzungen gemacht ist.

## Den Tab „Romane“ anzeigen {#show-the-novels-tab}

Bei neuen und bestehenden Installationen wird der Tab **Romane** standardmäßig nicht in der unteren Leiste angezeigt.
Bis du ihn hinzufügst, kannst du die Romanbibliothek über den Tab <nav to="main_more"> öffnen.

So fügst du ihn der unteren Leiste hinzu:

1. Gehe zu <nav to="appearance"> -> **Navigationsstil**.
1. Aktiviere **Romane** und ziehe den Tab an die gewünschte Position.

Dadurch erhalten „Neues“ und „Verlauf“ außerdem einen Unter-Tab **Romane**.

## Romanquellen hinzufügen {#add-novel-sources}

Romanquellen stammen aus Repositorys für Roman-Erweiterungen, genau wie Manga- und Anime-Quellen.

1. Gehe zu <nav to="browse"> -> **Roman-Erweiterungs-Bibliotheken**.
    > Du kannst auch den Tab **Roman-Erweiterungen** unter <nav to="main_browse"> öffnen und auf die Schaltfläche tippen, um ein Repository hinzuzufügen.
1. Füge die URL des Repositorys ein (sie endet meist auf `index.min.json`).
1. Öffne den Tab **Roman-Erweiterungen** unter <nav to="main_browse"> und installiere die gewünschten Erweiterungen.
1. Die installierten Quellen erscheinen im Tab **Romanquellen**.

::: warning Repository-Format
Nekoyomi verwendet Roman-Repositorys im Format **tsundoku / NovelSourcery** (`index.min.json` oder `index.pb`).
Repositorys für andere Apps wie Mangayomi oder LNReader verwenden ein anderes Format und können nicht hinzugefügt werden.
:::

::: tip
Die Aktion **Filter** in den Tabs für Romanquellen und Roman-Erweiterungen listet nur Romansprachen auf.
:::

## Lesen {#reading}

Romane werden automatisch im Textleser geöffnet.
Scrolle, um innerhalb eines Abschnitts zu lesen, und wische, um zwischen Abschnitten zu wechseln. Kapitelillustrationen und Cover werden direkt im Text angezeigt.
Ein Kapitel wird als gelesen markiert, wenn du das Ende seines Textes erreichst, nicht schon beim Öffnen.

### Leser-Einstellungen {#reader-settings}

Öffne die Leser-Einstellungen (die Schaltfläche ⚙ im Lesermenü), um den Text anzupassen.

Im Tab **Lesemodus** kannst du Folgendes ändern:

- **Textgröße**.
- **Schriftart**: Serif, Sans oder Mono.
- **Zeilenabstand** und **Ränder**.
- **Blocksatz**.

Im Tab **Allgemein** kannst du die Hintergrundfarbe wählen, darunter **Beige**, ein warmer, papierähnlicher Hintergrund mit Sepia-Text.

### Automatisches Scrollen {#auto-scroll}

1. Tippe im Lesermenü auf die Schaltfläche ▶ **Auto-Scroll**.
1. Passe die Geschwindigkeit mit **Auto-Scroll-Geschwindigkeit** im Tab **Lesemodus** der Leser-Einstellungen an.

Während das automatische Scrollen läuft, bleibt der Bildschirm an.
Tippe auf den Bildschirm, um es zu pausieren. Wischen pausiert es nur kurz, danach läuft es weiter.
Am Ende eines Kapitels geht es mit dem nächsten weiter und stoppt am Ende des letzten Kapitels.

## Downloads {#downloads}

Romankapitel lassen sich wie Mangakapitel herunterladen, und heruntergeladene Kapitel kannst du offline lesen.
Sie erscheinen im Tab **Manga** der Download-Warteschlange.

## Lokale Romane {#local-novels}

Um deine eigenen `.epub`-Dateien zu lesen, verwende die **Lokale Romanquelle** im Tab **Romanquellen**.
Du kannst sie aus der App importieren oder im Ordner `localnovel` ablegen. Wie das geht, erklärt die [Anleitung zur lokalen Romanquelle](/docs/guides/local-novel-source/).

## Deine Romane organisieren {#organizing-your-novels}

- **Kategorien:** Romankategorien sind von den Manga-Kategorien getrennt. Verwalte sie unter <nav to="categories"> -> **Romane**.
- **Bibliothekseinstellungen:** Filter, Tag-Filter, Gruppierung, Anheften, Spaltenanzahl und [eigene Serien](/docs/faq/library#how-do-i-group-several-entries-into-one-series) funktionieren wie in der Manga-Bibliothek, werden aber separat gespeichert.
- **Neues und Verlauf:** Romane haben in „Neues“ und „Verlauf“ einen eigenen Unter-Tab **Romane**, der angezeigt wird, wenn der Tab **Romane** in deiner Navigationsleiste ist.
- **Bibliotheksaktualisierungen:** Beim Aktualisieren der Romanbibliothek werden nur Romane aktualisiert. Um festzulegen, welche Romankategorien bei automatischen Aktualisierungen berücksichtigt oder ausgeschlossen werden, gehe zu <nav to="library"> und tippe unter **Globale Aktualisierung** auf **Romankategorien**.
- **Migration:** Nutze den Tab **Romane migrieren** unter <nav to="main_browse">. Romane werden nur mit Romanquellen abgeglichen.
- **Tracking:** Romane nutzen dieselben Tracker wie Manga. Siehe [Tracking](/docs/guides/tracking#light-novels).
- **Backups:** Romane und ihre Kategorien sind in deinen Backups enthalten.
