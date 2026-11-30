---
title: Menus do player
titleTemplate: Player de vídeo - Guias
description: Menus do player de vídeo.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Menus do player {#player-sheets}

Esta seção explica o que cada um dos menus faz.

## Faixas de legenda {#subtitle-tracks}

![Menu de faixas de legenda](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Menu de faixas de legenda](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Adicionar legendas externas {#add-external-subtitles}

Adiciona legendas a partir de um arquivo do seu dispositivo.

### Pesquisar no OpenSubtitles {#search-opensubtitles}

Pesquise legendas para o episódio atual no [OpenSubtitles](https://www.opensubtitles.com/) e adicione uma ao vídeo sem sair do player. Não é preciso ter conta.

### <TitleIcon name="subtitle_settings"/> Configurações das legendas {#subtitle-settings}

Abre o painel [Configurações das legendas](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Atraso da legenda {#subtitle-delay}

Abre o painel [Atraso da legenda](/docs/guides/video-player/panels#subtitle-delay).

### Lista de legendas {#subtitle-list}

Selecione qual(is) legenda(s) usar. O #1 indica a legenda principal e o #2, a legenda secundária.

::: warning Para sua informação
A legenda secundária tem algumas restrições, como a estilização desativada. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Faixas de áudio {#audio-tracks}

![Menu de faixas de áudio](/docs/guides/video-player/audio.light.webp#light =648x194)

![Menu de faixas de áudio](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Adicionar faixas de áudio externas {#add-external-audio}

Adiciona áudio a partir de um arquivo do seu dispositivo.

### <TitleIcon name="delay"/> Atraso de áudio {#audio-delay}

Abre o painel [Atraso de áudio](/docs/guides/video-player/panels#audio-delay).

### Lista de áudios {#audio-list}

Selecione qual áudio usar, ou "Desligado" para ficar sem áudio.

## Menu Mais {#more-sheet}

![Menu Mais](/docs/guides/video-player/more.light.webp#light =648x437)

![Menu Mais](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Temporizador de Sono {#sleep-timer}

Abre uma caixa de diálogo para definir um temporizador de sono. Quando o temporizador chega a zero, o vídeo é pausado.

### <TitleIcon name="filters"/> Filtros de vídeo {#video-filters}

Abre o painel [Filtros de vídeo](/docs/guides/video-player/panels#video-filters).

### Definir o modo de decodificação de hardware padrão {#hardware-decoding-mode}

Define a API de decodificação de vídeo por hardware que deve ser usada, se possível. Veja a [documentação do mpv](https://mpv.io/manual/master/#options-hwdec) para mais informações. Os valores possíveis são os seguintes:
- **Auto** - Seleciona automaticamente o melhor decodificador.
- **HW+** - Desempenho um pouco melhor que o `HW`, mas não permite alguns filtros.
- **HW** - Usa o hardware para decodificar o vídeo, oferecendo melhor desempenho e mais economia de bateria.
- **SW** - Usa o software para decodificar o vídeo; tem desempenho inferior ao do `HW`, mas oferece mais compatibilidade com celulares antigos.

### Página padrão de estatísticas {#default-statistics-page}

Mostra algumas estatísticas sobre o mpv; para mais informações, consulte a [documentação do mpv](https://mpv.io/manual/master/#stats). As diferentes páginas mostram:
- **Desligado** - Nenhuma estatística é mostrada.
- **Página 1** - Mostra as estatísticas habituais
- **Página 2** - Mostra os tempos dos quadros
- **Página 3** - Estatísticas do cache de entrada
- **Página 4** - Atalhos de teclado ativos
- **Página 5** - Informações das faixas selecionadas

### Botões customizados {#custom-buttons}

Aqui aparece uma lista com todos os [botões customizados](/docs/guides/player-settings/custom-buttons).

### Canais de áudio {#audio-channels}

Veja as [Configurações do player](/docs/guides/player-settings/audio#audio-channels).

## Menu de reprodução {#playback-sheet}

![Menu de reprodução](/docs/guides/video-player/playback.light.webp#light =648x292)

![Menu de reprodução](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Velocidade 1.00x {#speed-1-00x}

A velocidade atual. Ajuste a velocidade com mais precisão usando o slider.

### Lista de velocidades {#speed-list}

Adicione ou remova velocidades. Toque em <TitleIcon name="reset"/>para redefinir a lista.

### Habilitar correção de tom do áudio {#enable-audio-pitch-correction}

Impede que o áudio fique agudo em velocidades mais altas e grave em velocidades mais baixas. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Definir velocidade padrão {#make-default-speed}

Torna a velocidade atual a velocidade padrão. Toque em <TitleIcon name="reset"/>para voltar a 1.00x.

## Menu de compartilhamento {#share-sheet}

![Menu de compartilhamento](/docs/guides/video-player/share.light.webp#light =648x162)

![Menu de compartilhamento](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Usar como capa {#set-as-cover}

Define o quadro atual como a capa da entrada.

### <TitleIcon name="share"/> Compartilhar {#share}

Compartilha o quadro atual como imagem.

### <TitleIcon name="share_save"/> Salvar {#save}

Salva o quadro atual como imagem. As imagens são salvas em `Pictures/Nekoyomi/<anime name>/` no seu celular.
