---
title: Hareket ayarları
titleTemplate: Oynatıcı ayarları
description: Video oynatıcı için hareket ayarları.
---

# Hareketler {#gestures}

Bu bölüm hareket ayarlarını kapsar.

## Kaydırıcılar {#sliders}

### Ses ve Parlaklık Hareketlerini Etkinleştir <Badge text="Açık" type="info" /> {#enable-volume-and-brightness-gestures}

Oynatıcıda yukarı veya aşağı kaydırırken ses ve parlaklık kaydırıcısını etkinleştirme seçeneği.

### Ses ve parlaklık kaydırıcılarının yerini değiştir <Badge text="Kapalı" type="info" /> {#swap-volume-and-brightness-slider}

Kaydırıcıların yerini değiştirme seçeneği. Varsayılan olarak (kapalı) sağ tarafta kaydırmak sesi, sol tarafta kaydırmak parlaklığı ayarlar.

## Kaydırma {#seeking}

### Yatay Kaydırma Hareketini Etkinleştir <Badge text="Açık" type="info" /> {#enable-horizontal-seek-gesture}

Bu seçenek yatay kaydırma hareketini açıp kapatır; oynatıcıda sola veya sağa kaydırarak videoyu ileri ya da geri sarmanızı sağlar.

### Kaydırırken zaman çubuğunu göster <Badge text="Kapalı" type="info" /> {#show-seekbar-when-seeking}

Adından da anlaşılacağı gibi.

### Giriş kısmı için varsayılan atlama süresi <Badge text="85s" type="info" /> {#default-skip-intro-length}

Varsayılan giriş süresi. 1 ile 255 saniye arasında bir değer seçmek için dokunun. Bu değeri 0 olarak ayarlamak, +85s butonunu varsayılan olarak tüm animeler için devre dışı bırakır.

### Çift dokunmayla atlama süresi <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Oynatıcının sol veya sağ kısmına çift dokunmak, videoyu seçilen süre kadar sırasıyla geri veya ileri sarar.

### Hassas kaydırmayı etkinleştir <Badge text="Kapalı" type="info" /> {#enable-precise-seeking}

Etkinleştirildiğinde sarma işlemi anahtar karelere odaklanmaz; bu da daha yavaş ama daha hassas bir sarma sağlar. Performansı olumsuz etkileyebilir.

### AniSkip'i etkinleştir <Badge text="Kapalı" type="info" /> {#enable-aniskip}

AniSkip, bir bölümün giriş ve bitiş kısımlarını otomatik olarak atlamak için tasarlanmış bir işlevdir.

::: warning Bilginize
AniSkip'in çalışması için girdinin AniList veya MyAnimeList ile izleniyor olması gerekir.
:::

### Otomatik atlamayı etkinleştir <Badge text="Kapalı" type="info" /> {#enable-auto-skip}

Etkinleştirildiğinde tüm giriş ve bitiş kısımları otomatik olarak atlanır.

### Netflix tarzını etkinleştir <Badge text="Kapalı" type="info" /> {#enable-netflix-style}

Etkinleştirildiğinde, bir giriş veya bitiş kısmına gelindiğinde atlanmadan önce kalan süreyi gösteren bir bildirim belirir; kullanıcı bu süre içinde atlamamayı seçebilir.

### Buton zaman aşımı <Badge text="5s" type="info" /> {#button-timeout}

**Netflix tarzı** etkinken bir giriş veya bitiş kısmı atlanmadan önce geçen süre.

## Basılı tutma {#press-and-hold}

### Basılı tutma hızı <Badge text="Açık" type="info" /> {#hold-speed}

Videoyu 2x hızda oynatmak için basılı tutun, ardından hızı değiştirmek için parmağınızı sola veya sağa sürükleyin (0.25x ile 4x arası). Normal hıza dönmek için bırakın.

## Çift dokunma {#double-tap}

Oynatıcının her bölgesine çift dokunmanın ne yapacağını değiştirin. **Özel** ayarlanmışsa sol taraf `0x10001`, orta kısım `0x10002`, sağ taraf ise `0x10003` tuş kodunu gönderir.

## Medya kontrolleri {#media-controls}

Medya kontrollerini kullanmanın ne yapacağını değiştirin. **Özel** ayarlanmışsa önceki `0x10004`, oynat/duraklat `0x10005`, sonraki ise `0x10006` tuş kodunu gönderir.
