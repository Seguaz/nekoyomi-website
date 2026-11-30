---
title: Erweiterte Player-Einstellungen
titleTemplate: Player-Einstellungen
description: Erweiterte Einstellungen für den Videoplayer.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Erweiterte Videoplayer-Einstellungen {#advanced-video-player-settings}

In diesem Abschnitt geht es darum, das Anschauen in der App an deine Wünsche anzupassen.

::: warning
Diese Seite behandelt einige fortgeschrittene Funktionen.
:::

## Optionen {#options}

### MPV-Skripte aktivieren <Badge text="Aus" type="info" /> {#enable-mpv-scripts}

Ermöglicht die Verwendung von Lua-Skripten, die im Unterordner `mpv-config/scripts` an deinem Speicherort liegen. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### MPV-Konfigurationsdatei bearbeiten <Badge text="Nichts" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi verwendet den Player [mpv-android](https://github.com/mpv-android/mpv-android), dessen Einstellungen sich über eine eigene Konfigurationsdatei umfassend anpassen lassen. Mit dieser Funktion kannst du die Konfigurationsdatei bequem direkt in der App bearbeiten. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### MPV-Eingabedatei bearbeiten <Badge text="Nichts" type="info" /> {#edit-mpv-input-file}
Nekoyomi kann auch einige Tastenbelegungen von mpv nutzen, die du hier konfigurieren kannst. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
