---
title: প্লেয়াৰৰ তলৰ পেনেল
titleTemplate: ভিডিঅ’ প্লেয়াৰ - গাইড
description: ভিডিঅ’ প্লেয়াৰৰ শ্বীটসমূহ।
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# প্লেয়াৰৰ তলৰ পেনেল {#player-sheets}

এই অংশটোত বিভিন্ন শ্বীটে কি কৰে তাক ব্যাখ্যা কৰা হৈছে।

## উপশিৰোনামাৰ ট্ৰেক {#subtitle-tracks}

![উপশিৰোনামাৰ ট্ৰেকৰ শ্বীট](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![উপশিৰোনামাৰ ট্ৰেকৰ শ্বীট](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### বাহ্যিক উপশিৰোনামা যোগ কৰক {#add-external-subtitles}

আপোনাৰ ডিভাইচত থকা এটা ফাইলৰ পৰা উপশিৰোনামা যোগ কৰক।

### OpenSubtitles-ত সন্ধান কৰক {#search-opensubtitles}

প্লেয়াৰ এৰি নোযোৱাকৈ, বৰ্তমানৰ পৰ্বটোৰ উপশিৰোনামাৰ বাবে [OpenSubtitles](https://www.opensubtitles.com/)-ত সন্ধান কৰক আৰু ভিডিঅ’টোত এটা যোগ কৰক। কোনো একাউণ্টৰ প্ৰয়োজন নাই।

### <TitleIcon name="subtitle_settings"/> উপশিৰোনামাৰ সংহতি {#subtitle-settings}

[উপশিৰোনামাৰ সংহতি](/docs/guides/video-player/panels#subtitle-settings)-ৰ পেনেল খোলে।

### <TitleIcon name="delay"/> উপশিৰোনামাৰ বিলম্ব {#subtitle-delay}

[উপশিৰোনামাৰ বিলম্ব](/docs/guides/video-player/panels#subtitle-delay)-ৰ পেনেল খোলে।

### উপশিৰোনামাৰ তালিকা {#subtitle-list}

কোনটো (বা কোনবোৰ) উপশিৰোনামা ব্যৱহাৰ কৰিব বাছনি কৰক। #1-এ প্ৰাথমিক উপশিৰোনামা আৰু #2-এ গৌণ উপশিৰোনামা বুজায়।

::: warning আপোনাৰ জ্ঞাতাৰ্থে
গৌণ উপশিৰোনামাৰ কিছুমান সীমাবদ্ধতা আছে, যেনে শৈলী প্ৰয়োগ নিষ্ক্ৰিয় থাকে। <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## শব্দৰ ট্ৰেক {#audio-tracks}

![শব্দৰ ট্ৰেকৰ শ্বীট](/docs/guides/video-player/audio.light.webp#light =648x194)

![শব্দৰ ট্ৰেকৰ শ্বীট](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### বাহ্যিক শব্দ যোগ কৰক {#add-external-audio}

আপোনাৰ ডিভাইচত থকা এটা ফাইলৰ পৰা শব্দ যোগ কৰক।

### <TitleIcon name="delay"/> শব্দৰ বিলম্ব {#audio-delay}

[শব্দৰ বিলম্ব](/docs/guides/video-player/panels#audio-delay)-ৰ পেনেল খোলে।

### শব্দৰ তালিকা {#audio-list}

কোনটো শব্দ ব্যৱহাৰ কৰিব বাছনি কৰক, বা শব্দ নিবিচাৰিলে "বন্ধ" বাছনি কৰক।

## অধিক শ্বীট {#more-sheet}

![অধিক শ্বীট](/docs/guides/video-player/more.light.webp#light =648x437)

![অধিক শ্বীট](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> টোপনিৰ টাইমাৰ {#sleep-timer}

টোপনিৰ টাইমাৰ ছেট কৰিবলৈ এটা ডায়েলগ খোলে। টাইমাৰ শূন্যত উপনীত হ’লে ভিডিঅ’টো ৰৈ যাব।

### <TitleIcon name="filters"/> ভিডিঅ’ ফিল্টাৰ {#video-filters}

[ভিডিঅ’ ফিল্টাৰ](/docs/guides/video-player/panels#video-filters) পেনেলটো খোলে।

### হাৰ্ডৱেৰ ডিক’ডিং মোড {#hardware-decoding-mode}

সম্ভৱ হ’লে ব্যৱহাৰ কৰিবলগীয়া হাৰ্ডৱেৰ ভিডিঅ’ ডিক’ডিং API নিৰ্দিষ্ট কৰক। অধিক তথ্যৰ বাবে [mpv-ৰ নথিপত্ৰ](https://mpv.io/manual/master/#options-hwdec) চাওক। সম্ভাব্য মানসমূহ এনেধৰণৰ:
- **অটো** - স্বয়ংক্ৰিয়ভাৱে আটাইতকৈ ভাল ডিক’ডাৰ বাছনি কৰে।
- **HW+** - `HW`-তকৈ অলপ ভাল কাৰ্যক্ষমতা, কিন্তু কিছুমান ফিল্টাৰ ব্যৱহাৰ কৰিব নোৱাৰি।
- **HW** - ভিডিঅ’ ডিক’ড কৰিবলৈ হাৰ্ডৱেৰ ব্যৱহাৰ কৰে, যাৰ ফলত ভাল কাৰ্যক্ষমতা আৰু বেটাৰীৰ দক্ষতা পোৱা যায়।
- **SW** - ভিডিঅ’ ডিক’ড কৰিবলৈ ছফ্টৱেৰ ব্যৱহাৰ কৰে, `HW`-তকৈ কাৰ্যক্ষমতা কম, কিন্তু পুৰণি ফোনৰ সৈতে ভালদৰে খাপ খায়।

### ডিফল্ট পৰিসংখ্যান পৃষ্ঠা {#default-statistics-page}

mpv-ৰ বিষয়ে কিছু পৰিসংখ্যা দেখুৱায়, অধিক তথ্যৰ বাবে [mpv-ৰ নথিপত্ৰ](https://mpv.io/manual/master/#stats) চাওক। বিভিন্ন পৃষ্ঠাই দেখুৱায়:
- **বন্ধ** - কোনো পৰিসংখ্যা দেখুওৱা নহয়।
- **পৃষ্ঠা 1** - সাধাৰণ পৰিসংখ্যা দেখুৱায়
- **পৃষ্ঠা 2** - ফ্ৰেমৰ সময় দেখুৱায়
- **পৃষ্ঠা 3** - ইনপুট কেছৰ পৰিসংখ্যা
- **পৃষ্ঠা 4** - সক্ৰিয় কী-বাইণ্ডসমূহ
- **পৃষ্ঠা 5** - বাছনি কৰা ট্ৰেকৰ তথ্য

### কাষ্টম বাটন {#custom-buttons}

ইয়াত সকলো [কাষ্টম বাটন](/docs/guides/player-settings/custom-buttons)-ৰ এখন তালিকা দেখা যাব।

### শব্দৰ চেনেল {#audio-channels}

[প্লেয়াৰ সংহতি](/docs/guides/player-settings/audio#audio-channels) চাওক।

## প্লেবেক শ্বীট {#playback-sheet}

![প্লেবেক শ্বীট](/docs/guides/video-player/playback.light.webp#light =648x292)

![প্লেবেক শ্বীট](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### গতি 1.00x {#speed-1-00x}

বৰ্তমানৰ গতি। স্লাইডাৰৰ সহায়ত গতি অধিক সূক্ষ্মভাৱে সলনি কৰক।

### গতিৰ তালিকা {#speed-list}

গতি যোগ কৰক বা আঁতৰাওক। তালিকাখন ৰিছেট কৰিবলৈ <TitleIcon name="reset"/>টিপক।

### শব্দৰ পিচ সংশোধন সক্ৰিয় কৰক {#enable-audio-pitch-correction}

দ্ৰুত গতিত শব্দ উচ্চ-পিচ হোৱা আৰু ধীৰ গতিত কম-পিচ হোৱা প্ৰতিৰোধ কৰে। <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### ডিফল্ট গতি স্থাপন কৰক {#make-default-speed}

বৰ্তমানৰ গতিক ডিফল্ট গতি হিচাপে ছেট কৰে। ইয়াক পুনৰ 1.00x-লৈ ৰিছেট কৰিবলৈ <TitleIcon name="reset"/>টিপক।

## শ্বেয়াৰ শ্বীট {#share-sheet}

![শ্বেয়াৰ শ্বীট](/docs/guides/video-player/share.light.webp#light =648x162)

![শ্বেয়াৰ শ্বীট](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> কভাৰ হিচাপে নিৰ্ধাৰণ কৰক {#set-as-cover}

বৰ্তমানৰ ফ্ৰেমটো এণ্ট্ৰিটোৰ বেটুপাত হিচাপে ছেট কৰে।

### <TitleIcon name="share"/> শ্বেয়াৰ কৰক {#share}

বৰ্তমানৰ ফ্ৰেমটো এখন ছবি হিচাপে শ্বেয়াৰ কৰে।

### <TitleIcon name="share_save"/> সংৰক্ষণ কৰক {#save}

বৰ্তমানৰ ফ্ৰেমটো এখন ছবি হিচাপে সংৰক্ষণ কৰে। ছবিবোৰ আপোনাৰ ফোনৰ `Pictures/Nekoyomi/<anime name>/`-ত সংৰক্ষণ কৰা হয়।
