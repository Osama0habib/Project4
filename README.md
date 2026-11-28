# 📌 Location Reminder

An Android app that reminds you to do something when you arrive at a place you chose. Built with Kotlin as a Udacity Android Kotlin Nanodegree capstone project.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black) ![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)

## ✨ Features

- Sign in with FirebaseUI (email or Google)
- Pick a location or a POI on Google Maps
- Geofencing notifications when you enter the area
- Reminder list and details
- Local storage with Room

## 🧰 Tech Stack

| Area | Used |
|---|---|
| Architecture | MVVM |
| DI | Koin |
| Jetpack | Navigation, LiveData, ViewModel, Room |
| Maps & location | Google Maps SDK, Geofencing API |
| Auth | FirebaseUI Auth |
| Testing | Unit and instrumented tests (Espresso) |

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Osama0habib/Project4.git
   ```
2. Open the project in **Android Studio**.
3. Let Gradle sync, then run it on an emulator or a device.

## 🔑 Configuration

1. Add your Google Maps key in `app/src/debug/res/values/google_maps_api.xml` and `app/src/release/res/values/google_maps_api.xml`.
2. Connect your Firebase project and add `app/google-services.json`.

## 👨‍💻 Author

**Osama Habib**, Flutter & mobile developer

[![GitHub](https://img.shields.io/badge/GitHub-Osama0habib-181717?style=flat&logo=github)](https://github.com/Osama0habib)
