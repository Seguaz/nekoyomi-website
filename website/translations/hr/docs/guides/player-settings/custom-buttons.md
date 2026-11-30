---
title: Prilagođeni gumbi
titleTemplate: Postavke playera
description: Uređivanje i stvaranje prilagođenih gumba.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Prilagođeni gumbi {#custom-buttons}

Ovaj odjeljak opisuje prilagođene gumbe i način na koji rade.

::: warning
Ova stranica opisuje neke napredne značajke.
:::

## Što su prilagođeni gumbi? {#what-are-custom-buttons}

Prilagođeni gumbi omogućuju izvršavanje Lua koda pritiskom na gumb u playeru. Nekoyomi pruža i sučelje za upravljanje nekim dijelovima playera. Nekoyomi standardno dolazi s gumbom za premotavanje 85 sekundi unaprijed, namijenjenim preskakanju uvoda. Trajanje se može promijeniti dugim pritiskom na gumb.

## Dodavanje prilagođenog gumba {#adding-a-custom-button}

Da biste dodali prilagođeni gumb, pritisnite gumb **Dodaj** u donjem desnom kutu. Gumb mora imati jedinstven naslov i Lua kod koji će se izvršiti kada ga pritisnete. Osim toga, prilagođeni gumb može sadržavati kod koji će se izvršiti pri dugom pritisku te kod koji će se izvršiti jednom, pri pokretanju playera.

## Uređivanje prilagođenog gumba {#editing-a-custom-button}

Strelice gore i dolje određuju redoslijed prilagođenih gumba. Pritisnite gumb <TitleIcon name="custom_button_star"/>da biste gumb postavili kao primarni, <TitleIcon name="custom_button_edit"/>da biste uredili prilagođeni gumb, a <TitleIcon name="custom_button_delete"/>da biste izbrisali prilagođeni gumb.

::: warning Imajte na umu
Samo jedan gumb može biti postavljen kao primarni i on će se prikazati u playeru. Ostali će se prikazati na listu [Više](/docs/guides/video-player/sheets#more-sheet).
:::

## Primjeri {#examples}

::: details +85 s
Ovaj se gumb dodaje standardno. Dodirom prilagođenog gumba premotava se unaprijed za duljinu preskakanja uvoda, a dugim pritiskom mijenja se duljina uvoda za taj anime.

**Lua kod**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Lua kod (pri dugom pritisku)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**Prilikom pokretanja**:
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

::: details Uključivanje i isključivanje uklanjanja artefakata
Ovaj gumb pritiskom uključuje ili isključuje uklanjanje artefakata (debanding), a dugim pritiskom otvara birač za odabir praga uklanjanja artefakata.

**Lua kod**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Lua kod (pri dugom pritisku)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Napredno {#advanced}

Interno se gumbi pokreću putem `mp.register_script_message()` s nazivom `call_button_<id>` i `call_button_<id>_long`, gdje je `<id>` ID gumba (prikazuje se u gornjem desnom kutu pri uređivanju gumba). To znači da se mogu pokrenuti, primjerice, tipkovničkim prečacem. Ako je `Double tap (center)` postavljeno na `custom` u <nav to="gestures">, tada će `0x10002 script-message call_button_1_long` pokrenuti dugi pritisak prilagođenog gumba s ID-om 1.

Osim toga, `$id` se u prilagođenom gumbu može koristiti kao zamjenski znak za njegov vlastiti ID, a `$isPrimary` daje logičku vrijednost koja govori je li trenutačni gumb primarni. To može biti korisno ako želite izvršiti neki kod pri pokretanju samo ako je gumb primarni; primjer potražite u gumbu +85 s.

## Lua sučelje {#lua-interface}

Nekoyomi pruža Lua sučelje koje se može koristiti i u prilagođenim gumbima i u Lua skriptama.

::: info
Radi kompatibilnosti s postojećim skriptama i prilagođenim gumbima, sučelje zadržava svoj izvorni naziv `aniyomi` (npr. `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Prikazuje [tekst](/docs/guides/video-player/#auto-play-is-off) u playeru.

* `text` (string) - Tekst koji treba prikazati.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Skriva korisničko sučelje.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Prikazuje korisničko sučelje.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Prikazuje ili skriva korisničko sučelje.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Prikazuje ploču [Postavke titlova](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Prikazuje ploču [Kašnjenje titlova](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Prikazuje ploču [Kašnjenje zvuka](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Prikazuje ploču [Video filtri](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Prikazuje tipkovnicu na zaslonu.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Skriva tipkovnicu na zaslonu.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Prikazuje ili skriva tipkovnicu na zaslonu.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Postavlja naslov prilagođenog gumba.

* `text` (string) - Tekst koji će se postaviti na gumb.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Vraća izvorni naslov prilagođenog gumba.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Skriva primarni gumb u playeru.

### `aniyomi.show_button()` {#aniyomi-show-button}

Prikazuje primarni gumb.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Prikazuje ili skriva primarni gumb.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Prelazi na prethodnu epizodu.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Prelazi na sljedeću epizodu.

### `aniyomi.pause()` {#aniyomi-pause}

Pauzira player.

### `aniyomi.unpause()` {#aniyomi-unpause}

Nastavlja reprodukciju.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Pauzira ili nastavlja reprodukciju.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Premotava relativno za zadanu vrijednost. Unesite negativan broj za premotavanje unatrag.

* `value` (integer) - Broj sekundi za premotavanje.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Premotava na zadani položaj.

* `value` (integer) - Položaj na koji se premotava (u sekundama).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Isto kao [seek_by](#aniyomi-seek-by-value), ali prikazuje tekst u valovitom efektu premotavanja.

* `value` (integer) - Broj sekundi za premotavanje.
* `text` (string) - Tekst koji treba prikazati.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Isto kao [seek_to](#aniyomi-seek-to-value), ali prikazuje tekst u valovitom efektu premotavanja.

* `value` (integer) - Položaj na koji se premotava (u sekundama).
* `text` (string) - Tekst koji treba prikazati.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Otvara birač s kotačićem za postavljanje cjelobrojne vrijednosti svojstva.

* `title` (string) - Naslov dijaloga.
* `name_format` (string) - Format svake stavke. Postavite na `%d` da bi se prikazao samo broj.
* `start` (integer) - Početna vrijednost raspona cijelih brojeva.
* `stop` (integer) - Završna vrijednost raspona cijelih brojeva.
* `step` (integer) - Korak raspona cijelih brojeva.
* `property` (string) - Svojstvo mpv-a kojem se dodjeljuje vrijednost.
