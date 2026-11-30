---
title: Player sheets
titleTemplate: Video player - Guides
description: Sheets for the video player.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Player sheets {#player-sheets}

This section explains what the different sheets do.

## Subtitle tracks {#subtitle-tracks}

![Subtitle tracks sheet](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Subtitle tracks sheet](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Add external subtitles {#add-external-subtitles}

Add subtitles from a file on your device.

### Search OpenSubtitles {#search-opensubtitles}

Search [OpenSubtitles](https://www.opensubtitles.com/) for subtitles for the current episode and add one to the video, without leaving the player. No account is needed.

### <TitleIcon name="subtitle_settings"/> Subtitle settings {#subtitle-settings}

Open panel for [Subtitle settings](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Subtitle delay {#subtitle-delay}

Open panel for [Subtitle delay](/docs/guides/video-player/panels#subtitle-delay).

### Subtitle list {#subtitle-list}

Select which subtitle(s) to use. #1 denotes the primary subtitle and #2 for the secondary subtitle.

::: warning For your information
The secondary subtitle has some restrictions, such as styling being disabled. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Audio tracks {#audio-tracks}

![Audio tracks sheet](/docs/guides/video-player/audio.light.webp#light =648x194)

![Audio tracks sheet](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Add external audio {#add-external-audio}

Add audio from a file on your device.

### <TitleIcon name="delay"/> Audio delay {#audio-delay}

Open panel for [Audio delay](/docs/guides/video-player/panels#audio-delay).

### Audio list {#audio-list}

Select which audio to use, or "Off" for no audio.

## More sheet {#more-sheet}

![More sheet](/docs/guides/video-player/more.light.webp#light =648x437)

![More sheet](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Sleep timer {#sleep-timer}

Opens up a dialog to set a sleep timer. Once the timer reaches zero, the video will pause.

### <TitleIcon name="filters"/> Video filters {#video-filters}

Opens up the [Video filters](/docs/guides/video-player/panels#video-filters) panel.

### Hardware decoding mode {#hardware-decoding-mode}

Specify the hardware video decoding API that should be used if possible. See [mpv's documentation](https://mpv.io/manual/master/#options-hwdec) for more info. Possible values are as follows:
- **Auto** - Automatically select best decoder.
- **HW+** - Slightly better performance than `HW`, at the cost of not allowing some filters.
- **HW** - Uses hardware to decode video, providing better performance and battery efficiency.
- **SW** - Uses software to decode video, has less performance than `HW` but comes with better compatibility for older phones.

### Default statistics page {#default-statistics-page}

Show some statistics about mpv, for more information refer to [mpv's documentation](https://mpv.io/manual/master/#stats). The different pages show:
- **Off** - No statistics is shown.
- **Page 1** - Show usual stats
- **Page 2** - Show frame timings
- **Page 3** - Input cache stats
- **Page 4** - Active key bindings
- **Page 5** - Selected tracks info

### Custom buttons {#custom-buttons}

Here, a list of all the [Custom buttons](/docs/guides/player-settings/custom-buttons) will show up.

### Audio channels {#audio-channels}

See [Player settings](/docs/guides/player-settings/audio#audio-channels).

## Playback sheet {#playback-sheet}

![Playback sheet](/docs/guides/video-player/playback.light.webp#light =648x292)

![Playback sheet](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Speed 1.00x {#speed-1-00x}

The current speed. Change speed more precisely with the slider.

### Speed list {#speed-list}

Add or remove speeds. Press <TitleIcon name="reset"/>to reset the list.

### Enable audio pitch correction {#enable-audio-pitch-correction}

Prevents the audio from becoming high-pitched at faster speeds and low-pitched at slower speeds. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Make default speed {#make-default-speed}

Make the current speed the default speed. Press <TitleIcon name="reset"/>to reset it back to 1.00x.

## Share sheet {#share-sheet}

![Share sheet](/docs/guides/video-player/share.light.webp#light =648x162)

![Share sheet](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Set as cover {#set-as-cover}

Set the current frame as the cover of the entry.

### <TitleIcon name="share"/> Share {#share}

Share the current frame as an image.

### <TitleIcon name="share_save"/> Save {#save}

Save the current frame as an image. Images are saved in `Pictures/Nekoyomi/<anime name>/` on your phone.
