---
title: Video oynatıcı
titleTemplate: Kılavuzlar
description: Video oynatıcı hakkında bilgiler.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Video oynatıcı {#video-player}

Bu bölüm, oynatıcıdaki her butonun ne işe yaradığını ve diğer özellikleri açıklamayı amaçlar. Her buton soldan sağa, ardından yukarıdan aşağıya doğru açıklanmıştır.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## Üst bölüm {#top-section}

### <TitleIcon name="back_arrow"/> Geri oku {#back-arrow}

Oynatıcıdan çıkar.

### Başlık ve bölüm metni {#title-and-episode-text}

Üstteki metin animenin adı, alttaki metin ise bölümün adıdır. Bölüm listesini oynatıcıda açılır pencere olarak açmak için dokunun.

### <TitleIcon name="autoplay"/> Otomatik oynatma {#autoplay}

Etkinleştirildiğinde, video bittiğinde sonraki bölüm otomatik olarak oynatılmaya başlar.

### <TitleIcon name="subtitle_tracks"/> Alt yazılar {#subtitles}

[Alt yazı](/docs/guides/video-player/sheets#subtitle-tracks) alt sayfasını açmak için basın. [Alt yazı ayarları](/docs/guides/video-player/panels#subtitle-settings) panelini açmak için uzun basın.

### <TitleIcon name="audio_tracks"/> Ses {#audio}

[Ses](/docs/guides/video-player/sheets#audio-tracks) alt sayfasını açmak için basın. [Ses gecikmesi](/docs/guides/video-player/panels#audio-delay) panelini açmak için uzun basın.

### <TitleIcon name="video_tracks"/> Video listesi {#video-list}

Video kalitesini seçmek için bir alt sayfa açar. Bu buton yerel kaynakta bulunmaz.

### <TitleIcon name="overflow"/> Diğer oynatıcı ayarları {#more-player-settings}

[Daha fazla](/docs/guides/video-player/sheets#more-sheet) alt sayfasını açmak için basın.

### Otomatik oynatma kapalı {#auto-play-is-off}

[Otomatik oynatma](/docs/guides/video-player/#autoplay) durumu, geçerli [Görünüm modu](/docs/guides/video-player/#cycle-view-mode) ve [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text) gibi ek mesajlar burada görünür.

## Orta bölüm {#middle-section}

### <TitleIcon name="previous"/> Öncekine geç {#skip-previous}

Bölüm listesindeki önceki bölüme gider.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> Oynat / Duraklat {#play-pause}

Videoyu oynatma ve duraklatma arasında geçiş yapar.

### <TitleIcon name="next"/> Sonrakine geç {#skip-next}

Bölüm listesindeki sonraki bölüme gider.

## Alt bölüm {#bottom-section}

### <TitleIcon name="lock"/> Oynatıcıyı kilitle {#lock-player}

Oynatıcıyı kilitlemek için basın. Kilitliyken oynatıcıyla etkileşim kurmak mümkün değildir; bunun yerine yalnızca kilit simgesi yeniden gösterilir ve ona basıldığında oynatıcının kilidi açılır.

### <TitleIcon name="rotate"/> Oynatıcıyı döndür {#rotate-player}

Oynatıcıyı yatay ve dikey mod arasında döndürmek için basın.

### 1,00x oynatma hızı {#_1-00x-playback-speed}

Oynatma hızını 0,25x'lik adımlarla artırmak için basın. [Oynatma](/docs/guides/video-player/sheets#playback-sheet) alt sayfasını açmak için uzun basın.

### <TitleIcon name="chapters"/> Video bölümü {#chapter}

Geçerli video bölümünün (chapter) başlangıç zamanını ve adını gösterir. Mevcut video bölümlerinin bulunduğu bir alt sayfayı açmak için basın; bir video bölümüne gitmek için üzerine basın.

::: warning Bilginize
Bu yalnızca video, video bölümleri içeriyorsa görünür.
:::

### +85 s {#_85-s}

Ayarlanmışsa birincil [Özel butonu](/docs/guides/player-settings/custom-buttons) gösterir.

### <TitleIcon name="pip"/> Resim İçinde Resim {#picture-in-picture}

Resim içinde resim modunu etkinleştirmek için basın.

::: warning Bilginize
Bu buton yalnızca cihazınız PiP'i destekliyorsa ve <nav to="internal-player"> içinde **Resim İçinde Resim modunu etkinleştir** açıksa görünür
:::

### <TitleIcon name="aspect_ratio"/> Görünüm modunu değiştir {#cycle-view-mode}

Farklı görünüm modları arasında geçiş yapar. Olası değerler şunlardır:
- **Ekrana sığdır** - Hem en boy oranını hem de videonun her kısmını koruyarak videoyu en iyi şekilde göstermeye çalışır. Videonun çevresinde siyah şeritler oluşabilir.
- **Ekrana göre kırp** - Videonun tüm ekranı kaplaması için videoyu kırpar. Siyah şeritleri kaldırır ve en boy oranını korur, ancak videonun bazı kısımları kesilebilir.
- **Ekrana göre uzat** - Videonun tüm ekranı kaplaması için videoyu uzatır. Siyah şeritleri kaldırır ve videonun her kısmını korur, ancak en boy oranı değişebilir.

## Diğer {#other}

### Uzun basma {#long-press}

<nav to="gestures"> içinde **Basılı tutma hızı** etkinse, 2x hızda oynatmak için oynatıcıyı (bir buton dışında herhangi bir yerden) basılı tutun.
Parmağınızı kaldırmadan, hızı 0.25x'ten 4x'e kadar değiştirmek için sola veya sağa sürükleyin. Normal hıza dönmek için bırakın.

### İki parmakla basma {#two-finger-press}

Geçerli karenin ekran görüntüsünü kaydedebileceğiniz veya paylaşabileceğiniz [Paylaş](/docs/guides/video-player/sheets#share-sheet) alt sayfasını açmak için oynatıcıya iki parmakla basın.

### Yatay kaydırma {#horizontal-swiping}

<nav to="gestures"> içinde **Yatay Kaydırma Hareketini Etkinleştir** etkinse, sola/sağa kaydırmak videoyu ileri/geri sarar.

### Dikey kaydırma {#vertical-swiping}

<nav to="gestures"> içinde **Ses ve Parlaklık Hareketlerini Etkinleştir** etkinse, oynatıcının sağ kısmında yukarı/aşağı kaydırmak ses seviyesini, sol kısmında yukarı/aşağı kaydırmak ise parlaklığı ayarlar.
