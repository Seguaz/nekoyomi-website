---
title: Nabídky přehrávače
titleTemplate: Přehrávač videa - Návody
description: Nabídky přehrávače videa.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Nabídky přehrávače {#player-sheets}

Tato sekce vysvětluje, k čemu slouží jednotlivé nabídky.

## Stopy titulků {#subtitle-tracks}

![Nabídka stop titulků](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Nabídka stop titulků](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Přidat externí titulky {#add-external-subtitles}

Přidá titulky ze souboru ve vašem zařízení.

### Hledat na OpenSubtitles {#search-opensubtitles}

Vyhledejte na [OpenSubtitles](https://www.opensubtitles.com/) titulky k aktuální epizodě a přidejte je k videu, aniž byste opustili přehrávač. Není potřeba žádný účet.

### <TitleIcon name="subtitle_settings"/> Nastavení titulků {#subtitle-settings}

Otevře panel [Nastavení titulků](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Zpoždění titulků {#subtitle-delay}

Otevře panel [Zpoždění titulků](/docs/guides/video-player/panels#subtitle-delay).

### Seznam titulků {#subtitle-list}

Vyberte, které titulky se mají použít. #1 označuje primární titulky a #2 sekundární titulky.

::: warning Pro informaci
Sekundární titulky mají určitá omezení, například vypnuté styly. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Zvukové stopy {#audio-tracks}

![Nabídka zvukových stop](/docs/guides/video-player/audio.light.webp#light =648x194)

![Nabídka zvukových stop](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Přidat externí zvukové stopy {#add-external-audio}

Přidá zvuk ze souboru ve vašem zařízení.

### <TitleIcon name="delay"/> Zpoždění zvuku {#audio-delay}

Otevře panel [Zpoždění zvuku](/docs/guides/video-player/panels#audio-delay).

### Seznam zvukových stop {#audio-list}

Vyberte, která zvuková stopa se má použít, nebo „Vypnuto“ pro přehrávání bez zvuku.

## Nabídka Více {#more-sheet}

![Nabídka Více](/docs/guides/video-player/more.light.webp#light =648x437)

![Nabídka Více](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Časovač vypnutí {#sleep-timer}

Otevře dialog pro nastavení časovače vypnutí. Jakmile časovač dosáhne nuly, video se pozastaví.

### <TitleIcon name="filters"/> Filtry videa {#video-filters}

Otevře panel [Filtry videa](/docs/guides/video-player/panels#video-filters).

### Nastavit výchozí hardwarový dekódovací režim {#hardware-decoding-mode}

Určuje rozhraní API pro hardwarové dekódování videa, které se má podle možností použít. Více informací najdete v [dokumentaci mpv](https://mpv.io/manual/master/#options-hwdec). Možné hodnoty:
- **Automaticky** - Automaticky vybere nejlepší dekodér.
- **HW+** - O něco lepší výkon než `HW`, za cenu toho, že některé filtry nebudou k dispozici.
- **HW** - K dekódování videa používá hardware, což zajišťuje lepší výkon a nižší spotřebu baterie.
- **SW** - K dekódování videa používá software, má nižší výkon než `HW`, ale nabízí lepší kompatibilitu se staršími telefony.

### Stránka výchozích statistik {#default-statistics-page}

Zobrazí statistiky mpv, více informací najdete v [dokumentaci mpv](https://mpv.io/manual/master/#stats). Jednotlivé stránky zobrazují:
- **Vypnuto** - Nezobrazují se žádné statistiky.
- **Strana 1** - Zobrazí běžné statistiky
- **Strana 2** - Zobrazí časování snímků
- **Strana 3** - Statistiky vstupní mezipaměti
- **Strana 4** - Aktivní klávesové zkratky
- **Strana 5** - Informace o vybraných stopách

### Vlastní tlačítka {#custom-buttons}

Zde se zobrazí seznam všech [vlastních tlačítek](/docs/guides/player-settings/custom-buttons).

### Zvukové kanály {#audio-channels}

Viz [Nastavení přehrávače](/docs/guides/player-settings/audio#audio-channels).

## Nabídka přehrávání {#playback-sheet}

![Nabídka přehrávání](/docs/guides/video-player/playback.light.webp#light =648x292)

![Nabídka přehrávání](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Rychlost 1.00x {#speed-1-00x}

Aktuální rychlost. Pomocí posuvníku můžete rychlost nastavit přesněji.

### Seznam rychlostí {#speed-list}

Přidejte nebo odeberte rychlosti. Stisknutím <TitleIcon name="reset"/>seznam resetujete.

### Povolit korekci výšky tónu {#enable-audio-pitch-correction}

Zabraňuje tomu, aby zvuk při vyšších rychlostech zněl příliš vysoko a při nižších rychlostech příliš hluboko. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Nastavit výchozí rychlost {#make-default-speed}

Nastaví aktuální rychlost jako výchozí. Stisknutím <TitleIcon name="reset"/>ji vrátíte na 1.00x.

## Nabídka sdílení {#share-sheet}

![Nabídka sdílení](/docs/guides/video-player/share.light.webp#light =648x162)

![Nabídka sdílení](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Nastavit jako obal {#set-as-cover}

Nastaví aktuální snímek jako obal záznamu.

### <TitleIcon name="share"/> Sdílet {#share}

Sdílí aktuální snímek jako obrázek.

### <TitleIcon name="share_save"/> Uložit {#save}

Uloží aktuální snímek jako obrázek. Obrázky se ukládají do `Pictures/Nekoyomi/<anime name>/` ve vašem telefonu.
