---
title: Postavke dekodera
titleTemplate: Postavke playera
description: Postavke dekodera za video player.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Dekoder {#decoder}

Ovaj odjeljak obuhvaća postavke dekodiranja i iscrtavanja.

## Opcije {#options}

### Pokušaj hardversko dekodiranje <Badge text="Uključeno" type="info" /> {#try-hardware-decoding}

Uključite za korištenje bilo kojeg hardverskog dekodera, ako je dostupan.

### Aktiviraj gpu-next <Badge text="Isključeno" type="info" /> {#enable-gpu-next}

Uključite za korištenje gpu-next. Isključite ako video postane ljubičast. <MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### Uklanjanje artefakata <Badge text="Ništa" type="info" /> {#debanding}

Ovisno o modelu telefona, mpv ponekad ne može reproducirati videozapise s određenim kodecima (uglavnom h.264 10bit) pa umjesto toga prikazuje crni zaslon. Ako ste naišli na ovaj problem, upotrijebite jednu od ovih opcija.
- **Ništa** - Bez uklanjanja artefakata, video se reproducira kakav jest.
- **CPU** - Za uklanjanje artefakata koristi procesor. Kao nuspojavu pretvara video u 8-bitne boje. Ovo je najsporija opcija, ali radi na većini uređaja.
- **GPU** - Za uklanjanje artefakata koristi hardversko ubrzanje. Brža opcija, ali možda nije kompatibilna sa svim uređajima.

### Koristi YUV420P format piksela <Badge text="Uključeno" type="info" /> {#use-yuv420p-pixel-format}

Pogledajte opis opcije.

### Smanji kidanje slike (eksperimentalno) <Badge text="Isključeno" type="info" /> {#reduce-screen-tearing}

Usklađuje reprodukciju s frekvencijom osvježavanja zaslona i interpolira sličice kako bi se smanjilo kidanje slike.
Možda neće ukloniti kidanje na svakom uređaju i može trošiti više baterije.
