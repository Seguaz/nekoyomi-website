---
title: Botões personalizados
titleTemplate: Definições do reprodutor
description: Edite e crie botões personalizados.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Botões personalizados {#custom-buttons}

Esta secção trata dos botões personalizados e de como funcionam.

::: warning
Esta página aborda algumas funcionalidades avançadas.
:::

## O que são botões personalizados? {#what-are-custom-buttons}

Os botões personalizados permitem executar código lua ao premir um botão no reprodutor. O Nekoyomi também disponibiliza uma interface para interagir com algumas partes do reprodutor. Por predefinição, o Nekoyomi inclui um botão para avançar 85 segundos, que serve para saltar as introduções. A duração pode ser alterada mantendo o botão premido.

## Adicionar um botão personalizado {#adding-a-custom-button}

Para adicionar um botão personalizado, prima o botão **Adicionar** no canto inferior direito. Um botão tem de ter um título único, juntamente com algum código lua que será executado quando for premido. Além disso, o botão personalizado pode incluir código que será executado quando for mantido premido e código que será executado uma vez no arranque do reprodutor.

## Editar um botão personalizado {#editing-a-custom-button}

As setas para cima e para baixo determinam a ordem dos botões personalizados. Prima o botão <TitleIcon name="custom_button_star"/>para definir um botão como principal, <TitleIcon name="custom_button_edit"/>para editar um botão personalizado e <TitleIcon name="custom_button_delete"/>para eliminar um botão personalizado.

::: warning Para sua informação
Só é possível definir um botão como principal, e é esse que aparece no reprodutor. Os restantes aparecem no menu [Mais](/docs/guides/video-player/sheets#more-sheet).
:::

## Exemplos {#examples}

::: details +85 s
Este é adicionado por predefinição. Tocar no botão personalizado avança a duração definida para saltar a introdução, e mantê-lo premido altera a duração da introdução desse anime.

**Código da Lua**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Código da Lua (com pressionar longo)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**No arranque**:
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

::: details Alternar a remoção de faixas
Este botão ativa ou desativa a remoção de faixas quando é premido e, quando é mantido premido, abre um seletor para escolher o limiar de remoção de faixas.

**Código da Lua**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Código da Lua (com pressionar longo)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Avançado {#advanced}

Internamente, os botões são acionados através de `mp.register_script_message()` com o nome `call_button_<id>` e `call_button_<id>_long`, em que `<id>` é o id do botão (é mostrado no canto superior direito ao editar um botão). Isto significa que podem ser invocados, por exemplo, através de um atalho de teclado. Se `Double tap (center)` estiver definido como `custom` em <nav to="gestures">, então `0x10002 script-message call_button_1_long` invoca a ação de manter premido do botão personalizado com o id 1.

Além disso, `$id` pode ser usado num botão personalizado como marcador de posição para o seu próprio id, e `$isPrimary` resulta num valor booleano que indica se o botão atual é o principal. Isto pode ser útil se só quiser executar algum código no arranque quando se trata do botão principal; veja o +85s como exemplo.

## Interface lua {#lua-interface}

O Nekoyomi disponibiliza uma interface lua que pode ser usada tanto em botões personalizados como em scripts lua.

::: info
Para manter a compatibilidade com os scripts e botões personalizados existentes, a interface mantém o seu nome original `aniyomi` (por exemplo, `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Mostra algum [Texto](/docs/guides/video-player/#auto-play-is-off) no reprodutor.

* `text` (string) - O texto a mostrar.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Oculta a interface.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Mostra a interface.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Alterna a visibilidade da interface.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Mostra o painel [Definições das legendas](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Mostra o painel [Atraso das legendas](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Mostra o painel [Atraso de áudio](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Mostra o painel [Filtros de vídeo](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Mostra um teclado no ecrã.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Oculta o teclado no ecrã.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Alterna a visibilidade do teclado no ecrã.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Define o título do botão personalizado.

* `text` (string) - O texto a atribuir ao botão.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Repõe o título do botão personalizado.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Oculta o botão principal do reprodutor.

### `aniyomi.show_button()` {#aniyomi-show-button}

Mostra o botão principal.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Alterna a visibilidade do botão principal.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Muda para o episódio anterior.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Muda para o episódio seguinte.

### `aniyomi.pause()` {#aniyomi-pause}

Pausa o reprodutor.

### `aniyomi.unpause()` {#aniyomi-unpause}

Retoma o reprodutor.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Alterna entre pausar e retomar.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Avança ou recua relativamente um determinado valor. Introduza um número negativo para recuar.

* `value` (integer) - Segundos a avançar ou recuar.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Salta para uma posição.

* `value` (integer) - Posição para onde saltar (em segundos).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Igual a [seek_by](#aniyomi-seek-by-value), mas mostra algum texto na animação de avanço.

* `value` (integer) - Segundos a avançar ou recuar.
* `text` (string) - Texto a mostrar.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Igual a [seek_to](#aniyomi-seek-to-value), mas mostra algum texto na animação de avanço.

* `value` (integer) - Posição para onde saltar (em segundos).
* `text` (string) - Texto a mostrar.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Abre um seletor em roda para atribuir um valor inteiro a uma propriedade.

* `title` (string) - Título da caixa de diálogo.
* `name_format` (string) - Formato de cada entrada. Defina como `%d` para mostrar apenas o número.
* `start` (integer) - Valor inicial do intervalo de inteiros.
* `stop` (integer) - Valor final do intervalo de inteiros.
* `step` (integer) - Incremento do intervalo de inteiros.
* `property` (string) - Propriedade do mpv à qual atribuir o valor.
