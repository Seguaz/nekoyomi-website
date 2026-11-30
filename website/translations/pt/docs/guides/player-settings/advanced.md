---
title: Definições avançadas do reprodutor
titleTemplate: Definições do reprodutor
description: Definições avançadas do reprodutor de vídeo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Definições avançadas do reprodutor de vídeo {#advanced-video-player-settings}

Esta secção diz respeito à personalização da experiência de visualização na aplicação.

::: warning
Esta página aborda algumas funcionalidades avançadas.
:::

## Opções {#options}

### Ativar scripts MPV <Badge text="Desligado" type="info" /> {#enable-mpv-scripts}

Permite usar scripts lua, colocados na subpasta `mpv-config/scripts` dentro da sua localização de armazenamento. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### Editar o ficheiro de configuração MPV <Badge text="Nenhum" type="info" /> {#edit-mpv-configuration-file}

O Nekoyomi utiliza o reprodutor [mpv-android](https://github.com/mpv-android/mpv-android), que permite configurar amplamente as suas definições através de um ficheiro de configuração dedicado. Com esta funcionalidade, pode editar comodamente o ficheiro de configuração diretamente na aplicação. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### Editar o ficheiro de entrada MPV <Badge text="Nenhum" type="info" /> {#edit-mpv-input-file}
O Nekoyomi também pode usar alguns dos atalhos de teclado do mpv, que podem ser configurados aqui. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
