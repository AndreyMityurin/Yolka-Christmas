# Yolka Christmas — Android project

A local Android app built with Kotlin and WebView. The web page is stored in `app/src/main/assets/index.html`, so the app works offline after installation.

## Build the APK

Requirements: JDK 17, Android SDK Platform 35, Android Build Tools, Gradle 8.9+.

From the project root:

```bash
./gradlew assembleDebug
```

On Windows, use `gradlew.bat assembleDebug`.

The APK will be available at `app/build/outputs/apk/debug/app-debug.apk`.

## Build with GitHub Actions

1. Upload the contents of this archive to a GitHub repository.
2. Open the **Actions** tab and run **Build Android APK**.
3. Download the `Yolka-Christmas-debug-apk` artifact from the completed workflow run.

The APK is signed with a debug key and can be installed manually on a personal phone. This is not a Google Play release signature.
