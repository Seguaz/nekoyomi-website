---
title: Configurações do decodificador
titleTemplate: Configurações do player
description: Configurações do decodificador do player de vídeo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Decodificador {#decoder}

Esta seção trata das configurações de decodificação/renderização.

## Opções {#options}

### Tentar decodificação por hardware <Badge text="Ligado" type="info" /> {#try-hardware-decoding}

Ative para usar qualquer decodificador de hardware, se houver.

### Ativar gpu-next <Badge text="Desligado" type="info" /> {#enable-gpu-next}

Ative para usar o gpu-next. Desative se o vídeo ficar roxo. <MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### Debandar <Badge text="Nenhum" type="info" /> {#debanding}

Dependendo do modelo do celular, às vezes o mpv não consegue reproduzir vídeos com certos codecs (principalmente h.264 10bit) e mostra uma tela preta no lugar. Use uma destas opções se você tiver esse problema.
- **Nenhum** - Sem debanding; o vídeo será reproduzido como está.
- **CPU** - Usa a CPU para o debanding. Também tem o efeito colateral de converter o vídeo para cores de 8 bits. É a opção mais lenta, mas funciona na maioria dos dispositivos.
- **GPU** - Usa a aceleração de hardware para o debanding. É uma opção mais rápida, mas pode não ser compatível com todos os dispositivos.

### Use o formato de pixel YUV420P <Badge text="Ligado" type="info" /> {#use-yuv420p-pixel-format}

Veja a descrição da opção.

### Reduzir o screen tearing (experimental) <Badge text="Desligado" type="info" /> {#reduce-screen-tearing}

Sincroniza a reprodução com a taxa de atualização da tela e interpola quadros para reduzir o tearing.
Pode não eliminar o tearing em todos os dispositivos e pode consumir mais bateria.
