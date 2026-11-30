---
title: Gesture settings
titleTemplate: Player settings
description: Gesture settings for the video player.
---

# Gestures {#gestures}

This section deals with settings for gestures.

## Sliders {#sliders}

### Enable Volume and Brightness Gestures <Badge text="On" type="info" /> {#enable-volume-and-brightness-gestures}

Option to enable volume and brightness slider when swiping up or down on the player.

### Swap volume and brightness slider <Badge text="Off" type="info" /> {#swap-volume-and-brightness-slider}

Option to swap the sliders. Default (off) is swipe on the right side for volume and swipe on the left side for brightness.

## Seeking {#seeking}

### Enable Horizontal Seek Gesture <Badge text="On" type="info" /> {#enable-horizontal-seek-gesture}

This option toggles the horizontal seek gesture, allowing you to seek the video by swiping left or right on the player.

### Show seekbar when seeking <Badge text="Off" type="info" /> {#show-seekbar-when-seeking}

Self-explanatory.

### Default skip intro length <Badge text="85s" type="info" /> {#default-skip-intro-length}

Default intro length. Tap to change between a value between 1 and 255 seconds. Setting this value to 0 disabled the +85s button for all anime by default.

### Double tap to skip length <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Double tapping on left or right portion of the player will skip video forward or backward respectively by selected time.

### Enable precise seeking <Badge text="Off" type="info" /> {#enable-precise-seeking}

When enabled, seeking will not focus on keyframes leading to slower but more precise seeking. This may have a negative impact on performance.

### Enable AniSkip <Badge text="Off" type="info" /> {#enable-aniskip}

AniSkip is a functionality designed to automatically skip the intros and endings segments of an episode.

::: warning For your information
For AniSkip to work, the entry must be tracked with either AniList or MyAnimeList.
:::

### Enable auto skip <Badge text="Off" type="info" /> {#enable-auto-skip}

When enabled, any intros and endings will be automatically skipped.

### Enable Netflix style <Badge text="Off" type="info" /> {#enable-netflix-style}

When enabled and an intro or ending is reached, a toast will display showing the time left before it's skipped during which time the user can choose not to skip.

### Button timeout <Badge text="5s" type="info" /> {#button-timeout}

The time taken before an intro or ending is skipped when **Netflix style** is enabled.

## Press and hold {#press-and-hold}

### Hold speed <Badge text="On" type="info" /> {#hold-speed}

Press and hold the video to play at 2x speed, then drag your finger left or right to change the speed (from 0.25x to 4x). Release to go back to the normal speed.

## Double tap {#double-tap}

Change what double tapping on each region of the player does. If **Custom** is set, left will send the keycode `0x10001`, center will send the keycode `0x10002`, and right will send the keycode `0x10003`.

## Media controls {#media-controls}

Change what using media controls does. If **Custom** is set, previous will send the keycode `0x10004`, play/pause will send the keycode `0x10005`, and next will send the keycode `0x10006`.
