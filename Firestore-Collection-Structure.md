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
Berisi daftar Berita dari wilayah Jawa Barat.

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
## `articles_world`
## `banners`
## `broadcasts`
## `emergency_numbers`
## `faqs`
## `statistics`
## `surveys`
## `videos`
