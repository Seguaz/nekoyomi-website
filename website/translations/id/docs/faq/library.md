---
title: Pustaka
titleTemplate: Pertanyaan yang Sering Diajukan
description: Pertanyaan yang Sering Diajukan tentang Pustaka.
---

# Pustaka {#library}
Pertanyaan yang Sering Diajukan tentang Pustaka.

## Mengapa Pembaruan Global melewati beberapa entri? {#why-is-global-update-skipping-entries}
Secara bawaan, aplikasi ini melewati pembaruan untuk entri yang memenuhi kriteria berikut:

* Memiliki episode yang belum ditonton/bab yang belum dibaca
* Belum pernah dimulai
* Berstatus "**Selesai**"
* Belum diperkirakan memiliki bab baru

Aturan ini hanya berlaku untuk pembaruan otomatis, bukan untuk pemuatan ulang yang Anda mulai sendiri.

Strategi ini mencegah beban yang tidak perlu, yang dapat membuat sumber menerapkan tindakan terhadap **Nekoyomi**.
Untuk mengelola entri yang jarang atau tidak pernah diperbarui, pertimbangkan untuk menggunakan kategori dan mengecualikannya dari pembaruan.

Kami menyarankan untuk menggunakan pengaturan bawaan dan memprioritaskan episode yang belum ditonton untuk ditonton serta bab yang belum dibaca untuk dibaca.

Jika Anda ingin menonaktifkan notifikasi tentang item yang dilewati, Anda dapat melakukannya di <nav to="advanced"> lalu **Kelola notifikasi** (memerlukan Android 8 atau yang lebih baru).

## Mengapa saya diperingatkan tentang pembaruan dan unduhan massal yang besar? {#why-am-i-warned-about-large-bulk-updates-and-downloads}
Beban server yang berlebihan dapat memicu tindakan anti-**Nekoyomi** dari sumber. Lihat pertanyaan sebelumnya untuk konteks lebih lanjut. Pemeriksaan pembaruan dan unduhan yang berjalan lama juga dapat memengaruhi daya tahan baterai perangkat Anda.

Untuk mengurangi masalah ini:

* Gunakan kategori untuk membagi pustaka Anda ("Menonton", "Rencana Ditonton", "Selesai", dll.).
* Perbarui hanya kategori "Menonton" dengan membuka <nav to="library">, lalu ketuk **Kategori** di bawah **Pembaruan** (atau **Kategori novel** untuk novel).
* Jika peringatan masih muncul, buat kategori baru untuk entri yang jarang diperbarui (seperti serial bulanan atau yang sedang hiatus) dan atur pembaruan global agar menargetkan kategori "Menonton" yang lebih sering diperbarui.

## Mengapa pembaruan pustaka tidak berjalan? {#why-aren-t-library-updates-working}
Beberapa skin Android (misalnya **MIUI**) menghemat baterai secara agresif, sehingga dapat mematikan aplikasi yang berjalan di latar belakang.

Masukkan **Nekoyomi** ke daftar putih penghemat baterai Anda dengan membuka <nav to="advanced"> lalu mengetuk **Nonaktifkan optimisasi baterai**.

