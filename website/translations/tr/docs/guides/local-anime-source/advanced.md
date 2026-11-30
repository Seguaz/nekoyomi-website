---
title: Gelişmiş düzenleme
titleTemplate: Yerel anime kaynağı - Kılavuzlar
description: Kitaplığınızı daha iyi düzenlemek için yerel anime meta verilerinin gelişmiş düzenlenmesi.
---

# Gelişmiş düzenleme {#advanced-editing}
Kitaplığınızı daha iyi düzenlemek için yerel anime meta verilerinin gelişmiş düzenlenmesi.

## Yerel anime ayrıntılarını düzenleme {#editing-local-anime-details}

Yerel animelere ayrıntı eklemek mümkündür.
Diğer kaynaklardaki animelerde olduğu gibi, seriye `author`, `artist`, `description` ve `genre` etiketleri gibi bilgiler eklersiniz.

Ayrıntıları yerel animenizle birlikte içe aktarmak için `details.json` adlı bir JSON dosyası oluşturmanız gerekir.
Bu dosya **Anime** klasörünün içine yerleştirilmelidir.
Dosya, serinin genişletilmiş ayrıntılarını `JSON` biçiminde içerir.
Dosyanın nasıl oluşturulacağını aşağıdaki örnekte görebilirsiniz.
Dosya yerine yerleştirildikten sonra uygulama, animeyi ilk açtığınızda verileri yüklemelidir; ayrıntıları yenilemek için aşağı da çekebilirsiniz.

Aşağıdaki örneği kopyalayıp ayrıntıları ihtiyacınıza göre düzenleyebilirsiniz:

```json
{
  "title": "Example Title",
  "author": "Example Author",
  "artist": "Example Artist",
  "description": "Example Description",
  "genre": ["genre 1", "genre 2", "etc"],
  "status": "0",
  "_status values": ["0 = Unknown", "1 = Ongoing", "2 = Completed", "3 = Licensed", "4 = Publishing finished", "5 = Cancelled", "6 = On hiatus"]
}
```
::: tip
`details.json` dosyasını elle oluşturmak istemiyorsanız [bu web sitesini](https://aniyomi-local.netlify.app) kullanabilirsiniz
:::

## Bölüm ayrıntılarını düzenleme {#editing-episode-details}

Benzer şekilde, her bölümün ayrıntıları da bir JSON dosyasıyla özelleştirilebilir.

Ayrıntıları özelleştirmek için `episodes.json` adlı bir JSON dosyası oluşturun.
Bu dosya **Anime** klasörünün içine yerleştirilmelidir.
Bu JSON dosyasının yapısı, JSON nesnelerinden oluşan bir liste olacaktır.
Her JSON nesnesi bir `episode_number` anahtarı ve isteğe bağlı olarak `name`, `date_upload` veya `scanlator` anahtarlarını içermelidir.

Bir örnek aşağıdadır:

```json
[
  {
    "episode_number": 1,
    "name": "Ep 1 - Good vs. Evil",
    "date_upload": "2023-01-26T00:00:00"
  },
  {
    "episode_number": 1.5,
    "name": "Ep 1.5 - Inori",
    "scanlator": "Ending"
  }
]
```
::: warning Bilginize
Nekoyomi bölümleri eşleştirmek için `episode_number` anahtarını kullandığından, listedeki JSON nesnelerinin sırası önemli değildir.
:::

## Özel bir kapak görseli kullanma {#using-a-custom-cover-image}

Her yerel seri için kapak olarak özel bir görsel kullanmak da mümkündür.

Bunun için yalnızca `cover.jpg` olarak adlandırılması gereken görsel dosyasını anime klasörünün kök dizinine koymanız yeterlidir.
Uygulama bundan sonra yerel anime kaynağı listesinde özel görselinizi kullanır.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
