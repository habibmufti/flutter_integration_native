# Flutter Integration Native

Aplikasi Flutter yang mendemonstrasikan integrasi native menggunakan **MethodChannel** untuk membuka dialer telepon bawaan perangkat Android dan iOS.

## Ringkasan Sistem

### Arsitektur

```
┌─────────────────────────────────────────────────┐
│                   Flutter (Dart)                │
│                                                 │
│  main.dart → CallPage → CallService             │
│                           │                     │
│              MethodChannel('voip.method.channel')│
│                           │                     │
└───────────────────────────┼─────────────────────┘
                            │
              ┌─────────────┼─────────────────┐
              │             │                 │
     ┌────────▼────────┐  ┌▼────────────────┐
     │  Android (Kotlin) │  │   iOS (Swift)   │
     │  MainActivity.kt │  │ AppDelegate.swift│
     │                  │  │                  │
     │ Intent.ACTION_DIAL│  │ UIApplication    │
     │ tel:$phoneNumber │  │ .open(tel://...)  │
     └──────────────────┘  └──────────────────┘
```

### Alur Kerja

1. User memasukkan nomor telepon di `TextField`
2. User menekan tombol **Call**
3. `CallPage` memanggil `CallService.makeCall(phoneNumber)`
4. `CallService` mengirim pesan melalui `MethodChannel` dengan method `makeCall`
5. Native code (Kotlin/Swift) menerima pesan dan membuka dialer bawaan OS
6. Dialer terbuka dengan nomor telepon yang sudah terisi

### Struktur Project

```
lib/
├── main.dart                          # Entry point aplikasi
├── ui/
│   └── call_page.dart                 # Halaman utama (input nomor & tombol call)
└── core/
    └── Service/
        └── call_service.dart          # MethodChannel communication layer

android/app/src/main/kotlin/.../
└── MainActivity.kt                    # Handler native Android (Intent.ACTION_DIAL)

ios/Runner/
└── AppDelegate.swift                  # Handler native iOS (UIApplication.open)
```

### Teknologi

| Komponen | Teknologi |
|----------|-----------|
| Framework | Flutter (Material 3) |
| Bahasa Dart | SDK ^3.10.0 |
| Android Native | Kotlin |
| iOS Native | Swift |
| State Management | StatefulWidget (local state) |
| Komunikasi Native | MethodChannel (`voip.method.channel`) |

## Setup & Menjalankan Sistem

### Prasyarat

- **Flutter SDK** >= 3.10.0
- **Dart SDK** >= 3.10.0
- **Android Studio** (untuk Android)
  - Android SDK
  - Android Emulator atau device fisik
- **Xcode** (untuk iOS, khusus macOS)
  - iOS Simulator atau device fisik
  - CocoaPods

### Instalasi

1. **Clone repository**

   ```bash
   git clone <repository-url>
   cd flutter_integration_native
   ```

2. **Install dependencies**

   ```bash
   flutter pub get
   ```

3. **Verifikasi environment**

   ```bash
   flutter doctor
   ```

   Pastikan tidak ada issue pada platform target (Android/iOS).

### Menjalankan Aplikasi

#### Android

```bash
# Menggunakan emulator
flutter emulators --launch <emulator_id>
flutter run

# Menggunakan device fisik (pastikan USB debugging aktif)
flutter run -d <device_id>
```

#### iOS (khusus macOS)

```bash
# Install CocoaPods dependencies
cd ios && pod install && cd ..

# Menggunakan simulator
open -a Simulator
flutter run

# Menggunakan device fisik
flutter run -d <device_id>
```

> **Catatan:** Fitur dial telepon hanya berfungsi di **device fisik**. Emulator/simulator akan membuka dialer tetapi tidak bisa melakukan panggilan nyata.

### Build Release

```bash
# Android APK
flutter build apk --release

# Android App Bundle
flutter build appbundle --release

# iOS
flutter build ios --release
```


### Hasil di android dan iOS
#### Android
![alt text](ezgif.com-gif-maker-3.gif)
#### IOS
![alt text](ezgif.com-gif-maker-2.gif)