Jika tidak berhasil, lihat [Don't Kill My App](https://dontkillmyapp.com/) untuk mengetahui cara menonaktifkan opsi penghemat baterai tertentu di perangkat Anda.

## Bagaimana cara melihat jumlah episode/bab yang diunduh? {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
Lencana dapat diaktifkan dengan membuka <nav to="main_library">, lalu masuk ke **Filter** dan mengeklik tab **Tampilan**.
Kemudian, di bagian bawah, pilih **Lencana unduhan**.

## Bagaimana cara mengelompokkan beberapa entri ke dalam satu serial? {#how-do-i-group-several-entries-into-one-series}
Tekan lama entri yang ingin Anda kelompokkan, tekan **Kelompokkan ke dalam serial**, lalu beri nama serial tersebut.
Serial tersebut menjadi folder dengan lencana jumlah. Ketuk folder itu untuk melihat entri di dalamnya.

Dari menu <nav to="overflow"> folder tersebut (atau dengan menekannya lama), Anda dapat mengganti namanya, mengatur sampul kustom atau kolase 2×2, atau membubarkan kelompoknya.

## Bagaimana cara mengelompokkan pustaka saya menurut sumber, status, atau tag? {#how-do-i-group-my-library-by-source-status-or-tag}
Buka <nav to="main_library">, buka **Filter**, lalu pilih tab **Kelompok**.
Anda dapat mengelompokkan menurut sumber, status, bahasa, tag, atau status pelacakan. Kategori Anda tidak akan berubah.

## Bagaimana cara memfilter pustaka saya berdasarkan tag? {#how-do-i-filter-my-library-by-tags}
Buka <nav to="main_library">, buka **Filter**, lalu bentangkan bagian **Tag**.
Ketuk sebuah tag sekali untuk hanya menampilkan entri yang memilikinya, dan ketuk lagi untuk menyembunyikan entri tersebut. Tekan **Atur ulang** untuk menghapus semuanya.

## Bagaimana cara menjaga entri tetap di atas sebuah kategori? {#how-do-i-keep-entries-at-the-top-of-a-category}
Tekan lama entri tersebut lalu tekan **Tandai**.
Entri yang disematkan selalu berada di atas entri lain dalam kategorinya dan menampilkan lencana paku payung.

## Bagaimana cara melihat berapa kali saya telah menonton atau membaca sesuatu? {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
Setiap kali Anda menyelesaikan sebuah episode atau bab, hal itu akan dihitung, termasuk menonton ulang dan membaca ulang.
Setelah jumlahnya lebih dari satu, jumlah tersebut ditampilkan sebagai `×N` di daftar episode atau bab.

Anda juga dapat mengurutkan pustaka Anda berdasarkan **Jumlah ditonton** atau **Jumlah dibaca**.

## Bisakah saya menampilkan episode atau bab dalam bentuk kisi? {#can-i-show-episodes-or-chapters-as-a-grid}
Ya. Di sebuah entri, buka menu **Filter** pada daftar episode atau bab, masuk ke tab **Tampilan**, lalu aktifkan **Tampilan kisi (2 kolom)**.

## Seberapa sering pustaka dapat diperbarui secara otomatis? {#how-often-can-the-library-update-automatically}
Di <nav to="library">, atur **Pembaruan otomatis** di bawah **Pembaruan**.
Interval terpendek adalah setiap 12 jam, agar sumber tidak terbebani secara berlebihan.

## Bisakah saya memilih jam pembaruan pustaka? {#can-i-choose-what-time-the-library-updates}
Ya. Di <nav to="library">, atur **Perbarui pada waktu tertentu** di bawah **Pembaruan**.
Opsi ini tersedia untuk interval pembaruan harian dan yang lebih lama.

## Bisakah saya menyinkronkan antara beberapa perangkat? {#can-i-sync-between-multiple-devices}
**Nekoyomi** tidak dapat melakukan sinkronisasi antarperangkat.
Gunakan fitur [pencadangan dan pemulihan](/docs/guides/backups), termasuk [pencadangan otomatis](/docs/guides/backups#enabling-automatic-backups), untuk memindahkan database serial dan konten ke perangkat lain.

## Bagaimana cara mengabaikan episode duplikat? {#how-can-i-ignore-duplicate-episodes}
Menghadapi serial yang diterjemahkan oleh beberapa grup sehingga menghasilkan rilis episode duplikat?

Beri tanda (bookmark) pada episode yang tidak diinginkan atau tandai sebagai sudah ditonton, lalu buka menu **Filter**, pastikan Anda berada di tab **Filter**, lalu ketuk dua kali **Ditandai** atau ketuk sekali **Belum dilihat**.

Ini akan menyembunyikan episode yang ditandai atau sudah ditonton, sehingga Anda dapat melewatinya saat menonton.
Pastikan [Lewati episode yang difilter](/docs/guides/reader-settings#skip-filtered-chapters) diaktifkan di <nav to="reader"> pada bagian **Menonton**.

Sebagai alternatif, migrasikan ke sumber yang tidak memiliki duplikat.
Lihat [panduan migrasi](/docs/guides/source-migration) untuk petunjuk lengkapnya.

## Mengapa beberapa gambar mini sampul rusak atau kosong? {#why-are-some-cover-thumbnails-corrupted-or-blank}
Jika gambar mini sampul tampak rusak, kosong, atau tidak tampil, kemungkinan besar penyebabnya adalah unduhan yang tidak lengkap. Atasi hal ini dengan memuat ulang sampul di pengaturan.

Muat ulang sampul Anda di <nav to="advanced"> lalu ketuk **Muat ulang sampul pustaka**.

## Mengapa beberapa episode ditandai sebagai belum ditonton? {#why-have-some-episodes-been-marked-as-unwatched}
Jika episode tertentu dari sebuah serial ditandai sebagai belum ditonton tanpa tindakan dari Anda, hal ini mungkin disebabkan oleh URL yang berubah.
**Nekoyomi** mendeteksi perubahan tersebut dan menganggap episode-episode itu sebagai episode baru.

## Bagaimana cara menjeda riwayat tontonan? {#how-do-i-pause-watching-history}
Aktifkan **Mode penyamaran** melalui <nav to="incognito-mode">.
Selama mode ini aktif, sebuah notifikasi akan ditampilkan. Ketuk **Matikan mode penyamaran** di notifikasi tersebut untuk menonaktifkannya.

## Bisakah saya menghapus riwayat lama secara otomatis? {#can-i-delete-old-history-automatically}
Ya. Di <nav to="data-and-storage">, atur **Hapus otomatis riwayat yang lebih lama dari** ke periode yang Anda inginkan.
Riwayat baca dan tonton yang lebih lama dari periode tersebut akan dihapus secara otomatis.

## Bagaimana cara hanya membaca episode yang sudah diunduh? {#how-do-i-only-read-downloaded-episodes}
Aktifkan **Hanya yang sudah diunduh** melalui <nav to="downloaded-only">.

## Mengapa saya tidak bisa menonaktifkan filter Terunduh? {#why-can-t-i-disable-the-downloaded-filter}
Nonaktifkan **Hanya yang sudah diunduh** melalui <nav to="downloaded-only">.
