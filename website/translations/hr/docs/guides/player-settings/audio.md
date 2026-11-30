---
title: Postavke zvuka
titleTemplate: Postavke playera
description: Postavke zvuka za video player.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Audio {#audio}

Ovaj odjeljak obuhvaća postavke povezane sa zvukom.

## Opcije {#options}

### Preferirani jezici {#preferred-languages}

Unesite popis preferiranih jezika zvuka odvojenih zarezima. Svaki jezik unesite kao dvoslovni ili troslovni kod. Primjer: `ja,jpn`.

### Aktiviraj ispravljanje visine tona <Badge text="Uključeno" type="info" /> {#enable-audio-pitch-correction}

Sprječava da zvuk postane previsok pri većim brzinama i prenizak pri manjim brzinama. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Audio kanali <Badge text="Automatsko spremanje" type="info" /> {#audio-channels}

Određuje koji se audio kanali reproduciraju. Moguće vrijednosti su:

- **Automatsko spremanje** - Koristi raspored kanala koji preferira sustav. Ako ga nema, prisilno se koristi stereo.
- **Automatski** - Audio uređaju šalje sve što prihvaća, uz prednost izvornom rasporedu kanala zvuka.
- **Mono** - Prisiljava player da reproducira zvuk na jednom kanalu.
- **Stereo** - Prisiljava player da reproducira zvuk na dva kanala.
- **Preokrenuti stereo** - Stereo, ali sa zamijenjenim kanalima.

### Ograničenje pojačavanja glasnoće <Badge text="30" type="info" /> {#volume-boost-cap}

Ograničava koliko iznad 100 % glasnoća može ići.
