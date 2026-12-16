# Yolka Christmas — Android project

Локальное Android-приложение на Kotlin + WebView. Веб-страница лежит в `app/src/main/assets/index.html`, поэтому после установки приложение работает без интернета.

## Сборка APK

Требования: JDK 17, Android SDK Platform 35, Android Build Tools, Gradle 8.9+.

Из корня проекта:

```bash
gradle assembleDebug
```

APK появится в `app/build/outputs/apk/debug/app-debug.apk`.

## Облачная сборка через GitHub Actions

1. Создать пустой GitHub-репозиторий и загрузить в него содержимое этого архива.
2. Открыть вкладку **Actions** и запустить workflow **Build Android APK**.
3. Скачать артефакт `Yolka-Christmas-debug-apk` из завершённого запуска.

Файл будет подписан debug-ключом и пригоден для ручной установки на личный телефон. Это не публикационная release-подпись Google Play.
