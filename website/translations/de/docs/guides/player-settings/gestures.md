---
title: Gesteneinstellungen
titleTemplate: Player-Einstellungen
description: Gesteneinstellungen für den Videoplayer.
---

# Gesten {#gestures}

Dieser Abschnitt behandelt Einstellungen für Gesten.

## Schieberegler {#sliders}

### Lautstärke- und Helligkeitsgesten aktivieren <Badge text="An" type="info" /> {#enable-volume-and-brightness-gestures}

Aktiviert die Regler für Lautstärke und Helligkeit, wenn du im Player nach oben oder unten wischst.

### Lautstärke- und Helligkeitsregler tauschen <Badge text="Aus" type="info" /> {#swap-volume-and-brightness-slider}

Vertauscht die Regler. Standardmäßig (aus) regelst du mit einem Wisch auf der rechten Seite die Lautstärke und mit einem Wisch auf der linken Seite die Helligkeit.

## Suchen {#seeking}

### Horizontale Spul-Geste aktivieren <Badge text="An" type="info" /> {#enable-horizontal-seek-gesture}

Diese Option schaltet die horizontale Spul-Geste ein oder aus, mit der du im Video spulen kannst, indem du im Player nach links oder rechts wischst.

### Suchleiste beim Suchen anzeigen <Badge text="Aus" type="info" /> {#show-seekbar-when-seeking}

Selbsterklärend.

### Standard-Intro-Überspringungszeit <Badge text="85s" type="info" /> {#default-skip-intro-length}

Standardlänge des Intros. Tippe darauf, um einen Wert zwischen 1 und 255 Sekunden einzustellen. Wenn du diesen Wert auf 0 setzt, wird die Schaltfläche +85s standardmäßig für alle Anime deaktiviert.

### Länge zu überspringen durch doppeltes Tippen <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Doppeltippen auf den linken oder rechten Bereich des Players spult das Video um die gewählte Zeit zurück bzw. vor.

### Präzises Spulen aktivieren <Badge text="Aus" type="info" /> {#enable-precise-seeking}

Wenn aktiviert, richtet sich das Spulen nicht nach Keyframes, was zu langsamerem, aber präziserem Spulen führt. Das kann sich negativ auf die Leistung auswirken.

### AniSkip aktivieren <Badge text="Aus" type="info" /> {#enable-aniskip}

AniSkip ist eine Funktion, die Intros und Abspänne einer Folge automatisch überspringt.

::: warning Gut zu wissen
Damit AniSkip funktioniert, muss der Eintrag mit AniList oder MyAnimeList getrackt werden.
:::

### Automatisches Überspringen aktivieren <Badge text="Aus" type="info" /> {#enable-auto-skip}

Wenn aktiviert, werden alle Intros und Abspänne automatisch übersprungen.

### Netflix-Stil aktivieren <Badge text="Aus" type="info" /> {#enable-netflix-style}

Wenn aktiviert und ein Intro oder Abspann erreicht wird, erscheint eine Meldung mit der verbleibenden Zeit bis zum Überspringen. In dieser Zeit kannst du entscheiden, nicht zu überspringen.

### Knopf-Wartezeit <Badge text="5s" type="info" /> {#button-timeout}

Die Zeit, bis ein Intro oder Abspann übersprungen wird, wenn der **Netflix-Stil** aktiviert ist.

## Gedrückt halten {#press-and-hold}

### Geschwindigkeit beim Gedrückthalten <Badge text="An" type="info" /> {#hold-speed}

Halte das Video gedrückt, um es mit 2-facher Geschwindigkeit abzuspielen, und ziehe dann deinen Finger nach links oder rechts, um die Geschwindigkeit zu ändern (von 0.25x bis 4x). Lass los, um zur normalen Geschwindigkeit zurückzukehren.

## Doppeltippen {#double-tap}

Lege fest, was Doppeltippen auf die einzelnen Bereiche des Players bewirkt. Ist **Benutzerdefiniert** eingestellt, sendet links den Tastencode `0x10001`, die Mitte den Tastencode `0x10002` und rechts den Tastencode `0x10003`.

## Mediensteuerung {#media-controls}

Lege fest, was die Mediensteuerung bewirkt. Ist **Benutzerdefiniert** eingestellt, sendet „Zurück“ den Tastencode `0x10004`, „Wiedergabe/Pause“ den Tastencode `0x10005` und „Weiter“ den Tastencode `0x10006`.
