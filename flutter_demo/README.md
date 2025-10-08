# An-nour

This folder contains a demo Flutter application generated with `flutter create`.

Purpose
- Quick, runnable Flutter template to explore Flutter on Windows, web, or mobile.

Where to find the app
- The main entrypoint is `lib/main.dart`.

Prerequisites
- Flutter SDK installed and on your PATH. Test with `flutter --version`.

Run (Windows PowerShell)
```powershell
# change to the demo project folder
cd .\flutter_demo

# show Flutter environment info
flutter doctor

# fetch packages (this was already run when the project was created)
flutter pub get

# list connected devices / emulators
flutter devices

# Run on the default connected device (or specify with -d <deviceId>)
flutter run

# To run a Windows desktop build (if desktop is enabled):
flutter run -d windows

# To run on chrome (web):
flutter run -d chrome
```

Troubleshooting
- If no devices are listed, start an emulator or connect a physical device. See `flutter emulators` and `flutter devices`.
- If you see dependency errors, run `flutter pub get` and then `flutter pub upgrade`.

Notes
- The generated app is a minimal counter app. Edit `lib/main.dart` and hot-reload with `r` in the terminal or use your IDE's hot reload.
# flutter_demo

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
