---
title: Einstellungen des internen Videoplayers
titleTemplate: Player-Einstellungen
description: Einstellungen des internen Players für den Videoplayer.
---

# Interner Videoplayer {#internal-player}

Dieser Abschnitt behandelt Einstellungen für Bedienelemente, Anzeige, Bild-im-Bild und weitere Einstellungen, die in keine andere Kategorie passen.

## Optionen {#options}

### Ab welchem Zeitpunkt die Folge als gesehen markieren <Badge type="info" text="85%" /> {#at-what-point-to-mark-the-episode-as-seen}

Mit dieser Einstellung legst du fest, nach wie viel Prozent einer Folge sie automatisch als gesehen markiert wird.

#### 70% - 100% (in 5-%-Schritten) {#_70-100-5-increments}
- Mit dieser Option wird die Folge als gesehen markiert, nachdem du die ersten 70% - 100% der Folge angeschaut hast.

### Wiedergabeposition bei gesehenen Folgen erhalten <Badge text="An" type="info" /> {#preserve-watch-position-on-seen-episodes}
Mit dieser Option bleibt die Wiedergabeposition einer Folge erhalten, auch nachdem sie als gesehen markiert wurde.

### Orientierung <Badge type="info" text="Sensor-Querformat" /> {#orientation}

Mit dieser Option wählst du die Standardausrichtung des Players.
- **Frei** - Der Player dreht sich je nach Ausrichtung des Geräts.
- **Video** - Der Player dreht sich je nach Seitenverhältnis des Videos.
- **Hochformat** - Der Player ist immer im Hochformat.
- **Umgekehrtes Hochformat** - Der Player ist immer im umgekehrten Hochformat.
- **Querformat** - Der Player ist immer im Querformat.
- **Umgekehrtes Querformat** - Der Player ist immer im umgekehrten Querformat.
- **Sensor-Querformat** - Der Player wechselt je nach Ausrichtung des Geräts zwischen Querformat und umgekehrtem Querformat.

## Bedienelemente {#controls}

### Gesten in Einstellungs-Panels erlauben <Badge text="Aus" type="info" /> {#allow-gesture-in-panels}

Erlaubt Gesten, während ein Panel angezeigt wird.

### Ladekreis anzeigen <Badge text="An" type="info" /> {#show-loading-circle}

Zeigt einen Ladekreis an, während das Video und die Spuren geladen werden.

### Aktuelles Kapitel anzeigen <Badge text="An" type="info" /> {#show-current-chapter-indicator}

