---
title: Impostazioni del player interno
titleTemplate: Impostazioni del player
description: Impostazioni del player interno per il player video.
---

# Player interno {#internal-player}

Questa sezione riguarda le impostazioni dei controlli, della visualizzazione, del picture-in-picture e altre impostazioni che non rientrano in nessun'altra categoria.

## Opzioni {#options}

### L'episodio viene considerato come visto al seguente livello di progressione <Badge type="info" text="85%" /> {#at-what-point-to-mark-the-episode-as-seen}

Questa impostazione ti permette di configurare quale percentuale dell'episodio devi aver guardato perché venga segnato automaticamente come visto.

#### 70% - 100% (incrementi del 5%) {#_70-100-5-increments}
- Questa opzione segna l'episodio come visto dopo che ne hai guardato il primo 70% - 100%.

### Mantieni la posizione di visualizzazione sugli episodi visti <Badge text="Attivo" type="info" /> {#preserve-watch-position-on-seen-episodes}
Questa opzione mantiene la posizione di visualizzazione degli episodi anche dopo che sono stati segnati come visti.

### Orientamento <Badge type="info" text="Sensore landscape" /> {#orientation}

Questa opzione ti permette di scegliere l'orientamento predefinito del player.
- **Libero** - Il player ruota in base all'orientamento del dispositivo.
- **Video** - Il player ruota in base alle proporzioni del video.
- **Verticale** - Il player sarà sempre in modalità verticale.
- **Verticale inverso** - Il player sarà sempre in modalità verticale inversa.
- **Orizzontale** - Il player sarà sempre in modalità orizzontale.
- **Orizzontale inverso** - Il player sarà sempre in modalità orizzontale inversa.
- **Sensore landscape** - Il player ruota tra la modalità orizzontale e quella orizzontale inversa in base all'orientamento del dispositivo.

## Controlli {#controls}

### Consenti gesti nei pannelli <Badge text="Disattivo" type="info" /> {#allow-gesture-in-panels}

Opzione per consentire i gesti mentre è visualizzato un pannello.

### Mostra cerchio di caricamento <Badge text="Attivo" type="info" /> {#show-loading-circle}

Opzione per mostrare un cerchio di caricamento mentre il video e le tracce vengono caricati.

### Mostra indicatore capitolo corrente <Badge text="Attivo" type="info" /> {#show-current-chapter-indicator}

Opzione per mostrare l'[indicatore del capitolo corrente](/docs/guides/video-player/#chapter).

### Salva e utilizza l'ultimo livello di retroilluminazione impostato <Badge text="Disattivo" type="info" /> {#remember-and-switch-to-the-last-used-brightness}

Questa opzione attiva o disattiva la memorizzazione dell'ultimo livello di luminosità utilizzato.

### Salva e utilizza l'ultimo livello di volume impostato <Badge text="Disattivo" type="info" /> {#remember-and-switch-to-the-last-used-volume}

Questa opzione attiva o disattiva la memorizzazione dell'ultimo livello di volume utilizzato.

## Visualizzazione {#display}

### Mostra contenuti nel display cutout <Badge text="Attivo" type="info" /> {#show-content-in-display-cutout}
Questa opzione attiva o disattiva il margine sul lato sinistro del player, in modo che il notch dei telefoni non copra l'interfaccia del player.

::: tabs
=== Display cutout attivo
![Display cutout attivo](/docs/guides/player-settings/display-cutout-on.webp =512x788)
=== Display cutout disattivo
![Display cutout disattivo](/docs/guides/player-settings/display-cutout-off.webp =512x788)
:::

### Nascondi i controlli del player quando lo avvii <Badge text="Disattivo" type="info" /> {#hide-player-controls-when-opening-the-player}

Questa opzione attiva o disattiva la visibilità dei controlli del player mentre il player si apre.

### Visualizza volume come percentuale <Badge text="Attivo" type="info" /> {#display-volume-as-percentage}

Opzione per mostrare il volume come percentuale o come volume di sistema.

### Mostra la barra di stato di sistema con i controlli <Badge text="Disattivo" type="info" /> {#show-system-status-bar-with-controls}

Opzione per mostrare la barra di sistema insieme ai controlli del player.

### Riduci animatore del player <Badge text="Disattivo" type="info" /> {#reduce-player-animation}

Opzione per far apparire e scomparire in dissolvenza i controlli principali del player invece di farli scorrere orizzontalmente.

