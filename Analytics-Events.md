# Overview
Berikut adalah daftar event yang digunakan di Pikobar Flutter. Events dapat dibagi menjadi dua:
1. [Automatically Collected Events](#Automatically-Collected-Events)
2. [Custom Events](#Custom-Events) menggunakan method [logEvent()](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics#public-void-logevent-string-name,-bundle-params)

## Automatically Collected Events
[Referensi Automatically collected events](https://support.google.com/firebase/answer/6317485)

Berikut adalah default event yang digunakan pada Pikobar Flutter, diurutkan berdasarkan abjad. Penamaan event name pada umumnya self-explanatory, sehingga tidak membutuhkan penjelasan lebih jauh.

| Event name     | Description |
| -------------- | ----------- |
| app_clear_data |             |
| app_remove     | Aplikasi di-uninstall dari Android device,<br>tanpa membedakan installation source (Google Play, file .apk) |
| app_update     |             |
| first_open     | User pertama kali membuka app setelah install |
| notification_dismiss<br>notification_foreground<br>notification_open<br>notification_receive | Event yang berhubungan dengan push notification |
| os_update      |             |
| screen_view    | Selain screen yang di-track otomatis, ada beberapa screen name yang di-track manual menggunakan [setCurrentScreen()](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics#setCurrentScreen(android.app.Activity,%20java.lang.String,%20java.lang.String)), yaitu:<br>1. Home<br>2. Pesan<br>3. FAQ<br>4. Survei<br>5. Nomor Darurat<br>6. News |

## Custom Events
[Dokumentasi Firebase tentang custom events](https://firebase.google.com/docs/analytics/events?platform=android)

Custom event yang digunakan pada Pikobar Flutter dapat dilihat pada file [`Analytics.dart`](https://github.com/jabardigitalservice/pikobar-flutter/blob/master/lib/constants/Analytics.dart).

Berikut adalah daftar custom event yang menggunakan parameter.
| Event name                  | Parameter     |
| -----------------------     | ------------- |
| tapped_banner               | url: string   |
| tapped_berita_detail        | title: string |
| tapped_video                | title: string |
| tapped_nomor_darurat_detail | title: string |
| tapped_nomor_darurat_telp   | title: string |
| tapped_nomor_darurat_web    | title: string |
