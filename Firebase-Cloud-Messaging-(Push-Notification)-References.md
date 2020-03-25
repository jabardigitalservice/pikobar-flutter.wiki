Berikut ini adalah setup yang diperlukan untuk membuat push notification menggunakan Firebase Cloud Messaging (FCM) dari Firebase Console.

Current reference: https://github.com/jabardigitalservice/pikobar-flutter/issues/62#issuecomment-602671438

```
topic : general
Android Notification Channel: pikobar_channel_id

custom data:
click_action: FCM_PLUGIN_ACTIVITY
target: broadcast / news
type: articles / articles_national / articles_world / null (gunakan `articles`/`articles_national`/`articles_world` jika target-nya `news`, dan `null` untuk target lainnya)
id: <Document ID>
```