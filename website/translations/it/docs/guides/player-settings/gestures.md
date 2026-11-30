---
title: Impostazioni dei gesti
titleTemplate: Impostazioni del player
description: Impostazioni dei gesti per il player video.
---

# Gesti {#gestures}

Questa sezione riguarda le impostazioni dei gesti.

## Cursori {#sliders}

### Attiva regolazione Volume e Retroilluminazione attraverso i gesti <Badge text="Attivo" type="info" /> {#enable-volume-and-brightness-gestures}

Opzione per attivare i cursori del volume e della luminosità quando scorri verso l'alto o verso il basso sul player.

### Scambia i cursori del volume e della luminosità <Badge text="Disattivo" type="info" /> {#swap-volume-and-brightness-slider}

Opzione per scambiare i cursori. Per impostazione predefinita (disattivo), si scorre sul lato destro per il volume e sul lato sinistro per la luminosità.

## Scorrimento {#seeking}

### Attiva il gesto di scorrimento orizzontale <Badge text="Attivo" type="info" /> {#enable-horizontal-seek-gesture}

Questa opzione attiva o disattiva il gesto di scorrimento orizzontale, che ti permette di spostarti nel video scorrendo verso sinistra o verso destra sul player.

### Mostra la barra durante lo scorrimento <Badge text="Disattivo" type="info" /> {#show-seekbar-when-seeking}

Si spiega da sé.

### Lunghezza skip intro predefinita <Badge text="85s" type="info" /> {#default-skip-intro-length}

Lunghezza predefinita dell'intro. Tocca per scegliere un valore compreso tra 1 e 255 secondi. Impostando questo valore a 0, il pulsante +85s viene disattivato per tutti gli anime per impostazione predefinita.

### Doppio clic salta di <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Toccando due volte la parte sinistra o destra del player, il video torna indietro o va avanti, rispettivamente, del tempo selezionato.

### Abilita scorrimento di precisione <Badge text="Disattivo" type="info" /> {#enable-precise-seeking}

Se attivo, lo scorrimento non si concentra sui fotogrammi chiave, risultando più lento ma più preciso. Questo può avere un impatto negativo sulle prestazioni.

### Attiva AniSkip <Badge text="Disattivo" type="info" /> {#enable-aniskip}

AniSkip è una funzionalità pensata per saltare automaticamente le sigle iniziali e finali di un episodio.

::: warning Per tua informazione
Perché AniSkip funzioni, la voce deve essere tracciata con AniList o MyAnimeList.
:::

### Attiva auto skip <Badge text="Disattivo" type="info" /> {#enable-auto-skip}

Se attivo, tutte le sigle iniziali e finali verranno saltate automaticamente.

### Attiva lo stile Netflix <Badge text="Disattivo" type="info" /> {#enable-netflix-style}

Se attivo, quando si raggiunge una sigla iniziale o finale viene mostrato un avviso con il tempo rimanente prima che venga saltata, durante il quale puoi scegliere di non saltarla.

### Pulsante timeout <Badge text="5s" type="info" /> {#button-timeout}

Il tempo che passa prima che una sigla iniziale o finale venga saltata quando lo **stile Netflix** è attivo.

## Tieni premuto {#press-and-hold}

### Velocità tenendo premuto <Badge text="Attivo" type="info" /> {#hold-speed}

Tieni premuto sul video per riprodurlo a velocità 2x, poi trascina il dito verso sinistra o verso destra per cambiare la velocità (da 0.25x a 4x). Rilascia per tornare alla velocità normale.

## Doppio tocco {#double-tap}

Cambia cosa succede quando tocchi due volte ciascuna zona del player. Se è impostato **Personalizzato**, la sinistra invierà il keycode `0x10001`, il centro invierà il keycode `0x10002` e la destra invierà il keycode `0x10003`.

## Controlli multimediali {#media-controls}

Cambia cosa fanno i controlli multimediali. Se è impostato **Personalizzato**, precedente invierà il keycode `0x10004`, riproduci/pausa invierà il keycode `0x10005` e successivo invierà il keycode `0x10006`.
