---
title: Yedekler
titleTemplate: Kılavuzlar
description: Yedekler, bir şey olması durumunda kitaplığınızı kaybetmenizi önlemeye yardımcı olur.
---

# Yedekler {#backups}

**Nekoyomi**'deki yedekler, uygulamanın farklı sürümleri arasında uyumludur.

::: tip Yedek nasıl oluşturulur
1. <nav to="data-and-storage"> bölümüne gidin.
1. **Yedek oluştur** seçeneğini seçin ve kaydedileceği bir konum belirleyin.

![Yedekleme ve geri yükleme](/docs/guides/backups/backup.light.webp#light =414x194)

![Yedekleme ve geri yükleme](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## Genel yedekleme ayrıntıları {#general-backup-details}

### Yedeğe neler dahildir? {#what-s-included-in-a-backup}
- **Başlıklar** (anime, manga ve novel'lar)
- Novel kategorileri dahil **Kategoriler**
- Kitaplıktaki başlıkların **izlenen / okunan bölümleri**
- **İzlenme / okunma sayısı** sayaçları
- **İzleme ayarları**
- **İzleme/okuma geçmişi**
- **Seri bilgileri**
  - Yazar, çizer, kitaplığa eklenme tarihi, seçilen görüntüleyici, okuma süresi vb.
- Kullanılan **uzantılar**
- Uygulama ayarları ve kaynağa özel ayarlar dahil **ayarlar**

### Yedeğe neler dahil DEĞİLDİR? {#what-s-not-included-in-a-backup}
- Kitaplıkta OLMAYAN başlıkların **izleme/okuma geçmişi**
- [Yerel kaynak](/docs/faq/browse/local-source.md) bölümleri dahil olmak üzere **indirilmiş** bölümler
- **Özel kapaklar**

## Yedeği geri yükleme {#restoring-a-backup}
Yedeği geri yükleme işlemi "Veri ve depolama" ayarlarından yapılabilir.

Geri yüklemenin sorunsuz geçmesi için şunları yapmayı unutmayın:

1. Daha önce kullandığınız izleme hizmetlerinde oturum açın.
1. Yedeğinizde kullandığınız tüm uzantıları indirin.

Uygulama, seçilen yedeği içe aktarmaya başlamadan önce kullanıcıya bunları hatırlatır.

### İndirmeleri yeni bir kuruluma aktarma {#transferring-downloads-to-a-new-installation}
İndirme konumunu doğru şekilde belirterek indirilmiş seri bölümlerini **Nekoyomi**'nin bir sürümünden
diğerine aktarabilirsiniz.

## Yedekleme önerileri {#suggestions-for-backups}

### Otomatik yedeklemeleri etkinleştirme {#enabling-automatic-backups}
Herhangi bir sorun yaşamanız durumunda verilerinizi kurtarabilmek için otomatik yedeklemeleri etkinleştirmeniz şiddetle önerilir.

::: tip Otomatik yedeklemeler nasıl etkinleştirilir
1. <nav to="data-and-storage"> bölümüne gidin.
1. Otomatik yedeklemeleri zamanlamak için bir **Otomatik yedekleme sıklığı** belirleyin.
Böylece büyük çaplı arızalardan sonra verilerinizi kurtarabilirsiniz.

![Otomatik yedeklemeler](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![Otomatik yedeklemeler](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### Yedekleri harici bulut hizmetleriyle senkronize etme {#syncing-backups-with-external-cloud-services}
**Nekoyomi**'de cihazlar arası senkronizasyon şu anda mevcut değildir, ancak kullanıcılar
yedek dosyalarını Drive'a otomatik olarak senkronize etmek için aşağıdaki adımlarla [Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)
uygulamasını kullanabilir:

1. Uygulamayı yukarıdaki bağlantıdan yükleyin
2. [Otomatik yedeklemeleri](/docs/guides/backups#enabling-automatic-backups) etkinleştirin ve istediğiniz sıklığı ve depolama konumunu ayarlayın.
3. En son yedeği Google Drive'dan indirin ve istediğiniz cihaza geri yükleyin

[FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
veya [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) kullanmayı bilen kullanıcılar da yedeklerinin otomatik senkronizasyonunu benzer şekilde ayarlayabilir.

## Çatallar için ek bilgiler {#additional-information-for-forks}

::: warning
Bu bölüm, çatallarla (uygulamanın alternatif sürümleri) ilgili bazı ek ayrıntıları ele alır.
:::

**Nekoyomi**, **Aniyomi**, **Mihon** ve çatallarının çoğu, kitaplığınızı yedeklemek/geri yüklemek için `.tachibk`/`.proto.gz` biçimini destekler.

Ayrıca bazı çatalların yedek geri yüklemeyle ilgili belirli sınırlamaları vardır:

- Tüm çatalların yedeklere kaydedilebilecek, çatala özgü ayarları ve değişiklikleri vardır.
  Bu ayarlar **Nekoyomi**'de geri yüklenmez ve yeni bir yedek oluşturulduğunda kaybolur.
- Novel'lar ve novel kategorileri bir **Nekoyomi** özelliğidir, bu yüzden diğer uygulamalar bunları novel olarak geri yükleyemez.

Farklı **Aniyomi** ve **Mihon** çatallarındaki yedeklerle çalışırken bu sınırlamaları göz önünde bulundurun.
