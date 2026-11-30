---
title: Panely přehrávače
titleTemplate: Přehrávač videa - Návody
description: Panely přehrávače videa.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Panely přehrávače {#player-panels}

Tato sekce vysvětluje, k čemu slouží jednotlivé panely.

## Nastavení titulků {#subtitle-settings}

### Nastavení typografie titulků {#subtitle-typography-settings}

Nastavení pro změnu stylu titulků.

![Panel nastavení typografie titulků](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Panel nastavení typografie titulků](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Přepnout tučné písmo {#toggle-bold}

Zapne nebo vypne tučné písmo. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Přepnout kurzívu {#toggle-italic}

Zapne nebo vypne kurzívu. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Zarovnání titulků {#subtitle-justification}

Jak se zarovnávají víceřádkové titulky. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - Zarovnání vlevo
* <TitleIcon name="justify_center"/> - Zarovnání na střed
* <TitleIcon name="justify_right"/> - Zarovnání vpravo
* Nic nevybráno - Automatické zarovnání

#### <TitleIcon name="typography_clear"/> Resetovat {#reset}

Resetuje všechna nastavení typografie titulků.

#### <TitleIcon name="font_family"/> Rodina písma {#font-family}

Výběr rodiny písma. Na výběr je „Sans Serif“ (výchozí) a všechna písma umístěná v podadresáři `mpv-config/fonts` vašeho [umístění úložiště](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Velikost písma {#font-size}

Výběr velikosti písma. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Styl okraje {#border-style}

Styl okraje titulků. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Velikost okraje {#border-size}

Velikost okraje titulků. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Posun stínu {#shadow-offset}

Posunutí stínu titulků. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Nastavení barev titulků {#subtitle-colors-settings}

Nastavení pro změnu barvy titulků.

![Panel nastavení barev titulků](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Panel nastavení barev titulků](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Chcete-li změnit barvu, nejprve vyberte jednu ze tří vlastností, jejíž barvu chcete změnit, a poté barvu upravte pomocí posuvníků. Vlastnosti jsou následující:

* <TitleIcon name="font_color"/>- Barva textu. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- Barva pozadí/obrysu. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- Barva stínu textu. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Resetovat {#reset-1}

Resetuje barvy textu.

### Různá nastavení titulků {#subtitle-miscellaneous-settings}

![Panel různých nastavení titulků](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Panel různých nastavení titulků](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### Přepsat ASS/SSA titulky {#override-ass-ssa-subtitles}

Přepínač, který určuje, zda se mají upravovat styly titulků ass/ssa. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Měřítko titulků {#subtitle-scale}

Změna měřítka titulků. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Pozice titulků {#subtitle-position}

Svislá pozice titulků. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Zpoždění titulků {#subtitle-delay}

![Panel zpoždění titulků](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Panel zpoždění titulků](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Nastavení zpoždění titulků. Klepnutím na rozbalovací nabídku nastavíte zpoždění pro primární, sekundární nebo oboje titulky. Rychlost titulků lze nastavit pouze pro primární titulky. Místo ručního dolaďování zpoždění můžete také použít tlačítka **Hlas slyšen** a **Text viděn**. Pokud se text objeví dříve, než by měl, stiskněte tlačítko **Text viděn** ve chvíli, kdy se titulek objeví, a poté **Hlas slyšen**, když uslyšíte hlas odpovídající danému titulku.

### Nastavit jako výchozí {#set-as-default}

Nastaví aktuální zpoždění a rychlost jako výchozí. Stisknutím <TitleIcon name="delay_reset"/>resetujete zpoždění i rychlost.

## Zpoždění zvuku {#audio-delay}

![Panel zpoždění zvuku](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Panel zpoždění zvuku](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Nastavení zpoždění zvuku. Místo ručního dolaďování zpoždění můžete také použít **Zvuk slyšen** a **Zvuk zaznamenán**. Pokud se zvuk ozve dříve, než by měl, stiskněte tlačítko **Zvuk slyšen**, když nějaký zvuk uslyšíte, a poté **Zvuk zaznamenán** ve chvíli, kdy by se měl daný zvuk přehrát.

<!-- markdownlint-disable MD024 -->
### Nastavit jako výchozí {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Nastaví aktuální zpoždění jako výchozí. Stisknutím <TitleIcon name="delay_reset"/>zpoždění resetujete.

## Filtry videa {#video-filters}

![Panel filtrů](/docs/guides/video-player/filters.light.webp#light =648x585)

![Panel filtrů](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Jas {#brightness}

Jas videa. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Saturace {#saturation}

Saturace videa. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Kontrast {#contrast}

Kontrast videa. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Gamma {#gamma}

Gamma videa. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Odstín {#hue}

Odstín videa. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
