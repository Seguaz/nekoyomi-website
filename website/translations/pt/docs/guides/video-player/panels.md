---
title: Painéis do reprodutor
titleTemplate: Reprodutor de vídeo - Guias
description: Painéis do reprodutor de vídeo.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Painéis do reprodutor {#player-panels}

Esta secção explica o que fazem os diferentes painéis.

## Definições das legendas {#subtitle-settings}

### Definições de tipografia das legendas {#subtitle-typography-settings}

Definições para alterar o estilo das legendas.

![Painel de definições de tipografia das legendas](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Painel de definições de tipografia das legendas](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Alternar negrito {#toggle-bold}

Ativa ou desativa o negrito. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Alternar itálico {#toggle-italic}

Ativa ou desativa o itálico. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Alinhamento das legendas {#subtitle-justification}

Como são alinhadas as legendas com várias linhas. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - Alinhamento à esquerda
* <TitleIcon name="justify_center"/> - Alinhamento ao centro
* <TitleIcon name="justify_right"/> - Alinhamento à direita
* Nenhum selecionado - Alinhamento automático

#### <TitleIcon name="typography_clear"/> Reiniciar {#reset}

Repõe todas as definições de tipografia das legendas.

#### <TitleIcon name="font_family"/> Tipo de letra {#font-family}

Seleciona o tipo de letra. As opções incluem "Sans Serif" (predefinido) e todos os tipos de letra colocados na subpasta `mpv-config/fonts` da [Localização de armazenamento](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Tamanho da letra {#font-size}

Seleciona o tamanho da letra. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Estilo da margem {#border-style}

Estilo da margem das legendas. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Tamanho da margem {#border-size}

Tamanho da margem das legendas. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Deslocamento da sombra {#shadow-offset}

Deslocamento da sombra das legendas. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Definições de cores das legendas {#subtitle-colors-settings}

Definições para alterar a cor das legendas.

![Painel de definições de cores das legendas](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Painel de definições de cores das legendas](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Para alterar uma cor, selecione primeiro uma das três propriedades possíveis cuja cor quer alterar e, depois, use os cursores para alterar a cor. As propriedades são as seguintes:

* <TitleIcon name="font_color"/>- Cor do texto. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- Cor do fundo/contorno. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- Cor da sombra do texto. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Reiniciar {#reset-1}

Repõe as cores do texto.

### Definições diversas das legendas {#subtitle-miscellaneous-settings}

![Painel de definições diversas das legendas](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Painel de definições diversas das legendas](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### Substituir o estilo das legendas ASS/SSA {#override-ass-ssa-subtitles}

Interruptor para escolher se o estilo das legendas ass/ssa deve ser alterado. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Escala das legendas {#subtitle-scale}

Aplica uma escala às legendas. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Posição das legendas {#subtitle-position}

Posição vertical das legendas. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Atraso das legendas {#subtitle-delay}

![Painel de atraso das legendas](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Painel de atraso das legendas](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Define o atraso da(s) legenda(s). Toque na lista pendente para definir o atraso da legenda principal, da secundária ou de ambas. Tenha em conta que a velocidade das legendas só pode ser definida para a legenda principal. Em vez de tentar afinar o atraso manualmente, também pode usar os botões **Voz ouvida** e **Texto visto**. Se o texto aparecer antes do que devia, prima o botão **Texto visto** quando a legenda aparecer e, depois, **Voz ouvida** quando ouvir a voz correspondente a essa legenda.

### Definir como predefinição {#set-as-default}

Define o atraso e a velocidade atuais como predefinidos. Prima <TitleIcon name="delay_reset"/>para repor o atraso e a velocidade.

## Atraso de áudio {#audio-delay}

![Painel de atraso de áudio](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Painel de atraso de áudio](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Define o atraso do áudio. Em vez de tentar afinar o atraso manualmente, também pode usar **Som ouvido** e **Som detetado**. Se o som aparecer antes do que devia, prima o botão **Som ouvido** quando ouvir um som e, depois, **Som detetado** quando esse som devia ser reproduzido.

<!-- markdownlint-disable MD024 -->
### Definir como predefinição {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Define o atraso atual como predefinido. Prima <TitleIcon name="delay_reset"/>para repor o atraso.

## Filtros de vídeo {#video-filters}

![Painel de filtros](/docs/guides/video-player/filters.light.webp#light =648x585)

![Painel de filtros](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Brilho {#brightness}

Brilho do vídeo. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Saturação {#saturation}

Saturação do vídeo. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Contraste {#contrast}

Contraste do vídeo. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Gama {#gamma}

Gama do vídeo. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Tonalidade {#hue}

Tonalidade do vídeo. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
