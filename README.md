# 👥 Nitol Customer — নিটল কাস্টমার

Customer management app for commercial vehicle owners and spare-parts sales, built for daily field work in Bangladesh.

## ✨ Features

- 📇 Customer records: name, phone, vehicle count/type, area, notes
- 🔧 Tracks each customer's **mechanic** and 🏪 **parts retailer**, with grouped lists and vehicle totals per mechanic/retailer
- 📞 One-tap call and WhatsApp, dated contact history, follow-up dates with overdue highlighting
- 📋 Excel-style list view with Excel (CSV) download
- ☁️ Optional Google Drive sync (user's own OAuth Client ID) with conflict protection
- 💾 JSON backup export/import; data stored on-device by default

## 🛠️ Tech

Android WebView app (Java shell + HTML/CSS/JavaScript, Bengali UI), localStorage persistence. Min Android 7.0 (API 24).

## 🔨 Build

Requires JDK 17 and Android SDK build-tools (aapt2, d8, zipalign, apksigner). No Gradle needed — the project builds with the included script:

```bash
export KEYSTORE_PASS=your-keystore-password
./build.sh
```

The signing keystore is **not** included in this repository. Create your own and never commit it.

## 🔒 Privacy

All data stays on the device. No analytics, no tracking, no data is sent anywhere.

---

**Author:** MD. Shamsul Islam — Diploma in Power Engineering · Spare Parts Division, Nitol Motors Limited
