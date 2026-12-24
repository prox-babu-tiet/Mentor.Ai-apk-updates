# Mentor.ai

<p align="center">
  <a href="https://github.com/prox-babu-tiet/Mentor.Ai-apk-updates/releases/latest/download/MentorAi.apk"><img alt="Download APK" src="https://img.shields.io/badge/Download-APK-2ea44f?style=for-the-badge&logo=android&logoColor=white" height="48"></a>
</p>
<p align="center"><b><a href="https://github.com/prox-babu-tiet/Mentor.Ai-apk-updates/releases/latest/download/MentorAi.apk">⬇ Download the APK</a></b></p>
<p align="center"><b>Newest version: 2026.12.24.2128</b>, 24 December 2026</p>
<p align="center"><sub>Android 8.0 or newer · 60 MB · works offline · updates itself</sub></p>

Mentor.ai is an offline study companion for Indian students, built for budget Android phones and for students with disabilities. The app is in English, Hindi, Punjabi and Kannada. It has 142 chapters:

- **Class 10:** Maths (14), Science (13), Social Science (22), Hindi (43), English (35)
- **Class 11:** Maths (14)
- **Class 12:** Maths (1)

Lessons are in English and Hindi. Some are also in other languages: Kannada (4), Punjabi (4).

Doubts are answered at once from the app's own notes and more than 3,600 facts it knows by heart. An offline AI, which students can add inside the app (0.34 GB for the smallest), explains them.

## Install

1. Open the download link above on your Android phone.
2. Open the downloaded `MentorAi.apk`. If Android asks, allow installs from your browser or Files app ("Install unknown apps").
3. Tap **Install**.

From then on the app updates itself. When a new version is out, the **Today** page shows an update card: tap **Update**. You can also look yourself: **Me**, then **App updates**, then **Check for updates**.

**हिंदी:** ऊपर दिए लिंक से `MentorAi.apk` डाउनलोड करें, फ़ाइल खोलें और **Install** दबाएँ। अगर Android पूछे, तो "Install unknown apps" की अनुमति दें। इसके बाद ऐप अपने-आप नया वर्ज़न बताएगा: **आज** पेज पर **अपडेट करें** दबाएँ। आप खुद भी देख सकते हैं: **मैं**, फिर **ऐप अपडेट**, फिर **अपडेट देखें**।

## What's here

This repo holds only the app's releases:

- `MentorAi.apk`: the app. The download link above always gives the newest version.
- `update.json`: its version number, size, SHA-256 and what is new. The app reads this file to see whether there is something newer. It sends nothing about the student.
- `langs/`: the app's language packs. The app can load newer ones from here without a new version.

Every release is signed with the same Mentor.ai key. Its certificate's SHA-256 is:

```
0b72991f10c0ace7ff05a9995dbb48e0717117cfdbb9c359e743463d5121be9a
```

Android only installs an update over the app if it carries this same key, and the app checks the file's SHA-256 before installing it.
