# Mentor.ai

<p align="center">
  <a href="https://github.com/prox-babu-tiet/Mentor.Ai-apk-updates/releases/latest/download/MentorAi.apk"><img alt="Download APK" src="https://img.shields.io/badge/Download-APK-2ea44f?style=for-the-badge&logo=android&logoColor=white" height="48"></a>
</p>
<p align="center"><b><a href="https://github.com/prox-babu-tiet/Mentor.Ai-apk-updates/releases/latest/download/MentorAi.apk">⬇ Download the APK</a></b></p>
<p align="center"><b>Newest version: 2026.12.31.1900</b>, 31 December 2026</p>
<p align="center"><sub>Android 8.0 or newer · 77 MB · works offline · updates itself</sub></p>

Mentor.ai is an offline study companion for Indian students, built for cheap Android phones and for students with disabilities. It needs no account and works without internet. The app is in English, Hindi, Punjabi, Kannada, Marathi and Malayalam. It has 808 chapters:

- **Class 6:** Maths (10), Science (12), Social Science (14), Hindi (22), English (23)
- **Class 7:** Maths (15), Science (12), Social Science (20), Hindi (19), English (22)
- **Class 8:** Maths (14), Science (13), Social Science (15), Hindi (19), English (22)
- **Class 9:** Maths (14), Science (13), Social Science (15), Hindi (21), English (23)
- **Class 10:** Maths (14), Science (13), Social Science (22), Hindi (43), English (35)
- **Class 11:** Maths (14), English (22), Politics (18), Biology (19), Accountancy (9), Business (11), Sociology (10), Geography (20), Economics (13), Physics (14), Chemistry (9), Psychology (8), History (7)
- **Class 12:** Maths (13), English (22), Economics (14), Sociology (10), Politics (15), Business (12), Chemistry (10), History (12), Psychology (7), Physics (14), Geography (17), Accountancy (10), Biology (13)

Lessons in English are inside the app. Any other language is one small download in the app, and then works without internet: Hindi (all chapters but English), Kannada (397 chapters), Malayalam (10 chapters), Marathi (10 chapters), Punjabi (397 chapters).

## What it does

- **A route for every chapter.** Our own small AI plans what to read, practise and test next, and draws it as a map.
- **Mentor**, the round button in the middle. Ask a doubt, chat about your day, or say "take me to Triangles". Mentor answers at once from the app's own notes, more than 3,600 facts and hundreds of replies written beforehand.
- **Doubts where they come up**: beside a test question and at the end of a chapter.
- **Made to fit each student.** Voice control and read aloud, larger text, easy reading, one small step at a time, a calm screen: the app asks once what makes studying hard and sets itself up.
- **An AI that explains more**, if you want one. It is an extra download inside the app (0.34 GB for the smallest) and works offline too. It can be wrong, so the app's own notes come first.

Your progress and chats stay on your phone.

The lessons and replies were written with AI and are still being checked, so go by your textbook and your teacher where they differ. Mentor is not a helpline: if you are in danger or feel very low, talk to an adult you trust, or call 1098 (Child Helpline), 14416 (Tele-MANAS) or 112.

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
- `langs/`: the chapters in the app's other languages. The app downloads the ones a student chooses from here.

Every release is signed with the same Mentor.ai key. Its certificate's SHA-256 is:

```
0b72991f10c0ace7ff05a9995dbb48e0717117cfdbb9c359e743463d5121be9a
```

Android only installs an update over the app if it carries this same key, and the app checks the file's SHA-256 before installing it.
