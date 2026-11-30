---
title: Player-Menüs
titleTemplate: Videoplayer - Anleitungen
description: Menüs für den Videoplayer.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Player-Menüs {#player-sheets}

Dieser Abschnitt erklärt, was die verschiedenen Menüs bewirken.

## Untertitelspuren {#subtitle-tracks}

![Menü der Untertitelspuren](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Menü der Untertitelspuren](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Externe Untertitel hinzufügen {#add-external-subtitles}

Füge Untertitel aus einer Datei auf deinem Gerät hinzu.

### OpenSubtitles durchsuchen {#search-opensubtitles}

Durchsuche [OpenSubtitles](https://www.opensubtitles.com/) nach Untertiteln für die aktuelle Folge und füge einen davon zum Video hinzu, ohne den Player zu verlassen. Du brauchst dafür kein Konto.

### <TitleIcon name="subtitle_settings"/> Untertiteleinstellungen {#subtitle-settings}

Öffnet das Panel [Untertiteleinstellungen](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Untertitelverzögerung {#subtitle-delay}

Öffnet das Panel [Untertitelverzögerung](/docs/guides/video-player/panels#subtitle-delay).

### Untertitelliste {#subtitle-list}

Wähle aus, welche Untertitel verwendet werden sollen. #1 steht für die primären Untertitel und #2 für die sekundären.

::: warning Gut zu wissen
Für die sekundären Untertitel gelten einige Einschränkungen, zum Beispiel ist die Gestaltung deaktiviert. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Audiospuren {#audio-tracks}

![Menü der Audiospuren](/docs/guides/video-player/audio.light.webp#light =648x194)

![Menü der Audiospuren](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Externe Audiospur hinzufügen {#add-external-audio}

Füge Audio aus einer Datei auf deinem Gerät hinzu.

### <TitleIcon name="delay"/> Audioverzögerung {#audio-delay}

Öffnet das Panel [Audioverzögerung](/docs/guides/video-player/panels#audio-delay).

### Audioliste {#audio-list}

Wähle aus, welche Audiospur verwendet werden soll, oder „Aus“ für keinen Ton.

## Menü „Mehr“ {#more-sheet}

![Menü „Mehr“](/docs/guides/video-player/more.light.webp#light =648x437)

![Menü „Mehr“](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Sleep-Timer {#sleep-timer}

Öffnet einen Dialog, um einen Sleep-Timer einzustellen. Sobald der Timer null erreicht, wird das Video pausiert.

### <TitleIcon name="filters"/> Videofilter {#video-filters}

Öffnet das Panel [Videofilter](/docs/guides/video-player/panels#video-filters).

### Standard Hardware-Dekodierung wählen {#hardware-decoding-mode}

Gibt an, welche API zur Hardware-Videodekodierung nach Möglichkeit verwendet werden soll. Weitere Informationen findest du in der [Dokumentation von mpv](https://mpv.io/manual/master/#options-hwdec). Mögliche Werte sind:
- **Automatisch** - Wählt automatisch den besten Decoder.
- **HW+** - Etwas bessere Leistung als `HW`, dafür sind einige Filter nicht möglich.
- **HW** - Nutzt die Hardware zum Dekodieren des Videos und bietet so bessere Leistung und Akkueffizienz.
- **SW** - Nutzt Software zum Dekodieren des Videos; bietet weniger Leistung als `HW`, ist aber besser mit älteren Handys kompatibel.

### Standard-Statistikseite {#default-statistics-page}

Zeigt einige Statistiken über mpv an. Weitere Informationen findest du in der [Dokumentation von mpv](https://mpv.io/manual/master/#stats). Die verschiedenen Seiten zeigen:
- **Aus** - Es werden keine Statistiken angezeigt.
- **Seite 1** - Zeigt die üblichen Statistiken
- **Seite 2** - Zeigt die Frame-Timings
- **Seite 3** - Statistiken zum Eingabe-Cache
- **Seite 4** - Aktive Tastenbelegungen
- **Seite 5** - Infos zu den ausgewählten Spuren

### Benutzerdefinierte Schaltflächen {#custom-buttons}

Hier erscheint eine Liste aller [benutzerdefinierten Schaltflächen](/docs/guides/player-settings/custom-buttons).

### Audiokanäle {#audio-channels}

Siehe [Player-Einstellungen](/docs/guides/player-settings/audio#audio-channels).

## Wiedergabe-Menü {#playback-sheet}

![Wiedergabe-Menü](/docs/guides/video-player/playback.light.webp#light =648x292)

![Wiedergabe-Menü](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Geschwindigkeit 1.00x {#speed-1-00x}

Die aktuelle Geschwindigkeit. Mit dem Schieberegler kannst du die Geschwindigkeit genauer ändern.

### Geschwindigkeitsliste {#speed-list}

Füge Geschwindigkeiten hinzu oder entferne sie. Drücke <TitleIcon name="reset"/>, um die Liste zurückzusetzen.

### Tonhöhenanpassung aktivieren {#enable-audio-pitch-correction}

Verhindert, dass der Ton bei höheren Geschwindigkeiten zu hoch und bei niedrigeren Geschwindigkeiten zu tief klingt. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Als Standardgeschwindigkeit festlegen {#make-default-speed}

Legt die aktuelle Geschwindigkeit als Standardgeschwindigkeit fest. Drücke <TitleIcon name="reset"/>, um sie wieder auf 1.00x zurückzusetzen.

## Teilen-Menü {#share-sheet}

![Teilen-Menü](/docs/guides/video-player/share.light.webp#light =648x162)

![Teilen-Menü](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Als Vorschaubild festlegen {#set-as-cover}

Legt das aktuelle Bild als Cover des Eintrags fest.

### <TitleIcon name="share"/> Teilen {#share}

Teilt das aktuelle Bild als Bilddatei.

### <TitleIcon name="share_save"/> Speichern {#save}

Speichert das aktuelle Bild als Bilddatei. Bilder werden auf deinem Handy unter `Pictures/Nekoyomi/<anime name>/` gespeichert.
