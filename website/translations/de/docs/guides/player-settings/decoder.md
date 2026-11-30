---
title: Decodierer-Einstellungen
titleTemplate: Player-Einstellungen
description: Decodierer-Einstellungen für den Videoplayer.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Decodierer {#decoder}

Dieser Abschnitt behandelt Einstellungen zum Decodieren und Rendern.

## Optionen {#options}

### Hardwaredekodierung versuchen <Badge text="An" type="info" /> {#try-hardware-decoding}

Aktiviere diese Option, um einen beliebigen Hardware-Decoder zu verwenden, sofern verfügbar.

### GPU-Next aktivieren <Badge text="Aus" type="info" /> {#enable-gpu-next}

Aktiviere diese Option, um gpu-next zu verwenden. Deaktiviere sie, wenn das Video lila wird. <MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### Debanding <Badge text="Keine" type="info" /> {#debanding}

Je nach Handymodell kann mpv Videos mit bestimmten Codecs (meist h.264 10bit) manchmal nicht abspielen und zeigt stattdessen einen schwarzen Bildschirm. Nutze eine dieser Optionen, wenn du auf dieses Problem gestoßen bist.
- **Keine** - Kein Debanding, das Video wird so abgespielt, wie es ist.
- **CPU** - Nutzt die CPU für das Debanding. Wandelt das Video als Nebeneffekt außerdem in 8-Bit-Farbe um. Das ist die langsamste Option, funktioniert aber auf den meisten Geräten.
- **GPU** - Nutzt Hardwarebeschleunigung für das Debanding. Schnellere Option, ist aber möglicherweise nicht mit allen Geräten kompatibel.

### YUV420P-Pixelformat verwenden <Badge text="An" type="info" /> {#use-yuv420p-pixel-format}

Siehe Beschreibung der Option.

### Screen-Tearing reduzieren (experimentell) <Badge text="Aus" type="info" /> {#reduce-screen-tearing}

Synchronisiert die Wiedergabe mit der Bildwiederholrate deines Displays und interpoliert Bilder, um Tearing zu verringern.
Möglicherweise wird Tearing nicht auf jedem Gerät beseitigt, und der Akkuverbrauch kann steigen.
