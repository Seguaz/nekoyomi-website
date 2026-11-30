---
title: Oynatıcı alt sayfaları
titleTemplate: Video oynatıcı - Kılavuzlar
description: Video oynatıcının alt sayfaları.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Oynatıcı alt sayfaları {#player-sheets}

Bu bölüm, farklı alt sayfaların ne işe yaradığını açıklar.

## Alt yazı parçaları {#subtitle-tracks}

![Alt yazı parçaları alt sayfası](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Alt yazı parçaları alt sayfası](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Harici alt yazılar ekle {#add-external-subtitles}

Cihazınızdaki bir dosyadan alt yazı ekler.

### OpenSubtitles'da ara {#search-opensubtitles}

Oynatıcıdan çıkmadan geçerli bölüm için [OpenSubtitles](https://www.opensubtitles.com/)'da alt yazı arayın ve birini videoya ekleyin. Hesap gerekmez.

### <TitleIcon name="subtitle_settings"/> Alt yazı ayarları {#subtitle-settings}

[Alt yazı ayarları](/docs/guides/video-player/panels#subtitle-settings) panelini açar.

### <TitleIcon name="delay"/> Alt yazı gecikmesi {#subtitle-delay}

[Alt yazı gecikmesi](/docs/guides/video-player/panels#subtitle-delay) panelini açar.

### Alt yazı listesi {#subtitle-list}

Hangi alt yazı(lar)ın kullanılacağını seçin. #1 birincil alt yazıyı, #2 ise ikincil alt yazıyı belirtir.

::: warning Bilginize
İkincil alt yazının, stillendirmenin devre dışı olması gibi bazı kısıtlamaları vardır. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Ses parçaları {#audio-tracks}

![Ses parçaları alt sayfası](/docs/guides/video-player/audio.light.webp#light =648x194)

![Ses parçaları alt sayfası](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Harici ses kaynakları ekle {#add-external-audio}

Cihazınızdaki bir dosyadan ses ekler.

### <TitleIcon name="delay"/> Ses gecikmesi {#audio-delay}

[Ses gecikmesi](/docs/guides/video-player/panels#audio-delay) panelini açar.

### Ses listesi {#audio-list}

Hangi sesin kullanılacağını seçin veya ses olmaması için "Kapalı" seçeneğini seçin.

## Daha fazla alt sayfası {#more-sheet}

![Daha fazla alt sayfası](/docs/guides/video-player/more.light.webp#light =648x437)

![Daha fazla alt sayfası](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Uyku Zamanlayıcısı {#sleep-timer}

Uyku zamanlayıcısı ayarlamak için bir iletişim kutusu açar. Zamanlayıcı sıfıra ulaştığında video duraklatılır.

### <TitleIcon name="filters"/> Video filtreleri {#video-filters}

[Video filtreleri](/docs/guides/video-player/panels#video-filters) panelini açar.

### Donanım kod çözme modu {#hardware-decoding-mode}

Mümkünse kullanılması gereken donanımsal video kod çözme API'sini belirtin. Daha fazla bilgi için [mpv belgelerine](https://mpv.io/manual/master/#options-hwdec) bakın. Olası değerler şunlardır:
- **Otomatik** - En iyi kod çözücüyü otomatik olarak seçer.
- **HW+** - `HW`'den biraz daha iyi performans sunar, ancak bazı filtrelere izin vermez.
- **HW** - Videonun kodunu çözmek için donanımı kullanır; daha iyi performans ve pil verimliliği sağlar.
- **SW** - Videonun kodunu çözmek için yazılımı kullanır; `HW`'den daha düşük performans sunar ancak eski telefonlarla daha iyi uyumludur.

### Varsayılan istatistik sayfası {#default-statistics-page}

mpv hakkında bazı istatistikler gösterir; daha fazla bilgi için [mpv belgelerine](https://mpv.io/manual/master/#stats) bakın. Farklı sayfalar şunları gösterir:
- **Kapalı** - Hiçbir istatistik gösterilmez.
- **Sayfa 1** - Olağan istatistikleri gösterir
- **Sayfa 2** - Kare zamanlamalarını gösterir
- **Sayfa 3** - Giriş önbelleği istatistikleri
- **Sayfa 4** - Etkin tuş atamaları
- **Sayfa 5** - Seçili parçaların bilgileri

### Özel butonlar {#custom-buttons}

Burada tüm [Özel butonların](/docs/guides/player-settings/custom-buttons) listesi görünür.

### Ses kanalları {#audio-channels}

[Oynatıcı ayarlarına](/docs/guides/player-settings/audio#audio-channels) bakın.

## Oynatma alt sayfası {#playback-sheet}

![Oynatma alt sayfası](/docs/guides/video-player/playback.light.webp#light =648x292)

![Oynatma alt sayfası](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Hız 1.00x {#speed-1-00x}

Geçerli hız. Kaydırıcıyla hızı daha hassas bir şekilde değiştirin.

### Hız listesi {#speed-list}

Hız ekleyin veya kaldırın. Listeyi sıfırlamak için <TitleIcon name="reset"/>simgesine basın.

### Ses yüksekliği düzeltmeyi kullan {#enable-audio-pitch-correction}

Sesin yüksek hızlarda incelmesini ve düşük hızlarda kalınlaşmasını önler. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Varsayılan hız yap {#make-default-speed}

Geçerli hızı varsayılan hız yapar. 1.00x'e geri sıfırlamak için <TitleIcon name="reset"/>simgesine basın.

## Paylaş alt sayfası {#share-sheet}

![Paylaş alt sayfası](/docs/guides/video-player/share.light.webp#light =648x162)

![Paylaş alt sayfası](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Kapak olarak ayarla {#set-as-cover}

Geçerli kareyi girdinin kapağı olarak ayarlar.

### <TitleIcon name="share"/> Paylaş {#share}

Geçerli kareyi bir görsel olarak paylaşır.

### <TitleIcon name="share_save"/> Kaydet {#save}

Geçerli kareyi bir görsel olarak kaydeder. Görseller telefonunuzda `Pictures/Nekoyomi/<anime name>/` konumuna kaydedilir.
