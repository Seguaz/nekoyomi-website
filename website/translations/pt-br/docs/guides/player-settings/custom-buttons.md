---
title: Botões customizados
titleTemplate: Configurações do player
description: Edite e crie botões customizados.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Botões customizados {#custom-buttons}

Esta seção trata dos botões customizados e de como eles funcionam.

::: warning
Esta página aborda alguns recursos avançados.
:::

## O que são botões customizados? {#what-are-custom-buttons}

Os botões customizados permitem executar código Lua ao tocar em um botão no player. O Nekoyomi também oferece uma interface para interagir com algumas partes do player. Por padrão, o Nekoyomi vem com um botão que avança 85 segundos, pensado para pular aberturas. A duração pode ser alterada ao segurar o botão.

## Adicionando um botão customizado {#adding-a-custom-button}

Para adicionar um botão customizado, toque no botão **Adicionar** no canto inferior direito. Um botão precisa ter um título único, junto com um código Lua que será executado ao tocar nele. Além disso, o botão customizado pode incluir um código que será executado ao segurá-lo e um código que será executado uma vez ao iniciar o player.

## Editando um botão customizado {#editing-a-custom-button}

As setas para cima e para baixo definem a ordem dos botões customizados. Toque no botão <TitleIcon name="custom_button_star"/>para definir um botão como o principal, em <TitleIcon name="custom_button_edit"/>para editar um botão customizado e em <TitleIcon name="custom_button_delete"/>para excluir um botão customizado.

::: warning Para sua informação
Só um botão pode ser definido como principal, e ele aparecerá no player. Os demais aparecerão no menu [Mais](/docs/guides/video-player/sheets#more-sheet).
:::

## Exemplos {#examples}

::: details +85 s
Este botão é adicionado por padrão. Tocar no botão customizado avança pela duração do pulo de abertura, e segurá-lo muda a duração da abertura do anime.

**Código Lua**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Código Lua (ao segurar)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**No início**:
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

::: details Alternar o debanding
Este botão ativa ou desativa o debanding ao ser tocado e, ao ser segurado, abre um seletor para escolher o limite do debanding.

**Código Lua**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Código Lua (ao segurar)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Avançado {#advanced}

Internamente, os botões são acionados por meio de `mp.register_script_message()` com os nomes `call_button_<id>` e `call_button_<id>_long`, em que `<id>` é o id do botão (ele aparece no canto superior direito ao editar um botão). Isso significa que eles podem ser chamados por um atalho de teclado, por exemplo. Se `Double tap (center)` estiver definido como `custom` em <nav to="gestures">, então `0x10002 script-message call_button_1_long` vai acionar a ação de segurar do botão customizado com id 1.

Além disso, `$id` pode ser usado em um botão customizado como um marcador para o seu próprio id, e `$isPrimary` resulta em um booleano que indica se o botão atual é o principal. Isso pode ser útil se você quiser executar algum código ao iniciar apenas quando ele for o principal; veja o +85s como exemplo.

## Interface Lua {#lua-interface}

O Nekoyomi oferece uma interface Lua que pode ser usada tanto em botões customizados quanto em scripts Lua.

::: info
Para manter a compatibilidade com scripts e botões customizados existentes, a interface mantém seu nome original `aniyomi` (por exemplo, `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Mostra um [texto](/docs/guides/video-player/#auto-play-is-off) no player.

* `text` (string) - O texto a ser mostrado.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Oculta a interface.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Mostra a interface.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Alterna a visibilidade da interface.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Mostra o painel [Configurações das legendas](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Mostra o painel [Atraso da legenda](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Mostra o painel [Atraso de áudio](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Mostra o painel [Filtros de vídeo](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Mostra um teclado na tela.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Oculta o teclado na tela.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Alterna a visibilidade do teclado na tela.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Define o título do botão customizado.

* `text` (string) - O texto a ser definido no botão.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Redefine o título do botão customizado.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Oculta o botão principal do player.

### `aniyomi.show_button()` {#aniyomi-show-button}

Mostra o botão principal.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Alterna a visibilidade do botão principal.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Muda para o episódio anterior.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Muda para o próximo episódio.

### `aniyomi.pause()` {#aniyomi-pause}

Pausa o player.

### `aniyomi.unpause()` {#aniyomi-unpause}

Retoma a reprodução.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Alterna entre pausar e retomar.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Avança ou volta a partir da posição atual por um valor. Use um número negativo para voltar.

* `value` (integer) - Segundos a avançar ou voltar.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Vai para uma posição.

* `value` (integer) - Posição para a qual ir (em segundos).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Igual ao [seek_by](#aniyomi-seek-by-value), mas mostra um texto na animação de busca.

* `value` (integer) - Segundos a avançar ou voltar.
* `text` (string) - Texto a ser mostrado.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Igual ao [seek_to](#aniyomi-seek-to-value), mas mostra um texto na animação de busca.

* `value` (integer) - Posição para a qual ir (em segundos).
* `text` (string) - Texto a ser mostrado.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Abre um seletor em roda para definir um valor inteiro em uma propriedade.

* `title` (string) - Título da caixa de diálogo.
* `name_format` (string) - Formato de cada item. Defina como `%d` para mostrar apenas o número.
* `start` (integer) - Valor inicial do intervalo de inteiros.
* `stop` (integer) - Valor final do intervalo de inteiros.
* `step` (integer) - Valor do passo do intervalo de inteiros.
* `property` (string) - Propriedade do mpv à qual o valor será atribuído.
