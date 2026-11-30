---
title: Kaynak taşıma
titleTemplate: Kılavuzlar
description: Taşıma, serileri ilerlemenizi kaybetmeden kaynaklar arasında aktarma işlemidir.
---

# Kaynak taşıma {#source-migration}
Taşıma, serileri ilerlemenizi kaybetmeden kaynaklar arasında aktarma işlemidir. Genellikle bir kaynağa artık erişilemediğinde veya başka bir kaynak daha güncel olduğunda kullanılır.

::: warning
Beklenmedik bir şey olması ihtimaline karşı her zaman bir yedeğiniz olduğundan emin olun.
:::

::: danger
İndirilmiş bölümler taşıma sırasında aktarılmaz.

İndirilmiş bölümleri olan taşımalar, indirmeleri geride bırakabilir.
Bunları bir dosya yöneticisiyle elle kaldırmanız gerekir.
:::

## Taşıma kılavuzu {#migration-guide}

::::tabs
==Nekoyomi
### Seriden taşıma {#migrating-from-series}

1. Kitaplığınızdaki bir **Seri**'ye dokunun.
1. **Taşma** -> **Taşı** seçeneğine dokunun.
    > **Nekoyomi**, yüklediğiniz ve etkinleştirdiğiniz tüm kaynaklarda genel arama yapar.
1. Aramak ve _hedef_ olarak taşımak istediğiniz **Kaynakları** seçin ve sağ alttaki oka basın.
1. Seri bulunana kadar bekleyin, sağ üstteki _bitti_ seçeneğini seçin; işlem tamam.

    > Bir seri bulunamazsa veya yanlış bulunursa Taşma -> **Elle ara** seçeneğine basarak onu elle arayabilirsiniz

### Kaynaktan taşıma {#migrating-from-source}

1. Alt gezinme çubuğundaki Göz At'a dokunun.
1. Üstteki **Anime'yi Taşı**, **Manga'yı Taşı** veya **Novel'ları taşı** sekmesini açın.
1. Taşıma işleminin _kaynağı_ olacak **Kaynağı** seçin.
1. **Kaynaktan** taşımak istediğiniz **Seriye** dokunun.

    > **Nekoyomi**, yüklediğiniz ve etkinleştirdiğiniz tüm kaynaklarda genel arama yapar.
1. **Seri** küçük resmine dokunarak taşımanın _hedefi_ olacak **Kaynağı** seçin.
1. Hangi verileri aktarmak istediğinizi seçin; işlem tamam.

### Birden fazla seriyi tek seferde taşıma {#migrating-several-series-at-once}

1. Alt gezinme çubuğundaki Göz At'a dokunun ve **Anime'yi Taşı**, **Manga'yı Taşı** veya **Novel'ları taşı** sekmesini açın.
1. Taşıma işleminin _kaynağı_ olacak **Kaynağı** seçin.
1. Seçime başlamak için bir **Seriye** uzun basın, ardından taşımak istediğiniz diğer serilere dokunun (veya **Tümünü seç**'i kullanın).
1. Araç çubuğundaki **Taşı** okuna dokunun. **Nekoyomi** her seri için kaynaklarınızda arama yapar ve bulduğu en iyi eşleşmeyi gösterir.
1. Sonuçları gözden geçirin. Elle farklı bir eşleşme seçmek veya o seriyi atlamak için herhangi bir karttaki <nav to="overflow"> menüsüne dokunun.
1. **Tümünü taşı**'ya dokunun.
1. **Dahil edilecek veri seç** bölümünde neleri aktaracağınızı (**Bölümler**, **Kategoriler** ve **Özel kapak** gibi) ve eski serinin indirilen dosyalarını silmek için **İndirilenleri sil** seçeneğini kullanıp kullanmayacağınızı seçin.
1. Eski serinin yerine geçirmek için **Taşı**'ya, ikisini birden tutmak için **Kopyala**'ya dokunun.

::::

## Kaynak önceliği {#source-priority}

Taşıma sırasında kaynaklarda hangi sırayla arama yapılacağını seçebilirsiniz.

1. Bir taşıma ekranında **Kaynak önceliği**'ni açın.
1. Tercih ettiğiniz kaynakları en üste sürükleyin. Eşleşmeler önce bu kaynaklarda, ardından diğerlerinde aranır.
1. Bir kaynağı atlamak için işaretini kaldırın; yalnızca belirli bir dildeki kaynakları göstermek için dil çiplerini kullanın.

Aynı sıra, video oynatıcıdaki [otomatik kaynak değiştirme](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback) tarafından da kullanılır.

::: tip
Taşıma, içerik türlerine uyar: novel'lar yalnızca novel kaynaklarıyla, mangalar da yalnızca manga kaynaklarıyla eşleştirilir.
:::
