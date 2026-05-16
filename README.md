# 🚇 Namma Metro Sahaya — ನಮ್ಮ ಮೆಟ್ರೋ ಸಹಾಯ

**Your First-Timer's Bengaluru Metro Guide**

A beginner-friendly Android app designed to help people from rural areas navigate the Bengaluru Namma Metro system with ease — with full Kannada voice support and offline functionality.

---

## 📋 Project Info

| Field | Value |
|---|---|
| Package | `com.nammametrosahaya` |
| Min SDK | 24 (Android 7.0) |
| Target SDK | 34 (Android 14) |
| Language | Kotlin |
| Architecture | MVVM |
| UI | Material Design 3 |

---

## 🗂 Project Structure

```
NammaMetroSahaya/
├── app/
│   └── src/main/
│       ├── java/com/nammametrosahaya/
│       │   ├── activities/
│       │   │   ├── SplashActivity.kt
│       │   │   └── MainActivity.kt
│       │   ├── adapters/
│       │   │   ├── StationAdapter.kt
│       │   │   └── RouteStepAdapter.kt
│       │   ├── models/
│       │   │   └── MetroModels.kt
│       │   ├── repository/
│       │   │   └── MetroRepository.kt
│       │   ├── utils/
│       │   │   └── TTSManager.kt
│       │   ├── viewmodel/
│       │   │   └── MetroViewModel.kt
│       │   └── ui/fragments/
│       │       ├── HomeFragment.kt
│       │       ├── RouteFragment.kt
│       │       └── StepGuideFragment.kt
│       ├── assets/
│       │   └── metro_data.json
│       └── res/
│           ├── layout/
│           │   ├── activity_splash.xml
│           │   ├── activity_main.xml
│           │   ├── fragment_home.xml
│           │   ├── fragment_route.xml
│           │   ├── fragment_step_guide.xml
│           │   ├── item_station.xml
│           │   └── item_route_step.xml
│           ├── navigation/nav_graph.xml
│           ├── drawable/ (5 shape drawables)
│           ├── anim/ (4 slide animations)
│           └── values/
│               ├── colors.xml
│               ├── themes.xml
│               └── strings.xml
├── build.gradle
├── settings.gradle
└── gradle.properties
```

---

## ⚙️ Setup Instructions

### Prerequisites
- Android Studio Hedgehog (2023.1.1) or newer
- JDK 8 or higher
- Android SDK 34 installed

### Steps

1. **Open the project**
   - Launch Android Studio
   - Select `File → Open`
   - Navigate to the `NammaMetroSahaya/` folder
   - Click OK

2. **Gradle Sync**
   - Android Studio will automatically prompt for sync
   - Click `Sync Now` in the yellow banner
   - Wait for dependencies to download (~2–3 minutes first time)

3. **Run the app**
   - Connect a physical Android device (API 24+) **OR** create an emulator
   - Click the green ▶ Run button
   - Select your device and click OK

---

## 🧪 Testing Instructions

### Manual Test Scenarios

| Test | Steps | Expected Result |
|---|---|---|
| Same-line route | Select Majestic → Indiranagar | Route shown, no interchange |
| Cross-line route | Select Indiranagar → Silk Institute | Route with interchange at Majestic |
| Same station | Select Majestic → Majestic | Error message shown |
| Swap stations | Select stations, tap swap button | Source and destination switch |
| Voice route | Tap "Speak Route" on Route screen | Kannada TTS plays |
| Arrival TTS | Tap "Announce Arrival" on Step screen | Kannada arrival message plays |
| Step details | Tap any step card | TTS reads that step aloud |
| Offline test | Disable internet, use app | App works fully (data from assets) |

### Checking Kannada TTS
- On a physical device: go to Settings → Accessibility → Text-to-speech
- Download **Google Text-to-Speech** if not installed
- Add **Kannada (India)** language pack
- If Kannada is unavailable, the app gracefully falls back to English

---

## 🚀 Deployment Guide

### Debug APK (for testing)
1. `Build → Build Bundle(s) / APK(s) → Build APK(s)`
2. APK saved to: `app/build/outputs/apk/debug/app-debug.apk`
3. Transfer to device and install (enable Unknown Sources first)

### Release APK (for distribution)
1. `Build → Generate Signed Bundle / APK`
2. Choose `APK`
3. Create or use an existing keystore
4. Select `release` build variant
5. Click `Finish`

### Play Store
1. Generate a signed **AAB** (`Android App Bundle`) instead of APK
2. Upload to Google Play Console
3. Fill in listing details, screenshots, and content rating

---

## 🌟 Features

- **Route Finding** — BFS-based pathfinding across Purple and Green metro lines
- **Fare Calculation** — Automatic fare based on number of stations
- **Time Estimation** — 2 minutes per station estimate
- **Interchange Detection** — Highlights when line change at Majestic is needed
- **Exit Gate Info** — Shows which gate leads where at the destination
- **Kannada TTS** — All instructions read aloud in Kannada
- **Offline Mode** — All data stored locally in `assets/metro_data.json`
- **Accessibility** — Large fonts (15–22sp), high contrast, bilingual UI

---

## 📡 Adding More Stations

Edit `app/src/main/assets/metro_data.json`:

1. Add the station object to the `"stations"` array
2. Add the station ID to the correct `"stations_order"` in `"routes"`
3. The pathfinding engine will automatically include it — no code changes needed

---

## 🛠 Tech Stack

| Component | Library |
|---|---|
| Language | Kotlin 1.9 |
| UI | XML + Material Design 3 |
| Architecture | MVVM (ViewModel + LiveData) |
| Navigation | Jetpack Navigation Component |
| Data Binding | ViewBinding |
| JSON Parsing | Gson 2.10 |
| Async | Kotlin Coroutines |
| Voice | Android TextToSpeech API |
| Storage | Assets (offline JSON) |

---

*Built for MindMatrix VTU Internship Program — Project Title 73*
