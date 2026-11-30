---
title: Oynatıcı panelleri
titleTemplate: Video oynatıcı - Kılavuzlar
description: Video oynatıcının panelleri.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Oynatıcı panelleri {#player-panels}

Bu bölüm, farklı panellerin ne işe yaradığını açıklar.

## Alt yazı ayarları {#subtitle-settings}

### Alt yazı tipografi ayarları {#subtitle-typography-settings}

Alt yazıların stilini değiştirmeye yönelik ayarlar.

![Alt yazı tipografi ayarları paneli](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Alt yazı tipografi ayarları paneli](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Kalın yazıyı aç/kapat {#toggle-bold}

Kalın yazıyı açar/kapatır. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> İtalik yazıyı aç/kapat {#toggle-italic}

İtalik yazıyı açar/kapatır. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Alt yazı hizalaması {#subtitle-justification}

Çok satırlı alt yazıların nasıl hizalanacağı. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - Sola hizalama
* <TitleIcon name="justify_center"/> - Ortaya hizalama
* <TitleIcon name="justify_right"/> - Sağa hizalama
* Hiçbiri seçili değil - Otomatik hizalama

#### <TitleIcon name="typography_clear"/> Sıfırla {#reset}

Tüm alt yazı tipografi ayarlarını sıfırlar.

#### <TitleIcon name="font_family"/> Yazı tipi ailesi {#font-family}

Yazı tipi ailesini seçin. Seçenekler arasında "Sans Serif" (varsayılan) ve [Depolama konumunuzdaki](/docs/faq/storage#storage-location) `mpv-config/fonts` alt dizinine yerleştirilen tüm yazı tipleri bulunur. <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Yazı tipi boyutu {#font-size}

Yazı tipi boyutunu seçin. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Sınır şekli {#border-style}

Alt yazıların kenarlık stili. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Kenar boyutu {#border-size}

Alt yazıların kenarlık boyutu. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Gölge uzaklığı {#shadow-offset}

Alt yazı gölgesinin kayma miktarı. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Alt yazı renk ayarları {#subtitle-colors-settings}

Alt yazıların rengini değiştirmeye yönelik ayarlar.

![Alt yazı renk ayarları paneli](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Alt yazı renk ayarları paneli](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Bir rengi değiştirmek için önce rengini değiştirmek istediğiniz üç özellikten birini seçin, ardından rengi değiştirmek için kaydırıcıları kullanın. Özellikler şunlardır:

* <TitleIcon name="font_color"/>- Metin rengi. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- Arka plan/dış hat rengi. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- Metin gölgesi rengi. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Sıfırla {#reset-1}

Metin renklerini sıfırlar.

### Alt yazı diğer ayarları {#subtitle-miscellaneous-settings}

![Alt yazı diğer ayarları paneli](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Alt yazı diğer ayarları paneli](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### ASS/SSA alt yazılarını geçersiz kıl {#override-ass-ssa-subtitles}

ASS/SSA alt yazılarına stil uygulanıp uygulanmayacağını belirleyen anahtar. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Alt yazı boyutu {#subtitle-scale}

Alt yazılara ölçeklendirme ekler. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Alt yazı konumu {#subtitle-position}

Alt yazıların dikey konumu. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Alt yazı gecikmesi {#subtitle-delay}

![Alt yazı gecikmesi paneli](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Alt yazı gecikmesi paneli](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Alt yazı(ların) gecikmesini ayarlayın. Gecikmeyi birincil, ikincil veya her iki alt yazı için ayarlamak üzere açılır menüye dokunun. Alt yazı hızının yalnızca birincil alt yazı için ayarlanabileceğini unutmayın. Gecikmeyi elle ince ayar yapmaya çalışmak yerine **Duyulan ses** ve **Görülen metin** butonlarını da kullanabilirsiniz. Metin olması gerekenden önce görünüyorsa, alt yazı göründüğünde **Görülen metin** butonuna, ardından o alt yazının sesi duyulduğunda **Duyulan ses** butonuna basın.

### Varsayılan olarak ayarla {#set-as-default}

Geçerli gecikmeyi ve hızı varsayılan olarak ayarlar. Hem gecikmeyi hem de hızı sıfırlamak için <TitleIcon name="delay_reset"/>simgesine basın.

## Ses gecikmesi {#audio-delay}

![Ses gecikmesi paneli](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Ses gecikmesi paneli](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Ses gecikmesini ayarlayın. Gecikmeyi elle ince ayar yapmaya çalışmak yerine **Duyulan ses** ve **Algılanan ses** butonlarını da kullanabilirsiniz. Ses olması gerekenden önce geliyorsa, bir ses duyulduğunda **Duyulan ses** butonuna, ardından o sesin çalınması gereken anda **Algılanan ses** butonuna basın.

<!-- markdownlint-disable MD024 -->
### Varsayılan olarak ayarla {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Geçerli gecikmeyi varsayılan olarak ayarlar. Gecikmeyi sıfırlamak için <TitleIcon name="delay_reset"/>simgesine basın.

## Video filtreleri {#video-filters}

![Filtreler paneli](/docs/guides/video-player/filters.light.webp#light =648x585)

![Filtreler paneli](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Parlaklık {#brightness}

Video parlaklığı. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Doygunluk {#saturation}

Video doygunluğu. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Kontrast {#contrast}

Video kontrastı. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Gama {#gamma}

Video gaması. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Ton {#hue}

Video tonu. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
