---
title: Sorun giderme
titleTemplate: Kılavuzlar
description: Kaynak veya uygulama sorunları mı yaşıyorsunuz? Sorunları nasıl gidereceğiniz burada.
---

# Sorun giderme {#troubleshooting}

Kaynak veya uygulama sorunları mı yaşıyorsunuz? Sorunları nasıl gidereceğiniz burada.

Sık karşılaşılan sorunları nasıl çözeceğinizi öğrenmek için [Sıkça Sorulan Sorular](/docs/faq/general) sayfasına da göz atmayı unutmayın.

## WebView {#webview}

### Web sitelerine WebView ile erişme {#accessing-websites-via-webview}
Bir kaynağa/seriye girdikten sonra <nav to="webview"> bölümüne gidin veya doğrudan bir serinin içindeki <nav to="webview-single"> simgesine basın.

::: tabs
== Göz At'tan
1. Alt gezinme çubuğundan **Göz At** bölümünü açın.
2. İstediğiniz kaynağa dokunun.
3. Üst araç çubuğundaki **WebView** simgesine dokunun.
4. Gösterilirse bir **CAPTCHA**'yı tamamlayın.
5. Sol üstteki `X` simgesine dokunarak kapatın.
== Bir seriden
1. Bir seri açın.
2. **WebView** simge butonuna dokunun.
3. Gösterilirse bir **CAPTCHA**'yı tamamlayın.
4. Sol üstteki `X` simgesine dokunarak kapatın.
:::

### Çerezleri ve WebView verilerini temizleme {#clearing-cookies-and-webview-data}
Bu işlem, oturum açma durumları dahil olmak üzere **WebView**'unuzu temiz bir duruma sıfırlar.

1. <nav to="advanced"> bölümüne gidin.
1. **Çerezleri temizle** seçeneğine dokunun.
1. **WebView verilerini temizle** seçeneğine dokunun.

### WebView güncellemesi {#webview-update}
**WebView**'u güncellemek için cihazınızda hangi **WebView** uygulamasının kullanıldığını bulmanız gerekir.

Tipik varsayılan uygulama, Android sürümüne göre şu şekilde değişir:

::: tabs
== Android 10 ve üzeri
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 ve altı
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** ve üzeri
Daha yeni Android kullanıcıları WebView'u [Geliştirici Seçenekleri](https://developer.android.com/studio/debug/dev-options) içinden kontrol edebilir/değiştirebilir.
:::

::: warning Standart dışı WebView'a dikkat
Standart dışı bir **WebView** (örneğin **Firefox**) kullanmak **Nekoyomi**'nin hatalı çalışmasına veya çökmesine neden olabilir.

En iyisi standart [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) veya [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome) kullanmaktır.
:::

## Cloudflare {#cloudflare}

Bir bot önleme mekanizması olan **Cloudflare**, bazı kaynaklar tarafından kullanılır.
Bazı kaynaklar, **Nekoyomi** gibi uygulamaları caydırmak için bilerek daha yüksek **Cloudflare** koruması kullanır.

### Cloudflare döngüsüyle başa çıkma {#dealing-with-cloudflare-looping}
Bazı kaynaklar daha gelişmiş **Cloudflare** koruması kullanabilir; bu da yukarıdaki çözümle aşmaya çalışırken **WebView**'un sürekli yeniden yüklenmesine yol açar.
Böyle bir durumda [Web sitesine WebView ile erişmeyi](#accessing-websites-via-webview) deneyin.

### Kullanıcı aracınızı değiştirme {#changing-your-user-agent}
Kullanıcı aracısı dizesi, istekte bulunan hakkındaki bilgileri web siteleriyle paylaşır ve bu da **Cloudflare**'in bot algılamasını etkileyebilir.
Bazı kaynakların kendine özgü kullanıcı aracısı dizeleri olsa da çoğu uygulamanın varsayılanına dayanır.

::: info Kullanıcı aracınızı değiştirme
1. <nav to="advanced"> bölümüne gidin.
1. **Varsayılan kullanıcı aracısı** değerini farklı bir kullanıcı aracısı dizesiyle değiştirin.
   >    [İşte bir referans sitesi](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Referans sitesinde bulunan veya internette arayarak bulduğunuz herhangi bir kullanıcı aracısı dizesini kullanabilirsiniz.
   * Farklı cihazlardan, tarayıcılardan ve/veya işletim sistemlerinden farklı kullanıcı aracılarını denemeniz gerekebilir.
1. Kullanıcı aracısı dizesini değiştirdikten sonra uygulamayı yeniden başlatmayı ve doğrulamayı geçip geçmediğini görmek için WebView'u kontrol etmeyi unutmayın.
:::

::: tip Bu yöntemler işe yaramadı mı?
Kaynağın korumasını düşürmesini bekleyin veya farklı kaynaklara geçin.
:::

## Genel {#general}

### Çökme/hata günlüklerini alma {#obtaining-crash-error-logs}
Çökme incelemeleri için <nav to="advanced"> bölümüne gidin ve **Çökme günlüklerini paylaş** seçeneğine dokunun.

![Çökme günlüklerini paylaş](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Daha fazla günlük alma {#obtaining-more-logs}
Uygulamanın olağan dışı davranışlarını teşhis etmek için cihaz günlüklerini bir [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp) ile kaydedin.

### Uygulama veya uzantı yükleme sorunları {#app-or-extension-installation-issues}
Uygulama veya uzantı `.apk` dosyalarını yüklemeye çalışırken sorun mu yaşıyorsunuz?
Şu adımları izleyin:

1. Google Play Store'dan [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) uygulamasını yükleyin.
1. `.apk` dosyanızı Split APK Installer üzerinden yüklemeyi deneyin.

::: warning
Split APK Installer, Android 13 ve üzerinde desteklenmez
:::

**Split APK Installer** daha iyi hata mesajları göstermeye yardımcı olur, hatta `.apk` dosyanızı sorunsuz bir şekilde yükleyebilir.
Sık karşılaşılan hatalar şunlardır:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
`.apk` dosyasını başka bir yerden gelen mevcut bir sürümün (örneğin resmi olmayan bir sürümün) üzerine yüklerken bu hatayı görmek, imzaların uyuşmadığını gösterir.
Verilerinizi yedeklemeniz, uygulamayı kaldırmanız ve temiz bir kurulum yapmanız gerekir.
:::

::: details `DISPLAY_NAME column is null`
Bu hatayı görmek, `.apk` dosyasının bozuk olduğuna işaret eder.
`.apk` dosyasını yeniden indirmeyi deneyin.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Bu hatayı görmek, `.apk` dosyasının CPU mimarinizle uyumsuz olduğunu gösterir.
Uygun sürümü veya evrensel bir `.apk` dosyasını (yani GitHub'daki en büyük dosya boyutuna sahip seçeneği) edinin.
:::
