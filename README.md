# Akhbar Lakum

News reader for Android that pulls Antara, CNBC and CNN Indonesia into one app.

## Features

- Three news sources in one interface.
- Category feeds per source:
  - Antara: politik, hukum, ekonomi
  - CNBC: syariah, tech, lifestyle
  - CNN: nasional, internasional, hiburan
- Article list with thumbnails and a detail screen.
- Bottom navigation between sources.
- Splash screen on launch.

## Stack

- Kotlin, Android Views, ViewBinding
- Navigation Component, Material Components
- Retrofit and Gson, OkHttp
- Picasso for remote images
- Kotlin coroutines
- Kotlin Parcelize for model passing
- Gradle Kotlin DSL

## Data source

The app reads the public news API at `https://api-berita-indonesia.vercel.app/`. No key is required.

## Requirements

- Android Studio with Android SDK 34
- JDK 17
- Device or emulator running Android 5.1 (API 22) or newer

`minSdk 22`, `targetSdk 33`, `compileSdk 34`.

## Build

```bash
git clone https://github.com/alezunadhif/AkhbarLakumv2.git
cd AkhbarLakumv2
./gradlew :app:assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`.

## Project layout

```
app/src/main/java/com/nadhif/akhbar_lakum_v2/
  data/model/       response and article models
  data/network/     ApiClient and ApiService
  data/repository/  feed loading
  ui/               feed screens, detail screen, ViewModel
  adapter/          RecyclerView and ViewPager adapters
```

## Author

Alezuna M. Nadhif Pohan

- Portfolio: https://alezunadhif.github.io/
- GitHub: https://github.com/alezunadhif
