---
title: Impostazioni del decoder
titleTemplate: Impostazioni del player
description: Impostazioni del decoder per il player video.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Decoder {#decoder}

Questa sezione riguarda le impostazioni di decodifica e rendering.

## Opzioni {#options}

### Prova decodifica hardware <Badge text="Attivo" type="info" /> {#try-hardware-decoding}

Attivalo per usare qualsiasi decoder hardware, se disponibile.

### Abilita il rendering dell'anteprima <Badge text="Disattivo" type="info" /> {#enable-gpu-next}

Attivalo per usare gpu-next. Disattivalo se il video diventa viola. <MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### Debanding <Badge text="Nessuno" type="info" /> {#debanding}

A seconda del modello di telefono, a volte mpv non riesce a riprodurre video con determinati codec (soprattutto h.264 a 10 bit) e mostra invece uno schermo nero. Usa una di queste opzioni se hai riscontrato questo problema.
- **Nessuno** - Nessun debanding, il video viene riprodotto così com'è.
- **CPU** - Usa la CPU per il debanding. Ha anche l'effetto collaterale di convertire il video a colori a 8 bit. È l'opzione più lenta, ma funziona sulla maggior parte dei dispositivi.
- **GPU** - Usa l'accelerazione hardware per il debanding. È l'opzione più veloce, ma potrebbe non essere compatibile con tutti i dispositivi.

### Utilizza il formato pixel YUV420P <Badge text="Attivo" type="info" /> {#use-yuv420p-pixel-format}

Consulta la descrizione dell'opzione.

### Riduci il tearing dello schermo (sperimentale) <Badge text="Disattivo" type="info" /> {#reduce-screen-tearing}

Sincronizza la riproduzione con la frequenza di aggiornamento del display e interpola i fotogrammi per ridurre il tearing.
Potrebbe non eliminare il tearing su tutti i dispositivi e può consumare più batteria.
