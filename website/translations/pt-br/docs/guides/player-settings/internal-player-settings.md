---
title: Configurações do player interno
titleTemplate: Configurações do player
description: Configurações do player interno do player de vídeo.
---

# Player interno {#internal-player}

Esta seção trata das configurações de controles, exibição, picture-in-picture e outras configurações que não se encaixam em nenhuma outra categoria.

## Opções {#options}

### Em que ponto marcar o episódio como visto <Badge type="info" text="85%" /> {#at-what-point-to-mark-the-episode-as-seen}

Esta configuração permite definir depois de qual porcentagem assistida o episódio deve ser marcado automaticamente como visto.

#### 70% - 100% (incrementos de 5%) {#_70-100-5-increments}
- Esta opção marca o episódio como visto depois que você assistir aos primeiros 70% - 100% do episódio.

### Lembrar a posição de reprodução nos episódios vistos <Badge text="Ligado" type="info" /> {#preserve-watch-position-on-seen-episodes}
Esta opção mantém a posição de reprodução dos episódios mesmo depois de eles serem marcados como vistos.

### Orientação <Badge type="info" text="Paisagem (Sensor)" /> {#orientation}

Esta opção permite escolher a orientação padrão do player.
- **Automática** - O player gira de acordo com a orientação do dispositivo.
- **Vídeo** - O player gira de acordo com a proporção do vídeo.
- **Retrato** - O player fica sempre no modo retrato.
- **Retrato invertido** - O player fica sempre no modo retrato invertido.
- **Paisagem** - O player fica sempre no modo paisagem.
- **Paisagem reversa** - O player fica sempre no modo paisagem reversa.
- **Paisagem (Sensor)** - O player alterna entre os modos paisagem e paisagem reversa de acordo com a orientação do dispositivo.

## Controles {#controls}

### Permitir gestos em painéis <Badge text="Desligado" type="info" /> {#allow-gesture-in-panels}

Opção para permitir gestos enquanto um painel estiver aberto.

### Mostrar círculo de carregamento <Badge text="Ligado" type="info" /> {#show-loading-circle}

Opção para mostrar um círculo de carregamento enquanto o vídeo e as faixas estão sendo carregados.

### Mostrar indicador de capítulo atual <Badge text="Ligado" type="info" /> {#show-current-chapter-indicator}

Opção para mostrar o [indicador de capítulo atual](/docs/guides/video-player/#chapter).

### Lembrar e mudar para o último brilho usado <Badge text="Desligado" type="info" /> {#remember-and-switch-to-the-last-used-brightness}

Esta opção ativa ou desativa a memorização do último nível de brilho usado.

### Lembrar e mudar para o último volume usado <Badge text="Desligado" type="info" /> {#remember-and-switch-to-the-last-used-volume}

Esta opção ativa ou desativa a memorização do último nível de volume usado.

## Visualização {#display}

### Mostrar conteúdo no recorte de exibição <Badge text="Ligado" type="info" /> {#show-content-in-display-cutout}
Esta opção ativa ou desativa a margem no lado esquerdo do player, para que o notch dos celulares não atrapalhe a interface do player.

::: tabs
=== Recorte de exibição ativado
![Recorte de exibição ativado](/docs/guides/player-settings/display-cutout-on.webp =512x788)
=== Recorte de exibição desativado
![Recorte de exibição desativado](/docs/guides/player-settings/display-cutout-off.webp =512x788)
:::

### Ocultar os controles de reprodução ao abrir o player <Badge text="Desligado" type="info" /> {#hide-player-controls-when-opening-the-player}

Esta opção define se os controles do player ficam visíveis enquanto o player está abrindo.

### Mostrar volume como uma porcentagem <Badge text="Ligado" type="info" /> {#display-volume-as-percentage}

Opção para mostrar o volume como porcentagem ou como o volume do sistema.

### Mostrar barra de status do sistema com controles <Badge text="Desligado" type="info" /> {#show-system-status-bar-with-controls}

Opção para mostrar a barra do sistema junto com os controles do player.

### Reduzir animações do Player <Badge text="Desligado" type="info" /> {#reduce-player-animation}

Opção para que os controles principais do player apareçam e desapareçam com um esmaecimento, em vez de deslizarem na horizontal.

### Esconder o tempo dos controles do Player <Badge type="info" text="4000 ms" /> {#hide-player-controls-time}

Tempo até os controles se ocultarem se nada for pressionado.

### Opacidade do painel <Badge type="info" text="60%" /> {#panel-opacity}

Opacidade dos [painéis](/docs/guides/video-player/panels) do player.

## Picture-in-Picture (PiP) {#picture-in-picture-pip}

### Ativar o uso do modo PiP <Badge text="Desligado" type="info" /> {#enable-the-use-of-pip-mode}

Esta opção ativa ou desativa o modo Picture-in-Picture, que permite assistir ao vídeo em uma janela flutuante enquanto você usa outros apps.

### Mostrar toasts de episódios ao alternar episódios no modo PiP <Badge text="Ligado" type="info" /> {#show-episode-toasts-when-switching-episodes-in-pip-mode}

Esta opção ativa ou desativa os toasts de episódio que aparecem sempre que um novo episódio começa a tocar no modo PiP.

### Mude automaticamente para o modo PiP ao sair do reprodutor <Badge text="Desligado" type="info" /> {#automatically-switch-to-pip-mode-on-exiting-the-player}

Esta opção ativa ou desativa a entrada automática no modo PiP ao sair do player.

### Substitui a opção "Pular 10 segundos" por "Episódio anterior" <Badge text="Desligado" type="info" /> {#replaces-the-skip-10-seconds-option-with-previous-episode}

Dispensa explicações.

## Hosters {#hosters}

### Fonte alternativa automática <Badge text="Desligado" type="info" /> {#automatic-source-fallback}

Quando uma fonte não tem um vídeo que funcione para um episódio, retorna um erro (por exemplo, por causa de limites de requisições ou do Cloudflare) ou o vídeo dela não é reproduzido, o **Nekoyomi** procura o mesmo episódio nas suas outras fontes instaladas e muda para a primeira que reproduzir.
Enquanto procura, o player mostra *"A fonte não tem vídeo, tentando outra…"*.

::: warning Experimental
Este recurso ainda está sendo testado e aprimorado. Sua opinião é bem-vinda no [Discord](https://discord.gg/ZAUadQD5EM).
:::

### Prioridade de fontes {#source-priority}

A ordem em que as fontes são testadas. Ela é compartilhada com a [migração](/docs/guides/source-migration#source-priority).

## Player externo {#external-player}

### Sempre usar player externo <Badge text="Desligado" type="info" /> {#always-use-external-player}
Quem quiser usar players externos, como MX Player, VLC ou MPV, como player padrão pode ativar esta opção.

### Preferência do player externo <Badge text="Nenhuma" type="info" /> {#external-player-preference}
Mostra uma lista dos players instalados no seu celular que o Nekoyomi aceita como player externo e permite que você escolha o seu preferido.

#### Nenhuma {#none}
- Se a opção 'Nenhuma' estiver selecionada, o Nekoyomi vai mostrar todos os players externos compatíveis disponíveis no seu celular quando você tocar em um episódio para reproduzi-lo.

::: tip
Abaixo de 'Nenhuma' aparecem todos os players externos disponíveis no seu celular, e selecionar um deles fará dele o padrão do Nekoyomi.
:::

<!-- markdownlint-disable MD004 -->
::: details Players externos compatíveis atualmente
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
