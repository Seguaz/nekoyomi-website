---
title: Ekstensi
titleTemplate: Jelajahi - Pertanyaan yang Sering Diajukan
description: Pertanyaan yang Sering Diajukan tentang Ekstensi.
---

# Ekstensi {#extensions}
Pertanyaan yang Sering Diajukan tentang Ekstensi.

## Apa saja ekstensi dan sumber yang direkomendasikan? {#what-are-some-recommended-extensions-and-sources}
Nekoyomi mengharuskan Anda membawa konten sendiri dan tidak menyediakan apa pun.

::: info Penafian
**Nekoyomi** tidak bertanggung jawab atas sumber yang lambat, tidak dapat diakses, kehilangan bab/episode, atau memiliki kualitas gambar/video yang kurang baik, karena aplikasi ini tidak meng-host konten.
:::

## Mengaktifkan instalasi pihak ketiga {#enabling-third-party-installations}
::::tabs
== Android 8.0 dan yang lebih baru
Saat diminta ketika memasang ekstensi pertama Anda, izinkan instalasi aplikasi tidak dikenal dari sumber tersebut. Untuk Android yang lebih baru, aktifkan per aplikasi di **Instal aplikasi tidak dikenal**.

::: details Panduan video - Direkam di Android 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip Masih ada pertanyaan?
Jika Anda membutuhkan bantuan lebih lanjut terkait hal ini, baca [artikel ini](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie").
:::
== Android 7.1 dan yang lebih lama
Saat diminta ketika memasang ekstensi pertama Anda, izinkan instalasi aplikasi tidak dikenal dari sumber tersebut. Untuk Android yang lebih lama, aktifkan secara global di **Sumber tidak dikenal**.

::: details Panduan video - Direkam di Android 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## Repositori apa saja yang bisa saya tambahkan? {#which-repositories-can-i-add}
**Nekoyomi** bekerja dengan repositori ekstensi Aniyomi dan Mihon, termasuk yang menggunakan format ekstensi manga yang lebih baru (tachiyomix 1.6), seperti Keiyoushi.
Anda dapat menambahkan repositori melalui URL dasarnya atau melalui salah satu file indeksnya (`index.min.json`, `index.json`, atau `index.pb`).
Setiap ekstensi yang terpasang menunjukkan dari repositori mana ekstensi tersebut berasal.

Untuk repositori novel, lihat [panduan light novel](/docs/guides/novels#add-novel-sources).

## Bisakah saya memasang beberapa ekstensi sekaligus? {#can-i-install-several-extensions-at-once}
Ya. Ekstensi dimasukkan ke dalam antrean dan dipasang satu per satu, sehingga dialog instalasi sistem tidak bertumpuk.
Ekstensi yang sedang menunggu giliran menampilkan **Dalam antrean**.

## Mengapa saya tidak bisa memperbarui ekstensi? {#why-can-t-i-update-an-extension}
Jika versi baru ditandatangani dengan sertifikat yang berbeda (biasanya karena berasal dari repositori lain), Android tidak akan mengizinkannya menggantikan versi yang terpasang.
**Nekoyomi** menampilkan pesan saat hal ini terjadi: lepas ekstensi terlebih dahulu, lalu pasang kembali.

## Bagaimana cara melepas ekstensi? {#how-do-i-uninstall-an-extension}
Lepas ekstensi seperti aplikasi biasa: melalui pengaturan perangkat atau di **Nekoyomi**.

::: tip Melepas ekstensi
Di **Nekoyomi**, lepas ekstensi melalui <nav to="extensions">, lalu ketuk **Lepas** pada ekstensi yang dipilih.
:::
