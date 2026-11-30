---
title: Uzantılar
titleTemplate: Göz At - Sıkça Sorulan Sorular
description: Uzantılar hakkında Sıkça Sorulan Sorular.
---

# Uzantılar {#extensions}
Uzantılar hakkında Sıkça Sorulan Sorular.

## Önerilen uzantılar ve kaynaklar hangileri? {#what-are-some-recommended-extensions-and-sources}
Nekoyomi'de içeriği siz getirirsiniz; uygulama kendisi hiçbir içerik sunmaz.

::: info Sorumluluk reddi
**Nekoyomi** içerik barındırmadığı için kaynakların yavaş veya erişilemez olmasından, eksik bölümlerden ya da düşük görüntü/video kalitesinden sorumlu değildir.
:::

## Üçüncü taraf yüklemelerini etkinleştirme {#enabling-third-party-installations}
::::tabs
== Android 8.0 ve üstü
İlk uzantınızı yüklerken istendiğinde, o kaynaktan bilinmeyen uygulamaların yüklenmesine izin verin. Daha yeni Android sürümlerinde bunu **Bilinmeyen uygulamaları yükle** bölümünden uygulama bazında etkinleştirin.

::: details Video kılavuz - Android 10'da kaydedildi
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip Hâlâ sorularınız mı var?
Bu konuda daha fazla yardıma ihtiyacınız varsa [bu yazıyı](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie") okuyun.
:::
== Android 7.1 ve altı
İlk uzantınızı yüklerken istendiğinde, o kaynaktan bilinmeyen uygulamaların yüklenmesine izin verin. Eski Android sürümlerinde bunu **Bilinmeyen kaynaklar** bölümünden genel olarak etkinleştirin.

::: details Video kılavuz - Android 7'de kaydedildi
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## Hangi depoları ekleyebilirim? {#which-repositories-can-i-add}
**Nekoyomi**, Keiyoushi gibi daha yeni manga uzantı formatını (tachiyomix 1.6) kullananlar da dahil olmak üzere Aniyomi ve Mihon uzantı depolarıyla çalışır.
Bir depoyu temel URL'siyle veya dizin dosyalarından herhangi biriyle (`index.min.json`, `index.json` ya da `index.pb`) ekleyebilirsiniz.
Yüklü her uzantı, hangi depodan geldiğini gösterir.

Novel depoları için [light novel kılavuzuna](/docs/guides/novels#add-novel-sources) bakın.

## Birden fazla uzantıyı aynı anda yükleyebilir miyim? {#can-i-install-several-extensions-at-once}
Evet. Uzantılar sıraya alınır ve tek tek yüklenir; böylece sistemin yükleme istemleri üst üste binmez.
Sırasını bekleyen uzantılarda **Sırada** yazar.

## Bir uzantıyı neden güncelleyemiyorum? {#why-can-t-i-update-an-extension}
Yeni sürüm farklı bir sertifikayla imzalanmışsa (genellikle başka bir depodan geldiği için), Android onun yüklü olanın yerini almasına izin vermez.
Bu durumda **Nekoyomi** bir mesaj gösterir: önce uzantıyı kaldırın, ardından yeniden yükleyin.

## Bir uzantıyı nasıl kaldırırım? {#how-do-i-uninstall-an-extension}
Uzantıları normal uygulamalar gibi kaldırın: cihaz ayarlarından veya **Nekoyomi** içinden.

::: tip Bir uzantıyı kaldırma
**Nekoyomi**'de bir uzantıyı kaldırmak için <nav to="extensions"> bölümüne gidin, ardından seçtiğiniz uzantıda **Kaldır** seçeneğine dokunun.
:::
