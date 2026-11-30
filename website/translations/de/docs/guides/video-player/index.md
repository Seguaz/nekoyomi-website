---
title: Videoplayer
titleTemplate: Anleitungen
description: Informationen zum Videoplayer.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Videoplayer {#video-player}

Dieser Abschnitt erklärt, was die einzelnen Schaltflächen im Player bewirken, und stellt weitere Funktionen vor. Die Schaltflächen werden von links nach rechts und dann von oben nach unten erklärt.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## Oberer Bereich {#top-section}

### <TitleIcon name="back_arrow"/> Zurück-Pfeil {#back-arrow}

Verlässt den Player.

### Titel und Folgentext {#title-and-episode-text}

Der obere Text ist der Name des Anime, der untere Text der Name der Folge. Tippe darauf, um die Folgenliste als Pop-up im Player zu öffnen.

### <TitleIcon name="autoplay"/> Automatische Wiedergabe {#autoplay}

Wenn aktiviert, wird nach dem Ende des Videos automatisch die nächste Folge abgespielt.

### <TitleIcon name="subtitle_tracks"/> Untertitel {#subtitles}

Drücke darauf, um das Menü [Untertitel](/docs/guides/video-player/sheets#subtitle-tracks) zu öffnen. Drücke lange, um das Panel [Untertiteleinstellungen](/docs/guides/video-player/panels#subtitle-settings) zu öffnen.

### <TitleIcon name="audio_tracks"/> Audio {#audio}

Drücke darauf, um das Menü [Audio](/docs/guides/video-player/sheets#audio-tracks) zu öffnen. Drücke lange, um das Panel [Audioverzögerung](/docs/guides/video-player/panels#audio-delay) zu öffnen.

### <TitleIcon name="video_tracks"/> Videoliste {#video-list}

Öffnet ein Menü zur Auswahl der Videoqualität. Bei der lokalen Quelle gibt es diese Schaltfläche nicht.

### <TitleIcon name="overflow"/> Weitere Player-Einstellungen {#more-player-settings}

Drücke darauf, um das Menü [Mehr](/docs/guides/video-player/sheets#more-sheet) zu öffnen.

### Automatische Wiedergabe ist aus {#auto-play-is-off}

Hier erscheinen zusätzliche Meldungen wie der Status der [automatischen Wiedergabe](/docs/guides/video-player/#autoplay), der aktuelle [Anzeigemodus](/docs/guides/video-player/#cycle-view-mode) und [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text).

## Mittlerer Bereich {#middle-section}

### <TitleIcon name="previous"/> Vorherige Folge {#skip-previous}

Wechselt zur vorherigen Folge in der Folgenliste.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> Wiedergabe / Pause {#play-pause}

Wechselt zwischen Abspielen und Pausieren des Videos.

### <TitleIcon name="next"/> Nächste Folge {#skip-next}

Wechselt zur nächsten Folge in der Folgenliste.

## Unterer Bereich {#bottom-section}

### <TitleIcon name="lock"/> Player sperren {#lock-player}

Drücke darauf, um den Player zu sperren. Im gesperrten Zustand kannst du nicht mit dem Player interagieren; stattdessen wird nur wieder das Schlosssymbol angezeigt, das den Player beim Drücken entsperrt.

### <TitleIcon name="rotate"/> Player drehen {#rotate-player}

Drücke darauf, um den Player zwischen Quer- und Hochformat zu drehen.

### 1,00x Wiedergabegeschwindigkeit {#_1-00x-playback-speed}

Drücke darauf, um die Wiedergabegeschwindigkeit in Schritten von 0,25x zu erhöhen. Drücke lange, um das Menü [Wiedergabe](/docs/guides/video-player/sheets#playback-sheet) aufzurufen.

### <TitleIcon name="chapters"/> Kapitel {#chapter}

Zeigt den Zeitstempel für den Beginn des aktuellen Kapitels sowie dessen Namen an. Drücke darauf, um ein Menü mit den verfügbaren Kapiteln zu öffnen, und drücke auf ein Kapitel, um dorthin zu springen.

::: warning Gut zu wissen
Dies erscheint nur, wenn das Video Kapitel enthält.
:::

### +85 s {#_85-s}

Zeigt die primäre [benutzerdefinierte Schaltfläche](/docs/guides/player-settings/custom-buttons) an, sofern eine festgelegt ist.

### <TitleIcon name="pip"/> Bild-im-Bild {#picture-in-picture}

Drücke darauf, um den Bild-im-Bild-Modus zu aktivieren.

::: warning Gut zu wissen
Diese Schaltfläche erscheint nur, wenn dein Gerät PiP unterstützt und **Aktiviere Nutzung des Bild-im-Bild (PiP) Modus** in <nav to="internal-player"> aktiviert ist
:::

### <TitleIcon name="aspect_ratio"/> Anzeigemodus wechseln {#cycle-view-mode}

Wechselt zwischen verschiedenen Anzeigemodi. Mögliche Werte sind:
- **Dem Bildschirm anpassen** - Versucht, das Video bestmöglich darzustellen, wobei sowohl das Seitenverhältnis als auch jeder Teil des Videos erhalten bleiben. Kann zu schwarzen Balken um das Video führen.
- **Auf Bildschirm zuschneiden** - Schneidet das Video so zu, dass es den gesamten Bildschirm ausfüllt. Entfernt schwarze Balken und erhält das Seitenverhältnis, kann aber dazu führen, dass Teile des Videos abgeschnitten werden.
- **Auf den Bildschirm strecken** - Streckt das Video so, dass es den gesamten Bildschirm ausfüllt. Entfernt schwarze Balken und erhält jeden Teil des Videos, kann aber zu einem anderen Seitenverhältnis führen.

## Sonstiges {#other}

### Langes Drücken {#long-press}

Wenn **Geschwindigkeit beim Gedrückthalten** in <nav to="gestures"> aktiviert ist, halte den Player gedrückt (überall außer auf einer Schaltfläche), um mit 2-facher Geschwindigkeit abzuspielen.
Ziehe, ohne den Finger anzuheben, nach links oder rechts, um die Geschwindigkeit zu ändern, von 0.25x bis 4x. Lass los, um zur normalen Geschwindigkeit zurückzukehren.

### Mit zwei Fingern drücken {#two-finger-press}

Drücke mit zwei Fingern auf den Player, um das Menü [Teilen](/docs/guides/video-player/sheets#share-sheet) aufzurufen, in dem du einen Screenshot des aktuellen Bildes speichern oder teilen kannst.

### Horizontales Wischen {#horizontal-swiping}

Wenn **Horizontale Spul-Geste aktivieren** in <nav to="gestures"> aktiviert ist, spulst du durch Wischen nach links/rechts durch das Video.

### Vertikales Wischen {#vertical-swiping}

Wenn **Lautstärke- und Helligkeitsgesten aktivieren** in <nav to="gestures"> aktiviert ist, regelst du durch Wischen nach oben/unten auf der rechten Seite des Players die Lautstärke und durch Wischen nach oben/unten auf der linken Seite die Helligkeit.
