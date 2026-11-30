---
title: Configurações de gestos
titleTemplate: Configurações do player
description: Configurações de gestos do player de vídeo.
---

# Gestos {#gestures}

Esta seção trata das configurações de gestos.

## Sliders {#sliders}

### Ativar Gestos de Volume e Brilho <Badge text="Ligado" type="info" /> {#enable-volume-and-brightness-gestures}

Opção para ativar os sliders de volume e brilho ao deslizar para cima ou para baixo no player.

### Trocar slider de volume e brilho <Badge text="Desligado" type="info" /> {#swap-volume-and-brightness-slider}

Opção para trocar os sliders de lugar. Por padrão (desligado), deslizar no lado direito controla o volume e deslizar no lado esquerdo controla o brilho.

## Busca {#seeking}

### Ativar Gesto de Busca Horizontal <Badge text="Ligado" type="info" /> {#enable-horizontal-seek-gesture}

Esta opção ativa ou desativa o gesto de busca horizontal, que permite avançar ou voltar o vídeo deslizando para a esquerda ou para a direita no player.

### Mostrar barra de busca enquanto buscando <Badge text="Desligado" type="info" /> {#show-seekbar-when-seeking}

Dispensa explicações.

### Duração padrão do pulo de abertura <Badge text="85s" type="info" /> {#default-skip-intro-length}

Duração padrão da abertura. Toque para mudar para um valor entre 1 e 255 segundos. Definir este valor como 0 desativa por padrão o botão +85s para todos os animes.

### Tamanho do toque duas vezes para pular <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Tocar duas vezes na parte esquerda ou direita do player volta ou avança o vídeo, respectivamente, pelo tempo selecionado.

### Ativar busca precisa <Badge text="Desligado" type="info" /> {#enable-precise-seeking}

Quando ativada, a busca não se concentra nos quadros-chave, o que a torna mais lenta, porém mais precisa. Isso pode afetar negativamente o desempenho.

### Habilitar o AniSkip <Badge text="Desligado" type="info" /> {#enable-aniskip}

O AniSkip é um recurso criado para pular automaticamente os trechos de abertura e de encerramento de um episódio.

::: warning Para sua informação
Para o AniSkip funcionar, a entrada precisa estar sendo monitorada com o AniList ou com o MyAnimeList.
:::

### Ativar pulo automático <Badge text="Desligado" type="info" /> {#enable-auto-skip}

Quando ativado, todas as aberturas e encerramentos são pulados automaticamente.

### Ativar estilo Netflix <Badge text="Desligado" type="info" /> {#enable-netflix-style}

Quando ativado, ao chegar a uma abertura ou a um encerramento, aparece um toast mostrando o tempo restante até ele ser pulado, e durante esse tempo você pode escolher não pular.

### Tempo limite do botão <Badge text="5s" type="info" /> {#button-timeout}

O tempo até uma abertura ou um encerramento ser pulado quando o **estilo Netflix** está ativado.

## Pressionar e segurar {#press-and-hold}

### Velocidade ao segurar <Badge text="Ligado" type="info" /> {#hold-speed}

Pressione e segure o vídeo para reproduzi-lo em velocidade 2x e depois arraste o dedo para a esquerda ou para a direita para mudar a velocidade (de 0.25x a 4x). Solte para voltar à velocidade normal.

## Toque duplo {#double-tap}

Muda o que o toque duplo faz em cada região do player. Se **Customizado** estiver definido, a esquerda envia o código de tecla `0x10001`, o centro envia o código de tecla `0x10002` e a direita envia o código de tecla `0x10003`.

## Controles de mídia {#media-controls}

Muda o que os controles de mídia fazem. Se **Customizado** estiver definido, anterior envia o código de tecla `0x10004`, play/pause envia o código de tecla `0x10005` e próximo envia o código de tecla `0x10006`.
