# **📱 Lets Commect** (Connect + Communicate)

> **A Real-Time Flutter Chatting Application with Firebase**  

---

## 🌟 Overview

The **Commect App** is a mobile application developed using **Flutter** and **Firebase** that allows users to communicate in real time.  
Designed with a modern and responsive UI, it ensures smooth chatting experiences on Android devices.

---

## 🚀 Features

✅ **Firebase Authentication** – Secure login/signup  
✅ **Real-Time Messaging** – Instant chat updates without refresh  
✅ **Cloud Firestore** – Reliable NoSQL backend  
✅ **Responsive UI** – Mobile-friendly, smooth animations  
✅ **Scalable Architecture** – Easy to extend and maintain  

---

## 🛠 Tech Stack

- **Frontend:** Flutter (Dart)  
- **Backend & Database:** Firebase Authentication, Cloud Firestore  
- **Cloud Services:** Firebase Cloud Messaging (optional)  
- **Platform:** Android (can be extended to iOS)

---

## 📂 Project Structure

```plaintext
lib/               # Dart source files
android/           # Android native code
analysis_options.yaml
pubspec.yaml       # Flutter dependencies
firebase.json      # Firebase configuration (DO NOT SHARE PUBLICLY)
```

---

## ⚙️ Installation & Setup

Follow these steps to run the app locally:

### 1️⃣ Prerequisites
- Install **Flutter SDK** → [Flutter Installation Guide](https://docs.flutter.dev/get-started/install)  
- Install **Android Studio** or **VS Code** with Flutter/Dart plugins  
- Create a **Firebase project** in [Firebase Console](https://console.firebase.google.com/)  

### 2️⃣ Clone the Repository
```bash
git clone https://github.com/sabbas-ctrl/Commect.git
cd Commect
```

### 3️⃣ Install Dependencies
```bash
flutter pub get
```

### 4️⃣ Setup Firebase
- Download `google-services.json` from Firebase Console  
- Place it inside:
```plaintext
android/app/google-services.json
```
- Enable **Authentication** (Email/Password) in Firebase  
- Create a **Cloud Firestore** database

### 5️⃣ Run the App
```bash
flutter run
```

---

## ✍️ Author

**Sabbas Ahmad**  
**Syed Wasif Ali Shah**

BSCS Students, Air University Islamabad  

---
