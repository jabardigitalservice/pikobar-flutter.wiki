# Overview

Pikobar menggunakan [Firebase](https://firebase.google.com/) sebagai backend. Layanan yang digunakan terdiri dari:
- [Firebase Cloud Firestore](#firebase-cloud-firestore) untuk NoSQL database.
- [Firebase Cloud Storage](#firebase-cloud-storage) untuk object storage.
- [Firebase Remote Config](#firebase-remote-config) untuk menyimpan parameter dinamis seperti daftar URL eksternal.
- [Firebase Cloud Messaging (FCM)](#firebase-cloud-messaging-fcm) untuk layanan push notification.
- [Google Analytics](#google-analytics) untuk analytics, yang dapat diakses melalui Firebase console.

# Firebase Cloud Firestore

## Referensi
- [Konsep Cloud Firestore](https://firebase.google.com/docs/firestore/data-model)
- [Pikobar Firestore Collection Structure](https://github.com/jabardigitalservice/pikobar-flutter/wiki/Firestore-Collection-Structure)

[Cloud Firestore](https://firebase.google.com/docs/firestore) merupakan NoSQL database, yang terdiri dari beberapa **collection**. Setiap collection dapat terdiri dari beberapa **document**. Setiap document terdiri dari kumpulan pasangan **field-value** dengan tipe data tertentu. Setiap document juga dapat terdiri dari **subcollection**, dengan behavior yang sama dengan collection.

## Contoh Struktur Database pada Cloud Firestore (Dilihat dari Firebase Console)

![firestore-structure](https://user-images.githubusercontent.com/4391973/77337525-9657a800-6d5b-11ea-9dcb-db20c6e24f95.png)

## Representasi Struktur Database dalam JSON
```json
[
  {
    "news": [
      {
        "UBd46Y2KWxdGSeR8Mwh2": {
          "is_push": true,
          "published_at": 1584939600,
          "title": "News Title",
          "views": 5,
          "comments": [
            {
              "Gkephcan3001iu7mGnSS": {
                "text": "Sample comment"
              }
            },
            {
              "ne2yC7kNICSnQqrvFUAF": {
                "text": "Sample comment 2"
              }
            }
          ]
        }
      }
    ]
  }
]
```

# Firebase Cloud Storage

[Cloud Storage](https://firebase.google.com/docs/storage) digunakan untuk menyimpan static file seperti gambar untuk banner dan berita. Cloud Storage dapat terdiri dari struktur folder yang menyimpan berbagai macam file. Semua file yang sifatnya publik mempunyai URL yang dapat disimpan di dalam Firestore.

![storage-sample](https://user-images.githubusercontent.com/4391973/77384037-fe87a780-6db6-11ea-9acb-9d1eff6a67f4.png)

# Firebase Remote Config

[Remote Config](https://firebase.google.com/docs/remote-config) dapat dianggap sebagai environment variable yang menentukan value sebuah parameter di dalam app. Nilai parameter pada Remote Config dapat diubah dari Firebase Console tanpa harus melakukan update app. Berikut adalah contoh parameter yang digunakan di dalam Pikobar

```
logistic_url: http://bit.ly/logistikcovid19
world_info_url: https://coronavirus.thebaselab.com
```

# Firebase Cloud Messaging (FCM)
[Dokumentasi Firebase tentang FCM](https://firebase.google.com/docs/cloud-messaging)

[Pikobar FCM References](https://github.com/jabardigitalservice/pikobar-flutter/wiki/Firebase%20Cloud%20Messaging%20(Push%20Notification)%20References)

# Google Analytics

[Analytics](https://firebase.google.com/docs/analytics) digunakan untuk memahami behavior user dan fitur yang paling sering diakses. Untuk setiap analytics event, terdapat jumlah event count dan jumlah unique user yang men-trigger event tersebut.

[Analytics Events References](https://github.com/jabardigitalservice/pikobar-flutter/wiki/Analytics-Events)