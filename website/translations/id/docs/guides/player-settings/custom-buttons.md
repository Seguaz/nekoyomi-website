---
title: Tombol kustom
titleTemplate: Pengaturan pemutar
description: Edit dan buat tombol kustom.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Tombol kustom {#custom-buttons}

Bagian ini membahas tombol kustom dan cara kerjanya.

::: warning
Halaman ini membahas beberapa fitur lanjutan.
:::

## Apa itu tombol kustom? {#what-are-custom-buttons}

Tombol kustom memungkinkan Anda menjalankan kode lua dengan menekan sebuah tombol di pemutar. Nekoyomi juga menyediakan antarmuka untuk berinteraksi dengan beberapa bagian pemutar. Secara bawaan, Nekoyomi dilengkapi tombol untuk melompat 85 detik ke depan yang ditujukan untuk melewati intro. Durasinya dapat diubah dengan menekan lama tombol tersebut.

## Menambahkan tombol kustom {#adding-a-custom-button}

Untuk menambahkan tombol kustom, tekan tombol **Tambah** di kanan bawah. Sebuah tombol harus memiliki judul yang unik, beserta kode lua yang akan dijalankan saat tombol ditekan. Selain itu, tombol kustom juga dapat berisi kode yang dijalankan saat tombol ditekan lama, serta kode yang dijalankan sekali saat pemutar dimulai.

## Mengedit tombol kustom {#editing-a-custom-button}

Panah atas atau bawah menentukan urutan tombol kustom. Tekan tombol <TitleIcon name="custom_button_star"/>untuk menjadikan sebuah tombol sebagai tombol utama, <TitleIcon name="custom_button_edit"/>untuk mengedit tombol kustom, dan <TitleIcon name="custom_button_delete"/>untuk menghapus tombol kustom.

::: warning Sebagai informasi
Hanya satu tombol yang dapat dijadikan tombol utama, dan tombol itulah yang akan muncul di pemutar. Tombol lainnya akan muncul di lembar [Lebih lanjut](/docs/guides/video-player/sheets#more-sheet).
:::

## Contoh {#examples}

::: details +85 s
Tombol ini sudah ditambahkan secara bawaan. Mengetuk tombol kustom ini akan melompat maju sesuai durasi lewati intro, dan menekannya lama akan mengubah durasi intro untuk anime tersebut.

**Kode lua**:
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Kode lua (tekan tahan)**:
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**Saat memulai**:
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

::: details Aktifkan/nonaktifkan debanding
Tombol ini akan mengaktifkan atau menonaktifkan debanding saat ditekan, dan akan membuka pemilih untuk memilih ambang debanding saat ditekan lama.

**Kode lua**:
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Kode lua (tekan tahan)**:
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Lanjutan {#advanced}

Secara internal, tombol dijalankan melalui `mp.register_script_message()` dengan nama `call_button_<id>` dan `call_button_<id>_long`, dengan `<id>` adalah id tombol (ditampilkan di kanan atas saat mengedit tombol). Artinya, tombol-tombol ini dapat dipanggil, misalnya, melalui pintasan tombol. Jika `Double tap (center)` diatur ke `custom` di <nav to="gestures">, maka `0x10002 script-message call_button_1_long` akan memanggil aksi tekan lama dari tombol kustom dengan id 1.

Selain itu, `$id` dapat digunakan di dalam tombol kustom sebagai placeholder untuk id tombol itu sendiri, dan `$isPrimary` akan menghasilkan nilai boolean yang menunjukkan apakah tombol saat ini adalah tombol utama. Ini berguna jika Anda hanya ingin menjalankan kode saat pemutar dimulai apabila tombol tersebut adalah tombol utama; lihat +85s sebagai contoh.

## Antarmuka lua {#lua-interface}

Nekoyomi menyediakan antarmuka lua yang dapat digunakan baik di tombol kustom maupun di skrip lua.

::: info
Demi kompatibilitas dengan skrip dan tombol kustom yang sudah ada, antarmuka ini tetap menggunakan nama aslinya, `aniyomi` (misalnya `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Menampilkan [teks](/docs/guides/video-player/#auto-play-is-off) di pemutar.

* `text` (string) - Teks yang akan ditampilkan.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Menyembunyikan UI.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Menampilkan UI.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Menampilkan atau menyembunyikan UI.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Menampilkan panel [Pengaturan subtitel](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Menampilkan panel [Penundaan subtitle](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Menampilkan panel [Penundaan audio](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Menampilkan panel [Filter video](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Menampilkan keyboard di layar.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Menyembunyikan keyboard di layar.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Menampilkan atau menyembunyikan keyboard di layar.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Mengatur judul tombol kustom.

* `text` (string) - Teks yang akan dijadikan judul tombol.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Mengatur ulang judul tombol kustom.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Menyembunyikan tombol utama dari pemutar.

### `aniyomi.show_button()` {#aniyomi-show-button}

Menampilkan tombol utama.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Menampilkan atau menyembunyikan tombol utama.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Beralih ke episode sebelumnya.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Beralih ke episode berikutnya.

### `aniyomi.pause()` {#aniyomi-pause}

Menjeda pemutar.

### `aniyomi.unpause()` {#aniyomi-unpause}

Melanjutkan pemutar.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Menjeda atau melanjutkan pemutaran.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Melompat secara relatif sejauh nilai tertentu. Masukkan angka negatif untuk melompat mundur.

* `value` (integer) - Jumlah detik untuk melompat.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Melompat ke suatu posisi.

* `value` (integer) - Posisi tujuan lompatan (dalam detik).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Seperti [seek_by](#aniyomi-seek-by-value), tetapi menampilkan teks di efek riak pencarian.

* `value` (integer) - Jumlah detik untuk melompat.
* `text` (string) - Teks yang akan ditampilkan.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Seperti [seek_to](#aniyomi-seek-to-value), tetapi menampilkan teks di efek riak pencarian.

* `value` (integer) - Posisi tujuan lompatan (dalam detik).
* `text` (string) - Teks yang akan ditampilkan.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Membuka pemilih roda untuk menetapkan nilai bilangan bulat ke sebuah properti.

* `title` (string) - Judul dialog.
* `name_format` (string) - Format setiap entri. Atur ke `%d` untuk hanya menampilkan angkanya.
* `start` (integer) - Nilai awal rentang bilangan bulat.
* `stop` (integer) - Nilai akhir rentang bilangan bulat.
* `step` (integer) - Nilai langkah rentang bilangan bulat.
* `property` (string) - Properti mpv yang akan diberi nilai.
