---
title: Configurações de áudio
titleTemplate: Configurações do player
description: Configurações de áudio do player de vídeo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Áudio {#audio}

Esta seção trata das configurações relacionadas ao áudio.

## Opções {#options}

### Preferência de linguagens {#preferred-languages}

Digite uma lista, separada por vírgulas, dos idiomas de áudio preferidos. Digite cada idioma como um código de duas ou três letras. Exemplo: `ja,jpn`.

### Habilitar correção de tom do áudio <Badge text="Ligado" type="info" /> {#enable-audio-pitch-correction}

Impede que o áudio fique agudo em velocidades mais altas e grave em velocidades mais baixas. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Canais de áudio <Badge text="Auto-seguro" type="info" /> {#audio-channels}

Controla quais canais de áudio são reproduzidos. Os valores são os seguintes:

- **Auto-seguro** - Usa o layout de canais preferido pelo sistema. Se não houver nenhum, força o estéreo.
- **Automático** - Envia ao dispositivo de áudio o que ele aceitar, dando preferência ao layout de canais original do áudio.
- **Mono** - Força o player a reproduzir o áudio em um único canal.
- **Estéreo** - Força o player a reproduzir em dois canais.
- **Estéreo reverso** - Estéreo, mas com os canais invertidos.

### Limite do boost de volume <Badge text="30" type="info" /> {#volume-boost-cap}

Limite de quanto o volume pode passar de 100%.
