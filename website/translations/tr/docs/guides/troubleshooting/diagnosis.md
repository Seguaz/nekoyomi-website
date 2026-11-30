---
title: Teşhis
titleTemplate: Sorun giderme - Kılavuzlar
description: Bir kaynakla veya uygulamayla ilgili sorun mu yaşıyorsunuz? Sorunu gidermek ve çözüm bulmak için bu adımları izleyin.
---

# Teşhis {#diagnosis}

Bir kaynakla veya uygulamayla ilgili sorun mu yaşıyorsunuz?
Sorunu gidermek ve çözüm bulmak için bu adımları izleyin.

## Temel teşhis {#primary-diagnosis}

1. **Uzantıları güncelleyin**: <nav to="extensions"> bölümünde güncellemeleri kontrol edin; bekleyen güncelleme kalmamalıdır.
1. **Uygulamayı güncelleyin**: <nav to="about"> bölümüne gidin ve **Güncellemeleri kontrol et** seçeneğine dokunun.
1. **Seriyi elle yenileyin**: Sorunlu serileri elle yenilemek için aşağı çekin.
1. **Başka serileri deneyin**: Aynı kaynaktan farklı seriler deneyin.
1. **WebView'u güncelleyin**: WebView'unuzun güncel olduğundan emin olun.
1. **Genel WebView**: Serileri genel WebView'da açmayı deneyin. Gerekirse CAPTCHA'yı veya Cloudflare korumasını bekleyin.
1. **Bağlantıyı değiştirin**: Ağ değiştirin (Wi-Fi, mobil veri, VPN) ve IP'nizin değiştiğini doğrulayın.
1. **Başkalarıyla kontrol edin**: Hatanın başkalarında da oluşup oluşmadığını öğrenin.
1. **Kaynak durumu**: Kaynağın durumunu bir tarayıcıda doğrulayın.
1. **Tekrar dene butonu**: Seri sayfasında bir tekrar dene butonu olup olmadığına bakın.
1. **Gelişmiş ayarlar**: <nav to="advanced"> altında şu seçenekleri deneyin:
   - Önbelleği temizle
   - Çerezleri temizle
   - Veritabanını temizle
   - HTTPS üzerinden DNS
1. **İndirme sorunları**: Kuyruğu silin ve indirmeleri yeniden deneyin.
1. **Nekoyomi'yi yeniden başlatın**: Uygulamayı zorla kapatıp yeniden açın.

Bu çözümlerden herhangi biri işe yararsa [Kişisel sorun](#personalized-issue) bölümüne gidin.
Sorun yalnızca sizde değilse [Yaygın sorun](#widespread-issue) bölümüne gidin.

Bu çözümlerin hiçbiri işe yaramazsa [Discord sunucumuzda](https://discord.gg/ZAUadQD5EM) sormayı deneyin.

Sorununuzun zaten bilinip bilinmediğini görmek için önce Discord kanallarına göz atın.
Listede yoksa uygulama sürümünüzü ve sorunun yaşandığı kaynağı, animeyi ve bölümü belirtin.

::: tip Bir uzantı güncellemesi sorununuzu çözebilir
Henüz yapmadıysanız bekleyin veya bir uzantı güncellemesi olup olmadığını kontrol edin.
Güncellemeler için tahmini bir tarih yoktur.
:::

## Kişisel sorun {#personalized-issue}
Bir sorunla karşılaşan tek kişi sizseniz, [Cloudflare](/docs/guides/troubleshooting/#cloudflare) korumasıyla, bir IP yasağıyla veya web sitesi sahiplerinin **Nekoyomi** gibi programlara karşı aldığı diğer önlemlerle karşılaşıyor olabilirsiniz.

**Gelecekteki sorunları en aza indirmek için:**
- O kaynakla indirme yapmaktan kaçının.
- Kitaplığınızda o kaynaktan gelen seri sayısını azaltın.

::: warning
Bunlar genel yönergelerdir; çünkü her sitenin kendine özgü, açıklanmayan sınırları ve tetikleyicileri vardır.
:::

## Yaygın sorun {#widespread-issue}
Herkes bir sorun yaşıyorsa, sorun uzantıda veya uygulamada olabilir:

1. [Açık sorunlara](https://github.com/Seguaz/Nekoyomi/issues) göz atın
2. Çözülmüş ancak henüz yayınlanmamış olma ihtimaline karşı [kapatılmış sorunlara](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed) göz atın.
3. Bulamazsanız yeni bir sorun bildirimi oluşturun.

::: warning
Sorun sitenin kendisindeyse, site yeniden çalışır hale gelene kadar sabırlı olmaktan başka çözüm yoktur.
:::
