---
title: İzleme
titleTemplate: Kılavuzlar
description: İzleme, kitaplığınızı farklı çevrimiçi hizmetlerle takip etmenize yardımcı olur.
---

# İzleme {#tracking}
İzleme, okuduğunuz bölümleri desteklenen izleyicilere otomatik olarak göndermenize yardımcı olur; böylece neyi ne zaman okuduğunuzu çevrimiçi olarak takip edebilirsiniz.

## Hizmetler {#services}

[MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [MangaUpdates](https://www.mangaupdates.com/), [Shikimori](https://shikimori.one/), [Bangumi](https://bangumi.tv/) ve [Kitsu](https://kitsu.io/).

- İzleme her girdi için elle ayarlanır.
- Bir bölümü izlendi olarak işaretleyip izlemek için bölümün belirli bir yüzdesini (Oynatıcı ayarlarından ayarlanır) izlemeniz, bir bölümü okundu olarak işaretleyip izlemek için ise son sayfasını okumanız gerekir.
- Bölümleri sayaca dokunarak veya onu sürükleyerek ayarlayın.
- Çevrimdışı ilerleme, çevrimiçi olduğunuzda senkronize edilir.
- Başlangıç tarihi otomatik olarak ayarlanır.
- Tamamlanma durumu otomatik olarak güncellenir.
- İzleme tek yönlüdür: **Nekoyomi -> İzleyici**.

## Gelişmiş hizmetler {#enhanced-services}

::::tabs
==Komga
- Ayrıca oturum açmak gerekmez.
- Otomatik izleme.
- Yalnızca **Komga** kaynaklarıyla çalışır.
- Yerel bölümler için iki yönlü senkronizasyon.
- Elle okundu olarak işaretlenen bölümler gecikmeli senkronize edilir.
- Kitaplığa eklerken otomatik izleme: <nav to="tracking">.

> Nasıl kurulacağını [Komga](https://komga.org/) web sitesinden öğrenin.
==Kavita
> Nasıl kurulacağını [Kavita](https://www.kavitareader.com/) web sitesinden öğrenin.
==Suwayomi
> Nasıl kurulacağını [Suwayomi](https://suwayomi.org/) web sitesinden öğrenin.
::::

## Light novel'lar {#light-novels}

Novel'larda da **İzleme** düğmesi vardır ve manga ile aynı izleyicileri kullanırlar.
Ancak çoğu izleyici light novel'ları arama sonuçlarına dahil etmez, bu yüzden okuduğunuz novel'ı bulamayabilirsiniz.

## Genel sorular {#general-questions}

### İzleyicilere nasıl giriş yaparım? {#how-do-i-log-in-to-trackers}
1. <nav to="tracking"> bölümüne gidin.
1. Giriş yapmaya başlamak için istediğiniz izleyiciye dokunun.

### Her seri için izlemeyi nasıl ayarlarım? {#how-do-i-set-up-tracking-for-each-series}
1. Seriyi açın.
1. **İzleme**'ye dokunun.
1. İstediğiniz hizmet için **İzleme ekle**'ye dokunun.

::: tip
Eşleşme yoksa arama sorgusunu da değiştirebilirsiniz.
:::

### Kitsu ile nasıl giriş yaparım? {#how-do-i-log-in-with-kitsu}
Kitsu ile giriş yapmak için kullanıcı adı olarak e-posta adresinizi kullanmanız gerekir.

### MyAnimeList'te bir seriyi bulamıyor musunuz? {#can-t-find-a-series-on-myanimelist}
Bir seriyi adıyla bulamıyorsanız onu MyAnimeList'te arayabilir, ardından **Nekoyomi**'de şu biçimi kullanarak arayabilirsiniz: `id:<id from series URL>`.

MAL profil listenizdeki bir seriyi de şu biçimde arayarak bulabilirsiniz: `my:<series name>`.

::: warning Bilginize
İlgili GitHub sorunu: [#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### Kitaplığınızdaki izlenen/izlenmeyen serileri bulma {#finding-tracked-untracked-series-in-your-library}
<nav to="main_library"> bölümüne gidin, ardından **Filtrele (sağ üst) -> Filtrele sekmesi** ve sonra **İzleniyor** seçeneğini değiştirin.
Birden fazla izleyicide oturum açtıysanız dahil etmek veya hariç tutmak istediğiniz izleyiciyi değiştirin.
