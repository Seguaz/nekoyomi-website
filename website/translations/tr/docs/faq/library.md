---
title: Kitaplık
titleTemplate: Sıkça Sorulan Sorular
description: Kitaplık hakkında Sıkça Sorulan Sorular.
---

# Kitaplık {#library}
Kitaplık hakkında Sıkça Sorulan Sorular.

## Genel güncelleme neden bazı girdileri atlıyor? {#why-is-global-update-skipping-entries}
Uygulama varsayılan olarak aşağıdaki koşulları karşılayan girdilerin güncellemelerini atlar:

* İzlenmemiş veya okunmamış bölümleri olanlar
* Henüz başlanmamış olanlar
* "**Tamamlandı**" durumunda olanlar
* Henüz yeni bölüm gelmesi beklenmeyenler

Bu kurallar yalnızca otomatik güncellemeler için geçerlidir, kendi başlattığınız bir yenileme için geçerli değildir.

Bu yaklaşım, kaynakların **Nekoyomi**'ye karşı önlem almasına yol açabilecek gereksiz yükü önler.
Seyrek güncellenen veya hiç güncellenmeyen girdileri yönetmek için kategorileri kullanmayı ve bunları güncellemelerin dışında bırakmayı düşünebilirsiniz.

Varsayılan ayarları kullanmanızı ve izlemek için izlenmemiş, okumak için okunmamış bölümlere öncelik vermenizi öneririz.

Atlanan öğelerle ilgili bildirimi kapatmak isterseniz bunu <nav to="advanced"> bölümünden, ardından **Bildirimleri yönet** üzerinden yapabilirsiniz (Android 8 veya üstü gerekir).

## Büyük toplu güncellemeler ve indirmeler konusunda neden uyarılıyorum? {#why-am-i-warned-about-large-bulk-updates-and-downloads}
Aşırı sunucu yükü, kaynakların **Nekoyomi**'ye karşı önlem almasına neden olabilir. Daha fazla bilgi için önceki soruya bakın. Uzun süren güncelleme kontrolleri ve indirmeler cihazınızın pil ömrünü de etkileyebilir.

Bu sorunları azaltmak için:

