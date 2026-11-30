---
title: Özel butonlar
titleTemplate: Oynatıcı ayarları
description: Özel butonları düzenleyin ve oluşturun.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Özel butonlar {#custom-buttons}

Bu bölüm özel butonları ve nasıl çalıştıklarını ele alır.

::: warning
Bu sayfa bazı gelişmiş özellikleri ele alır.
:::

## Özel butonlar nedir? {#what-are-custom-buttons}

Özel butonlar, oynatıcıdaki bir butona basarak lua kodu çalıştırmanın bir yolunu sunar. Nekoyomi ayrıca oynatıcının bazı kısımlarıyla etkileşim kurmak için bir arayüz de sağlar. Nekoyomi varsayılan olarak, girişleri atlamak için 85 saniye ileri saran bir butonla gelir. Süre, butona uzun basılarak değiştirilebilir.

## Özel buton ekleme {#adding-a-custom-button}

Özel buton eklemek için sağ alttaki **Ekle** butonuna basın. Bir butonun benzersiz bir başlığı ve basıldığında çalıştırılacak bir lua kodu olmalıdır. Ayrıca özel buton, uzun basıldığında çalıştırılacak kod ve oynatıcı başlatılırken bir kez çalıştırılacak kod da içerebilir.

## Özel butonu düzenleme {#editing-a-custom-button}

Yukarı veya aşağı ok, özel butonların sırasını belirler. Bir butonu birincil buton olarak ayarlamak için <TitleIcon name="custom_button_star"/>butonuna, özel bir butonu düzenlemek için <TitleIcon name="custom_button_edit"/>butonuna, özel bir butonu silmek için ise <TitleIcon name="custom_button_delete"/>butonuna basın.

::: warning Bilginize
Yalnızca bir buton birincil olarak ayarlanabilir ve bu buton oynatıcıda görünür. Diğerleri [Daha fazla](/docs/guides/video-player/sheets#more-sheet) alt sayfasında görünür.
:::

## Örnekler {#examples}

::: details +85 s
Bu buton varsayılan olarak eklenmiştir. Özel butona dokunmak, giriş atlama süresi kadar ileri sarar; uzun basmak ise anime için giriş süresini değiştirir.

**Lua kodu**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Lua kodu (uzun dokunma)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**Başlangıçta**:
```lua
function update_button(_, length)
  if length ~= nil then
    if length == 0 then
      aniyomi.hide_button()
      return
    else
      aniyomi.show_button()
    end
    aniyomi.set_button_title("+" .. length .. " s")
  end
end

if $isPrimary then
  mp.observe_property("user-data/current-anime/intro-length", "number", update_button)
end
```
  :::

::: details Debanding'i aç/kapat
Bu buton basıldığında debanding'i açıp kapatır, uzun basıldığında ise debanding eşiğini seçmek için bir seçici açar.

**Lua kodu**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Lua kodu (uzun dokunma)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Gelişmiş {#advanced}

Butonlar dahili olarak `mp.register_script_message()` aracılığıyla `call_button_<id>` ve `call_button_<id>_long` adlarıyla tetiklenir; burada `<id>` butonun kimliğidir (bir butonu düzenlerken sağ üstte gösterilir). Bu da örneğin bir tuş atamasıyla çağrılabilecekleri anlamına gelir. <nav to="gestures"> altında `Double tap (center)` seçeneği `custom` olarak ayarlanmışsa, `0x10002 script-message call_button_1_long` kimliği 1 olan özel butonun uzun basma işlemini çağırır.

Ayrıca bir özel butonda kendi kimliği için yer tutucu olarak `$id` kullanılabilir; `$isPrimary` ise geçerli butonun birincil buton olup olmadığını belirten bir boolean değer verir. Bu, bir kodu yalnızca birincil butonsa başlangıçta çalıştırmak istediğinizde işe yarayabilir; örnek için +85s'ye bakın.

## Lua arayüzü {#lua-interface}

Nekoyomi, hem özel butonlarda hem de lua betiklerinde kullanılabilen bir lua arayüzü sağlar.

::: info
Mevcut betikler ve özel butonlarla uyumluluk için arayüz, orijinal `aniyomi` adını korur (ör. `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Oynatıcıda bir [Metin](/docs/guides/video-player/#auto-play-is-off) gösterir.

* `text` (string) - Gösterilecek metin.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Arayüzü gizler.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Arayüzü gösterir.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Arayüzün görünürlüğünü açıp kapatır.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

[Alt yazı ayarları](/docs/guides/video-player/panels#subtitle-settings) panelini gösterir.

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

[Alt yazı gecikmesi](/docs/guides/video-player/panels#subtitle-delay) panelini gösterir.

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

[Ses gecikmesi](/docs/guides/video-player/panels#audio-delay) panelini gösterir.

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

[Video filtreleri](/docs/guides/video-player/panels#video-filters) panelini gösterir.

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Ekranda bir klavye gösterir.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Ekran klavyesini gizler.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Ekran klavyesinin görünürlüğünü açıp kapatır.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Özel butonun başlığını ayarlar.

* `text` (string) - Butona ayarlanacak metin.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Özel buton başlığını sıfırlar.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Birincil butonu oynatıcıdan gizler.

### `aniyomi.show_button()` {#aniyomi-show-button}

Birincil butonu gösterir.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Birincil butonun görünürlüğünü açıp kapatır.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Önceki bölüme geçer.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Sonraki bölüme geçer.

### `aniyomi.pause()` {#aniyomi-pause}

Oynatıcıyı duraklatır.

### `aniyomi.unpause()` {#aniyomi-unpause}

Oynatıcıyı devam ettirir.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Duraklatmayı açıp kapatır.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Bir değer kadar göreli olarak sarar. Geri sarmak için negatif bir sayı girin.

* `value` (integer) - Sarılacak saniye sayısı.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Bir konuma sarar.

* `value` (integer) - Sarılacak konum (saniye cinsinden).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

[seek_by](#aniyomi-seek-by-value) gibidir, ancak sarma dalgasında bir metin gösterir.

* `value` (integer) - Sarılacak saniye sayısı.
* `text` (string) - Gösterilecek metin.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

[seek_to](#aniyomi-seek-to-value) gibidir, ancak sarma dalgasında bir metin gösterir.

* `value` (integer) - Sarılacak konum (saniye cinsinden).
* `text` (string) - Gösterilecek metin.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Bir özelliğe tam sayı değeri atamak için bir çark seçici açar.

* `title` (string) - İletişim kutusunun başlığı.
* `name_format` (string) - Her girdinin biçimi. Yalnızca sayıyı göstermek için `%d` olarak ayarlayın.
* `start` (integer) - Tam sayı aralığının başlangıç değeri.
* `stop` (integer) - Tam sayı aralığının bitiş değeri.
* `step` (integer) - Tam sayı aralığının adım değeri.
* `property` (string) - Değerin atanacağı mpv özelliği.
