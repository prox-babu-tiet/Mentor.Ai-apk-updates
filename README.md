# Mentor.ai

<p align="center">
  <a href="https://github.com/prox-babu-tiet/Mentor.Ai-apk-updates/raw/main/MentorAi.apk"><img alt="Download APK" src="https://img.shields.io/badge/Download-APK-2ea44f?style=for-the-badge&logo=android&logoColor=white" height="48"></a>
</p>
<p align="center"><b><a href="https://github.com/prox-babu-tiet/Mentor.Ai-apk-updates/raw/main/MentorAi.apk">⬇ Download the APK</a></b></p>
<p align="center"><sub>Android 8.0 or newer · about 25 MB · works offline · updates itself</sub></p>

Mentor.ai is an offline study companion for Indian students, built for budget Android phones and for students with disabilities. It has every Class 10 subject now: Maths, Science, Social Science, Hindi and English (127 chapters).

## Install

1. Open the download link above on your Android phone.
2. Open the downloaded `MentorAi.apk`. If Android asks, allow installs from your browser or Files app ("Install unknown apps").
3. Tap **Install**.

From then on the app updates itself. When a new version is out, Home shows an update card: tap **Update**. You can also check yourself in Settings, under "Check for updates".

**हिंदी:** ऊपर दिए लिंक से `MentorAi.apk` डाउनलोड करें, फ़ाइल खोलें और **Install** दबाएँ। अगर Android पूछे, तो "Install unknown apps" की अनुमति दें। इसके बाद ऐप अपने-आप नया वर्ज़न बताएगा: होम पर **Update** दबाएँ।

## What's here

This repo holds only the app's releases:

- `MentorAi.apk`: the newest version.
- `update.json`: its version number, size and SHA-256. The app reads this file to see whether there is something newer. It sends nothing about the student.

Every release is signed with the same Mentor.ai key. Its certificate's SHA-256 is:

```
0b72991f10c0ace7ff05a9995dbb48e0717117cfdbb9c359e743463d5121be9a
```

Android only installs an update over the app if it carries this same key, and the app checks the file's SHA-256 before installing it.
