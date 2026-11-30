---
title: Gelişmiş düzenleme
titleTemplate: Yerel kaynak - Kılavuzlar
description: Kitaplığınızı daha iyi düzenlemek için yerel seri meta verilerinin gelişmiş düzenlenmesi.
---

# Gelişmiş düzenleme {#advanced-editing}
Kitaplığınızı daha iyi düzenlemek için yerel seri meta verilerinin gelişmiş düzenlenmesi.

## Yerel seri ayrıntılarını düzenleme {#editing-local-series-details}

Yerel serilere ayrıntı eklemek mümkündür.
Diğer kaynaklardaki serilerde olduğu gibi, seriye `author`, `artist`, `description` ve `genre` etiketleri gibi bilgiler eklersiniz.

Ayrıntıları yerel serinizle birlikte içe aktarmak için `details.json` adlı bir JSON dosyası oluşturmanız gerekir.
Bu dosya **Series** klasörünün içine yerleştirilmelidir.
Dosya, serinin genişletilmiş ayrıntılarını `JSON` biçiminde içerir.
Dosyanın nasıl oluşturulacağını aşağıdaki örnekte görebilirsiniz.
Dosya yerine yerleştirildikten sonra uygulama, seriyi ilk açtığınızda verileri yüklemelidir; ayrıntıları yenilemek için aşağı da çekebilirsiniz.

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
`details.json` dosyasını elle oluşturmak istemiyorsanız Android uygulaması [Koguma](https://github.com/ghostbear/koguma/releases/latest)'yı veya [bu web sitesini](https://aniyomi-local.netlify.app/manga) kullanabilirsiniz
:::

## Bölüm ayrıntılarını düzenleme {#editing-chapter-details}

Benzer şekilde, her bölümün ayrıntıları da bir JSON dosyasıyla özelleştirilebilir.

Ayrıntıları özelleştirmek için `chapters.json` adlı bir JSON dosyası oluşturun.
Bu dosya **Series** klasörünün içine yerleştirilmelidir.
Bu JSON dosyasının yapısı, JSON nesnelerinden oluşan bir liste olacaktır.
Her JSON nesnesi bir `chapter_number` anahtarı ve isteğe bağlı olarak `name`, `date_upload` veya `scanlator` anahtarlarını içermelidir.

Bir örnek aşağıdadır:

```json
[
  {
    "chapter_number": 1,
    "name": "Ch 1 - His Name Is...",
    "date_upload": "2022-03-22T00:00:00"
  },
  {
    "chapter_number": 1.5,
    "name": "Ch 1.5 - Genius",
    "scanlator": "TranslatingTeam"
  }
]
```
::: warning Bilginize
Nekoyomi bölümleri eşleştirmek için `chapter_number` anahtarını kullandığından, listedeki JSON nesnelerinin sırası önemli değildir.
:::

## Özel bir kapak görseli kullanma {#using-a-custom-cover-image}

Her yerel seri için kapak olarak özel bir görsel kullanmak da mümkündür.

Bunun için yalnızca `cover.jpg` olarak adlandırılması gereken görsel dosyasını seri klasörünün kök dizinine koymanız yeterlidir.
Uygulama bundan sonra yerel kaynak listesinde özel görselinizi kullanır.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
