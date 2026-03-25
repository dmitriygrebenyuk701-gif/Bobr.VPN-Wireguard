# Bobr.VPN — Flutter Source Code

Кроссплатформенный VPN-клиент на Flutter.
Один код → Windows EXE + Android APK + iOS IPA.

---

## Быстрый старт

### 1. Установи Flutter
https://flutter.dev/docs/get-started/install

### 2. Клонируй / распакуй проект

### 3. Установи зависимости
```bash
flutter pub get
```

---

## Сборка

### Windows (.exe)
```bash
flutter config --enable-windows-desktop
flutter build windows --release
```
Готовый файл: `build/windows/x64/runner/Release/Bobr.VPN.exe`

### Android (.apk)
```bash
flutter build apk --release
```
Готовый файл: `build/app/outputs/flutter-apk/app-release.apk`

### Android (.aab для Google Play)
```bash
flutter build appbundle --release
```

### iOS (.ipa) — нужен Mac
```bash
flutter build ios --release
```

### Linux
```bash
flutter config --enable-linux-desktop
flutter build linux --release
```

---

## Структура проекта

```
lib/
  main.dart              — точка входа
  theme.dart             — цвета и шрифты
  models/
    tunnel.dart          — модель туннеля
    vpn_provider.dart    — state management
  screens/
    home_screen.dart     — главный экран (sidebar + список)
    detail_screen.dart   — детали туннеля + вкладки
  widgets/
    common.dart          — переиспользуемые компоненты
```

---

## Требования

- Flutter 3.16+
- Dart 3.0+
- Для Windows: Visual Studio 2022 с Desktop C++ workload
- Для Android: Android Studio + NDK
- Для iOS: Xcode 14+

---

## Следующие шаги для реального VPN

Для интеграции реального WireGuard/AmneziaWG тоннелинга:
- **Android**: используй `amnezia-client` библиотеку через platform channels
- **Windows**: интегрируй `wireguard-nt.dll` через FFI
- **iOS**: используй Network Extension framework

Репозиторий AmneziaWG: https://github.com/amnezia-vpn/amnezia-client
