# Reagent System — Firebase সংস্করণ (বাংলা গাইড)

এই ফোল্ডারে যা যা আছে:

- `public/index.html` — মূল অ্যাপ (লগইন + Entry + Report + Order + Expiry)
- `firebase.json` — Hosting সেটআপ
- `.firebaserc` — প্রজেক্ট নাম `reagent-system`

Google Sheets / Apps Script আর লাগবে না। সব ডাটা থাকবে **Firestore**-এ, লগইন হবে **Firebase Authentication** দিয়ে।

## ১. firebaseConfig বসানো (সবচেয়ে জরুরি)

`public/index.html` খুলুন। একদম নিচের দিকে `<script type="module">` এর শুরুতে দেখবেন:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyAW77KD4Ci3f37US31hGM852csgMeafTw0",
  authDomain: "reagent-system.firebaseapp.com",
  projectId: "reagent-system",
  storageBucket: "reagent-system.appspot.com",
  messagingSenderId: "24047325686",
  appId:"1:24047325686:web:6a3040ebd40f1bf7bbb7d7"
};
```

Firebase Console-এ Web App বানানোর সময় (<script> tag অপশন) যে config দিয়েছিল, সেটা পুরোটা এখানে কপি করে বসিয়ে দিন।
শুধু `apiKey`, `messagingSenderId`, `appId` বদলালেই হবে — বাকিগুলো তোমার প্রজেক্টের নাম দিয়ে এমনিতেই ঠিক আছে।

> ⚠️ স্ক্রিনশটে কখনো apiKey পাঠাবেন না।

## ২. লগইন কীভাবে কাজ করবে

- ব্যবহারকারী শুধু **Username** আর **Password** দেবে। ইমেইল দিতে হবে না।
- কোড ভেতরে `username + "@reagent.local"` বানিয়ে Firebase-এ পাঠায়। যেমন `najmul` → `najmul@reagent.local`
- লগইনের পর Firestore-এর `Users` কালেকশন থেকে তার `role` আর `department` পড়া হয়।
- **admin** (শুধু তুমি) — সব ডিপার্টমেন্ট দেখতে পারবে, নতুন User বানাতে পারবে, এন্ট্রি ডিলিট করতে পারবে।
- **User** — শুধু নিজের ডিপার্টমেন্টের ডাটা দেখতে/বদলাতে পারবে। ডিলিট করতে পারবে না।

## ৩. ডাটা স্ট্রাকচার (Firestore)

| Collection | ডকুমেন্টে যা যা থাকে |
|---|---|
| `Users` | `username`, `role` (`admin`/`User`), `department` — Document ID = Firebase UID |
| `reagents` | `department`, `category`, `name`, `pack`, `unit`, `vendor`, `openingByYear`, `months`, `reqQty` |
| `entries` | `department`, `reagentId`, `reagentName`, `kind` (`IN`/`OUT`), `qty`, `month`, `year`, `date`, `remark`, `createdBy`, `deleted` |
| `expiryLots` | `department`, `reagentId`, `expiry`, `qty`, `remaining`, `lotNo`, `source` |

Balance হিসাব হয়: `opening + বছরের মোট IN − বছরের মোট OUT`।

## ৪. নতুন reagent যোগ করা

অ্যাপে reagent সিলেক্ট করলে ডান পাশে **"নতুন Reagent যোগ করুন"** বক্স আছে — নাম, category, pack, unit, 1 Jan opening, vendor দিলেই যোগ হয়ে যাবে।
পুরোনো শিটের ডাটা অটো-আসবে না; প্রথমে প্রতিটা ডিপার্টমেন্টের reagent এখানে যোগ করতে হবে।

## ৫. পরীক্ষা করা (সবচেয়ে সহজ উপায়)

1. কম্পিউটারে Node.js থাকলে এই ফোল্ডারে বসে চালান:
   ```
   npx serve public
   ```
   তারপর ব্রাউজারে `http://localhost:3000` খুলুন।
2. `admin` username আর তোমার পাসওয়ার্ড দিয়ে লগইন করুন।
3. একটা reagent যোগ করে IN/OUT এন্ট্রি দিয়ে দেখুন।

## ৬. অনলাইনে দেওয়া (Firebase Hosting) — ফ্রি

1. কম্পিউটারে Firebase CLI বসান (একবার): Node.js থাকলে টার্মিনালে `npm install -g firebase-tools`
2. এই ফোল্ডারে গিয়ে লগইন করুন: `firebase login`
3. Deploy করুন: `firebase deploy --only hosting`
4. হয়ে গেলে `https://reagent-system.web.app` লিংক পাবেন — ওটাই সবাই ব্যবহার করবে।

## ৭. সচরাচর সমস্যা

| সমস্যা | কারণ / সমাধান |
|---|---|
| লগইন হয় না, "profile পাওয়া যাচ্ছে না" | Firestore `Users`-এ ওই UID-এর ডকুমেন্ট নেই। Authentication থেকে UID কপি করে আবার বানান। |
| "permission-denied" | Security Rules publish করা হয়নি, বা role/department ভুল। Rules ট্যাবে আগের দেওয়া কোড Publish করুন। |
| reagent লিস্ট খালি | ওই ডিপার্টমেন্টে এখনো reagent যোগ করা হয়নি, বা User ভুল ডিপার্টমেন্টে আছে। |
| admin সব দেখছে না | `Users` ডকুমেন্টে `role` হুবহু `admin` (ছোট হাতের) আছে তো? |
| নতুন User বানালে admin logout হয়ে যায় | না, কোডে আলাদা Firebase app ব্যবহার করা হয়েছে, admin লগইন থাকবে। |

## ৮. পুরোনো শিট থেকে ডাটা আনা

প্রথমবারের জন্য পুরোনো Google Sheet থেকে reagent নাম + opening stock গুলো দেখে দেখে অ্যাপে "নতুন Reagent" দিয়ে যোগ করুন। পরিমাণ বেশি হলে আমাকে বলুন, একবারে import করার স্ক্রিপ্ট বানিয়ে দেব।