### Tempo di scomparsa dei controlli del player <Badge type="info" text="4000 ms" /> {#hide-player-controls-time}

Tempo che passa prima che i controlli si nascondano se non viene premuto nulla.

### Opacità pannello <Badge type="info" text="60%" /> {#panel-opacity}

Opacità dei [pannelli](/docs/guides/video-player/panels) del player.

## Picture in Picture (PiP) {#picture-in-picture-pip}

### Abilita l'uso della modalità PiP <Badge text="Disattivo" type="info" /> {#enable-the-use-of-pip-mode}

Questa opzione attiva o disattiva la modalità Picture in Picture, che ti permette di guardare il video in una finestra fluttuante mentre usi altre app.

### Mostra gli "episode toasts" quando passi alla modalità PiP <Badge text="Attivo" type="info" /> {#show-episode-toasts-when-switching-episodes-in-pip-mode}

Questa opzione attiva o disattiva gli avvisi dell'episodio che compaiono ogni volta che inizia la riproduzione di un nuovo episodio in PiP.

### Passa in modalità PiP quando esci dal player <Badge text="Disattivo" type="info" /> {#automatically-switch-to-pip-mode-on-exiting-the-player}

Questa opzione attiva o disattiva il passaggio automatico alla modalità PiP quando esci dal player.

### Sostituisce l'opzione "Salta 10 secondi" con "Episodio precedente" <Badge text="Disattivo" type="info" /> {#replaces-the-skip-10-seconds-option-with-previous-episode}

Si spiega da sé.

## Hoster {#hosters}

### Cambio automatico della fonte <Badge text="Disattivo" type="info" /> {#automatic-source-fallback}

Quando una fonte non ha un video funzionante per un episodio, restituisce un errore (ad esempio per i limiti di richieste o per Cloudflare) o il suo video non viene riprodotto, **Nekoyomi** cerca lo stesso episodio nelle altre fonti installate e passa alla prima che riesce a riprodurlo.
Durante la ricerca, il player mostra *"Source has no video, trying another…"*.

::: warning Sperimentale
Questa funzionalità è ancora in fase di test e perfezionamento. I tuoi commenti sono benvenuti su [Discord](https://discord.gg/ZAUadQD5EM).
:::

### Priorità delle fonti {#source-priority}

L'ordine in cui vengono provate le fonti. È condiviso con la [migrazione](/docs/guides/source-migration#source-priority).

## Player esterno {#external-player}

### Usa sempre un player esterno <Badge text="Disattivo" type="info" /> {#always-use-external-player}
Chi vuole usare come player predefinito un player esterno come MX Player, VLC o MPV può attivare questa opzione.

### Player esterno scelto <Badge text="Nessuna" type="info" /> {#external-player-preference}
Mostra un elenco dei player installati sul tuo telefono che Nekoyomi supporta come player esterni e ti permette di selezionare quello che preferisci.

#### Nessuna {#none}
- Se è selezionata l'opzione 'Nessuna', Nekoyomi ti mostrerà tutti i player esterni supportati disponibili sul tuo telefono quando tocchi un episodio per riprodurlo.

::: tip
Sotto 'Nessuna' vengono mostrati tutti i player esterni disponibili sul tuo telefono: selezionandone uno, diventerà quello predefinito per Nekoyomi.
:::

<!-- markdownlint-disable MD004 -->
::: details Player esterni attualmente supportati
* [Just Player](https://play.google.com/store/apps/details?id=com.brouken.player)
* [mpv-android](https://play.google.com/store/apps/details?id=is.xyz.mpv)
* [MPV-Remote](https://github.com/husudosu/mpv-remote-app)
* [mpvKt](https://play.google.com/store/apps/details?id=live.mehiz.mpvkt) / [mpvKt Preview](https://github.com/abdallahmehiz/mpvKt)
* [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad) / [MX Player Pro](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.pro)
* [Next Player](https://play.google.com/store/apps/details?id=dev.anilbeesetti.nextplayer)
* [VLC](https://play.google.com/store/apps/details?id=org.videolan.vlc)
* [Web Video Cast](https://play.google.com/store/apps/details?id=com.instantbits.cast.webvideo)
* [XPlayer](https://play.google.com/store/apps/details?id=video.player.videoplayer)
  :::
<!-- markdownlint-enable MD004 -->
