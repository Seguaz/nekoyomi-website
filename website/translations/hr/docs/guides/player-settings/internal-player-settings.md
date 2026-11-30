---
title: Postavke internog playera
titleTemplate: Postavke playera
description: Postavke internog playera za video player.
---

# Interni player {#internal-player}

Ovaj odjeljak obuhvaća postavke kontrola, prikaza, načina slika-u-slici i druge postavke koje ne pripadaju nijednoj drugoj kategoriji.

## Opcije {#options}

### U kojem trenutku označiti epizodu kao pogledanu <Badge type="info" text="85%" /> {#at-what-point-to-mark-the-episode-as-seen}

Ova postavka omogućuje vam da odredite koliki postotak epizode trebate pogledati da bi se ona automatski označila kao pogledana.

#### 70% - 100% (u koracima od 5%) {#_70-100-5-increments}
- Ova opcija označit će epizodu kao pogledanu nakon što pogledate prvih 70% - 100% epizode.

### Zadrži poziciju gledanja za pogledane epizode <Badge text="Uključeno" type="info" /> {#preserve-watch-position-on-seen-episodes}
Ova opcija zadržava poziciju gledanja epizoda čak i nakon što su označene kao pogledane.

### Položaj <Badge type="info" text="Ležeći format" /> {#orientation}

Ova opcija omogućuje vam odabir standardnog položaja playera.
- **Slobodno** - Player se okreće ovisno o položaju uređaja.
- **Video** - Player se okreće ovisno o omjeru slike videa.
- **Uspravno** - Player je uvijek u uspravnom položaju.
- **Preokrenuto uspravno** - Player je uvijek u preokrenutom uspravnom položaju.
- **Polegnuto** - Player je uvijek u položenom položaju.
- **Preokreni ležeći format** - Player je uvijek u preokrenutom položenom položaju.
- **Ležeći format** - Player se okreće između položenog i preokrenutog položenog položaja, ovisno o položaju uređaja.

## Kontrole {#controls}

### Dozvoli geste u pločama <Badge text="Isključeno" type="info" /> {#allow-gesture-in-panels}

Opcija koja dopušta geste dok je prikazana ploča.

### Prikaži krug pri učitavanju <Badge text="Uključeno" type="info" /> {#show-loading-circle}

Opcija za prikaz kruga učitavanja dok se video i zapisi učitavaju.

### Prikaži indikator trenutačnog poglavlja <Badge text="Uključeno" type="info" /> {#show-current-chapter-indicator}

