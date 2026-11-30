---
title: Ploče playera
titleTemplate: Video player - Vodiči
description: Ploče video playera.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Ploče playera {#player-panels}

Ovaj odjeljak objašnjava čemu služe različite ploče.

## Postavke titlova {#subtitle-settings}

### Postavke tipografije titlova {#subtitle-typography-settings}

Postavke za promjenu stila titlova.

![Ploča postavki tipografije titlova](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Ploča postavki tipografije titlova](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Podebljano {#toggle-bold}

Uključuje ili isključuje podebljani tekst. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Kurziv {#toggle-italic}

Uključuje ili isključuje kurziv. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Poravnanje titlova {#subtitle-justification}

Kako se poravnavaju titlovi u više redaka. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - Poravnanje lijevo
* <TitleIcon name="justify_center"/> - Poravnanje po sredini
* <TitleIcon name="justify_right"/> - Poravnanje desno
* Ništa nije odabrano - Automatsko poravnanje

#### <TitleIcon name="typography_clear"/> Obnovi {#reset}

Vraća sve postavke tipografije titlova na zadano.

#### <TitleIcon name="font_family"/> Obitelj fontova {#font-family}

Odabir obitelji fontova. Opcije uključuju "Sans Serif" (zadano) i sve fontove smještene u podmapi `mpv-config/fonts` [lokacije za pohranu](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Veličina fonta {#font-size}

Odabir veličine fonta. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Stil ruba {#border-style}

Stil ruba titlova. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Veličina ruba {#border-size}

Veličina ruba titlova. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Odmak sjene {#shadow-offset}

Pomak sjene titlova. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Postavke boja titlova {#subtitle-colors-settings}

Postavke za promjenu boje titlova.

![Ploča postavki boja titlova](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Ploča postavki boja titlova](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Da biste promijenili boju, najprije odaberite jedno od tri moguća svojstva kojem želite promijeniti boju, a zatim pomoću klizača promijenite boju. Svojstva su:

* <TitleIcon name="font_color"/>- Boja teksta. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- Boja pozadine/obruba. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- Boja sjene teksta. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Obnovi {#reset-1}

Vraća boje teksta na zadano.

### Ostale postavke titlova {#subtitle-miscellaneous-settings}

![Ploča ostalih postavki titlova](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Ploča ostalih postavki titlova](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### Prepiši ASS/SSA titlove {#override-ass-ssa-subtitles}

Prekidač kojim se određuje hoće li se ASS/SSA titlovima mijenjati stil. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Uvećanje titlova {#subtitle-scale}

Dodaje skaliranje titlova. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Pozicija titlova {#subtitle-position}

Okomiti položaj titlova. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Kašnjenje titlova {#subtitle-delay}

![Ploča kašnjenja titlova](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Ploča kašnjenja titlova](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Postavite kašnjenje titlova. Dodirnite padajući izbornik da biste postavili kašnjenje za primarne, sekundarne ili za oba titla. Imajte na umu da se brzina titlova može postaviti samo za primarni titl. Umjesto da kašnjenje precizno podešavate ručno, možete koristiti i gumbe **Čujeni glas** i **Viđeni tekst**. Ako se tekst pojavi prije nego što bi trebao, pritisnite gumb **Viđeni tekst** kada se titl pojavi, a zatim **Čujeni glas** kada se čuje glas koji odgovara tom titlu.

### Postavi kao standardno {#set-as-default}

Postavlja trenutačno kašnjenje i brzinu kao standardne. Pritisnite <TitleIcon name="delay_reset"/>da biste vratili i kašnjenje i brzinu na zadano.

## Kašnjenje zvuka {#audio-delay}

![Ploča kašnjenja zvuka](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Ploča kašnjenja zvuka](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Postavite kašnjenje zvuka. Umjesto da kašnjenje precizno podešavate ručno, možete koristiti i gumbe **Čujeni zvuk** i **Uočeni zvuk**. Ako se zvuk pojavi prije nego što bi trebao, pritisnite gumb **Čujeni zvuk** kada se neki zvuk čuje, a zatim **Uočeni zvuk** kada bi se taj zvuk trebao reproducirati.

<!-- markdownlint-disable MD024 -->
### Postavi kao standardno {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Postavlja trenutačno kašnjenje kao standardno. Pritisnite <TitleIcon name="delay_reset"/>da biste vratili kašnjenje na zadano.

## Video filtri {#video-filters}

![Ploča filtara](/docs/guides/video-player/filters.light.webp#light =648x585)

![Ploča filtara](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Svjetlina {#brightness}

Svjetlina videa. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Zasićenost {#saturation}

Zasićenost videa. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Kontrast {#contrast}

Kontrast videa. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Gamut {#gamma}

Gama videa. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Nijansa {#hue}

Nijansa videa. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
