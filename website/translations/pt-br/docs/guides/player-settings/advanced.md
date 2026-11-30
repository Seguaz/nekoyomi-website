---
title: Configurações avançadas do player
titleTemplate: Configurações do player
description: Configurações avançadas do player de vídeo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Configurações avançadas do player de vídeo {#advanced-video-player-settings}

Esta seção trata da personalização da experiência de assistir no app.

::: warning
Esta página aborda alguns recursos avançados.
:::

## Opções {#options}

### Ativar scripts do MPV <Badge text="Desligado" type="info" /> {#enable-mpv-scripts}

Ativa o uso de scripts Lua colocados na subpasta `mpv-config/scripts` dentro do seu local de armazenamento. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### Editar o arquivo de configuração do MPV <Badge text="Nenhuma" type="info" /> {#edit-mpv-configuration-file}

O Nekoyomi usa o player [mpv-android](https://github.com/mpv-android/mpv-android), que permite configurar amplamente as suas opções por meio de um arquivo de configuração próprio. Com este recurso, você pode editar o arquivo de configuração de forma prática, diretamente no app. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### Editar o arquivo de entrada do MPV <Badge text="Nenhuma" type="info" /> {#edit-mpv-input-file}
O Nekoyomi também pode usar alguns dos atalhos de teclado do mpv, que podem ser configurados aqui. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
