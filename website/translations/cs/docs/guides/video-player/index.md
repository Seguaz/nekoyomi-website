---
title: Přehrávač videa
titleTemplate: Návody
description: Informace o přehrávači videa.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Přehrávač videa {#video-player}

Tato sekce vysvětluje, co dělá každé tlačítko v přehrávači, a popisuje i další funkce. Tlačítka jsou popsána zleva doprava a shora dolů.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## Horní část {#top-section}

### <TitleIcon name="back_arrow"/> Šipka zpět {#back-arrow}

Ukončí přehrávač.

### Název a text epizody {#title-and-episode-text}

Horní text je název anime a spodní text je název epizody. Klepnutím otevřete seznam epizod jako vyskakovací okno v přehrávači.

### <TitleIcon name="autoplay"/> Automatické přehrávání {#autoplay}

Je-li zapnuto, po skončení videa se automaticky začne přehrávat další epizoda.

### <TitleIcon name="subtitle_tracks"/> Titulky {#subtitles}

Stisknutím otevřete nabídku [Titulky](/docs/guides/video-player/sheets#subtitle-tracks). Dlouhým stisknutím otevřete panel [Nastavení titulků](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="audio_tracks"/> Zvuk {#audio}

Stisknutím otevřete nabídku [Zvuk](/docs/guides/video-player/sheets#audio-tracks). Dlouhým stisknutím otevřete panel [Zpoždění zvuku](/docs/guides/video-player/panels#audio-delay).

### <TitleIcon name="video_tracks"/> Seznam videí {#video-list}

Otevře nabídku pro výběr kvality videa. U lokálního zdroje toto tlačítko není.

### <TitleIcon name="overflow"/> Další nastavení přehrávače {#more-player-settings}

Stisknutím otevřete nabídku [Více](/docs/guides/video-player/sheets#more-sheet).

### Automatické přehrávání je vypnuté {#auto-play-is-off}

Zde se zobrazují další zprávy, například stav [automatického přehrávání](/docs/guides/video-player/#autoplay), aktuální [režim zobrazení](/docs/guides/video-player/#cycle-view-mode) a [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text).

## Prostřední část {#middle-section}

### <TitleIcon name="previous"/> Přeskočit na předchozí {#skip-previous}

Přejde na předchozí epizodu v seznamu epizod.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> Přehrát / Pozastavit {#play-pause}

Přepíná mezi přehráváním a pozastavením videa.

### <TitleIcon name="next"/> Přeskočit na další {#skip-next}

Přejde na další epizodu v seznamu epizod.

## Spodní část {#bottom-section}

### <TitleIcon name="lock"/> Zamknout přehrávač {#lock-player}

Stisknutím přehrávač zamknete. V zamčeném stavu s přehrávačem nelze pracovat, místo toho se znovu zobrazí jen ikona zámku, která po stisknutí přehrávač odemkne.

### <TitleIcon name="rotate"/> Otočit přehrávač {#rotate-player}

Stisknutím přepnete přehrávač mezi režimem na šířku a na výšku.

### Rychlost přehrávání 1,00x {#_1-00x-playback-speed}

Stisknutím zvýšíte rychlost přehrávání o 0,25x. Dlouhým stisknutím otevřete nabídku [Přehrávání](/docs/guides/video-player/sheets#playback-sheet).

### <TitleIcon name="chapters"/> Kapitola {#chapter}

Zobrazuje časovou značku začátku aktuální kapitoly a její název. Stisknutím otevřete nabídku dostupných kapitol. Stisknutím kapitoly na ni přetočíte.

::: warning Pro informaci
Zobrazí se pouze v případě, že video obsahuje kapitoly.
:::

### +85 s {#_85-s}

Zobrazuje primární [vlastní tlačítko](/docs/guides/player-settings/custom-buttons), pokud je nastavené.

### <TitleIcon name="pip"/> Miniokno {#picture-in-picture}

Stisknutím zapnete režim obrazu v obraze.

::: warning Pro informaci
Toto tlačítko se zobrazí pouze v případě, že vaše zařízení podporuje PiP a v <nav to="internal-player"> je zapnutá možnost **Povolit použití režimu PiP**
:::

### <TitleIcon name="aspect_ratio"/> Přepínání režimu zobrazení {#cycle-view-mode}

Přepíná mezi různými režimy zobrazení. Možné hodnoty:
- **Přizpůsobit obraz obrazovce** - Pokusí se video zobrazit co nejlépe se zachováním poměru stran i všech částí videa. Kolem videa se mohou objevit černé pruhy.
- **Oříznuto na obrazovku** - Ořízne video tak, aby zabíralo celou obrazovku. Odstraní všechny černé pruhy a zachová poměr stran, ale některé části videa mohou být oříznuty.
- **Roztaženo na obrazovku** - Roztáhne video tak, aby zabíralo celou obrazovku. Odstraní všechny černé pruhy a zachová všechny části videa, ale poměr stran se může změnit.

## Ostatní {#other}

### Dlouhé stisknutí {#long-press}

Pokud je v <nav to="gestures"> zapnutá možnost **Rychlost při podržení**, stiskněte a podržte přehrávač (kdekoli mimo tlačítka) a video se přehraje rychlostí 2x.
Bez zvednutí prstu ho posuňte doleva nebo doprava a změníte rychlost, od 0,25x až do 4x. Po uvolnění se vrátíte k normální rychlosti.

### Stisknutí dvěma prsty {#two-finger-press}

Stisknutím přehrávače dvěma prsty otevřete nabídku [sdílení](/docs/guides/video-player/sheets#share-sheet), kde můžete uložit nebo sdílet snímek aktuálního záběru.

### Vodorovné přejetí {#horizontal-swiping}

Pokud je v <nav to="gestures"> zapnutá možnost **Přepnutí gesta pro horizontální posun**, přejetím doleva/doprava budete video přetáčet.

### Svislé přejetí {#vertical-swiping}

Pokud je v <nav to="gestures"> zapnutá možnost **Přepnutí gest pro hlasitost a jas**, přejetím nahoru/dolů po pravé části přehrávače upravíte hlasitost a přejetím nahoru/dolů po levé části upravíte jas.
