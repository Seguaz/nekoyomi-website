---
title: Definições de áudio
titleTemplate: Definições do reprodutor
description: Definições de áudio do reprodutor de vídeo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Áudio {#audio}

Esta secção trata das definições relacionadas com o áudio.

## Opções {#options}

### Idiomas preferidos {#preferred-languages}

Introduza uma lista de idiomas de áudio preferidos, separados por vírgulas. Introduza cada idioma como um código de duas ou três letras. Exemplo: `ja,jpn`.

### Ativar correção de afinação do áudio <Badge text="Ligado" type="info" /> {#enable-audio-pitch-correction}

Impede que o áudio fique mais agudo a velocidades mais rápidas e mais grave a velocidades mais lentas. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Canais de Áudio <Badge text="Auto-salvar" type="info" /> {#audio-channels}

Controla que canais de áudio são emitidos. Os valores são os seguintes:

- **Auto-salvar** - Usa a disposição de canais preferida do sistema. Se não houver nenhuma, força o estéreo.
- **Automático** - Envia ao dispositivo de áudio tudo o que este aceitar, dando preferência à disposição de canais original do áudio.
- **Mono** - Força o reprodutor a emitir o áudio num único canal.
- **Estéreo** - Força o reprodutor a emitir em dois canais.
- **Estéreo Invertido** - Estéreo, mas com os canais invertidos.

### Limite de aumento do volume <Badge text="30" type="info" /> {#volume-boost-cap}

Limite de quanto o volume pode subir acima de 100%.