Zeigt die [Anzeige des aktuellen Kapitels](/docs/guides/video-player/#chapter) an.

### Die zuletzt eingestellte Helligkeit merken <Badge text="Aus" type="info" /> {#remember-and-switch-to-the-last-used-brightness}

Mit dieser Option merkt sich der Player die zuletzt verwendete Helligkeit.

### Die zuletzt eingestellte Lautstärke merken <Badge text="Aus" type="info" /> {#remember-and-switch-to-the-last-used-volume}

Mit dieser Option merkt sich der Player die zuletzt verwendete Lautstärke.

## Anzeige {#display}

### Inhalte in Bildschirmaussparung anzeigen <Badge text="An" type="info" /> {#show-content-in-display-cutout}
Diese Option schaltet den Rand auf der linken Seite des Players ein oder aus, damit bei Handys mit Notch die Bedienoberfläche des Players nicht verdeckt wird.

::: tabs
=== Bildschirmaussparung aktiviert
![Bildschirmaussparung aktiviert](/docs/guides/player-settings/display-cutout-on.webp =512x788)
=== Bildschirmaussparung deaktiviert
![Bildschirmaussparung deaktiviert](/docs/guides/player-settings/display-cutout-off.webp =512x788)
:::

### Player-Bedienelemente beim Öffnen verstecken <Badge text="Aus" type="info" /> {#hide-player-controls-when-opening-the-player}

Diese Option legt fest, ob die Bedienelemente des Players beim Öffnen sichtbar sind.

### Lautstärke in Prozent anzeigen <Badge text="An" type="info" /> {#display-volume-as-percentage}

Zeigt die Lautstärke in Prozent oder als Systemlautstärke an.

### System-Statusleiste mit den Bedienelementen anzeigen <Badge text="Aus" type="info" /> {#show-system-status-bar-with-controls}

Zeigt die Systemleiste zusammen mit den Bedienelementen des Players an.

### Player-Animationen reduzieren <Badge text="Aus" type="info" /> {#reduce-player-animation}

Blendet die Hauptbedienelemente des Players ein und aus, statt sie horizontal hereingleiten zu lassen.

### Einblendedauer Player-Bedienelemente <Badge type="info" text="4000 ms" /> {#hide-player-controls-time}

Die Zeit, nach der die Bedienelemente ausgeblendet werden, wenn nichts gedrückt wird.

### Deckkraft des Panels <Badge type="info" text="60%" /> {#panel-opacity}

Deckkraft der [Panels](/docs/guides/video-player/panels) des Players.

## Bild-im-Bild (PiP) {#picture-in-picture-pip}

### Aktiviere Nutzung des Bild-im-Bild (PiP) Modus <Badge text="Aus" type="info" /> {#enable-the-use-of-pip-mode}

Diese Option schaltet den Bild-im-Bild-Modus ein oder aus, mit dem du das Video in einem schwebenden Fenster ansehen kannst, während du andere Apps nutzt.

### Popupbenachrichtigung beim Folgenwechsel im PiP-Modus anzeigen <Badge text="An" type="info" /> {#show-episode-toasts-when-switching-episodes-in-pip-mode}

Diese Option schaltet die Meldungen ein oder aus, die erscheinen, sobald im PiP-Modus eine neue Folge abgespielt wird.

### Automatisch in den PiP-Modus wechseln, wenn der Player verlassen wird <Badge text="Aus" type="info" /> {#automatically-switch-to-pip-mode-on-exiting-the-player}

Diese Option legt fest, ob beim Verlassen des Players automatisch in den PiP-Modus gewechselt wird.

### Ersetzt den 10-Sekunden-überspringen-Knopf mit „Vorherige Folge“ <Badge text="Aus" type="info" /> {#replaces-the-skip-10-seconds-option-with-previous-episode}

Selbsterklärend.

## Hoster {#hosters}

### Automatischer Quellenwechsel <Badge text="Aus" type="info" /> {#automatic-source-fallback}

Wenn eine Quelle für eine Folge kein funktionierendes Video hat, einen Fehler zurückgibt (zum Beispiel wegen Ratenbegrenzungen oder Cloudflare) oder ihr Video sich nicht abspielen lässt, sucht **Nekoyomi** dieselbe Folge in deinen anderen installierten Quellen und wechselt zur ersten, die sich abspielen lässt.
Während der Suche zeigt der Player *„Quelle hat kein Video, versuche eine andere …“* an.

::: warning Experimentell
Diese Funktion wird noch getestet und verbessert. Feedback ist auf [Discord](https://discord.gg/ZAUadQD5EM) willkommen.
:::

### Quellenpriorität {#source-priority}

Die Reihenfolge, in der Quellen ausprobiert werden. Sie wird mit der [Migration](/docs/guides/source-migration#source-priority) geteilt.

## Externer Player {#external-player}

### Immer externen Player benutzen <Badge text="Aus" type="info" /> {#always-use-external-player}
Wer externe Player wie MX Player, VLC oder MPV als Standard-Player verwenden möchte, kann diese Option aktivieren.

### Bevorzugter externer Player <Badge text="Nichts" type="info" /> {#external-player-preference}
Zeigt dir eine Liste der auf deinem Handy installierten Player, die Nekoyomi als externe Player unterstützt, und lässt dich deinen bevorzugten auswählen.

#### Nichts {#none}
- Wenn die Option „Nichts“ ausgewählt ist, zeigt dir Nekoyomi alle unterstützten externen Player auf deinem Handy an, sobald du auf eine Folge tippst, um sie abzuspielen.

::: tip
Unter „Nichts“ werden alle auf deinem Handy verfügbaren externen Player angezeigt. Wenn du einen davon auswählst, wird er zum Standard für Nekoyomi.
:::

<!-- markdownlint-disable MD004 -->
::: details Derzeit unterstützte externe Player
* [Just Player](https://play.google.com/store/apps/details?id=com.brouken.player)
* [mpv-android](https://play.google.com/store/apps/details?id=is.xyz.mpv)
* [MPV-Remote](https://github.com/husudosu/mpv-remote-app)
* [mpvKt](https://play.google.com/store/apps/details?id=live.mehiz.mpvkt) / [mpvKt Preview](https://github.com/abdallahmehiz/mpvKt)
* [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad) / [MX Player Pro](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.pro)
* [Next Player](https://play.google.com/store/apps/details?id=dev.anilbeesetti.nextplayer)
* [VLC](https://play.google.com/store/apps/details?id=org.videolan.vlc)
* [Web Video Cast](https://play.google.com/store/apps/details?id=com.instantbits.cast.webvideo)
* [XPlayer](https://play.google.com/store/apps/details?id=video.player.videoplayer)
  :::
<!-- markdownlint-enable MD004 -->
