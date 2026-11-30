---
title: Light novel'lar
titleTemplate: Kılavuzlar
description: Nekoyomi'de novel kaynakları eklemeyi, light novel'ları metin olarak okumayı ve novel kitaplığınızı düzenlemeyi öğrenin.
---

# Light novel'lar {#light-novels}

**Nekoyomi**, light novel'ları anime ve manganın yanında ayrı bir içerik türü olarak ele alır.
Novel'ların ayrı bir kitaplığı, ayrı kategorileri ve Güncellemeler ile Geçmiş'te kendi kısımları vardır; ayrıca uzun okuma oturumları için tasarlanmış bir metin okuyucuda açılırlar.

## Novel'lar sekmesini gösterme {#show-the-novels-tab}

Yeni ve mevcut kurulumlar, alt çubukta varsayılan olarak **Novel'lar** sekmesini göstermez.
Sekmeyi ekleyene kadar novel kitaplığını <nav to="main_more"> sekmesinden açabilirsiniz.

Alt çubuğa eklemek için:

1. <nav to="appearance"> -> **Gezinme stili** bölümüne gidin.
1. **Novel'lar** seçeneğini işaretleyin ve istediğiniz konuma sürükleyin.

## Novel kaynakları ekleme {#add-novel-sources}

Novel kaynakları, tıpkı manga ve anime kaynakları gibi novel uzantı depolarından gelir.

1. <nav to="browse"> -> **Novel uzantı depoları** bölümüne gidin.
    > <nav to="main_browse"> bölümündeki **Novel uzantıları** sekmesini açıp depo ekleme düğmesine de dokunabilirsiniz.
1. Depo URL'sini yapıştırın (genellikle `index.min.json` ile biter).
1. <nav to="main_browse"> bölümündeki **Novel uzantıları** sekmesini açın ve istediğiniz uzantıları yükleyin.
1. Yüklenen kaynaklar **Novel kaynakları** sekmesinde görünür.

::: warning Depo formatı
Nekoyomi, **tsundoku / NovelSourcery** formatındaki (`index.min.json` veya `index.pb`) novel depolarını kullanır.
Mangayomi veya LNReader gibi başka uygulamalar için hazırlanmış depolar farklı bir format kullanır ve eklenemez.
:::

::: tip
Novel kaynakları ve uzantıları sekmelerindeki **Filtrele** eylemi yalnızca novel dillerini listeler.
:::

## Okuma {#reading}

Novel'lar otomatik olarak metin okuyucuda açılır.
Bir kısım içinde okumak için kaydırın, kısımlar arasında geçmek için ekranı çekin. Bölüm illüstrasyonları ve kapaklar metnin içinde gösterilir.
Bir bölüm, onu açtığınızda değil, metninin sonuna ulaştığınızda okundu olarak işaretlenir.

### Okuyucu ayarları {#reader-settings}

Metni özelleştirmek için okuyucu ayarlarını açın (okuyucu menüsündeki ⚙ düğmesi).

**Okuma modu** sekmesinde şunları değiştirebilirsiniz:

- **Metin boyutu**.
- **Yazı tipi**: serif, sans veya mono.
- **Satır aralığı** ve **Kenar boşlukları**.
- **Metni iki yana yasla**.

**Genel** sekmesinde, sepya metinli, sıcak, kâğıt benzeri bir arka plan olan **Bej** dahil olmak üzere arka plan rengini seçebilirsiniz.

### Otomatik kaydırma {#auto-scroll}

1. Okuyucu menüsündeki ▶ **Otomatik kaydırma** düğmesine dokunun.
1. Hızı, okuyucu ayarlarının **Okuma modu** sekmesindeki **Otomatik kaydırma hızı** ile ayarlayın.

Otomatik kaydırma çalışırken ekran açık kalır.
Duraklatmak için ekrana dokunun. Ekranı kaydırmak onu yalnızca kısa bir süre duraklatır, ardından devam eder.
Bir bölüm bittiğinde sonrakine geçer ve son bölümün sonunda durur.

## İndirmeler {#downloads}

Novel bölümleri manga bölümleri gibi indirilebilir ve indirilen bölümler çevrimdışı okunabilir.

## Yerel novel'lar {#local-novels}

Kendi `.epub` dosyalarınızı okumak için **Novel kaynakları** sekmesindeki **Yerel novel kaynağı**'nı kullanın.

### Uygulamadan içe aktarma {#importing-from-the-app}

1. **Yerel novel kaynağı**'nı açın.
1. Araç çubuğundaki **İçe aktar** düğmesine dokunun.
1. Bir başlık girin, ardından `.epub` dosyalarını (veya bütün bir klasörü) ekleyip onaylayın.

### Dosyaları elle ekleme {#adding-files-manually}

Novel'ları, her novel için bir klasör olacak şekilde depolama konumunuzdaki `localnovel` klasörüne de koyabilirsiniz (ör. `/Nekoyomi/localnovel/`):

```
Nekoyomi/
└── localnovel/
    └── Novel title/
        ├── Volume 1.epub
        └── Volume 2.epub
```

Yerel novel kaynağındaki epub'lar novel sayılır: novel kitaplığına, güncellemelerine ve geçmişine gider ve metin okuyucuda açılırlar.

## Novel'larınızı düzenleme {#organizing-your-novels}

- **Kategoriler:** novel kategorileri manga kategorilerinden ayrıdır. Bunları <nav to="categories"> -> **Novel'lar** bölümünden yönetin.
- **Kitaplık ayarları:** filtreler, etiket filtreleri, gruplandırma, sabitleme, sütun sayısı ve [özel seriler](/docs/faq/library#how-do-i-group-several-entries-into-one-series) manga kitaplığındakiyle aynı şekilde çalışır, ancak ayrı olarak kaydedilir.
- **Güncellemeler ve geçmiş:** novel'ların Güncellemeler ve Geçmiş'te kendi **Novel'lar** alt sekmesi vardır.
- **Kitaplık güncellemeleri:** novel kitaplığını yenilemek yalnızca novel'ları günceller. Hangi novel kategorilerinin otomatik güncellemelere dahil edileceğini veya hariç tutulacağını seçmek için <nav to="library"> bölümüne gidin.
- **Taşıma:** <nav to="main_browse"> bölümündeki **Novel'ları taşı** sekmesini kullanın. Novel'lar yalnızca novel kaynaklarıyla eşleştirilir.
- **Yedekler:** novel'lar ve kategorileri yedeklerinize dahil edilir.
