---
title: Depolama
titleTemplate: Sıkça Sorulan Sorular
description: Depolama izinlerini anlamak.
---

# Depolama konumu {#storage-location}

Nekoyomi, otomatik yedeklemeler, bölüm indirmeleri ve Yerel kaynak dahil olmak üzere birçok şeyi seçilen bir depolama konumunda yönetir.

Klasör yapısı aşağıda gösterilmiştir:

:::info Örnek
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
    <span class="folder root">[seçtiğiniz depolama konumu]</span>
    <li>
      <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Dosya" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Dosya" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder dynamic">Kaynak adı (LANG)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
                <span class="folder dynamic">Anime başlığı</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="Video" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
                <span class="folder dynamic">Seri başlığı</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="Sıkıştırılmış dosya" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="Sıkıştırılmış dosya" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder dynamic">Anime başlığı</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder dynamic">Diğer anime başlığı</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder dynamic">Seri başlığı</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Sıkıştırılmış dosya" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Sıkıştırılmış dosya" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder dynamic">Diğer seri başlığı</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Sıkıştırılmış dosya" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder dynamic">Novel başlığı</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Dosya" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="Dosya" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Yazı tipi dosyası" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Yazı tipi dosyası" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Betik dosyası" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Klasör" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Betik yapılandırma dosyası" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Yedek dosyası adlarının önekleri, çatallar arasında olası çakışmaları önlemek için uygulamaya özeldir.

## v0.14.x veya önceki sürümlerden geçiş {#migrating-from-v0-14-x-or-earlier}

Daha önce varsayılan konumları kullanıyorduysanız mevcut `Nekoyomi` klasörünü seçmeniz yeterlidir.

::: warning
Mevcut bir `downloads` klasörünüz varsa onun üst klasörünü seçmeli (varsa; depolamanızın kök dizinini seçmekten kaçının) veya indirmelerinizi yeni bir konuma taşımalısınız.

Yukarıdaki örnekte `downloads` klasörünün ayarlanan konumun _içinde_ bir klasör olduğuna ve her kaynağın klasörünün o `downloads` klasörünün _içinde_ bulunduğuna dikkat edin.
:::

Depolama konumunuzu değiştirmeniz gerekiyorsa veya dosyaları uygulamanın dışından taşıdıysanız, <nav to="data-and-storage"> (veya <nav to="advanced">) bölümüne gidip **İndirmeleri tekrar kontrol et** seçeneğine dokunarak uygulamayı dosyaları yeniden kontrol etmeye zorlamanız gerekebilir.

# Kapsamlı Depolama {#scoped-storage}

Android 11'den bu yana çoğu uygulama, kullanıcıların güvenliğini artırmak ve uygulamaların cihazdaki her şeyi okuyamaması için [Kapsamlı Depolama](https://developer.android.com/about/versions/11/privacy/storage) (Scoped Storage) kullanmak zorundadır.

**Kapsamlı Depolama**'nın gelişi, **Nekoyomi**'deki depolamayla ilgili çeşitli işlevleri etkiler.
Bu işlevler, [burada](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/) ayrıntılı olarak ele alındığı gibi **Kapsamlı Depolama**'nın doğası gereği getirdiği gecikme nedeniyle yavaşlayabilir.

Bu durum bölüm silme, kitaplık yükleme süreleri, indirmeler veya yerel kaynak gibi yerel dosyalara erişim ve daha fazlasını etkileyebilir. Gecikme sizin için önemliyse, her zaman olduğu gibi SD kartlar yerine dahili depolama kullanmanız önerilir.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
