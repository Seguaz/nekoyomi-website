---
title: Yerel anime kaynağı
titleTemplate: Kılavuzlar
description: Kendi medyalarını indirip düzenlemek isteyen kullanıcılar için.
---

# Yerel anime kaynağı {#local-anime-source}

Medyalarınızı kendiniz indirip düzenlemeyi seviyorsanız, kendi animelerinizi Nekoyomi'de nasıl yöneteceğinizi bilmek isteyeceksiniz.

::: warning
Bu sayfa bazı gelişmiş özellikleri ele alır.
:::

## Uygulamadan içe aktarma {#importing-from-the-app}

Anime eklemenin en kolay yolu, dosya yöneticisi kullanmadan doğrudan **Nekoyomi**'nin içinden içe aktarmaktır.

1. <nav to="sources"> bölümünü açın ve **Yerel anime kaynağı**'na dokunun.
1. Araç çubuğundaki **İçe aktar** düğmesine dokunun.
1. Anime için bir başlık girin.
1. **Dosya ekle** veya **Klasör ekle** seçeneğine dokunun ve içe aktarmak istediğiniz şeyi seçin. Bölüm başına alt klasörlerdeki videolar bölüm olarak içe aktarılır.
1. Onaylayın; anime Yerel anime kaynağında görünür.

**Nekoyomi** dosyaları kendi `localanime` klasörüne kopyalar, bu yüzden orijinal dosyalarınıza dokunulmaz.

::: tip Yerel animeleri silme
Yerel anime kaynağındaki bir animeye uzun basın ve onu ve kopyalanan dosyalarını kaldırmak için **Yerelden sil** seçeneğini seçin.
Aynı başlığı daha sonra tekrar içe aktarırsanız sıfırdan başlar.
:::

## Yerel seri oluşturma {#creating-local-series}

1. Depolama konumu olarak belirttiğiniz yerde (ör. `/Nekoyomi/`) bir `localanime` klasörü bulunmalıdır. Doğru yapılandırılmış serileri bunun içine yerleştirin (ör. `/Nekoyomi/localanime/`).

    > Serileri klasörler hâlinde ekliyorsanız, görsellerin ve videoların galeride görünmemesi için yerel klasöre `.nomedia` adlı bir dosya eklemeniz önerilir.

1. Artık seriye <nav to="sources"> bölümünde **Yerel anime kaynağı** altından erişebilmelisiniz.

Daha fazla bölüm eklerseniz bölüm listesini elle yenilemeniz gerekir (listeyi aşağı çekerek).

Desteklenen bölüm biçimleri `.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.wmv` ve `.flv` video dosyalarıdır.

### Klasör yapısı {#folder-structure}

Yerel serilerin doğru işlenebilmesi için Nekoyomi belirli bir klasör yapısı gerektirir.
Yerel animeler `localanime` klasöründen okunur.
Her serinin bir `Anime` klasörü olmalıdır.
Videolar da bu Anime klasörüne yerleştirilir.
Arşiv dosyaları hakkında daha fazla bilgi için aşağıya bakın.
Aşağıdaki örneğe başvurabilirsiniz:

:::info Örnek
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
    <span class="folder root">[depolama konumunuz]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
      <span class="folder main">[anime başlığı]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Dosya" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
          <span class="file jpg">ep01<span class="file-extension">.mp4</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
          <span class="file jpg">ep02<span class="file-extension">.mkv</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
