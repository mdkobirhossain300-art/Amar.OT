# Amar.OT — Starter app source

এটি একটি installable web-app/PWA source project। এটি এখনই APK নয়। Android APK বানাতে Capacitor/Android Studio build প্রয়োজন।

## চালানোর নিয়ম
1. `index.html` hosting-এ দিন (GitHub Pages/HTTPS hosting)।
2. Firebase Console-এ একটি project তৈরি করুন।
3. Authentication > Sign-in method থেকে **Anonymous** চালু করুন।
4. Firestore Database তৈরি করুন।
5. `index.html`-এর `firebaseConfig`-এ আপনার Firebase web config বসান।
6. Firestore Rules অংশের `firestore.rules` কপি করে deploy করুন।
7. নিজের creator admin UID পেতে Firebase Authentication-এর Users-এ নিজের anonymous UID দেখুন এবং rules-এর `CREATOR_ADMIN_UID` বদলে দিন। এই UID গোপন রাখুন।
8. HTTPS-এ খুলে Android Chrome-এর Install app/Add to Home Screen ব্যবহার করুন।

## গুরুত্বপূর্ণ সীমাবদ্ধতা
- Firebase config ছাড়া শুধু এই ডিভাইসের local storage-এ ডেটা থাকে; অন্য ডিভাইসে sync হবে না।
- Firebase Anonymous Auth স্বয়ংক্রিয় UID দেয়; তবে anonymous UID-তে অ্যাপ ডেটা account recovery/নতুন ফোনে স্থানান্তর নিশ্চিত নয়। হারানো browser data ফিরিয়ে আনা যাবে না।
- রিভিউ জমা দেওয়ার কোড আছে। Creator-only review inbox/dashboard পরবর্তী সংযোজন; Firestore Rules অন্যদের review পড়া বন্ধ রাখে।
- Salary/OT amount আনুমানিক। বাংলাদেশের প্রযোজ্য শ্রম আইন, কারখানার নীতিমালা, হাজিরা/ছুটি ও payroll rule যাচাই করে ব্যবহার করুন। এই starter স্বয়ংক্রিয়ভাবে আইনগত wage calculation নির্ধারণ করে না।
- বাংলা/English toggle এখন placeholder; সম্পূর্ণ অনুবাদ এখনো যুক্ত হয়নি।
- এই project-এ বাস্তব build/device test করা হয়নি; production ব্যবহারের আগে পরীক্ষা আবশ্যক।

## Android APK
Capacitor-এ wrap করতে:
```bash
npm create @capacitor/app
# app name: Amar.OT, app id: com.kobirahomed.amarot
# webDir-এ এই project-এর web files রাখুন
npm install @capacitor/android
npx cap add android
npx cap sync android
npx cap open android
```
Android Studio-তে Build > Generate Signed Bundle / APK দিয়ে APK তৈরি করুন।
