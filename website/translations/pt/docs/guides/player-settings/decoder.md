---
title: Definições do descodificador
titleTemplate: Definições do reprodutor
description: Definições do descodificador do reprodutor de vídeo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Descodificador {#decoder}

Esta secção trata das definições de descodificação/renderização.

## Opções {#options}

### Tentar descodificação por hardware <Badge text="Ligado" type="info" /> {#try-hardware-decoding}

Ative para usar qualquer descodificador por hardware, se estiver disponível.

### Ativar renderização prévia <Badge text="Desligado" type="info" /> {#enable-gpu-next}

Ative para usar o gpu-next. Desative se o vídeo ficar roxo. <MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### Remoção de faixas <Badge text="Nenhum" type="info" /> {#debanding}

Consoante o modelo do telemóvel, por vezes o mpv não consegue reproduzir vídeos com determinados codecs (sobretudo h.264 de 10 bits) e mostra um ecrã preto. Use uma destas opções se já se deparou com este problema.
- **Nenhum** - Sem remoção de faixas; o vídeo é reproduzido tal como está.
- **CPU** - Usa o CPU para remover as faixas. Tem também o efeito secundário de converter o vídeo para cor de 8 bits. É a opção mais lenta, mas funciona na maioria dos dispositivos.
- **GPU** - Usa a aceleração por hardware para remover as faixas. É uma opção mais rápida, mas pode não ser compatível com todos os dispositivos.

### Usar o formato de pixel YUV420P <Badge text="Ligado" type="info" /> {#use-yuv420p-pixel-format}

Consulte a descrição da opção.

### Reduzir o screen tearing (experimental) <Badge text="Desligado" type="info" /> {#reduce-screen-tearing}

Sincroniza a reprodução com a taxa de atualização do seu ecrã e interpola fotogramas para reduzir o tearing.
Pode não eliminar o tearing em todos os dispositivos e pode gastar mais bateria.
