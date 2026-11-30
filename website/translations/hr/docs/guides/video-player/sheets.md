---
title: Listovi playera
titleTemplate: Video player - Vodiči
description: Listovi video playera.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Listovi playera {#player-sheets}

Ovaj odjeljak objašnjava čemu služe različiti listovi.

## Zapisi titlova {#subtitle-tracks}

![List zapisa titlova](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![List zapisa titlova](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Dodaj eksterne titlove {#add-external-subtitles}

Dodajte titlove iz datoteke na svom uređaju.

### Pretraži OpenSubtitles {#search-opensubtitles}

Pretražite [OpenSubtitles](https://www.opensubtitles.com/) za titlove trenutačne epizode i dodajte jedan u video, bez napuštanja playera. Račun nije potreban.

### <TitleIcon name="subtitle_settings"/> Postavke titlova {#subtitle-settings}

Otvara ploču [Postavke titlova](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Kašnjenje titlova {#subtitle-delay}

Otvara ploču [Kašnjenje titlova](/docs/guides/video-player/panels#subtitle-delay).

### Popis titlova {#subtitle-list}

Odaberite koje titlove želite koristiti. #1 označava primarne titlove, a #2 sekundarne titlove.

::: warning Imajte na umu
Sekundarni titlovi imaju neka ograničenja, primjerice isključeno oblikovanje stila. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Audio zapisi {#audio-tracks}

![List audio zapisa](/docs/guides/video-player/audio.light.webp#light =648x194)

![List audio zapisa](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Dodaj vanjske audio snimke {#add-external-audio}

Dodajte zvuk iz datoteke na svom uređaju.

### <TitleIcon name="delay"/> Kašnjenje zvuka {#audio-delay}

Otvara ploču [Kašnjenje zvuka](/docs/guides/video-player/panels#audio-delay).

### Popis zvučnih zapisa {#audio-list}

Odaberite koji zvučni zapis želite koristiti ili "Isključeno" za reprodukciju bez zvuka.

## List Više {#more-sheet}

![List Više](/docs/guides/video-player/more.light.webp#light =648x437)

![List Više](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Timer odbrojavanja {#sleep-timer}

Otvara dijalog za postavljanje timera za spavanje. Kada timer dođe do nule, video se pauzira.

### <TitleIcon name="filters"/> Video filtri {#video-filters}

Otvara ploču [Video filtri](/docs/guides/video-player/panels#video-filters).

### Modus hardverskog dekodiranja {#hardware-decoding-mode}

Odredite koji će se API za hardversko dekodiranje videa koristiti ako je moguće. Više informacija potražite u [dokumentaciji mpv-a](https://mpv.io/manual/master/#options-hwdec). Moguće vrijednosti su:
- **Automatski** - Automatski odabire najbolji dekoder.
- **HW+** - Nešto bolje performanse od `HW`, ali uz cijenu da neki filtri nisu dopušteni.
- **HW** - Za dekodiranje videa koristi hardver, što pruža bolje performanse i manju potrošnju baterije.
- **SW** - Za dekodiranje videa koristi softver; ima slabije performanse od `HW`, ali bolju kompatibilnost sa starijim telefonima.

### Standardna stranica statistike {#default-statistics-page}

Prikazuje statistiku o mpv-u; više informacija potražite u [dokumentaciji mpv-a](https://mpv.io/manual/master/#stats). Različite stranice prikazuju:
- **Isključeno** - Statistika se ne prikazuje.
- **Stranica 1** - Prikazuje uobičajenu statistiku
- **Stranica 2** - Prikazuje vremena sličica
- **Stranica 3** - Statistika ulazne predmemorije
- **Stranica 4** - Aktivni tipkovnički prečaci
- **Stranica 5** - Podaci o odabranim zapisima

### Prilagođeni gumbi {#custom-buttons}

Ovdje se prikazuje popis svih [prilagođenih gumba](/docs/guides/player-settings/custom-buttons).

### Audio kanali {#audio-channels}

Pogledajte [Postavke playera](/docs/guides/player-settings/audio#audio-channels).

## List reprodukcije {#playback-sheet}

![List reprodukcije](/docs/guides/video-player/playback.light.webp#light =648x292)

![List reprodukcije](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Brzina 1.00x {#speed-1-00x}

Trenutačna brzina. Pomoću klizača brzinu možete promijeniti preciznije.

### Popis brzina {#speed-list}

Dodajte ili uklonite brzine. Pritisnite <TitleIcon name="reset"/>da biste vratili popis na zadano.

### Aktiviraj ispravljanje visine tona {#enable-audio-pitch-correction}

Sprječava da zvuk postane previsok pri većim brzinama i prenizak pri manjim brzinama. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Postavi kao standardnu brzinu {#make-default-speed}

Postavlja trenutačnu brzinu kao standardnu. Pritisnite <TitleIcon name="reset"/>da biste je vratili na 1.00x.

## List dijeljenja {#share-sheet}

![List dijeljenja](/docs/guides/video-player/share.light.webp#light =648x162)

![List dijeljenja](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Postavi kao naslovnicu {#set-as-cover}

Postavlja trenutačni kadar kao naslovnicu unosa.

### <TitleIcon name="share"/> Dijeli {#share}

Dijeli trenutačni kadar kao sliku.

### <TitleIcon name="share_save"/> Spremi {#save}

Sprema trenutačni kadar kao sliku. Slike se spremaju u `Pictures/Nekoyomi/<anime name>/` na vašem telefonu.
