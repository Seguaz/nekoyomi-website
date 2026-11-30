---
title: Reprodutor de vídeo
titleTemplate: Guias
description: Informações sobre o reprodutor de vídeo.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Reprodutor de vídeo {#video-player}

Esta secção pretende explicar o que faz cada botão do reprodutor, bem como outras funcionalidades. Cada botão é explicado da esquerda para a direita e de cima para baixo.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## Secção superior {#top-section}

### <TitleIcon name="back_arrow"/> Seta para trás {#back-arrow}

Sai do reprodutor.

### Texto do título e do episódio {#title-and-episode-text}

O texto de cima é o nome do anime e o texto de baixo é o nome do episódio. Toque para abrir a lista de episódios numa janela sobreposta no reprodutor.

### <TitleIcon name="autoplay"/> Reprodução automática {#autoplay}

Quando ativada, o episódio seguinte começa a ser reproduzido automaticamente quando o vídeo termina.

### <TitleIcon name="subtitle_tracks"/> Legendas {#subtitles}

Prima para abrir o menu [Legendas](/docs/guides/video-player/sheets#subtitle-tracks). Mantenha premido para abrir o painel [Definições das legendas](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="audio_tracks"/> Áudio {#audio}

Prima para abrir o menu [Áudio](/docs/guides/video-player/sheets#audio-tracks). Mantenha premido para abrir o painel [Atraso de áudio](/docs/guides/video-player/panels#audio-delay).

### <TitleIcon name="video_tracks"/> Lista de vídeos {#video-list}

Abre um menu para selecionar a qualidade do vídeo. Este botão não está presente na fonte local.

### <TitleIcon name="overflow"/> Mais definições do reprodutor {#more-player-settings}

Prima para abrir o menu [Mais](/docs/guides/video-player/sheets#more-sheet).

### A reprodução automática está desativada {#auto-play-is-off}

Aqui aparecem mensagens adicionais, como o estado da [Reprodução automática](/docs/guides/video-player/#autoplay), o [Modo de visualização](/docs/guides/video-player/#cycle-view-mode) atual e [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text).

## Secção central {#middle-section}

### <TitleIcon name="previous"/> Anterior {#skip-previous}

Vai para o episódio anterior da lista de episódios.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> Reproduzir / Pausar {#play-pause}

Alterna entre reproduzir e pausar o vídeo.

### <TitleIcon name="next"/> Seguinte {#skip-next}

Vai para o episódio seguinte da lista de episódios.

## Secção inferior {#bottom-section}

### <TitleIcon name="lock"/> Bloquear o reprodutor {#lock-player}

Prima para bloquear o reprodutor. No estado bloqueado, não é possível interagir com o reprodutor; em vez disso, só volta a aparecer o ícone do cadeado, que desbloqueia o reprodutor quando é premido.

### <TitleIcon name="rotate"/> Rodar o reprodutor {#rotate-player}

Prima para rodar o reprodutor entre o modo horizontal e o vertical.

### Velocidade de reprodução 1,00x {#_1-00x-playback-speed}

Prima para aumentar a velocidade de reprodução em incrementos de 0,25x. Mantenha premido para abrir o menu [Reprodução](/docs/guides/video-player/sheets#playback-sheet).

### <TitleIcon name="chapters"/> Capítulo {#chapter}

Mostra a marca de tempo do início do capítulo atual, bem como o seu nome. Prima para abrir um menu com os capítulos disponíveis e prima num capítulo para saltar para ele.

::: warning Para sua informação
Isto só aparece se o vídeo tiver capítulos.
:::

### +85 s {#_85-s}

Mostra o [Botão personalizado](/docs/guides/player-settings/custom-buttons) principal, se estiver definido.

### <TitleIcon name="pip"/> Imagem-sobre-Imagem {#picture-in-picture}

Prima para ativar o modo imagem-sobre-imagem.

::: warning Para sua informação
Este botão só aparece se o seu dispositivo suportar PiP e se **Ativar o uso do modo PiP** estiver ativado em <nav to="internal-player">
:::

### <TitleIcon name="aspect_ratio"/> Alternar o modo de visualização {#cycle-view-mode}

Alterna entre diferentes modos de visualização. Os valores possíveis incluem:
- **Ajustar ao ecrã** - Tenta mostrar o vídeo da melhor forma, mantendo a proporção e todas as partes do vídeo. Pode resultar em barras pretas à volta do vídeo.
- **Cortado ao ecrã** - Corta o vídeo para que ocupe todo o ecrã. Remove as barras pretas e mantém a proporção, mas algumas partes do vídeo podem ficar cortadas.
- **Esticado ao ecrã** - Estica o vídeo para que ocupe todo o ecrã. Remove as barras pretas e mantém todas as partes do vídeo, mas pode resultar numa proporção diferente.

## Outros {#other}

### Manter premido {#long-press}

Se **Velocidade ao manter premido** estiver ativado em <nav to="gestures">, mantenha o reprodutor premido (em qualquer sítio exceto num botão) para reproduzir à velocidade 2x.
Sem levantar o dedo, arraste para a esquerda ou para a direita para alterar a velocidade, de 0.25x até 4x. Solte para voltar à velocidade normal.

### Premir com dois dedos {#two-finger-press}

Prima o reprodutor com dois dedos para abrir o menu [Partilhar](/docs/guides/video-player/sheets#share-sheet), onde pode guardar ou partilhar uma captura de ecrã do fotograma atual.

### Deslizar na horizontal {#horizontal-swiping}

Se **Ativar Gesto de Procurar Horizontal** estiver ativado em <nav to="gestures">, deslizar para a esquerda/direita avança ou recua no vídeo.

### Deslizar na vertical {#vertical-swiping}

Se **Ativar Gestos de Volume e Brilho** estiver ativado em <nav to="gestures">, deslizar para cima/baixo na parte direita do reprodutor ajusta o volume e deslizar para cima/baixo na parte esquerda ajusta o brilho.
