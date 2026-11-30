---
title: Benutzerdefinierte Schaltflächen
titleTemplate: Player-Einstellungen
description: Benutzerdefinierte Schaltflächen bearbeiten und erstellen.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Benutzerdefinierte Schaltflächen {#custom-buttons}

Dieser Abschnitt behandelt benutzerdefinierte Schaltflächen und wie sie funktionieren.

::: warning
Diese Seite behandelt einige fortgeschrittene Funktionen.
:::

## Was sind benutzerdefinierte Schaltflächen? {#what-are-custom-buttons}

Mit benutzerdefinierten Schaltflächen kannst du Lua-Code ausführen, indem du im Player auf eine Schaltfläche drückst. Nekoyomi bietet außerdem eine Schnittstelle, um mit einigen Teilen des Players zu interagieren. Standardmäßig bringt Nekoyomi eine Schaltfläche mit, die 85 Sekunden vorspult und zum Überspringen von Intros gedacht ist. Die Dauer kannst du ändern, indem du lange auf die Schaltfläche drückst.

## Eine benutzerdefinierte Schaltfläche hinzufügen {#adding-a-custom-button}

Um eine benutzerdefinierte Schaltfläche hinzuzufügen, drücke unten rechts auf die Schaltfläche **Hinzufügen**. Eine Schaltfläche braucht einen eindeutigen Titel sowie etwas Lua-Code, der beim Drücken ausgeführt wird. Zusätzlich kann die benutzerdefinierte Schaltfläche Code enthalten, der bei langem Drücken ausgeführt wird, sowie Code, der einmalig beim Start des Players ausgeführt wird.

## Eine benutzerdefinierte Schaltfläche bearbeiten {#editing-a-custom-button}

Mit dem Pfeil nach oben oder unten legst du die Reihenfolge der benutzerdefinierten Schaltflächen fest. Drücke <TitleIcon name="custom_button_star"/>, um eine Schaltfläche als primäre festzulegen, <TitleIcon name="custom_button_edit"/>, um eine benutzerdefinierte Schaltfläche zu bearbeiten, und <TitleIcon name="custom_button_delete"/>, um eine benutzerdefinierte Schaltfläche zu löschen.

::: warning Gut zu wissen
Nur eine Schaltfläche kann als primäre festgelegt werden; sie erscheint im Player. Die übrigen erscheinen im Menü [Mehr](/docs/guides/video-player/sheets#more-sheet).
:::

## Beispiele {#examples}

::: details +85 s
Diese Schaltfläche ist standardmäßig vorhanden. Ein Tippen auf die benutzerdefinierte Schaltfläche spult um die Intro-Länge vor, und langes Drücken ändert die Intro-Länge für den Anime.

**Lua-Code**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Lua-Code (bei langem Drücken)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**Beim Start**:
```lua
function update_button(_, length)
  if length ~= nil then
    if length == 0 then
      aniyomi.hide_button()
      return
    else
      aniyomi.show_button()
    end
    aniyomi.set_button_title("+" .. length .. " s")
  end
end

if $isPrimary then
  mp.observe_property("user-data/current-anime/intro-length", "number", update_button)
end
```
  :::

::: details Debanding umschalten
Diese Schaltfläche schaltet beim Drücken das Debanding um und öffnet bei langem Drücken eine Auswahl für den Debanding-Schwellenwert.

**Lua-Code**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Lua-Code (bei langem Drücken)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Erweitert {#advanced}

Intern werden Schaltflächen über `mp.register_script_message()` mit dem Namen `call_button_<id>` bzw. `call_button_<id>_long` aufgerufen, wobei `<id>` die ID der Schaltfläche ist (sie wird beim Bearbeiten einer Schaltfläche oben rechts angezeigt). Dadurch lassen sie sich zum Beispiel über eine Tastenbelegung auslösen. Wenn `Double tap (center)` unter <nav to="gestures"> auf `custom` gesetzt ist, löst `0x10002 script-message call_button_1_long` das lange Drücken der benutzerdefinierten Schaltfläche mit der ID 1 aus.

Außerdem kann `$id` in einer benutzerdefinierten Schaltfläche als Platzhalter für ihre eigene ID verwendet werden, und `$isPrimary` ergibt einen booleschen Wert, der angibt, ob die aktuelle Schaltfläche die primäre ist. Das ist nützlich, wenn du Code beim Start nur dann ausführen möchtest, wenn es die primäre Schaltfläche ist; ein Beispiel findest du bei +85s.

## Lua-Schnittstelle {#lua-interface}

Nekoyomi bietet eine Lua-Schnittstelle, die sowohl in benutzerdefinierten Schaltflächen als auch in Lua-Skripten verwendet werden kann.

::: info
Aus Gründen der Kompatibilität mit bestehenden Skripten und benutzerdefinierten Schaltflächen behält die Schnittstelle ihren ursprünglichen Namen `aniyomi` (z. B. `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Zeigt [Text](/docs/guides/video-player/#auto-play-is-off) im Player an.

* `text` (string) - Der anzuzeigende Text.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Blendet die Benutzeroberfläche aus.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Blendet die Benutzeroberfläche ein.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Schaltet die Sichtbarkeit der Benutzeroberfläche um.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Zeigt das Panel [Untertiteleinstellungen](/docs/guides/video-player/panels#subtitle-settings) an.

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Zeigt das Panel [Untertitelverzögerung](/docs/guides/video-player/panels#subtitle-delay) an.

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Zeigt das Panel [Audioverzögerung](/docs/guides/video-player/panels#audio-delay) an.

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Zeigt das Panel [Videofilter](/docs/guides/video-player/panels#video-filters) an.

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Zeigt eine Bildschirmtastatur an.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Blendet die Bildschirmtastatur aus.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Schaltet die Sichtbarkeit der Bildschirmtastatur um.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Legt den Titel der benutzerdefinierten Schaltfläche fest.

* `text` (string) - Der Text, der als Titel der Schaltfläche gesetzt wird.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Setzt den Titel der benutzerdefinierten Schaltfläche zurück.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Blendet die primäre Schaltfläche im Player aus.

### `aniyomi.show_button()` {#aniyomi-show-button}

Blendet die primäre Schaltfläche ein.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Schaltet die Sichtbarkeit der primären Schaltfläche um.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Wechselt zur vorherigen Folge.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Wechselt zur nächsten Folge.

### `aniyomi.pause()` {#aniyomi-pause}

Pausiert den Player.

### `aniyomi.unpause()` {#aniyomi-unpause}

Setzt die Wiedergabe fort.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Schaltet zwischen Pause und Wiedergabe um.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Spult relativ um einen Wert. Gib eine negative Zahl ein, um zurückzuspulen.

* `value` (integer) - Anzahl der Sekunden, um die gespult wird.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Springt zu einer Position.

* `value` (integer) - Position, zu der gesprungen wird (in Sekunden).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Wie [seek_by](#aniyomi-seek-by-value), zeigt aber zusätzlich Text in der Spulanzeige an.

* `value` (integer) - Anzahl der Sekunden, um die gespult wird.
* `text` (string) - Anzuzeigender Text.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Wie [seek_to](#aniyomi-seek-to-value), zeigt aber zusätzlich Text in der Spulanzeige an.

* `value` (integer) - Position, zu der gesprungen wird (in Sekunden).
* `text` (string) - Anzuzeigender Text.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Öffnet eine Radauswahl, um einer Eigenschaft einen ganzzahligen Wert zuzuweisen.

* `title` (string) - Titel des Dialogs.
* `name_format` (string) - Format jedes Eintrags. Setze es auf `%d`, um nur die Zahl anzuzeigen.
* `start` (integer) - Startwert des Zahlenbereichs.
* `stop` (integer) - Endwert des Zahlenbereichs.
* `step` (integer) - Schrittweite des Zahlenbereichs.
* `property` (string) - mpv-Eigenschaft, der der Wert zugewiesen wird.
