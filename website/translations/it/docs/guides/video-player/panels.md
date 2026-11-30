---
title: Pannelli del player
titleTemplate: Player video - Guide
description: Pannelli del player video.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Pannelli del player {#player-panels}

Questa sezione spiega cosa fanno i diversi pannelli.

## Impostazioni sottotitoli {#subtitle-settings}

### Impostazioni tipografiche dei sottotitoli {#subtitle-typography-settings}

Impostazioni per cambiare lo stile dei sottotitoli.

![Pannello delle impostazioni tipografiche dei sottotitoli](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Pannello delle impostazioni tipografiche dei sottotitoli](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Grassetto {#toggle-bold}

Attiva o disattiva il grassetto. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Corsivo {#toggle-italic}

Attiva o disattiva il corsivo. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Allineamento dei sottotitoli {#subtitle-justification}

Come vengono allineati i sottotitoli su più righe. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - Allineamento a sinistra
* <TitleIcon name="justify_center"/> - Allineamento al centro
* <TitleIcon name="justify_right"/> - Allineamento a destra
* Nessuna selezione - Allineamento automatico

#### <TitleIcon name="typography_clear"/> Reimposta {#reset}

Reimposta tutte le impostazioni tipografiche dei sottotitoli.

#### <TitleIcon name="font_family"/> Famiglia di caratteri {#font-family}

Seleziona la famiglia di caratteri. Le opzioni includono "Sans Serif" (predefinita) e tutti i caratteri posizionati nella sottocartella `mpv-config/fonts` della [posizione di archiviazione](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Dimensione carattere {#font-size}

Seleziona la dimensione del carattere. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Stile bordo {#border-style}

Stile del bordo dei sottotitoli. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Dimensione bordo {#border-size}

Dimensione del bordo dei sottotitoli. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Sfasamento ombra {#shadow-offset}

Spostamento dell'ombra dei sottotitoli. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Impostazioni dei colori dei sottotitoli {#subtitle-colors-settings}

Impostazioni per cambiare il colore dei sottotitoli.

![Pannello delle impostazioni dei colori dei sottotitoli](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Pannello delle impostazioni dei colori dei sottotitoli](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Per cambiare un colore, seleziona prima una delle tre proprietà di cui vuoi cambiare il colore, poi usa i cursori per modificarlo. Le proprietà sono le seguenti:

* <TitleIcon name="font_color"/>- Colore del testo. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- Colore dello sfondo/contorno. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- Colore dell'ombra del testo. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Reimposta {#reset-1}

Reimposta i colori del testo.

### Impostazioni varie dei sottotitoli {#subtitle-miscellaneous-settings}

![Pannello delle impostazioni varie dei sottotitoli](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Pannello delle impostazioni varie dei sottotitoli](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### Sovrascrivi i sottotitoli ASS/SSA {#override-ass-ssa-subtitles}

Interruttore per scegliere se applicare il proprio stile ai sottotitoli ass/ssa. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Scala dei sottotitoli {#subtitle-scale}

Aggiunge un ridimensionamento dei sottotitoli. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Posizione dei sottotitoli {#subtitle-position}

Posizione verticale dei sottotitoli. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Ritardo sottotitoli {#subtitle-delay}

![Pannello del ritardo dei sottotitoli](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Pannello del ritardo dei sottotitoli](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Imposta il ritardo dei sottotitoli. Tocca il menu a tendina per impostare il ritardo per i sottotitoli primari, secondari o entrambi. Tieni presente che la velocità dei sottotitoli può essere impostata solo per i sottotitoli primari. Invece di regolare il ritardo manualmente, puoi anche usare i pulsanti **Voce udita** e **Testo visto**. Se il testo compare prima del dovuto, premi il pulsante **Testo visto** quando compare il sottotitolo e poi **Voce udita** quando senti la voce corrispondente a quel sottotitolo.

### Imposta come predefinito {#set-as-default}

Imposta il ritardo e la velocità attuali come predefiniti. Premi <TitleIcon name="delay_reset"/>per reimpostare sia il ritardo sia la velocità.

## Ritardo audio {#audio-delay}

![Pannello del ritardo audio](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Pannello del ritardo audio](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Imposta il ritardo dell'audio. Invece di regolare il ritardo manualmente, puoi anche usare **Suono udito** e **Suono individuato**. Se il suono arriva prima del dovuto, premi il pulsante **Suono udito** quando senti un suono e poi **Suono individuato** nel momento in cui quel suono dovrebbe essere riprodotto.

<!-- markdownlint-disable MD024 -->
### Imposta come predefinito {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Imposta il ritardo attuale come predefinito. Premi <TitleIcon name="delay_reset"/>per reimpostare il ritardo.

## Filtri video {#video-filters}

![Pannello dei filtri](/docs/guides/video-player/filters.light.webp#light =648x585)

![Pannello dei filtri](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Luminosità {#brightness}

Luminosità del video. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Saturazione {#saturation}

Saturazione del video. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Contrasto {#contrast}

Contrasto del video. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Gamma {#gamma}

Gamma del video. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Tonalità {#hue}

Tonalità del video. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
