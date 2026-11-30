---
title: Vlastní tlačítka
titleTemplate: Nastavení přehrávače
description: Úprava a vytváření vlastních tlačítek.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Vlastní tlačítka {#custom-buttons}

Tato sekce se zabývá vlastními tlačítky a tím, jak fungují.

::: warning
Tato stránka se zabývá některými pokročilými funkcemi.
:::

## Co jsou vlastní tlačítka? {#what-are-custom-buttons}

Vlastní tlačítka umožňují spustit kód lua stisknutím tlačítka v přehrávači. Nekoyomi také poskytuje rozhraní pro práci s některými částmi přehrávače. Ve výchozím nastavení obsahuje Nekoyomi tlačítko, které přetočí o 85 sekund dopředu a slouží k přeskočení úvodní znělky. Délku lze změnit dlouhým stisknutím tlačítka.

## Přidání vlastního tlačítka {#adding-a-custom-button}

Vlastní tlačítko přidáte stisknutím tlačítka **Přidat** vpravo dole. Tlačítko musí mít jedinečný název a kód lua, který se spustí po jeho stisknutí. Vlastní tlačítko může navíc obsahovat kód, který se spustí při dlouhém stisknutí, a kód, který se spustí jednou při spuštění přehrávače.

## Úprava vlastního tlačítka {#editing-a-custom-button}

Šipka nahoru nebo dolů určuje pořadí vlastních tlačítek. Tlačítkem <TitleIcon name="custom_button_star"/>nastavíte tlačítko jako primární, tlačítkem <TitleIcon name="custom_button_edit"/>vlastní tlačítko upravíte a tlačítkem <TitleIcon name="custom_button_delete"/>vlastní tlačítko smažete.

::: warning Pro informaci
Jako primární lze nastavit pouze jedno tlačítko, které se zobrazí v přehrávači. Ostatní se zobrazí v nabídce [Více](/docs/guides/video-player/sheets#more-sheet).
:::

## Příklady {#examples}

::: details +85 s
Toto tlačítko je přidané ve výchozím nastavení. Klepnutím na vlastní tlačítko přetočíte dopředu o délku přeskočení intra a dlouhým stisknutím změníte délku intra pro dané anime.

**Kód lua**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Kód lua (při dlouhém stisknutí)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**Při spuštění**:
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

::: details Přepnutí debandingu
Toto tlačítko po stisknutí zapne nebo vypne debanding a při dlouhém stisknutí otevře výběr prahu debandingu.

**Kód lua**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Kód lua (při dlouhém stisknutí)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Pokročilé {#advanced}

Interně se tlačítka volají přes `mp.register_script_message()` s názvem `call_button_<id>` a `call_button_<id>_long`, kde `<id>` je ID tlačítka (zobrazuje se vpravo nahoře při úpravě tlačítka). Díky tomu je lze vyvolat například klávesovou zkratkou. Pokud je v <nav to="gestures"> nastaveno `Double tap (center)` na `custom`, pak `0x10002 script-message call_button_1_long` vyvolá dlouhé stisknutí vlastního tlačítka s ID 1.

Kromě toho lze ve vlastním tlačítku použít `$id` jako zástupný symbol pro jeho vlastní ID a `$isPrimary` vrátí logickou hodnotu podle toho, zda je aktuální tlačítko primární. To se hodí, pokud chcete při spuštění spustit nějaký kód pouze u primárního tlačítka, příklad najdete u +85s.

## Rozhraní lua {#lua-interface}

Nekoyomi poskytuje rozhraní lua, které lze použít ve vlastních tlačítkách i ve skriptech lua.

::: info
Kvůli kompatibilitě s existujícími skripty a vlastními tlačítky si rozhraní ponechává svůj původní název `aniyomi` (např. `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Zobrazí v přehrávači [text](/docs/guides/video-player/#auto-play-is-off).

* `text` (řetězec) - Text, který se má zobrazit.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Skryje rozhraní.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Zobrazí rozhraní.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Přepne viditelnost rozhraní.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Zobrazí panel [Nastavení titulků](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Zobrazí panel [Zpoždění titulků](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Zobrazí panel [Zpoždění zvuku](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Zobrazí panel [Filtry videa](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Zobrazí klávesnici na obrazovce.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Skryje klávesnici na obrazovce.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Přepne viditelnost klávesnice na obrazovce.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Nastaví název vlastního tlačítka.

* `text` (řetězec) - Text, který se má na tlačítku nastavit.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Resetuje název vlastního tlačítka.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Skryje primární tlačítko v přehrávači.

### `aniyomi.show_button()` {#aniyomi-show-button}

Zobrazí primární tlačítko.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Přepne viditelnost primárního tlačítka.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Přepne na předchozí epizodu.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Přepne na další epizodu.

### `aniyomi.pause()` {#aniyomi-pause}

Pozastaví přehrávač.

### `aniyomi.unpause()` {#aniyomi-unpause}

Obnoví přehrávání.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Přepne pozastavení.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Přetočí relativně o zadanou hodnotu. Pro přetočení zpět zadejte záporné číslo.

* `value` (celé číslo) - Počet sekund, o který se má přetočit.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Přetočí na zadanou pozici.

* `value` (celé číslo) - Pozice, na kterou se má přetočit (v sekundách).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Jako [seek_by](#aniyomi-seek-by-value), ale v animaci přetáčení zobrazí text.

* `value` (celé číslo) - Počet sekund, o který se má přetočit.
* `text` (řetězec) - Text, který se má zobrazit.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Jako [seek_to](#aniyomi-seek-to-value), ale v animaci přetáčení zobrazí text.

* `value` (celé číslo) - Pozice, na kterou se má přetočit (v sekundách).
* `text` (řetězec) - Text, který se má zobrazit.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Otevře kolečkový výběr pro nastavení celočíselné hodnoty vlastnosti.

* `title` (řetězec) - Název dialogu.
* `name_format` (řetězec) - Formát každé položky. Chcete-li zobrazit jen číslo, nastavte `%d`.
* `start` (celé číslo) - Počáteční hodnota rozsahu celých čísel.
* `stop` (celé číslo) - Koncová hodnota rozsahu celých čísel.
* `step` (celé číslo) - Krok rozsahu celých čísel.
* `property` (řetězec) - Vlastnost mpv, které se má hodnota přiřadit.