Opcija za prikaz [indikatora trenutačnog poglavlja](/docs/guides/video-player/#chapter).

### Zapamti i prebaci na zadnju korištenu svjetlinu <Badge text="Isključeno" type="info" /> {#remember-and-switch-to-the-last-used-brightness}

Ova opcija uključuje ili isključuje pamćenje zadnje korištene razine svjetline.

### Zapamti i prebaci na zadnju korištenu glasnoću <Badge text="Isključeno" type="info" /> {#remember-and-switch-to-the-last-used-volume}

Ova opcija uključuje ili isključuje pamćenje zadnje korištene razine glasnoće.

## Prikaz {#display}

### Prikaži sadržaj u izresku ekrana <Badge text="Uključeno" type="info" /> {#show-content-in-display-cutout}
Ova opcija uključuje ili isključuje marginu na lijevoj strani playera kako izrez na telefonima ne bi zaklanjao korisničko sučelje playera.

::: tabs
=== Izrez zaslona uključen
![Izrez zaslona uključen](/docs/guides/player-settings/display-cutout-on.webp =512x788)
=== Izrez zaslona isključen
![Izrez zaslona isključen](/docs/guides/player-settings/display-cutout-off.webp =512x788)
:::

### Sakrij kontrole playera pri otvaranju playera <Badge text="Isključeno" type="info" /> {#hide-player-controls-when-opening-the-player}

Ova opcija određuje jesu li kontrole playera vidljive dok se player otvara.

### Prikaži glasnoću kao postotak <Badge text="Uključeno" type="info" /> {#display-volume-as-percentage}

Opcija za prikaz glasnoće kao postotka ili kao glasnoće sustava.

### Prikaži statusnu traku sustava s kontrolama <Badge text="Isključeno" type="info" /> {#show-system-status-bar-with-controls}

Opcija za prikaz trake sustava uz kontrole playera.

### Smanji animaciju playera <Badge text="Isključeno" type="info" /> {#reduce-player-animation}

Opcija da se glavne kontrole playera postupno pojavljuju i nestaju umjesto da kližu vodoravno.

### Vrijeme do skrivanja kontrola playera <Badge type="info" text="4000 ms" /> {#hide-player-controls-time}

Vrijeme nakon kojeg se kontrole skrivaju ako se ništa ne pritisne.

### Prozirnost ploče <Badge type="info" text="60%" /> {#panel-opacity}

Prozirnost [ploča](/docs/guides/video-player/panels) playera.

## Slika-u-slici (PiP) {#picture-in-picture-pip}

### Aktiviraj korištenje modusa slika-u-slici <Badge text="Isključeno" type="info" /> {#enable-the-use-of-pip-mode}

Ova opcija uključuje ili isključuje način slika-u-slici, koji vam omogućuje gledanje videa u plutajućem prozoru dok koristite druge aplikacije.

### Prikaži obavijesti o epizodama prilikom mijenjanju epizoda u modusu slika-u-slici <Badge text="Uključeno" type="info" /> {#show-episode-toasts-when-switching-episodes-in-pip-mode}

Ova opcija uključuje ili isključuje obavijesti o epizodi koje se pojavljuju kad god se u načinu slika-u-slici počne reproducirati nova epizoda.

### Automatski prebaci u modus slika-u-slici pri zatvaranju playera <Badge text="Isključeno" type="info" /> {#automatically-switch-to-pip-mode-on-exiting-the-player}

Ova opcija uključuje ili isključuje automatski prelazak u način slika-u-slici pri izlasku iz playera.

### Zamjenjuje opciju Preskoči 10 sekundi s prethodnom epizodom <Badge text="Isključeno" type="info" /> {#replaces-the-skip-10-seconds-option-with-previous-episode}

Samo po sebi razumljivo.

## Pružatelji hosting usluge {#hosters}

### Automatski prelazak na drugi izvor <Badge text="Isključeno" type="info" /> {#automatic-source-fallback}

Kada izvor nema video koji radi za neku epizodu, vrati pogrešku (primjerice zbog ograničenja broja zahtjeva ili zaštite Cloudflare) ili se njegov video ne reproducira, **Nekoyomi** traži istu epizodu u vašim ostalim instaliranim izvorima i prebacuje se na prvi koji je može reproducirati.
Tijekom pretraživanja player prikazuje *"Izvor nema video, pokušavam drugi…"*.

::: warning Eksperimentalno
Ova se značajka još testira i dorađuje. Povratne informacije dobrodošle su na [Discordu](https://discord.gg/ZAUadQD5EM).
:::

### Prioritet izvora {#source-priority}

Redoslijed kojim se izvori isprobavaju. Dijeli se s [migracijom](/docs/guides/source-migration#source-priority).

## Eksterni player {#external-player}

### Uvijek koristi eksterni player <Badge text="Isključeno" type="info" /> {#always-use-external-player}
Oni koji žele koristiti eksterne playere poput MX Playera, VLC-a ili MPV-a kao standardni player mogu uključiti ovu opciju.

### Postavke eksternog playera <Badge text="Ništa" type="info" /> {#external-player-preference}
Prikazuje popis playera trenutačno instaliranih na vašem telefonu koje Nekoyomi podržava kao eksterne playere i omogućuje vam da odaberete onaj koji želite.

#### Ništa {#none}
- Ako je odabrana opcija 'Ništa', Nekoyomi će vam ponuditi sve podržane eksterne playere dostupne na vašem telefonu kada dodirnete epizodu da biste je reproducirali.

::: tip
Ispod opcije 'Ništa' prikazuju se svi eksterni playeri dostupni na vašem telefonu, a odabirom jednog od njih on postaje standardni player za Nekoyomi.
:::

<!-- markdownlint-disable MD004 -->
::: details Trenutačno podržani eksterni playeri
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
