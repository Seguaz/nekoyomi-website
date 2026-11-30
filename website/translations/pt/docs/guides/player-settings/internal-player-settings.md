---
title: Definições do reprodutor interno
titleTemplate: Definições do reprodutor
description: Definições do reprodutor interno do reprodutor de vídeo.
---

# Reprodutor interno {#internal-player}

Esta secção trata das definições dos controlos, da visualização, da imagem-sobre-imagem e de outras definições que não se enquadram em nenhuma outra categoria.

## Opções {#options}

### Em que ponto marcar o episódio como visto <Badge type="info" text="85%" /> {#at-what-point-to-mark-the-episode-as-seen}

Esta definição permite configurar a partir de que percentagem do episódio vista este deve ser marcado automaticamente como visto.

#### 70% - 100% (incrementos de 5%) {#_70-100-5-increments}
- Esta opção marca o episódio como visto depois de ter visto os primeiros 70% - 100% do episódio.

### Lembrar a posição de reprodução nos episódios vistos <Badge text="Ligado" type="info" /> {#preserve-watch-position-on-seen-episodes}
Esta opção mantém a posição de reprodução dos episódios mesmo depois de serem marcados como vistos.

### Orientação <Badge type="info" text="Paisagem (Sensor)" /> {#orientation}

Esta opção permite escolher a orientação predefinida do reprodutor.
- **Livre** - O reprodutor roda consoante a orientação do dispositivo.
- **Vídeo** - O reprodutor roda consoante a proporção do vídeo.
- **Vertical** - O reprodutor fica sempre no modo vertical.
- **Vertical invertido** - O reprodutor fica sempre no modo vertical invertido.
- **Horizontal** - O reprodutor fica sempre no modo horizontal.
- **Paisagem reversa** - O reprodutor fica sempre no modo horizontal invertido.
- **Paisagem (Sensor)** - O reprodutor alterna entre o modo horizontal e o horizontal invertido consoante a orientação do dispositivo.

## Controlos {#controls}

### Permitir gestos nos painéis <Badge text="Desligado" type="info" /> {#allow-gesture-in-panels}

Opção para permitir gestos enquanto um painel está visível.

### Mostrar circulo de carregar <Badge text="Ligado" type="info" /> {#show-loading-circle}

Opção para mostrar um círculo de carregamento enquanto o vídeo e as faixas estão a ser carregados.

### Mostrar indicador do capítulo atual <Badge text="Ligado" type="info" /> {#show-current-chapter-indicator}

