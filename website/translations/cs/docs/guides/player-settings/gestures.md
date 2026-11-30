---
title: Nastavení gest
titleTemplate: Nastavení přehrávače
description: Nastavení gest přehrávače videa.
---

# Gesta {#gestures}

Tato sekce se zabývá nastaveními gest.

## Posuvníky {#sliders}

### Přepnutí gest pro hlasitost a jas <Badge text="Zapnuto" type="info" /> {#enable-volume-and-brightness-gestures}

Možnost zapnout posuvník hlasitosti a jasu při přejetí nahoru nebo dolů po přehrávači.

### Vyměnit posuvník hlasitosti a jasu <Badge text="Vypnuto" type="info" /> {#swap-volume-and-brightness-slider}

Možnost prohodit posuvníky. Ve výchozím nastavení (vypnuto) se hlasitost ovládá přejetím po pravé straně a jas přejetím po levé straně.

## Vyhledávání {#seeking}

### Přepnutí gesta pro horizontální posun <Badge text="Zapnuto" type="info" /> {#enable-horizontal-seek-gesture}

Tato možnost zapíná a vypíná gesto vodorovného přetáčení, díky kterému můžete video přetáčet přejetím doleva nebo doprava po přehrávači.

### Zobrazit vyhledávací lištu při vyhledávání <Badge text="Vypnuto" type="info" /> {#show-seekbar-when-seeking}

Vysvětluje se samo.

### Výchozí délka přeskakování intra <Badge text="85s" type="info" /> {#default-skip-intro-length}

Výchozí délka intra. Klepnutím ji změníte na hodnotu od 1 do 255 sekund. Nastavením hodnoty 0 se ve výchozím stavu vypne tlačítko +85s pro všechna anime.

### Délka přeskočení při dvojkliku <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Dvojitým klepnutím na levou nebo pravou část přehrávače přetočíte video o zvolený čas dozadu nebo dopředu.

### Povolit přesné vyhledávání <Badge text="Vypnuto" type="info" /> {#enable-precise-seeking}

Je-li zapnuto, přetáčení se nebude zaměřovat na klíčové snímky, takže bude pomalejší, ale přesnější. Může to mít negativní dopad na výkon.

### Zapnout AniSkip <Badge text="Vypnuto" type="info" /> {#enable-aniskip}

AniSkip je funkce, která automaticky přeskakuje úvodní a závěrečné části epizody.

::: warning Pro informaci
Aby AniSkip fungoval, musí být záznam sledován přes AniList nebo MyAnimeList.
:::

### Zapnout automatické přeskakování <Badge text="Vypnuto" type="info" /> {#enable-auto-skip}

Je-li zapnuto, všechny úvodní a závěrečné znělky se automaticky přeskočí.

### Zapnout styl Netflixu <Badge text="Vypnuto" type="info" /> {#enable-netflix-style}

Je-li zapnuto a přehrávání dojde k úvodní nebo závěrečné znělce, zobrazí se oznámení se zbývajícím časem do přeskočení. Během této doby se uživatel může rozhodnout, že znělku nepřeskočí.

### Časový limit tlačítka <Badge text="5s" type="info" /> {#button-timeout}

Doba, po které se úvodní nebo závěrečná znělka přeskočí, když je zapnutý **styl Netflixu**.

## Stisknutí a podržení {#press-and-hold}

### Rychlost při podržení <Badge text="Zapnuto" type="info" /> {#hold-speed}

Stisknutím a podržením videa ho přehrajete rychlostí 2x. Posunutím prstu doleva nebo doprava pak rychlost změníte (od 0,25x do 4x). Po uvolnění se vrátíte k normální rychlosti.

## Dvojité kliknutí {#double-tap}

Změňte, co dělá dvojité klepnutí na jednotlivé oblasti přehrávače. Pokud je nastaveno **Vlastní**, levá strana odešle kód klávesy `0x10001`, střed odešle kód klávesy `0x10002` a pravá strana odešle kód klávesy `0x10003`.

## Ovládání médií {#media-controls}

Změňte, co dělají ovládací prvky médií. Pokud je nastaveno **Vlastní**, tlačítko předchozí odešle kód klávesy `0x10004`, přehrát/pozastavit odešle kód klávesy `0x10005` a další odešle kód klávesy `0x10006`.
