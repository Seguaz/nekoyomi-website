---
title: Menus do reprodutor
titleTemplate: Reprodutor de vídeo - Guias
description: Menus do reprodutor de vídeo.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Menus do reprodutor {#player-sheets}

Esta secção explica o que fazem os diferentes menus.

## Faixas de legendas {#subtitle-tracks}

![Menu de faixas de legendas](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Menu de faixas de legendas](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Adicionar legendas externas {#add-external-subtitles}

Adiciona legendas a partir de um ficheiro no seu dispositivo.

### Procurar no OpenSubtitles {#search-opensubtitles}

Procure legendas para o episódio atual no [OpenSubtitles](https://www.opensubtitles.com/) e adicione uma ao vídeo, sem sair do reprodutor. Não é necessária uma conta.

### <TitleIcon name="subtitle_settings"/> Definições das legendas {#subtitle-settings}

Abre o painel [Definições das legendas](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Atraso das legendas {#subtitle-delay}

Abre o painel [Atraso das legendas](/docs/guides/video-player/panels#subtitle-delay).

### Lista de legendas {#subtitle-list}

Selecione que legenda(s) usar. O #1 indica a legenda principal e o #2 a legenda secundária.

::: warning Para sua informação
A legenda secundária tem algumas restrições, como a estilização estar desativada. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Faixas de áudio {#audio-tracks}

![Menu de faixas de áudio](/docs/guides/video-player/audio.light.webp#light =648x194)

![Menu de faixas de áudio](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Adicionar faixas de áudio externas {#add-external-audio}

Adiciona áudio a partir de um ficheiro no seu dispositivo.

### <TitleIcon name="delay"/> Atraso de áudio {#audio-delay}

Abre o painel [Atraso de áudio](/docs/guides/video-player/panels#audio-delay).

### Lista de áudio {#audio-list}

Selecione que áudio usar, ou "Desativado" para não ter áudio.

## Menu Mais {#more-sheet}

![Menu Mais](/docs/guides/video-player/more.light.webp#light =648x437)

![Menu Mais](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Temporizador de desligamento {#sleep-timer}

Abre uma caixa de diálogo para definir um temporizador de desligamento. Quando o temporizador chega a zero, o vídeo é pausado.

### <TitleIcon name="filters"/> Filtros de vídeo {#video-filters}

Abre o painel [Filtros de vídeo](/docs/guides/video-player/panels#video-filters).

### Modo de descodificação por hardware {#hardware-decoding-mode}

Especifica a API de descodificação de vídeo por hardware a usar, se possível. Consulte a [documentação do mpv](https://mpv.io/manual/master/#options-hwdec) para mais informações. Os valores possíveis são os seguintes:
- **Auto** - Seleciona automaticamente o melhor descodificador.
- **HW+** - Desempenho ligeiramente melhor do que `HW`, à custa de não permitir alguns filtros.
- **HW** - Usa o hardware para descodificar o vídeo, o que proporciona melhor desempenho e eficiência energética.
- **SW** - Usa software para descodificar o vídeo; tem menor desempenho do que `HW`, mas oferece melhor compatibilidade com telemóveis mais antigos.

### Página de estatísticas predefinida {#default-statistics-page}

Mostra algumas estatísticas sobre o mpv; para mais informações, consulte a [documentação do mpv](https://mpv.io/manual/master/#stats). As diferentes páginas mostram:
- **Desativado** - Não é mostrada nenhuma estatística.
- **Página 1** - Mostra as estatísticas habituais
- **Página 2** - Mostra os tempos dos fotogramas
- **Página 3** - Estatísticas da cache de entrada
- **Página 4** - Atalhos de teclado ativos
- **Página 5** - Informações das faixas selecionadas

### Botões personalizados {#custom-buttons}

Aqui aparece uma lista de todos os [Botões personalizados](/docs/guides/player-settings/custom-buttons).

### Canais de áudio {#audio-channels}

Consulte as [Definições do reprodutor](/docs/guides/player-settings/audio#audio-channels).

## Menu de reprodução {#playback-sheet}

![Menu de reprodução](/docs/guides/video-player/playback.light.webp#light =648x292)

![Menu de reprodução](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Velocidade 1.00x {#speed-1-00x}

A velocidade atual. Altere a velocidade com mais precisão com o cursor.

### Lista de velocidades {#speed-list}

Adicione ou remova velocidades. Prima <TitleIcon name="reset"/>para repor a lista.

### Ativar correção de afinação do áudio {#enable-audio-pitch-correction}

Impede que o áudio fique mais agudo a velocidades mais rápidas e mais grave a velocidades mais lentas. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Criar velocidade predefinida {#make-default-speed}

Torna a velocidade atual a velocidade predefinida. Prima <TitleIcon name="reset"/>para a repor em 1.00x.

## Menu Partilhar {#share-sheet}

![Menu Partilhar](/docs/guides/video-player/share.light.webp#light =648x162)

![Menu Partilhar](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Usar como capa {#set-as-cover}

Define o fotograma atual como capa da entrada.

### <TitleIcon name="share"/> Partilhar {#share}

Partilha o fotograma atual como imagem.

### <TitleIcon name="share_save"/> Guardar {#save}

Guarda o fotograma atual como imagem. As imagens são guardadas em `Pictures/Nekoyomi/<anime name>/` no seu telemóvel.
