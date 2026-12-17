SCHOOL MASTER — STARTER PROJECT
================================

এই প্যাকেজে আছে:
- www/index.html: সম্পূর্ণ offline-first Web App
- manifest.webmanifest ও sw.js: PWA install/offline cache
- package.json ও capacitor.config.json: Android APK তৈরির wrapper source

ওয়েব অ্যাপ চালানো:
1) www ফোল্ডারের ফাইলগুলো HTTPS hosting-এ প্রকাশ করুন (যেমন GitHub Pages/Netlify)।
2) ওয়েবসাইট Chrome-এ খুলে Install app / Add to Home Screen নির্বাচন করুন।
3) প্রথমবার অনলাইনে খুলে cache তৈরি হলে পরেরবার সংযোগ ছাড়াও অ্যাপের shell চালু হবে।

Android APK source project তৈরি:
1) কম্পিউটারে Node.js LTS এবং Android Studio ইনস্টল করুন।
2) এই ZIP extract করে project folder-এ terminal খুলুন।
3) চালান: npm install
4) চালান: npx cap add android
5) চালান: npx cap sync android
6) চালান: npx cap open android
7) Android Studio-তে Build > Build Bundle(s) / APK(s) > Build APK(s)।
এতে APK তৈরি হবে। এই ZIP-এ আগে থেকে compiled APK নেই; Android build Android Studio-তে করতে হবে।

ডেটা ও অনলাইন/অফলাইন সীমা:
- এই সংস্করণে তথ্য ডিভাইসের browser localStorage-এ থাকে; ইন্টারনেট ছাড়াও কাজ করে।
- ব্যাকআপ/রিস্টোর JSON ফাইল আছে। নিয়মিত ব্যাকআপ নিন।
- একাধিক ফোন/কম্পিউটারের মধ্যে স্বয়ংক্রিয় cloud sync এখনো যুক্ত নয়। এর জন্য আলাদা secure backend/database, login ও access control লাগবে।
- APK এবং browser/PWA-র local data আলাদা হতে পারে; JSON backup/restore দিয়ে স্থানান্তর করুন।
- শিক্ষার্থীদের তথ্য সংবেদনশীল; প্রকাশ্যে shared device-এ ব্যবহার করলে logout/role control-সহ server security যুক্ত করা জরুরি।

গুরুত্বপূর্ণ:
এটি একটি কার্যকর starter version। আপনার স্কুলের নির্দিষ্ট grading rules, subject-wise pass rules, attendance, student ID, multi-user login, cloud sync, data privacy policy ইত্যাদি চূড়ান্ত করার পর production release করুন।
