---
title: Player-Panels
titleTemplate: Videoplayer - Anleitungen
description: Panels für den Videoplayer.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Player-Panels {#player-panels}

Dieser Abschnitt erklärt, was die verschiedenen Panels bewirken.

## Untertiteleinstellungen {#subtitle-settings}

### Typografie-Einstellungen für Untertitel {#subtitle-typography-settings}

Einstellungen, um das Aussehen von Untertiteln zu ändern.

![Panel der Typografie-Einstellungen für Untertitel](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Panel der Typografie-Einstellungen für Untertitel](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Fett umschalten {#toggle-bold}

Schaltet Fettdruck ein oder aus. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Kursiv umschalten {#toggle-italic}

Schaltet Kursivschrift ein oder aus. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Ausrichtung der Untertitel {#subtitle-justification}

Wie mehrzeilige Untertitel ausgerichtet werden. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - Linksbündig
* <TitleIcon name="justify_center"/> - Zentriert
* <TitleIcon name="justify_right"/> - Rechtsbündig
* Keine Auswahl - Automatische Ausrichtung

#### <TitleIcon name="typography_clear"/> Zurücksetzen {#reset}

Setzt alle Typografie-Einstellungen für Untertitel zurück.

#### <TitleIcon name="font_family"/> Schriftart {#font-family}

Wähle die Schriftart. Zur Auswahl stehen „Sans Serif“ (Standard) und alle Schriftarten, die im Unterordner `mpv-config/fonts` des [Speicherorts](/docs/faq/storage#storage-location) liegen. <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Schriftgröße {#font-size}

Wähle die Schriftgröße. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Rahmenstil {#border-style}

Rahmenstil der Untertitel. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Rahmenstärke {#border-size}

Rahmenstärke der Untertitel. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Schattenversatz {#shadow-offset}

Versatz des Untertitelschattens. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Farbeinstellungen für Untertitel {#subtitle-colors-settings}

Einstellungen, um die Farbe von Untertiteln zu ändern.

![Panel der Farbeinstellungen für Untertitel](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Panel der Farbeinstellungen für Untertitel](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Um eine Farbe zu ändern, wähle zuerst eine der drei möglichen Eigenschaften aus, deren Farbe du ändern möchtest, und passe die Farbe dann mit den Schiebereglern an. Die Eigenschaften sind:

* <TitleIcon name="font_color"/>- Farbe für den Text. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- Farbe für Hintergrund/Umriss. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- Farbe für den Textschatten. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Zurücksetzen {#reset-1}

Setzt die Textfarben zurück.

### Sonstige Untertiteleinstellungen {#subtitle-miscellaneous-settings}

![Panel der sonstigen Untertiteleinstellungen](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Panel der sonstigen Untertiteleinstellungen](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### ASS/SSA-Untertitel überschreiben {#override-ass-ssa-subtitles}

Schalter, mit dem du festlegst, ob ASS/SSA-Untertitel mit deinem Stil versehen werden. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Untertitelskalierung {#subtitle-scale}

Skaliert die Untertitel zusätzlich. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Untertitelposition {#subtitle-position}

Vertikale Position der Untertitel. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Untertitelverzögerung {#subtitle-delay}

![Panel der Untertitelverzögerung](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Panel der Untertitelverzögerung](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Lege die Verzögerung der Untertitel fest. Tippe auf das Dropdown-Menü, um die Verzögerung für die primären, die sekundären oder beide Untertitel festzulegen. Beachte, dass die Untertitelgeschwindigkeit nur für die primären Untertitel festgelegt werden kann. Statt die Verzögerung mühsam von Hand anzupassen, kannst du auch die Schaltflächen **Stimme gehört** und **Text gesehen** verwenden. Wenn der Text früher erscheint, als er sollte, drücke die Schaltfläche **Text gesehen**, sobald der Untertitel erscheint, und dann **Stimme gehört**, sobald die Stimme zu diesem Untertitel zu hören ist.

### Als Standard setzen {#set-as-default}

Legt die aktuelle Verzögerung und Geschwindigkeit als Standard fest. Drücke <TitleIcon name="delay_reset"/>, um Verzögerung und Geschwindigkeit zurückzusetzen.

## Audioverzögerung {#audio-delay}

![Panel der Audioverzögerung](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Panel der Audioverzögerung](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Lege die Audioverzögerung fest. Statt die Verzögerung mühsam von Hand anzupassen, kannst du auch **Ton gehört** und **Ton erkannt** verwenden. Wenn der Ton früher kommt, als er sollte, drücke die Schaltfläche **Ton gehört**, sobald ein Ton zu hören ist, und dann **Ton erkannt**, wenn dieser Ton eigentlich abgespielt werden sollte.

<!-- markdownlint-disable MD024 -->
### Als Standard setzen {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Legt die aktuelle Verzögerung als Standard fest. Drücke <TitleIcon name="delay_reset"/>, um die Verzögerung zurückzusetzen.

## Videofilter {#video-filters}

![Filter-Panel](/docs/guides/video-player/filters.light.webp#light =648x585)

![Filter-Panel](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Helligkeit {#brightness}

Helligkeit des Videos. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Sättigung {#saturation}

Sättigung des Videos. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Kontrast {#contrast}

Kontrast des Videos. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Gamma {#gamma}

Gamma des Videos. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Farbton {#hue}

Farbton des Videos. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
