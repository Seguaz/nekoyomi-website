---
title: Fogli del player
titleTemplate: Player video - Guide
description: Fogli del player video.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Fogli del player {#player-sheets}

Questa sezione spiega cosa fanno i diversi fogli.

## Tracce dei sottotitoli {#subtitle-tracks}

![Foglio delle tracce dei sottotitoli](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Foglio delle tracce dei sottotitoli](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Aggiungi sottotitoli esterni {#add-external-subtitles}

Aggiungi i sottotitoli da un file presente sul tuo dispositivo.

### Cerca su OpenSubtitles {#search-opensubtitles}

Cerca su [OpenSubtitles](https://www.opensubtitles.com/) i sottotitoli dell'episodio corrente e aggiungine uno al video, senza uscire dal player. Non serve un account.

### <TitleIcon name="subtitle_settings"/> Impostazioni sottotitoli {#subtitle-settings}

Apre il pannello [Impostazioni sottotitoli](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Ritardo sottotitoli {#subtitle-delay}

Apre il pannello [Ritardo sottotitoli](/docs/guides/video-player/panels#subtitle-delay).

### Elenco dei sottotitoli {#subtitle-list}

Seleziona quali sottotitoli usare. #1 indica i sottotitoli primari e #2 i sottotitoli secondari.

::: warning Per tua informazione
I sottotitoli secondari hanno alcune limitazioni, ad esempio lo stile è disattivato. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Tracce audio {#audio-tracks}

![Foglio delle tracce audio](/docs/guides/video-player/audio.light.webp#light =648x194)

![Foglio delle tracce audio](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Aggiungi tracce audio esterne {#add-external-audio}

Aggiungi l'audio da un file presente sul tuo dispositivo.

### <TitleIcon name="delay"/> Ritardo audio {#audio-delay}

Apre il pannello [Ritardo audio](/docs/guides/video-player/panels#audio-delay).

### Elenco delle tracce audio {#audio-list}

Seleziona quale traccia audio usare, oppure "Disattivato" per non avere audio.

## Foglio Altro {#more-sheet}

![Foglio Altro](/docs/guides/video-player/more.light.webp#light =648x437)

![Foglio Altro](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Timer di sospensione {#sleep-timer}

Apre una finestra di dialogo per impostare un timer di sospensione. Quando il timer arriva a zero, il video viene messo in pausa.

### <TitleIcon name="filters"/> Filtri video {#video-filters}

Apre il pannello [Filtri video](/docs/guides/video-player/panels#video-filters).

### Imposta la modalità di decodifica hardware predefinita {#hardware-decoding-mode}

Specifica l'API di decodifica video hardware da usare, se possibile. Consulta la [documentazione di mpv](https://mpv.io/manual/master/#options-hwdec) per maggiori informazioni. I valori possibili sono i seguenti:
- **Auto** - Seleziona automaticamente il decoder migliore.
- **HW+** - Prestazioni leggermente migliori rispetto a `HW`, ma non permette di usare alcuni filtri.
- **HW** - Usa l'hardware per decodificare il video, offrendo prestazioni migliori e un consumo di batteria più efficiente.
- **SW** - Usa il software per decodificare il video: ha prestazioni inferiori rispetto a `HW`, ma offre una compatibilità migliore con i telefoni più vecchi.

### Pagina statistiche predefinita {#default-statistics-page}

Mostra alcune statistiche su mpv; per maggiori informazioni, consulta la [documentazione di mpv](https://mpv.io/manual/master/#stats). Le diverse pagine mostrano:
- **Disattivato** - Non viene mostrata nessuna statistica.
- **Pagina 1** - Mostra le statistiche abituali
- **Pagina 2** - Mostra i tempi dei fotogrammi
- **Pagina 3** - Statistiche della cache di input
- **Pagina 4** - Scorciatoie da tastiera attive
- **Pagina 5** - Informazioni sulle tracce selezionate

### Pulsanti personalizzati {#custom-buttons}

Qui viene mostrato un elenco di tutti i [pulsanti personalizzati](/docs/guides/player-settings/custom-buttons).

### Canali audio {#audio-channels}

Consulta le [impostazioni del player](/docs/guides/player-settings/audio#audio-channels).

## Foglio Riproduzione {#playback-sheet}

![Foglio Riproduzione](/docs/guides/video-player/playback.light.webp#light =648x292)

![Foglio Riproduzione](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Velocità 1.00x {#speed-1-00x}

La velocità attuale. Puoi cambiarla con più precisione usando il cursore.

### Elenco delle velocità {#speed-list}

Aggiungi o rimuovi velocità. Premi <TitleIcon name="reset"/>per reimpostare l'elenco.

### Abilita correzione pitch audio {#enable-audio-pitch-correction}

Evita che l'audio diventi troppo acuto alle velocità più alte e troppo grave a quelle più basse. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Rendi velocità predefinita {#make-default-speed}

Rende la velocità attuale quella predefinita. Premi <TitleIcon name="reset"/>per riportarla a 1.00x.

## Foglio Condividi {#share-sheet}

![Foglio Condividi](/docs/guides/video-player/share.light.webp#light =648x162)

![Foglio Condividi](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Imposta come copertina {#set-as-cover}

Imposta il fotogramma attuale come copertina della voce.

### <TitleIcon name="share"/> Condividi {#share}

Condivide il fotogramma attuale come immagine.

### <TitleIcon name="share_save"/> Salva {#save}

Salva il fotogramma attuale come immagine. Le immagini vengono salvate in `Pictures/Nekoyomi/<anime name>/` sul tuo telefono.
