---
title: Audioeinstellungen
titleTemplate: Player-Einstellungen
description: Audioeinstellungen für den Videoplayer.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Audio {#audio}

Dieser Abschnitt behandelt Einstellungen rund um den Ton.

## Optionen {#options}

### Bevorzugte Sprachen {#preferred-languages}

Gib eine durch Kommas getrennte Liste bevorzugter Audiosprachen ein. Gib jede Sprache als Code aus zwei oder drei Buchstaben ein. Beispiel: `ja,jpn`.

### Tonhöhenanpassung aktivieren <Badge text="An" type="info" /> {#enable-audio-pitch-correction}

Verhindert, dass der Ton bei höheren Geschwindigkeiten zu hoch und bei niedrigeren Geschwindigkeiten zu tief klingt. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Audiokanäle <Badge text="Auto-Speichern" type="info" /> {#audio-channels}

Legt fest, welche Audiokanäle ausgegeben werden. Die möglichen Werte sind:

- **Auto-Speichern** - Verwendet die bevorzugte Kanalanordnung des Systems. Gibt es keine, wird Stereo erzwungen.
- **Automatisch** - Schickt dem Audiogerät alles, was es akzeptiert, und bevorzugt dabei die ursprüngliche Kanalanordnung des Tons.
- **Mono** - Zwingt den Player, den Ton auf einem einzigen Kanal auszugeben.
- **Stereo** - Zwingt den Player, den Ton auf zwei Kanälen auszugeben.
- **Stereo (Umgekehrt)** - Stereo, aber mit vertauschten Kanälen.

### Lautstärkenboostlimit <Badge text="30" type="info" /> {#volume-boost-cap}

Legt fest, wie weit die Lautstärke über 100 % hinaus angehoben werden kann.