* Kitaplığınızı kategorilere ayırın ("İzleniyor", "İzlenecek", "Tamamlandı" vb.).
* <nav to="library"> bölümüne gidip **Genel güncelleme** altındaki **Kategoriler** (novel'lar için **Novel kategorileri**) seçeneğine dokunarak yalnızca "İzleniyor" kategorisini güncelleyin.
* Uyarı devam ederse seyrek güncellenen girdiler için (aylık seriler veya ara verilmiş olanlar gibi) yeni bir kategori oluşturun ve genel güncellemeleri daha sık güncellenen "İzleniyor" kategorisini hedefleyecek şekilde ayarlayın.

## Kitaplık güncellemeleri neden çalışmıyor? {#why-aren-t-library-updates-working}
Bazı Android arayüzleri (ör. **MIUI**) pil tasarrufu konusunda agresif davranır ve arka plandaki uygulamaları kapatabilir.

<nav to="advanced"> bölümüne gidip **Pil iyileştirmesini devre dışı bırak** seçeneğine dokunarak **Nekoyomi**'yi pil tasarrufu uygulamasının beyaz listesine ekleyin.

Bu işe yaramazsa, cihazınıza özel pil tasarrufu seçeneklerini nasıl kapatacağınızı öğrenmek için [Don't Kill My App](https://dontkillmyapp.com/) sitesine bakın.

## İndirilen bölümlerin sayısını nasıl görebilirim? {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
Rozetleri etkinleştirmek için <nav to="main_library"> bölümüne gidin, ardından **Filtrele**'yi açıp **Görüntüleme** sekmesine dokunun.
Ardından en alttan **İndirme rozetleri** seçeneğini seçin.

## Birkaç girdiyi tek bir seride nasıl gruplarım? {#how-do-i-group-several-entries-into-one-series}
Gruplamak istediğiniz girdilere uzun basın, **Seri olarak grupla** seçeneğine dokunun ve seriye bir ad verin.
Seri, sayı rozetli bir klasöre dönüşür. Girdilerini görmek için üzerine dokunun.

Klasörün <nav to="overflow"> menüsünden (veya üzerine uzun basarak) onu yeniden adlandırabilir, özel bir kapak veya 2×2 kolaj ayarlayabilir ya da grubu dağıtabilirsiniz.

## Kitaplığımı kaynağa, duruma veya etikete göre nasıl gruplarım? {#how-do-i-group-my-library-by-source-status-or-tag}
<nav to="main_library"> bölümüne gidin, **Filtrele**'yi açın ve **Gruplama** sekmesini seçin.
Kaynağa, duruma, dile, etikete veya izleme durumuna göre gruplayabilirsiniz. Kategorileriniz değişmez.

## Kitaplığımı etiketlere göre nasıl filtrelerim? {#how-do-i-filter-my-library-by-tags}
<nav to="main_library"> bölümüne gidin, **Filtrele**'yi açın ve **Etiketler** bölümünü genişletin.
Yalnızca o etikete sahip girdileri göstermek için etikete bir kez dokunun; bunun yerine o girdileri gizlemek için tekrar dokunun. Hepsini temizlemek için **Sıfırla**'ya basın.

## Girdileri bir kategorinin en üstünde nasıl tutarım? {#how-do-i-keep-entries-at-the-top-of-a-category}
Girdilere uzun basın ve **Sabitle** seçeneğine dokunun.
Sabitlenen girdiler her zaman kategorilerindeki diğer girdilerin üstünde kalır ve bir raptiye rozeti gösterir.

## Bir şeyi kaç kez izlediğimi veya okuduğumu nasıl görebilirim? {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
Bir bölümü her bitirdiğinizde, yeniden izlemeler ve yeniden okumalar da dahil olmak üzere sayılır.
Sayı birin üzerine çıktığında bölüm listesinde `×N` olarak gösterilir.

Kitaplığınızı **İzlenme sayısı** veya **Okunma sayısı**'na göre de sıralayabilirsiniz.

## Bölümleri ızgara olarak gösterebilir miyim? {#can-i-show-episodes-or-chapters-as-a-grid}
Evet. Bir girdide, bölüm listesinin **Filtrele** menüsünü açın, **Görüntüleme** sekmesine gidin ve **Izgara görünümü (2 sütun)** seçeneğini açın.

## Kitaplık ne sıklıkla otomatik olarak güncellenebilir? {#how-often-can-the-library-update-automatically}
<nav to="library"> bölümünde, **Genel güncelleme** altındaki **Otomatik güncellemeler** seçeneğini ayarlayın.
Kaynaklara fazla yük bindirmemek için en kısa aralık 12 saattir.

## Kitaplığın hangi saatte güncelleneceğini seçebilir miyim? {#can-i-choose-what-time-the-library-updates}
Evet. <nav to="library"> bölümünde, **Genel güncelleme** altındaki **Belirli bir saatte güncelle** seçeneğini ayarlayın.
Bu seçenek günlük ve daha uzun güncelleme aralıkları için kullanılabilir.

## Birden fazla cihaz arasında senkronizasyon yapabilir miyim? {#can-i-sync-between-multiple-devices}
**Nekoyomi** cihazlar arasında senkronizasyon yapamaz.
Seri veritabanınızı ve içeriğinizi başka bir cihaza taşımak için [otomatik yedeklemeler](/docs/guides/backups#enabling-automatic-backups) dahil olmak üzere [yedekleme ve geri yükleme](/docs/guides/backups) özelliklerini kullanın.

## Yinelenen bölümleri nasıl yok sayabilirim? {#how-can-i-ignore-duplicate-episodes}
Birden fazla grup tarafından çevrildiği için bölümleri yinelenen serilerle mi uğraşıyorsunuz?

İstemediğiniz bölümlere yer imi koyun veya onları izlendi olarak işaretleyin, ardından **Filtrele** menüsünü açın, **Filtrele** sekmesinde olduğunuzdan emin olun ve **Yer imli** seçeneğine iki kez ya da **İzlenmemiş** seçeneğine bir kez dokunun.

Bu, yer imli veya izlenmiş bölümleri gizler ve izlerken onları atlamanızı sağlar.
<nav to="reader"> bölümünde, **Okuma** başlığı altındaki [Filtrelenmiş bölümleri atla](/docs/guides/reader-settings#skip-filtered-chapters) seçeneğinin etkin olduğundan emin olun.

Alternatif olarak, yinelenen bölümleri olmayan bir kaynağa taşıyın.
Ayrıntılı talimatlar için [taşıma kılavuzuna](/docs/guides/source-migration) bakın.

## Bazı kapak küçük resimleri neden bozuk veya boş? {#why-are-some-cover-thumbnails-corrupted-or-blank}
Kapak küçük resimleri bozuk, boş veya hatalı görünüyorsa bunun nedeni büyük olasılıkla tamamlanmamış bir indirmedir. Bunu ayarlardan kapakları yenileyerek düzeltebilirsiniz.

Kapaklarınızı yenilemek için <nav to="advanced"> bölümüne gidin ve **Kitaplıktakilerin kapaklarını yenile** seçeneğine dokunun.

## Bazı bölümler neden izlenmemiş olarak işaretlendi? {#why-have-some-episodes-been-marked-as-unwatched}
Bazı serilerin bölümleri siz bir şey yapmadan izlenmemiş olarak işaretlendiyse bunun nedeni URL'lerin değişmiş olması olabilir.
**Nekoyomi** bu değişiklikleri algılar ve bölümleri yeni olarak yorumlar.

## İzleme geçmişini nasıl duraklatırım? {#how-do-i-pause-watching-history}
<nav to="incognito-mode"> üzerinden **Gizli mod**'u etkinleştirin.
Açıkken bir bildirim gösterilir. Kapatmak için bildirimdeki **Gizli modu devre dışı bırak** seçeneğine dokunun.

## Eski geçmişi otomatik olarak silebilir miyim? {#can-i-delete-old-history-automatically}
Evet. <nav to="data-and-storage"> bölümünde **Şundan eski geçmişi otomatik sil** seçeneğini istediğiniz süreye ayarlayın.
Bundan daha eski okuma ve izleme geçmişi otomatik olarak kaldırılır.

## Yalnızca indirilmiş bölümleri nasıl okurum? {#how-do-i-only-read-downloaded-episodes}
<nav to="downloaded-only"> üzerinden **Yalnızca indirilen** seçeneğini etkinleştirin.

## İndirilen filtresini neden kapatamıyorum? {#why-can-t-i-disable-the-downloaded-filter}
<nav to="downloaded-only"> üzerinden **Yalnızca indirilen** seçeneğini kapatın.
