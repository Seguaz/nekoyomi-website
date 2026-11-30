---
title: Video player
titleTemplate: Vodiči
description: Informacije o video playeru.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Video player {#video-player}

Ovaj odjeljak objašnjava čemu služi svaki gumb u playeru, kao i druge značajke. Gumbi su objašnjeni slijeva nadesno, a zatim odozgo prema dolje.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## Gornji dio {#top-section}

### <TitleIcon name="back_arrow"/> Strelica natrag {#back-arrow}

Izlaz iz playera.

### Naslov i tekst epizode {#title-and-episode-text}

Gornji tekst je naziv animea, a donji tekst je naziv epizode. Dodirnite da biste otvorili popis epizoda kao skočni prozor u playeru.

### <TitleIcon name="autoplay"/> Automatska reprodukcija {#autoplay}

Kada je uključeno, sljedeća epizoda automatski se počinje reproducirati kada video završi.

### <TitleIcon name="subtitle_tracks"/> Titlovi {#subtitles}

Pritisnite da biste otvorili list [Titlovi](/docs/guides/video-player/sheets#subtitle-tracks). Dugo pritisnite da biste otvorili ploču [Postavke titlova](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="audio_tracks"/> Audio {#audio}

Pritisnite da biste otvorili list [Audio](/docs/guides/video-player/sheets#audio-tracks). Dugo pritisnite da biste otvorili ploču [Kašnjenje zvuka](/docs/guides/video-player/panels#audio-delay).

### <TitleIcon name="video_tracks"/> Popis videa {#video-list}

Otvara list za odabir kvalitete videa. Ovaj gumb ne postoji za lokalni izvor.

### <TitleIcon name="overflow"/> Više postavki playera {#more-player-settings}

Pritisnite da biste otvorili list [Više](/docs/guides/video-player/sheets#more-sheet).

### Automatska reprodukcija je deaktivirana {#auto-play-is-off}

Ovdje se prikazuju dodatne poruke, poput stanja [automatske reprodukcije](/docs/guides/video-player/#autoplay), trenutačnog [načina prikaza](/docs/guides/video-player/#cycle-view-mode) i [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text).

## Srednji dio {#middle-section}

### <TitleIcon name="previous"/> Prethodna epizoda {#skip-previous}

Prelazak na prethodnu epizodu s popisa epizoda.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> Reprodukcija / Pauza {#play-pause}

Prebacivanje između reprodukcije i pauziranja videa.

### <TitleIcon name="next"/> Sljedeća epizoda {#skip-next}

Prelazak na sljedeću epizodu s popisa epizoda.

## Donji dio {#bottom-section}

### <TitleIcon name="lock"/> Zaključaj player {#lock-player}

Pritisnite da biste zaključali player. Dok je zaključan, s playerom nije moguće upravljati; umjesto toga ponovno se prikazuje samo ikona lokota, koja otključava player kada je pritisnete.

### <TitleIcon name="rotate"/> Okreni player {#rotate-player}

Pritisnite da biste okrenuli player između položenog i uspravnog položaja.

### Brzina reprodukcije 1,00x {#_1-00x-playback-speed}

Pritisnite da biste povećali brzinu reprodukcije u koracima od 0,25x. Dugo pritisnite da biste otvorili [list reprodukcije](/docs/guides/video-player/sheets#playback-sheet).

### <TitleIcon name="chapters"/> Poglavlje {#chapter}

Prikazuje vremensku oznaku početka trenutačnog poglavlja i njegov naziv. Pritisnite da biste otvorili list dostupnih poglavlja, a zatim pritisnite poglavlje da biste premotali do njega.

::: warning Imajte na umu
Ovo se prikazuje samo ako video sadrži poglavlja.
:::

### +85 s {#_85-s}

Prikazuje primarni [prilagođeni gumb](/docs/guides/player-settings/custom-buttons), ako je postavljen.

### <TitleIcon name="pip"/> Slika-u-slici {#picture-in-picture}

Pritisnite da biste uključili način slika-u-slici.

::: warning Imajte na umu
Ovaj se gumb prikazuje samo ako vaš uređaj podržava način slika-u-slici i ako je opcija **Aktiviraj korištenje modusa slika-u-slici** uključena u <nav to="internal-player">
:::

### <TitleIcon name="aspect_ratio"/> Promjena načina prikaza {#cycle-view-mode}

Izmjenjuje različite načine prikaza. Moguće vrijednosti su:
- **Prilagođeno na veličinu ekrana** - Pokušava najbolje prikazati video, čuvajući i omjer slike i svaki dio videa. Oko videa se mogu pojaviti crne trake.
- **Odrezano na veličinu ekrana** - Obrezuje video tako da zauzme cijeli zaslon. Uklanja crne trake i čuva omjer slike, ali neki dijelovi videa mogu biti odrezani.
- **Rastegnuto na veličinu ekrana** - Rasteže video tako da zauzme cijeli zaslon. Uklanja crne trake i čuva svaki dio videa, ali omjer slike može se promijeniti.

## Ostalo {#other}

### Dugi pritisak {#long-press}

Ako je opcija **Brzina pri držanju** uključena u <nav to="gestures">, pritisnite i držite player (bilo gdje osim na gumbu) za reprodukciju brzinom 2x.
Ne podižući prst, povucite lijevo ili desno da biste promijenili brzinu, od 0.25x do 4x. Otpustite za povratak na normalnu brzinu.

### Pritisak s dva prsta {#two-finger-press}

Pritisnite player s dva prsta da biste otvorili [list dijeljenja](/docs/guides/video-player/sheets#share-sheet), na kojem možete spremiti ili podijeliti snimku zaslona trenutačnog kadra.

### Vodoravno povlačenje {#horizontal-swiping}

Ako je opcija **Aktiviraj geste za vodoravno prematanje** uključena u <nav to="gestures">, povlačenjem prstom lijevo/desno premotava se video.

### Okomito povlačenje {#vertical-swiping}

Ako je opcija **Aktiviraj geste za glasnoću i svjetlinu** uključena u <nav to="gestures">, povlačenjem prstom gore/dolje po desnom dijelu playera podešava se glasnoća, a povlačenjem gore/dolje po lijevom dijelu svjetlina.
