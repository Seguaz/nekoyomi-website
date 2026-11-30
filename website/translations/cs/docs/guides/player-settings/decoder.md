---
title: Nastavení dekódovače
titleTemplate: Nastavení přehrávače
description: Nastavení dekódovače přehrávače videa.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Dekódovač {#decoder}

Tato sekce se zabývá nastaveními dekódování a vykreslování.

## Možnosti {#options}

### Zkuste hardwarové dekódování <Badge text="Zapnuto" type="info" /> {#try-hardware-decoding}

Zapněte, chcete-li používat jakýkoli hardwarový dekodér, pokud je k dispozici.

### Povolit gpu-next <Badge text="Vypnuto" type="info" /> {#enable-gpu-next}

Zapněte, chcete-li používat gpu-next. Pokud video zfialoví, vypněte ho. <MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### Debandování <Badge text="Žádné" type="info" /> {#debanding}

V závislosti na modelu telefonu mpv někdy nedokáže přehrát videa s určitými kodeky (většinou h.264 10bit) a místo nich zobrazí černou obrazovku. Pokud jste se s tímto problémem setkali, použijte jednu z těchto možností.
- **Žádné** - Bez debandingu, video se přehraje tak, jak je.
- **Procesor** - K debandingu použije procesor. Vedlejším účinkem je také převod videa na 8bitové barvy. Jde o nejpomalejší možnost, ale funguje na většině zařízení.
- **Grafická karta** - K debandingu použije hardwarovou akceleraci. Rychlejší možnost, která ale nemusí být kompatibilní se všemi zařízeními.

### Použít YUV420P formát pixelů <Badge text="Zapnuto" type="info" /> {#use-yuv420p-pixel-format}

Viz popis možnosti.

### Omezit trhání obrazu (experimentální) <Badge text="Vypnuto" type="info" /> {#reduce-screen-tearing}

Synchronizuje přehrávání s obnovovací frekvencí displeje a interpoluje snímky, aby omezil trhání obrazu.
Nemusí odstranit trhání na každém zařízení a může zvýšit spotřebu baterie.