Opção para mostrar o [Indicador do capítulo atual](/docs/guides/video-player/#chapter).

### Lembrar e mudar para o último brilho usado <Badge text="Desligado" type="info" /> {#remember-and-switch-to-the-last-used-brightness}

Esta opção ativa ou desativa a memorização do último nível de brilho utilizado.

### Lembrar e mudar para o último volume usado <Badge text="Desligado" type="info" /> {#remember-and-switch-to-the-last-used-volume}

Esta opção ativa ou desativa a memorização do último nível de volume utilizado.

## Visualização {#display}

### Mostrar conteúdo no recorte de exibição <Badge text="Ligado" type="info" /> {#show-content-in-display-cutout}
Esta opção ativa ou desativa a margem do lado esquerdo do reprodutor, para que os entalhes dos telemóveis não tapem a interface do reprodutor.

::: tabs
=== Recorte de ecrã ativado
![Recorte de ecrã ativado](/docs/guides/player-settings/display-cutout-on.webp =512x788)
=== Recorte de ecrã desativado
![Recorte de ecrã desativado](/docs/guides/player-settings/display-cutout-off.webp =512x788)
:::

### Ocultar os controlos de reprodução ao abrir o reprodutor <Badge text="Desligado" type="info" /> {#hide-player-controls-when-opening-the-player}

Esta opção ativa ou desativa a visibilidade dos controlos do reprodutor enquanto este está a abrir.

### Exibir volume como percentagem <Badge text="Ligado" type="info" /> {#display-volume-as-percentage}

Opção para mostrar o volume em percentagem ou como o volume do sistema.

### Mostrar a barra do estado do sistema com controlos <Badge text="Desligado" type="info" /> {#show-system-status-bar-with-controls}

Opção para mostrar a barra do sistema juntamente com os controlos do reprodutor.

### Reduzir a animação do reprodutor <Badge text="Desligado" type="info" /> {#reduce-player-animation}

Opção para fazer os controlos principais do reprodutor aparecer e desaparecer gradualmente, em vez de deslizarem na horizontal.

### Tempo até ocultar controle do player <Badge type="info" text="4000 ms" /> {#hide-player-controls-time}

Tempo que os controlos demoram a ocultar-se se nada for premido.

### Opacidade do painel <Badge type="info" text="60%" /> {#panel-opacity}

Opacidade dos [Painéis](/docs/guides/video-player/panels) do reprodutor.

## Imagem-sobre-Imagem (PiP) {#picture-in-picture-pip}

### Ativar o uso do modo PiP <Badge text="Desligado" type="info" /> {#enable-the-use-of-pip-mode}

Esta opção ativa ou desativa o modo Imagem-sobre-Imagem, que lhe permite ver o vídeo numa janela flutuante enquanto usa outras aplicações.

### Mostrar toasts de episódios ao alternar episódios no modo PiP <Badge text="Ligado" type="info" /> {#show-episode-toasts-when-switching-episodes-in-pip-mode}

Esta opção ativa ou desativa os avisos de episódio que aparecem sempre que um novo episódio começa a ser reproduzido no modo PiP.

### Mudar automaticamente para o modo PiP ao sair do reprodutor <Badge text="Desligado" type="info" /> {#automatically-switch-to-pip-mode-on-exiting-the-player}

Esta opção ativa ou desativa a entrada automática no modo PiP ao sair do reprodutor.

### Substitui a opção de Ignorar 10 segundos com o episódio Anterior <Badge text="Desligado" type="info" /> {#replaces-the-skip-10-seconds-option-with-previous-episode}

Dispensa explicações.

## Hosters {#hosters}

### Fonte alternativa automática <Badge text="Desligado" type="info" /> {#automatic-source-fallback}

Quando uma fonte não tem nenhum vídeo que funcione para um episódio, devolve um erro (por exemplo, devido a limites de pedidos ou ao Cloudflare) ou o seu vídeo não é reproduzido, o **Nekoyomi** procura o mesmo episódio nas suas outras fontes instaladas e muda para a primeira que o reproduza.
Durante a procura, o reprodutor mostra *"A fonte não tem vídeo, a tentar outra…"*.

::: warning Experimental
Esta funcionalidade ainda está a ser testada e aperfeiçoada. Todas as opiniões são bem-vindas no [Discord](https://discord.gg/ZAUadQD5EM).
:::

### Prioridade das fontes {#source-priority}

A ordem pela qual as fontes são experimentadas. É partilhada com a [migração](/docs/guides/source-migration#source-priority).

## Reprodutor externo {#external-player}

### Usar sempre o reprodutor externo <Badge text="Desligado" type="info" /> {#always-use-external-player}
Quem quiser usar reprodutores externos como o MX Player, o VLC ou o MPV como reprodutor predefinido pode ativar esta opção.

### Preferência do reprodutor externo <Badge text="Nenhum" type="info" /> {#external-player-preference}
Mostra-lhe uma lista dos reprodutores instalados no seu telemóvel que o Nekoyomi suporta como reprodutor externo e permite-lhe selecionar o seu preferido.

#### Nenhum {#none}
- Se a opção 'Nenhum' estiver selecionada, o Nekoyomi apresenta-lhe todos os reprodutores externos suportados disponíveis no seu telemóvel quando toca num episódio para o reproduzir.

::: tip
Abaixo de 'Nenhum' são apresentados todos os reprodutores externos disponíveis no seu telemóvel, e selecionar um deles torna-o o reprodutor predefinido do Nekoyomi.
:::

<!-- markdownlint-disable MD004 -->
::: details Reprodutores externos suportados atualmente
* [Just Player](https://play.google.com/store/apps/details?id=com.brouken.player)
* [mpv-android](https://play.google.com/store/apps/details?id=is.xyz.mpv)
* [MPV-Remote](https://github.com/husudosu/mpv-remote-app)
* [mpvKt](https://play.google.com/store/apps/details?id=live.mehiz.mpvkt) / [mpvKt Preview](https://github.com/abdallahmehiz/mpvKt)
* [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad) / [MX Player Pro](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.pro)
* [Next Player](https://play.google.com/store/apps/details?id=dev.anilbeesetti.nextplayer)
* [VLC](https://play.google.com/store/apps/details?id=org.videolan.vlc)
* [Web Video Cast](https://play.google.com/store/apps/details?id=com.instantbits.cast.webvideo)
* [XPlayer](https://play.google.com/store/apps/details?id=video.player.videoplayer)
  :::
<!-- markdownlint-enable MD004 -->
