---
title: Yerel novel kaynağı
titleTemplate: Kılavuzlar
description: Yerel novel kaynağı ile kendi EPUB light novel'larınızı Nekoyomi'de okuyun.
---

# Yerel novel kaynağı {#local-novel-source}

Light novel'larınız `.epub` dosyaları olarak elinizdeyse, onları **Nekoyomi**'de **Yerel novel kaynağı** ile okuyabilirsiniz.
Novel kitaplığınıza, güncellemelerinize ve geçmişinize giderler ve [metin okuyucuda](/docs/guides/novels#reading) açılırlar.

## Uygulamadan içe aktarma {#importing-from-the-app}

Novel eklemenin en kolay yolu, dosya yöneticisi kullanmadan doğrudan **Nekoyomi**'nin içinden içe aktarmaktır.

1. <nav to="main_browse"> bölümündeki **Novel kaynakları** sekmesini açın ve **Yerel novel kaynağı**'na dokunun.
1. Araç çubuğundaki **İçe aktar** düğmesine dokunun.
1. Novel için bir başlık girin.
1. **Dosya ekle** veya **Klasör ekle** seçeneğine dokunun ve `.epub` dosyalarınızı seçin. Diğer dosya türleri atlanır.
1. **İçe aktar**'a dokunun; novel Yerel novel kaynağında görünür.

**Nekoyomi** dosyaları kendi `localnovel` klasörüne kopyalar, bu yüzden orijinal dosyalarınıza dokunulmaz.
Daha sonra başka ciltler eklemek için onları aynı başlıkla içe aktarın.

::: tip Yerel novel'ları silme
Yerel novel kaynağındaki bir novel'a uzun basın ve onu ve kopyalanan dosyalarını kaldırmak için **Yerelden sil** seçeneğini seçin.
:::

## Yerel novel oluşturma {#creating-local-novels}

1. Depolama konumunuzda (ör. `/Nekoyomi/`) bir `localnovel` klasörü bulunmalıdır. Novel'larınızı bunun içine yerleştirin (ör. `/Nekoyomi/localnovel/`).
1. Artık novel'lara <nav to="main_browse"> bölümündeki **Novel kaynakları** sekmesinde, **Yerel novel kaynağı** altından erişebilmelisiniz.

Daha sonra başka dosyalar eklerseniz, bölüm listesini yenilemek için listeyi aşağı çekin.

Desteklenen biçim: `.epub`.

### Klasör yapısı {#folder-structure}

Her novel'ın `localnovel` içinde kendi klasörü olmalıdır. Klasörün adı, novel'ın başlığıdır.
İçindeki her `.epub` dosyası bir bölümdür, böylece her cilt için bir dosyanız olabilir.
Bölümler, dosya adlarına göre numaralandırılır.

:::info Örnek
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
    <span class="folder root">[depolama konumunuz]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
      <span class="folder main">[novel başlığı]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Dosya" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Dosya" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Dosya" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## Kapaklar ve ayrıntılar {#covers-and-details}

- **Kapak:** novel'ın klasöründeki `cover` adlı bir görsel (ör. `cover.jpg`) kapak olarak kullanılır. Böyle bir görsel yoksa **Nekoyomi**, ilk `.epub` dosyasının ilk görselini kullanır ve onu `cover.jpg` olarak kaydeder.
- **Yazar ve açıklama:** `.epub` dosyalarından okunur.
- **Bölüm adları:** her bölüm, kendi `.epub` dosyasında kayıtlı olan başlığı alır.

Ayrıntıları kendiniz belirlemek için, [gelişmiş düzenleme kılavuzunda](/docs/guides/local-manga-source/advanced) açıklandığı gibi novel'ın klasörüne bir `details.json` dosyası (ve bölüm adları için bir `chapters.json` dosyası) ekleyin. Novel'lar için de aynı şekilde çalışır.

::: tip
Çoğunlukla resimlerden oluşan bir `.epub` (örneğin bir manga cildi) metin okuyucu yerine manga okuyucuda açılır.
Yerel novel'lar zaten cihazınızda bulunduğu için indirilemez.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
