# Overview

Berikut adalah daftar Firestore collection yang digunakan oleh aplikasi Pikobar, beserta dengan struktur document untuk setiap collection.

Aturan dasar dalam penamaan collection adalah:
1. Menggunakan **kata benda jamak/plural** dalam bahasa inggris.
2. Menggunakan **huruf kecil/lowercase**.
3. Nama collection yang terdiri dari beberapa kata disambung menggunakan **underscore (`_`)**.

# Collection References
- [`articles`](#articles)
- [`articles_national`](#articles_national)
- [`articles_world`](#articles_world)
- [`banners`](#banners)
- [`broadcasts`](#broadcasts)
- [`emergency_numbers`](#emergency_numbers)
- [`faqs`](#faqs)
- [`statistics`](#statistics)
- [`surveys`](#surveys)
- [`videos`](#videos)

***

## `articles`
Berita dari wilayah Jawa Barat. Menggunakan [berita Humas Jabar].(http://humas.jabarprov.go.id/jabartanggap).

| Field Name        | Type      | Decsription  |
| ----------------- |:---------:| ------------ |
| backlink          | string    | URL sumber berita yang digunakan saat melakukan share berita |
| content           | string    | Isi berita yang ditampilkan<br>Dapat mengandung tag HTML untuk keperluan formatting |
| image             | string    | URL gambar berita<br>Digunakan sebagai thumbnail di list berita, dan gambar full di detail berita |
| news_channel      | string    | Nama media eksternal yang menjadi sumber berita |
| news_channel_icon | string    | URL icon media eksternal yang menjadi sumber berita |
| published_at      | timestamp | Tanggal publikasi berita |
| title             | string    | Judul berita |


## `articles_national`
Berita nasional dari media berita online. Struktur document sama dengan [`articles`](#articles).

## `articles_world`
Berita internasional dari media berita online. Struktur document sama dengan [`articles`](#articles).

## `banners`
Banner yang ditampilkan di Beranda.

| Field Name | Type        | Decsription  |
| ---------- |:-----------:| ------------ |
| action_url | null,string | URL eksternal yang akan dibuka saat banner di-tap |
| sequence   | number      | Urutan sideshow banner, dimulai dari angka 1 |
| title      | string      | Judul atau deskripsi banner |
| url        | string      | URL gambar untuk banner |

## `broadcasts`
Berisi daftar pesan yang ada pada menu Pesan

| Field Name | Type        | Decsription  |
| ---------- |:-----------:| ------------ |
| backlink          | string    | URL pesan pada pikobar.jabarprob.go.id yang digunakan saat melakukan share pesan<br>Mempunyai format `https://pikobar.jabarprov.go.id/notifications/:notificationId` |
| content           | string    | Isi pesan yang ditampilkan<br>Dapat mengandung tag HTML untuk keperluan formatting |
| published_at      | timestamp | Tanggal publikasi pesan |
| title             | string    | Judul pesan |

## `emergency_numbers`
## `faqs`
## `statistics`
## `surveys`
## `videos`
