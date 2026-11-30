---
title: Yerel kaynak
titleTemplate: Kılavuzlar
description: Kendi medyalarını indirip düzenlemek isteyen kullanıcılar için.
---

# Yerel kaynak {#local-source}

Medyalarınızı kendiniz indirip düzenlemeyi seviyorsanız, kendi serilerinizi Nekoyomi'de nasıl yöneteceğinizi bilmek isteyeceksiniz.

::: warning
Bu sayfa bazı gelişmiş özellikleri ele alır.
:::

## Uygulamadan içe aktarma {#importing-from-the-app}

Seri eklemenin en kolay yolu, dosya yöneticisi kullanmadan doğrudan **Nekoyomi**'nin içinden içe aktarmaktır.

1. <nav to="sources"> bölümünü açın ve **Yerel kaynak**'a dokunun.
1. Araç çubuğundaki **İçe aktar** düğmesine dokunun.
1. Seri için bir başlık girin.
1. **Dosya ekle** veya **Klasör ekle** seçeneğine dokunun ve içe aktarmak istediğiniz şeyi seçin. Bölüm alt klasörleri bölüm olarak korunur.
1. Onaylayın; seri Yerel kaynakta görünür.

**Nekoyomi** dosyaları kendi `local` klasörüne kopyalar, bu yüzden orijinal dosyalarınıza dokunulmaz.

::: tip Yerel serileri silme
Yerel kaynaktaki bir seriye uzun basın ve onu ve kopyalanan dosyalarını kaldırmak için **Yerelden sil** seçeneğini seçin.
Aynı başlığı daha sonra tekrar içe aktarırsanız sıfırdan başlar.
:::

::: tip Light novel'lar
`.epub` biçimindeki metin novel'ları için bunun yerine **Yerel novel kaynağı**'nı kullanın. [Light novel kılavuzuna](/docs/guides/novels#local-novels) bakın.
:::

## Yerel seri oluşturma {#creating-local-series}

1. Depolama konumu olarak belirttiğiniz yerde (ör. `/Nekoyomi/`) bir `local` klasörü bulunmalıdır. Doğru yapılandırılmış serileri bunun içine yerleştirin (ör. `/Nekoyomi/local/`).

    > Serileri klasörler hâlinde ekliyorsanız, görsellerin galeride görünmemesi için yerel klasöre `.nomedia` adlı bir dosya eklemeniz önerilir.

1. Artık seriye <nav to="sources"> bölümünde **Yerel kaynak** altından erişebilmelisiniz.

Daha fazla bölüm eklerseniz bölüm listesini elle yenilemeniz gerekir (listeyi aşağı çekerek).

Desteklenen bölüm biçimleri, içinde resimler bulunan klasörler (`.jpg`, `.png` vb.) veya arşiv dosyalarıdır (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` ve `EPUB`).
`.epub` biçimindeki light novel'ları metin olarak okumak için bunun yerine [Yerel novel kaynağı](/docs/guides/local-novel-source/)'nı kullanın.
Ancak klasörler ve `ZIP`/`CBZ` ile daha iyi performans bekleyebilirsiniz.

Tek bir klasörün veya arşiv dosyasının tek bir bölüm olarak değerlendirildiğini unutmayın. Örneğin Nekoyomi, birden fazla bölüm içeren bir `EPUB` dosyasını uygulama içinde otomatik olarak ayrı bölümlere bölmez.

### Klasör yapısı {#folder-structure}

Yerel serilerin doğru işlenebilmesi için Nekoyomi belirli bir klasör yapısı gerektirir.
Yerel seriler `local` klasöründen okunur.
Her serinin bir `Series` klasörü ve bir `Chapter` klasörü olmalıdır.
Resimler de bölüm klasörüne yerleştirilir.
Arşiv dosyaları hakkında daha fazla bilgi için aşağıya bakın.
Aşağıdaki örneğe başvurabilirsiniz:

:::info Örnek
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
    <span class="folder root">[depolama konumunuz]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
      <span class="folder main">[seri başlığı]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Dosya" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder">chapter_n</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Nekoyomi tek bir seride üç bölüm görür.
Resimlerin bulunduğu klasörün yolu hem seri başlığını hem de bölüm adını içermelidir (yukarıda görüldüğü gibi).

### Arşiv dosyaları {#archive-files}

`ZIP`/`CBZ` gibi arşiv dosyaları desteklenir, ancak içlerindeki klasör yapısı desteklenmez.
Arşiv dosyasının içindeki tüm klasörler yok sayılır.
Arşivi `Series` klasörünün içine koymalısınız; arşivin adı `Chapter` başlığı olur.
Klasör yapısından bağımsız olarak arşivin içindeki tüm resimler o bölümün sayfaları olur.

#### Örnek {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
    <span class="folder root">[depolama konumunuz]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
      <span class="folder main">[seri başlığı]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Dosya" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Sıkıştırılmış dosya" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Dosya" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Dosya" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Sıkıştırılmış dosya" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Dosya" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Dosya" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Sıkıştırılmış dosya" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Dosya" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Dosya" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
