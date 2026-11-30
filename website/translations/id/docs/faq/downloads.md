---
title: Unduhan
titleTemplate: Pertanyaan yang Sering Diajukan
description: Pertanyaan yang Sering Diajukan tentang Unduhan.
---

# Unduhan {#downloads}
Pertanyaan yang Sering Diajukan tentang Unduhan.

## Bagaimana cara mengunduh beberapa bab/episode atau serial sekaligus? {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
Aplikasi ini tidak mendukung unduhan paralel dari satu sumber untuk mencegah kemungkinan pemblokiran IP akibat permintaan yang berlebihan.
Meskipun hal ini dapat memengaruhi kecepatan, cara ini lebih baik daripada membuat sebuah sumber tidak dapat diakses.

Perlu diketahui bahwa Nekoyomi akan mengunduh dari hingga lima sumber berbeda secara paralel.

## Mengapa unduhan saya berhenti di tengah jalan? {#why-did-my-downloads-stop-midway}
Unduhan yang berhenti di tengah jalan mungkin berkaitan dengan masalah koneksi jaringan atau masalah pada sumber.
**Nekoyomi** akan memberikan notifikasi tentang kesalahan yang terjadi selama upaya pengunduhan.

Jika koneksi Anda terputus, unduhan akan dijeda dan berlanjut dengan sendirinya saat koneksi kembali.

## Bagaimana cara melihat berapa banyak ruang yang digunakan unduhan saya? {#how-can-i-see-how-much-space-my-downloads-use}
Aktifkan **Tampilkan ukuran unduhan** di <nav to="appearance"> untuk melihat ukuran di penyimpanan dari setiap bab atau episode yang diunduh dalam daftarnya.

## Mengapa saya tidak bisa melihat unduhan saya? {#why-can-t-i-see-my-downloads}
Unduhan mungkin tidak terdeteksi karena beberapa faktor:

* Lokasi unduhan tidak dapat diakses.
  > Pastikan kartu SD terdeteksi dengan benar jika Anda menggunakannya.
* Perubahan nama sumber.
  > Ganti nama folder sumber agar sesuai dengan nama yang baru.
* Judul serial diubah oleh sumber.
  > Sesuaikan nama folder dengan nama yang diperbarui.
* Aplikasi belum mendeteksi file yang Anda pindahkan sendiri.
  > Buka <nav to="data-and-storage"> lalu ketuk **Mengindeks ulang unduhan**.

## Bisakah saya mengunduh novel? {#can-i-download-novels}
Ya. Bab novel dari ekstensi dapat diunduh dan dibaca secara offline di pembaca teks.
Bab tersebut muncul di tab **Manga** pada antrean unduhan. Karena disimpan sebagai teks, **Simpan sebagai arsip CBZ** tidak berlaku untuknya.

## Bagaimana cara mengelola apa yang sedang diunduh? {#how-do-i-manage-what-s-downloading}
Buka <nav to="download-queue"> untuk mengelola unduhan dalam antrean.

Batalkan semua item dengan mengeklik tombol **Overflow** di samping bab serial atau di pojok kanan atas.

Untuk mengubah urutan antrean, tekan lama lalu seret ikon `=` di samping item antrean.

## Bisakah saya menggunakan penyimpanan internal dan kartu SD eksternal sekaligus? {#can-i-use-both-internal-storage-and-external-sd-card-storage}
Tidak, Anda harus memilih satu lokasi saja. Penyimpanan internal bekerja lebih baik daripada kartu SD eksternal.

## Mengapa galeri foto perangkat saya berisi gambar mini serial dan episode? {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
Secara bawaan, **Nekoyomi** biasanya mencegah gambar/video serial dalam unduhan muncul di galeri foto perangkat Anda melalui file `.nomedia`.
Namun, dalam beberapa kasus, cara ini mungkin tidak berfungsi sebagaimana mestinya.

Solusi cepatnya adalah membuat file `.nomedia` sendiri, beri nama persis seperti itu, lalu letakkan di folder unduhan Anda. Jika masalahnya berkaitan dengan sumber lokal, letakkan file `.nomedia` di folder lokal yang bersangkutan.
