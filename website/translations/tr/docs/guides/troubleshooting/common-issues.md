---
title: Sık karşılaşılan sorunlar
titleTemplate: Sorun giderme - Kılavuzlar
description: Bir kaynakla veya uygulamayla ilgili sorun mu yaşıyorsunuz? Sık karşılaşılan sorunları nasıl çözeceğiniz burada.
---

# Sık karşılaşılan sorunlar {#common-issues}

Bir kaynakla veya uygulamayla ilgili sorun mu yaşıyorsunuz?
Sık karşılaşılan sorunları nasıl çözeceğiniz burada.

## Temel sorunlar {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* İndirme konumunu geçici olarak SD karttan başka bir yere alın, ardından geri alıp uygulamayı yeniden başlatın.
* Bu soruna uzun dosya adları yol açar. Android dosya yöneticisi **255**'ten uzun karakterleri desteklemez.
  * Biliniyorsa, SD kart bilgisayara bağlıyken dosya/klasör adını bilgisayar üzerinden kısaltın.
* Aksi takdirde SD karttaki **Nekoyomi** indirmeler klasörünü silin.

### Android 11+ ile depolama sorunları {#storage-issues-with-android-11}
Kapsamlı Depolama'nın (Scoped Storage) **Android 11+** sürümünde **Nekoyomi**'yi nasıl etkilediğini ve bunu nasıl düzelteceğinizi öğrenmek için SSS'nin [bu](/docs/faq/storage) bölümüne bakın.

### Yavaş yükleme {#slow-loading}
Kaynakların yavaş olması; sitenin yavaşlığından, internetinizden veya kaynağın uyguladığı hız sınırlarından/IP yasaklarından kaynaklanabilir.

### Okuma takılıyor {#reading-is-laggy}
* Bölümlerdeki aşırı büyük görsellerden kaynaklanır.
* RAM'i boşaltın.
* Daha küçük görseller sunan kaynakları kullanın.

### Uygulama yüklenmedi {#app-not-installed}
"[Uygulama veya uzantılar yüklenemiyor](/docs/guides/troubleshooting/#app-or-extension-installation-issues)" bölümüne bakın.

## Gelişmiş hatalar {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
Bu hata, seçilen kaynağın **Cloudflare** ile korunduğunu gösterir.

Çözümler için [Cloudflare kılavuzuna](/docs/guides/troubleshooting/#cloudflare) başvurun.
Sorunlar devam ederse, kaynağın **Cloudflare** koruması yüksek olabilir.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
Bu hatalar bağlantı sorunlarına işaret eder. Olası nedenler şunlardır:

* Zayıf internet bağlantısı.
* Uygulamanın internet erişimi yok.
* İnternet servis sağlayıcınız siteyi engellemiş.
* Site çalışmıyor.

Şu çözümleri deneyin:

* <nav to="advanced"> altında **HTTPS üzerinden DNS** seçeneğini etkinleştirin.
* Ağı değiştirin (Wi-Fi, mobil veri, VPN).
* Modemi yeniden başlatın.

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
Kaynağın sertifikasıyla ilgili bir doğrulama sorunu.

Şu çözümleri deneyin:

* Sertifikanın süresinin dolup dolmadığını kontrol edin; bir SSL denetleyicisi kullanın.
* Cihazın tarih ve saatini doğru ayarlayın.
* <nav to="advanced"> bölümünde **Önbelleği temizle** ve **Çerezleri temizle** seçeneklerini deneyin.
* Ağı değiştirin (Wi-Fi, mobil veri, VPN).
* Cihazı yeniden başlatın.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

Depolamayla ilgili hatanın nedenleri:

* Depolama dolu; cihazı/SD kartı kontrol edin.
* Android ayarlarından **Nekoyomi**'ye SD kart erişimi verin.
* İndirme klasörüne erişim sorunları; yolları doğrulayın.
* Yazma yapılan sürücü bozuk veya erişilemez; bir dosya yöneticisiyle kontrol edin.

## HTTP hataları {#http-errors}
HTTP hatalarıyla mı karşılaşıyorsunuz? Ne anlama geldikleri ve nasıl çözülecekleri burada.

### `HTTP Error: 403` - Yasak {#http-error-403-forbidden}
Bu hatanın olası nedenleri:
* Seçilen kaynakta Cloudflare koruması vardır. Çözümler için [Cloudflare kılavuzuna](/docs/guides/troubleshooting/#cloudflare) bakın.
* Kaynak çalışmıyor olabilir, seriyi kaldırmış olabilir veya IP'nizi yasaklamış olabilir.
  > Doğrulamak için WebView'u açın.

### `HTTP Error: 404` - Bulunamadı {#http-error-404-not-found}
Bu hata büyük olasılıkla çalışmayan bir kaynağa veya kaldırılmış bir seriye işaret eder.
* Doğrulamak için **WebView**'u kullanın.
  > Seri için farklı bir kaynağa geçmeyi düşünün.

### `HTTP Error: 429` - Çok Fazla İstek {#http-error-429-too-many-requests}
Bu hata, kaynağın hızlı indirmeler/okumalar nedeniyle IP'nizi geçici olarak yasakladığını gösterir.

### `HTTP Error: 5xx` {#http-error-5xx}
`500`, `502` gibi hatalar, kaynak tarafındaki sunucu sorunlarına işaret eder.

Çalışmıyor olup olmadığını doğrulamak için [kaynağı WebView'da kontrol edin](/docs/guides/troubleshooting/#accessing-websites-via-webview).

### `HTTP Error: 1006` {#http-error-1006}
Bu hata, kaynağın IP'nizi geçici olarak yasakladığı anlamına gelir.

### `HTTP Error: 1020` {#http-error-1020}
Bu hata, site sahibinin belirlediği bir güvenlik duvarı kuralının ihlal edildiğine işaret eder.
Site sahibi Cloudflare korumasını artırmış veya kendi ülkesi dışındaki IP'leri engelliyor olabilir.

::: warning
Listede olmayan hatalar için veya talimatlar işe yaramazsa [Teşhis](/docs/guides/troubleshooting/diagnosis) sayfasına bakın.
:::
