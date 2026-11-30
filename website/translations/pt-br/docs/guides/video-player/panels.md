---
title: Painéis do player
titleTemplate: Player de vídeo - Guias
description: Painéis do player de vídeo.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Painéis do player {#player-panels}

Esta seção explica o que cada um dos painéis faz.

## Configurações das legendas {#subtitle-settings}

### Configurações de tipografia das legendas {#subtitle-typography-settings}

Configurações para mudar o estilo das legendas.

![Painel de configurações de tipografia das legendas](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Painel de configurações de tipografia das legendas](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Alternar negrito {#toggle-bold}

Ativa ou desativa o negrito. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Alternar itálico {#toggle-italic}

Ativa ou desativa o itálico. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Alinhamento das legendas {#subtitle-justification}

Como as legendas com várias linhas são alinhadas. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - Alinhamento à esquerda
* <TitleIcon name="justify_center"/> - Alinhamento centralizado
* <TitleIcon name="justify_right"/> - Alinhamento à direita
* Nenhum selecionado - Alinhamento automático

#### <TitleIcon name="typography_clear"/> Redefinir {#reset}

Redefine todas as configurações de tipografia das legendas.

#### <TitleIcon name="font_family"/> Família da fonte {#font-family}

Seleciona a família da fonte. As opções incluem "Sans Serif" (padrão) e todas as fontes colocadas na subpasta `mpv-config/fonts` do [local de armazenamento](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Tamanho da fonte {#font-size}

Seleciona o tamanho da fonte. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Estilo da borda {#border-style}

Estilo da borda das legendas. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Tamanho da borda {#border-size}

Tamanho da borda das legendas. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Posição da sombra {#shadow-offset}

Deslocamento da sombra das legendas. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Configurações de cores das legendas {#subtitle-colors-settings}

Configurações para mudar a cor das legendas.

![Painel de configurações de cores das legendas](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Painel de configurações de cores das legendas](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Para mudar uma cor, primeiro selecione uma das três propriedades cuja cor você quer mudar e depois use os sliders para ajustar a cor. As propriedades são as seguintes:

* <TitleIcon name="font_color"/>- Cor do texto. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- Cor do fundo/contorno. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- Cor da sombra do texto. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Redefinir {#reset-1}

Redefine as cores do texto.

### Configurações diversas das legendas {#subtitle-miscellaneous-settings}

![Painel de configurações diversas das legendas](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Painel de configurações diversas das legendas](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### Sobrescrever legendas ASS/SSA {#override-ass-ssa-subtitles}

Chave para ativar ou desativar a aplicação de estilo às legendas ASS/SSA. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Escala da legenda {#subtitle-scale}

Ajusta a escala das legendas. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Posição da legenda {#subtitle-position}

Posição vertical das legendas. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Atraso da legenda {#subtitle-delay}

![Painel de atraso da legenda](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Painel de atraso da legenda](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Define o atraso da(s) legenda(s). Toque no menu suspenso para definir o atraso da legenda principal, da secundária ou de ambas. Observe que a velocidade da legenda só pode ser definida para a legenda principal. Em vez de tentar ajustar o atraso manualmente, você também pode usar os botões **Voz ouvida** e **Texto visto**. Se o texto aparecer antes do que deveria, toque no botão **Texto visto** quando a legenda aparecer e depois no **Voz ouvida** quando ouvir a fala correspondente a essa legenda.

### Definir como padrão {#set-as-default}

Define o atraso e a velocidade atuais como padrão. Toque em <TitleIcon name="delay_reset"/>para redefinir o atraso e a velocidade.

## Atraso de áudio {#audio-delay}

![Painel de atraso de áudio](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Painel de atraso de áudio](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Define o atraso do áudio. Em vez de tentar ajustar o atraso manualmente, você também pode usar os botões **Som ouvido** e **Som encontrado**. Se o som aparecer antes do que deveria, toque no botão **Som ouvido** quando ouvir algum som e depois no **Som encontrado** quando esse som deveria ser reproduzido.

<!-- markdownlint-disable MD024 -->
### Definir como padrão {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Define o atraso atual como padrão. Toque em <TitleIcon name="delay_reset"/>para redefinir o atraso.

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

### Matiz {#hue}

Matiz do vídeo. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
