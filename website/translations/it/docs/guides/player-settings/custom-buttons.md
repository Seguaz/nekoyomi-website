---
title: Pulsanti personalizzati
titleTemplate: Impostazioni del player
description: Modifica e crea pulsanti personalizzati.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Pulsanti personalizzati {#custom-buttons}

Questa sezione riguarda i pulsanti personalizzati e il loro funzionamento.

::: warning
Questa pagina esplora alcune funzionalità avanzate.
:::

## Cosa sono i pulsanti personalizzati? {#what-are-custom-buttons}

I pulsanti personalizzati permettono di eseguire codice lua premendo un pulsante nel player. Nekoyomi offre anche un'interfaccia per interagire con alcune parti del player. Per impostazione predefinita, Nekoyomi include un pulsante che avanza di 85 secondi, pensato per saltare le sigle iniziali. La durata può essere modificata tenendo premuto il pulsante.

## Aggiungere un pulsante personalizzato {#adding-a-custom-button}

Per aggiungere un pulsante personalizzato, premi il pulsante **Aggiungi** in basso a destra. Un pulsante deve avere un titolo univoco e del codice lua che verrà eseguito quando viene premuto. Inoltre, il pulsante personalizzato può includere del codice da eseguire quando viene tenuto premuto e del codice da eseguire una sola volta all'avvio del player.

## Modificare un pulsante personalizzato {#editing-a-custom-button}

Le frecce su e giù determinano l'ordine dei pulsanti personalizzati. Premi il pulsante <TitleIcon name="custom_button_star"/>per impostare un pulsante come principale, <TitleIcon name="custom_button_edit"/>per modificare un pulsante personalizzato e <TitleIcon name="custom_button_delete"/>per eliminarlo.

::: warning Per tua informazione
Solo un pulsante può essere impostato come principale, ed è quello che apparirà nel player. Gli altri appariranno nel foglio [Altro](/docs/guides/video-player/sheets#more-sheet).
:::

## Esempi {#examples}

::: details +85 s
Questo pulsante è aggiunto per impostazione predefinita. Toccando il pulsante personalizzato si avanza della lunghezza impostata per saltare l'intro, mentre tenendolo premuto si cambia la lunghezza dell'intro per l'anime.

**Codice lua**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Codice lua (tenendo premuto)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**All'avvio**:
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

::: details Attiva/disattiva il debanding
Questo pulsante attiva o disattiva il debanding quando viene premuto e, tenendolo premuto, apre un selettore per scegliere la soglia di debanding.

**Codice lua**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Codice lua (tenendo premuto)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Avanzate {#advanced}

Internamente, i pulsanti vengono richiamati tramite `mp.register_script_message()` con il nome `call_button_<id>` e `call_button_<id>_long`, dove `<id>` è l'id del pulsante (viene mostrato in alto a destra quando modifichi un pulsante). Questo significa che possono essere invocati, ad esempio, tramite una scorciatoia da tastiera. Se `Double tap (center)` è impostato su `custom` in <nav to="gestures">, allora `0x10002 script-message call_button_1_long` invocherà la pressione prolungata del pulsante personalizzato con id 1.

Inoltre, in un pulsante personalizzato puoi usare `$id` come segnaposto per il suo id, mentre `$isPrimary` restituisce un valore booleano che indica se il pulsante corrente è quello principale. Questo può essere utile se vuoi eseguire del codice all'avvio solo quando si tratta del pulsante principale: vedi +85s come esempio.

## Interfaccia lua {#lua-interface}

Nekoyomi offre un'interfaccia lua utilizzabile sia nei pulsanti personalizzati sia negli script lua.

::: info
Per compatibilità con gli script e i pulsanti personalizzati esistenti, l'interfaccia mantiene il nome originale `aniyomi` (ad es. `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Mostra del [testo](/docs/guides/video-player/#auto-play-is-off) nel player.

* `text` (string) - Il testo da mostrare.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Nasconde l'interfaccia.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Mostra l'interfaccia.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Mostra o nasconde l'interfaccia.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Mostra il pannello [Impostazioni dei sottotitoli](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Mostra il pannello [Ritardo sottotitoli](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Mostra il pannello [Ritardo audio](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Mostra il pannello [Filtri video](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Mostra una tastiera sullo schermo.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Nasconde la tastiera sullo schermo.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Mostra o nasconde la tastiera sullo schermo.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Imposta il titolo del pulsante personalizzato.

* `text` (string) - Il testo da assegnare al pulsante.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Ripristina il titolo del pulsante personalizzato.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Nasconde il pulsante principale dal player.

### `aniyomi.show_button()` {#aniyomi-show-button}

Mostra il pulsante principale.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Mostra o nasconde il pulsante principale.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Passa all'episodio precedente.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Passa all'episodio successivo.

### `aniyomi.pause()` {#aniyomi-pause}

Mette in pausa il player.

### `aniyomi.unpause()` {#aniyomi-unpause}

Riprende la riproduzione.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Mette in pausa o riprende la riproduzione.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Sposta la riproduzione di un certo valore rispetto alla posizione attuale. Inserisci un numero negativo per tornare indietro.

* `value` (integer) - Secondi di cui spostarsi.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Sposta la riproduzione a una posizione.

* `value` (integer) - Posizione a cui spostarsi (in secondi).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Come [seek_by](#aniyomi-seek-by-value), ma mostra del testo nell'effetto a onda dello scorrimento.

* `value` (integer) - Secondi di cui spostarsi.
* `text` (string) - Testo da mostrare.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Come [seek_to](#aniyomi-seek-to-value), ma mostra del testo nell'effetto a onda dello scorrimento.

* `value` (integer) - Posizione a cui spostarsi (in secondi).
* `text` (string) - Testo da mostrare.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Apre un selettore a rotella per assegnare un valore intero a una proprietà.

* `title` (string) - Titolo della finestra di dialogo.
* `name_format` (string) - Formato di ogni voce. Imposta `%d` per mostrare solo il numero.
* `start` (integer) - Valore iniziale dell'intervallo di interi.
* `stop` (integer) - Valore finale dell'intervallo di interi.
* `step` (integer) - Valore del passo dell'intervallo di interi.
* `property` (string) - Proprietà di mpv a cui assegnare il valore.
