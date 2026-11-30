---
title: Player de vídeo
titleTemplate: Guias
description: Informações sobre o player de vídeo.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Player de vídeo {#video-player}

Esta seção explica o que cada botão do player faz, além de outros recursos. Os botões são explicados da esquerda para a direita e de cima para baixo.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## Seção superior {#top-section}

### <TitleIcon name="back_arrow"/> Seta de voltar {#back-arrow}

Sai do player.

### Texto do título e do episódio {#title-and-episode-text}

O texto de cima é o nome do anime e o texto de baixo é o nome do episódio. Toque para abrir a lista de episódios em uma janela pop-up no player.

### <TitleIcon name="autoplay"/> Reprodução automática {#autoplay}

Quando ativada, o próximo episódio começa a tocar automaticamente quando o vídeo termina.

### <TitleIcon name="subtitle_tracks"/> Legendas {#subtitles}

Toque para abrir o menu [Legendas](/docs/guides/video-player/sheets#subtitle-tracks). Segure para abrir o painel [Configurações das legendas](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="audio_tracks"/> Áudio {#audio}

Toque para abrir o menu [Áudio](/docs/guides/video-player/sheets#audio-tracks). Segure para abrir o painel [Atraso de áudio](/docs/guides/video-player/panels#audio-delay).

### <TitleIcon name="video_tracks"/> Lista de vídeos {#video-list}

Abre um menu para selecionar a qualidade do vídeo. Este botão não aparece na fonte local.

### <TitleIcon name="overflow"/> Mais configurações do player {#more-player-settings}

Toque para abrir o menu [Mais](/docs/guides/video-player/sheets#more-sheet).

### A reprodução automática está desativada {#auto-play-is-off}

Aqui aparecem mensagens adicionais, como o status da [reprodução automática](/docs/guides/video-player/#autoplay), o [modo de visualização](/docs/guides/video-player/#cycle-view-mode) atual e o [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text).

## Seção do meio {#middle-section}

### <TitleIcon name="previous"/> Episódio anterior {#skip-previous}

Vai para o episódio anterior da lista de episódios.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> Reproduzir / Pausar {#play-pause}

Alterna entre reproduzir e pausar o vídeo.

### <TitleIcon name="next"/> Próximo episódio {#skip-next}

Vai para o próximo episódio da lista de episódios.

## Seção inferior {#bottom-section}

### <TitleIcon name="lock"/> Bloquear o player {#lock-player}

Toque para bloquear o player. Enquanto ele estiver bloqueado, não é possível interagir com o player; em vez disso, só o ícone de cadeado aparece novamente, e tocar nele desbloqueia o player.

### <TitleIcon name="rotate"/> Girar o player {#rotate-player}

Toque para girar o player entre os modos paisagem e retrato.

### Velocidade de reprodução 1,00x {#_1-00x-playback-speed}

Toque para aumentar a velocidade de reprodução em incrementos de 0,25x. Segure para abrir o menu de [reprodução](/docs/guides/video-player/sheets#playback-sheet).

### <TitleIcon name="chapters"/> Capítulo {#chapter}

Mostra o momento em que o capítulo atual começa, além do nome dele. Toque para abrir um menu com os capítulos disponíveis e toque em um capítulo para ir até ele.

::: warning Para sua informação
Isto só aparece se o vídeo tiver capítulos.
:::

### +85 s {#_85-s}

Mostra o [botão customizado](/docs/guides/player-settings/custom-buttons) principal, se houver um definido.

### <TitleIcon name="pip"/> Picture-in-Picture {#picture-in-picture}

Toque para ativar o modo picture-in-picture.

::: warning Para sua informação
Este botão só aparece se o seu dispositivo for compatível com PiP e se a opção **Ativar o uso do modo PiP** estiver ativada em <nav to="internal-player">
:::

### <TitleIcon name="aspect_ratio"/> Alternar o modo de visualização {#cycle-view-mode}

Alterna entre os diferentes modos de visualização. Os valores possíveis incluem:
- **Ajustar a tela** - Tenta exibir o vídeo da melhor forma, mantendo tanto a proporção quanto todas as partes do vídeo. Pode deixar barras pretas ao redor do vídeo.
- **Cortado para a tela** - Corta o vídeo para que ele ocupe a tela inteira. Remove as barras pretas e mantém a proporção, mas algumas partes do vídeo podem ficar de fora.
- **Esticado para a tela** - Estica o vídeo para que ele ocupe a tela inteira. Remove as barras pretas e mantém todas as partes do vídeo, mas a proporção pode ficar diferente.

## Outros {#other}

### Toque longo {#long-press}

Se a opção **Velocidade ao segurar** estiver ativada em <nav to="gestures">, pressione e segure o player (em qualquer lugar, menos em um botão) para reproduzir em velocidade 2x.
Sem tirar o dedo da tela, arraste para a esquerda ou para a direita para mudar a velocidade, de 0.25x até 4x. Solte para voltar à velocidade normal.

### Toque com dois dedos {#two-finger-press}

Toque no player com dois dedos para abrir o menu de [compartilhamento](/docs/guides/video-player/sheets#share-sheet), onde você pode salvar ou compartilhar uma captura de tela do quadro atual.

### Deslizar na horizontal {#horizontal-swiping}

Se a opção **Ativar Gesto de Busca Horizontal** estiver ativada em <nav to="gestures">, deslizar para a esquerda/direita avança ou volta o vídeo.

### Deslizar na vertical {#vertical-swiping}

Se a opção **Ativar Gestos de Volume e Brilho** estiver ativada em <nav to="gestures">, deslizar para cima/baixo na parte direita do player ajusta o volume, e deslizar para cima/baixo na parte esquerda ajusta o brilho.
