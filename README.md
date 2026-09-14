<!--
Repository "About" সেকশনে (Description) এটা বসাও:
"Marketplace for buying ready-made website templates in Bangladesh — bKash/Nagad/Rocket support. Built with vanilla HTML/CSS/JS, Firebase, Cloudinary & Node.js. Live: [LIVE_LINK]"
-->

<div align="center">

# 🛍️ Website Bazer

### Bangladeshi বায়ারদের জন্য Ready-Made Website Template Marketplace

[![Live Demo](https://img.shields.io/badge/Live-Demo-2ea44f?style=for-the-badge)](https://[LIVE_LINK])
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

<!-- এখানে প্রজেক্টের একটা স্ক্রিনশট বসাও -->
<img src="./screenshot.png" alt="Website Bazer preview" width="80%"/>

</div>

## 📖 Overview

**Website Bazer** একটা মার্কেটপ্লেস প্ল্যাটফর্ম যেখানে ready-made website template বিক্রি করা হয়, বাংলাদেশি বায়ারদের জন্য টার্গেট করে বানানো — লোকাল পেমেন্ট মেথড (bKash, Nagad, Rocket) সাপোর্ট সহ। শুরুতে React/TypeScript/Firebase/Node.js দিয়ে বানানো হয়েছিল, পরে সিকিউরিটি অডিট (exposed credentials, open Firestore rules) করে vanilla HTML/CSS/JS ক্লোন হিসেবে রিবিল্ড করা হয়েছে এবং ধাপে ধাপে ফিচার যোগ করা হয়েছে।

## ✨ Key Features

- 🔐 Firebase Auth দিয়ে ইউজার লগইন (Email/Password + Google)
- 🔄 Firebase Firestore দিয়ে রিয়েল-টাইম ডেটা সিঙ্ক
- 🖼️ Cloudinary দিয়ে ইমেজ আপলোড ও ম্যানেজমেন্ট
- 🛠️ ফুল Admin Panel — Products, Orders, Guide Packs, Payment Config-এর জন্য CRUD
- 💳 লোকাল পেমেন্ট: bKash, Nagad, Rocket
- 🔓 Confirmed অর্ডারের জন্য Download-Unlock সিস্টেম
- 👥 Buyer, Seller, Admin — তিনটা আলাদা role-ভিত্তিক সিস্টেম

## 🧰 Tech Stack

| Category | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Node.js |
| Database | Firebase Firestore, MongoDB Atlas |
| Auth | Firebase Authentication |
| Media Storage | Cloudinary |
| Hosting | GitHub Pages (frontend), Render.com (backend) |
| CI/CD | GitHub Actions |
| Uptime | UptimeRobot |

## 📦 Dependencies

```
firebase
cloudinary
express (Node.js backend)
dotenv
```
*(তোমার আসল `package.json` অনুযায়ী এই লিস্ট আপডেট করে নাও)*

## 🚀 Getting Started (Run Locally)

```bash
# Repository ক্লোন করো
git clone https://github.com/orjodasutshab/website-bazer.git
cd website-bazer

# ডিপেন্ডেন্সি ইনস্টল করো
npm install

# .env ফাইল বানাও এবং Firebase + Cloudinary config যোগ করো
cp .env.example .env

# ডেভেলপমেন্ট সার্ভার চালু করো
npm run dev
```

Environment variables (`.env`):
```
FIREBASE_API_KEY=your_key
FIREBASE_PROJECT_ID=website-bazer-v2
CLOUDINARY_CLOUD_NAME=dzkffnro1
CLOUDINARY_UPLOAD_PRESET=h0nxlim1
MONGODB_URI=your_mongodb_uri
```

## 🔗 Links

- 🌐 Live Site: [LIVE_LINK]
- 📄 Blueprint Doc: [BLUEPRINT_DOC_LINK]
- 🐛 Report an Issue: https://github.com/orjodasutshab/website-bazer/issues
- ✉️ Contact: orjodasutshab@gmail.com
