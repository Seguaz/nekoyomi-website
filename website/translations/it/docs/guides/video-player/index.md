---
title: Player video
titleTemplate: Guide
description: Informazioni sul player video.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Player video {#video-player}

Questa sezione spiega cosa fa ogni pulsante del player, oltre ad altre funzionalità. I pulsanti sono spiegati da sinistra a destra, poi dall'alto in basso.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## Sezione superiore {#top-section}

### <TitleIcon name="back_arrow"/> Freccia indietro {#back-arrow}

Esce dal player.

### Titolo ed episodio {#title-and-episode-text}

Il testo in alto è il nome dell'anime e quello in basso è il nome dell'episodio. Toccalo per aprire l'elenco degli episodi in una finestra a comparsa nel player.

### <TitleIcon name="autoplay"/> Riproduzione automatica {#autoplay}

Se attiva, l'episodio successivo inizierà automaticamente quando il video finisce.

### <TitleIcon name="subtitle_tracks"/> Sottotitoli {#subtitles}

Premi per aprire il foglio [Sottotitoli](/docs/guides/video-player/sheets#subtitle-tracks). Tieni premuto per aprire il pannello [Impostazioni sottotitoli](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="audio_tracks"/> Audio {#audio}

Premi per aprire il foglio [Audio](/docs/guides/video-player/sheets#audio-tracks). Tieni premuto per aprire il pannello [Ritardo audio](/docs/guides/video-player/panels#audio-delay).

### <TitleIcon name="video_tracks"/> Elenco dei video {#video-list}

Apre un foglio per selezionare la qualità del video. Questo pulsante non è presente per la fonte locale.

### <TitleIcon name="overflow"/> Altre impostazioni del player {#more-player-settings}

Premi per aprire il foglio [Altro](/docs/guides/video-player/sheets#more-sheet).

### Auto-play è disattivato {#auto-play-is-off}

Qui compaiono messaggi aggiuntivi, come lo stato della [riproduzione automatica](/docs/guides/video-player/#autoplay), la [modalità di visualizzazione](/docs/guides/video-player/#cycle-view-mode) attuale e [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text).

## Sezione centrale {#middle-section}

### <TitleIcon name="previous"/> Precedente {#skip-previous}

Passa all'episodio precedente dell'elenco degli episodi.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> Riproduci / Pausa {#play-pause}

Alterna tra riproduzione e pausa del video.

### <TitleIcon name="next"/> Successivo {#skip-next}

Passa all'episodio successivo dell'elenco degli episodi.

## Sezione inferiore {#bottom-section}

### <TitleIcon name="lock"/> Blocca il player {#lock-player}

Premi per bloccare il player. Quando è bloccato non è possibile interagire con il player: viene mostrata solo l'icona del lucchetto, che sblocca il player quando la premi.

### <TitleIcon name="rotate"/> Ruota il player {#rotate-player}

Premi per ruotare il player tra la modalità orizzontale e quella verticale.

### Velocità di riproduzione 1,00x {#_1-00x-playback-speed}

Premi per aumentare la velocità di riproduzione con incrementi di 0,25x. Tieni premuto per aprire il foglio [Riproduzione](/docs/guides/video-player/sheets#playback-sheet).

### <TitleIcon name="chapters"/> Capitolo {#chapter}

Mostra il minutaggio di inizio del capitolo corrente e il suo nome. Premi per aprire un foglio con i capitoli disponibili, poi premi su un capitolo per spostarti lì.

::: warning Per tua informazione
Compare solo se il video contiene dei capitoli.
:::

### +85 s {#_85-s}

Mostra il [pulsante personalizzato](/docs/guides/player-settings/custom-buttons) principale, se impostato.

### <TitleIcon name="pip"/> Picture in Picture {#picture-in-picture}

Premi per attivare la modalità picture in picture.

::: warning Per tua informazione
Questo pulsante compare solo se il tuo dispositivo supporta il PiP e se **Abilita l'uso della modalità PiP** è attivo in <nav to="internal-player">
:::

### <TitleIcon name="aspect_ratio"/> Cambia modalità di visualizzazione {#cycle-view-mode}

Passa a rotazione tra diverse modalità di visualizzazione. I valori possibili sono:
- **Adatta allo schermo** - Cerca di mostrare il video al meglio, mantenendo sia le proporzioni sia ogni parte del video. Possono comparire delle bande nere attorno al video.
- **Centrato** - Ritaglia il video in modo che occupi tutto lo schermo. Elimina le bande nere e mantiene le proporzioni, ma alcune parti del video potrebbero essere tagliate.
- **Allungato** - Allunga il video in modo che occupi tutto lo schermo. Elimina le bande nere e mantiene ogni parte del video, ma le proporzioni potrebbero cambiare.

## Altro {#other}

### Pressione prolungata {#long-press}

Se **Velocità tenendo premuto** è attivo in <nav to="gestures">, tieni premuto sul player (in qualsiasi punto tranne che su un pulsante) per riprodurre a velocità 2x.
Senza sollevare il dito, trascina verso sinistra o verso destra per cambiare la velocità, da 0.25x fino a 4x. Rilascia per tornare alla velocità normale.

### Pressione con due dita {#two-finger-press}

Premi sul player con due dita per aprire il foglio [Condividi](/docs/guides/video-player/sheets#share-sheet), da cui puoi salvare o condividere uno screenshot del fotogramma attuale.

### Scorrimento orizzontale {#horizontal-swiping}

Se **Attiva il gesto di scorrimento orizzontale** è attivo in <nav to="gestures">, scorrendo verso sinistra o destra ti sposti nel video.

### Scorrimento verticale {#vertical-swiping}

Se **Attiva regolazione Volume e Retroilluminazione attraverso i gesti** è attivo in <nav to="gestures">, scorrendo verso l'alto o il basso sulla parte destra del player regoli il volume, mentre scorrendo verso l'alto o il basso sulla parte sinistra regoli la luminosità.
