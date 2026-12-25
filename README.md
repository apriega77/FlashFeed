# FlashFeed

![FlashFeed Banner](https://github.com/apriega77/FlashFeed/assets/35925292/6ab37fd7-f934-4118-9414-2d01751f61f2)

FlashFeed is a multi-module Android news client built with Kotlin, Jetpack Compose, and Hilt. It fetches top headlines from NewsAPI, splits articles into a headlines carousel and a recommendations list, and opens selected articles in an in-app WebView.

## Features

- Onboarding entry screen (`OnboardingActivity`) that routes into the main home screen
- Top headlines and recommended articles feed fetched from the NewsAPI `top-headlines` endpoint
- In-app article reader (`WebViewActivity`) with close and reload controls
- Multi-module Clean Architecture split across `abstraction`, `data`, `model`, `presentation`, `usecase`, and `hub` layers
- Custom Gradle convention plugins in `build-logic` for module configuration, build flavors (`dev` and `prod`), and Spotless formatting
- Encrypted preference storage via Android Keystore (`BasePreference`) and Chucker network inspection in the data layer

## Screenshots

![Screenshot 1](https://github.com/apriega77/FlashFeed/assets/35925292/a05ea661-26c8-43c3-90a7-ed413a645422)
![Screenshot 2](https://github.com/apriega77/FlashFeed/assets/35925292/6a535cac-d4ed-491c-bdd2-b984d16d483b)
![Screenshot 3](https://github.com/apriega77/FlashFeed/assets/35925292/1d723d5f-35eb-4450-8fe8-54ea8df75c41)

https://github.com/apriega77/FlashFeed/assets/35925292/7a8785f1-29e0-409f-b745-f72d5a61be21

## Tech Stack

- Kotlin 1.9.0, Android Gradle Plugin 8.1.0, Gradle 8.2.1, JVM target 17
- Android SDK: `compileSdk 33`, `minSdk 24`
- UI: Jetpack Compose BOM `2023.06.01`, Compose Compiler `1.5.1`, Navigation Compose `2.5.2`, Accompanist `0.30.1` (WebView, System UI Controller, Permissions), Coil Compose `2.4.0`, Compose Shimmer `1.0.3`
- Dependency Injection: Dagger Hilt `2.47`, Hilt Navigation Compose `1.0.0`
- Networking and Data: Retrofit `2.9.0`, Gson Converter `2.9.0`, OkHttp Logging Interceptor `4.11.0`, Chucker `3.5.2`, AndroidX Security Crypto `1.1.0-alpha03`, Kotlin Coroutines `1.7.1`
- Code Quality and Docs: Spotless `6.20.0`, Dokka `1.8.20`

## Project Structure

```text
FlashFeed/
├── build-logic/
│   ├── configuration/       # AppConfig, FlavorConfig, ProjectConfig, TesterConfig
│   └── convention/          # Builder, BuildFlavors, Firebase, Spotless convention plugins
├── flashfeed-app/           # Application module (com.apriega77.flashfeed)
└── flashfeed/
    ├── abstraction/         # Repository and data source interfaces (base, core, home)
    ├── data/                # Network, preferences, and repository implementations (base, core, home)
    ├── gradle/              # Subproject version catalog (libs.versions.toml)
    ├── hub/                 # Cross-module navigation contracts and router base classes
    ├── model/               # Domain and base models (base, core, home)
    ├── presentation/        # Compose UI, state machines, WebView (base, core, home, onboarding)
    └── usecase/             # Use cases (base, core, home)
```

## Requirements

- JDK 17
- Android Studio with Android SDK 33 installed
- Android device or emulator running API 24 or higher

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/apriega77/FlashFeed.git
cd FlashFeed
```

2. Configure your NewsAPI key (see Configuration below).
3. Build a debug APK for the `dev` or `prod` flavor:

```bash
./gradlew :flashfeed-app:assembleDevDebug
```

4. Install on a connected device or emulator:

```bash
./gradlew :flashfeed-app:installDevDebug
```

## Configuration

- **NewsAPI key (`apiKey`)**: Configured in `flashfeed/data/core/src/main/kotlin/flashfeed/data/core/network/DefaultServerConfig.kt` and attached as a Bearer `Authorization` header by `TokenHeaderInterceptor`. Replace the existing value with your own NewsAPI key before running.
- **Firebase (optional, currently disabled)**: The Firebase convention plugin (`com.apriega77.flashfeedfirebasePlugin`) is commented out in `flashfeed-app/build.gradle.kts`. Enabling it requires a `google-services.json` file and Firebase plugin setup in `build-logic/convention/src/main/kotlin/FirebaseConventionPlugin.kt`.

## Status and Known Limitations

- In `flashfeed/presentation/home/src/main/java/flashfeed/presentation/home/HomeActivity.kt`, only the Dashboard tab is implemented; the Bookmark, Explore, and Setting tabs are empty composables and their bottom navigation clicks perform no action.
- `DashboardStateMachine` slices the returned article list with `0..5` and `6..it.lastIndex`, which assumes at least 7 articles are returned by the API.
