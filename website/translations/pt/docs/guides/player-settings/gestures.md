---
title: Definições de gestos
titleTemplate: Definições do reprodutor
description: Definições de gestos do reprodutor de vídeo.
---

# Gestos {#gestures}

Esta secção trata das definições dos gestos.

## Cursores {#sliders}

### Ativar Gestos de Volume e Brilho <Badge text="Ligado" type="info" /> {#enable-volume-and-brightness-gestures}

Opção para ativar os cursores de volume e brilho ao deslizar para cima ou para baixo no reprodutor.

### Trocar cursor do volume e brilho <Badge text="Desligado" type="info" /> {#swap-volume-and-brightness-slider}

Opção para trocar os cursores. Por predefinição (desligado), desliza-se no lado direito para o volume e no lado esquerdo para o brilho.

## A procurar {#seeking}

### Ativar Gesto de Procurar Horizontal <Badge text="Ligado" type="info" /> {#enable-horizontal-seek-gesture}

Esta opção ativa ou desativa o gesto horizontal de procura, que lhe permite avançar ou recuar no vídeo deslizando para a esquerda ou para a direita no reprodutor.

### Mostrar barra de procurar quando pesquisar <Badge text="Desligado" type="info" /> {#show-seekbar-when-seeking}

Dispensa explicações.

### Duração predefinida de ignorar a introdução <Badge text="85s" type="info" /> {#default-skip-intro-length}

Duração predefinida da introdução. Toque para escolher um valor entre 1 e 255 segundos. Definir este valor como 0 desativa, por predefinição, o botão +85s para todos os animes.

### Duração do toque duplo para ignorar <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Tocar duas vezes na parte esquerda ou direita do reprodutor recua ou avança o vídeo, respetivamente, o tempo selecionado.

### Ativar procura precisa <Badge text="Desligado" type="info" /> {#enable-precise-seeking}

Quando ativado, a procura não se limita aos fotogramas-chave, o que a torna mais lenta, mas mais precisa. Isto pode ter um impacto negativo no desempenho.

### Ativar AniSkip <Badge text="Desligado" type="info" /> {#enable-aniskip}

O AniSkip é uma funcionalidade concebida para saltar automaticamente os segmentos de introdução e de encerramento de um episódio.

::: warning Para sua informação
Para o AniSkip funcionar, a entrada tem de estar a ser acompanhada com o AniList ou o MyAnimeList.
:::

### Ativar ignorar automático <Badge text="Desligado" type="info" /> {#enable-auto-skip}

Quando ativado, todas as introduções e encerramentos são saltados automaticamente.

### Ativar estilo da Netflix <Badge text="Desligado" type="info" /> {#enable-netflix-style}

Quando ativado e se chega a uma introdução ou a um encerramento, é apresentado um aviso com o tempo que falta até ser saltado, durante o qual o utilizador pode optar por não o saltar.

### Tempo limite do botão <Badge text="5s" type="info" /> {#button-timeout}

O tempo que decorre até uma introdução ou um encerramento ser saltado quando o **Ativar estilo da Netflix** está ativado.

## Manter premido {#press-and-hold}

### Velocidade ao manter premido <Badge text="Ligado" type="info" /> {#hold-speed}

Mantenha o vídeo premido para o reproduzir à velocidade 2x e, depois, arraste o dedo para a esquerda ou para a direita para alterar a velocidade (de 0.25x a 4x). Solte para voltar à velocidade normal.

## Toque duplo {#double-tap}

Altere o que o toque duplo faz em cada zona do reprodutor. Se estiver definido como **Personalizado**, a esquerda envia o código de tecla `0x10001`, o centro envia o código de tecla `0x10002` e a direita envia o código de tecla `0x10003`.

## Controlos de multimédia {#media-controls}

Altere o que fazem os controlos de multimédia. Se estiver definido como **Personalizado**, o anterior envia o código de tecla `0x10004`, reproduzir/pausar envia o código de tecla `0x10005` e o seguinte envia o código de tecla `0x10006`.
