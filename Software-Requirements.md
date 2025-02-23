# Software Requirements


## Flutter
* Download and install
  * https://docs.flutter.dev/get-started/install

Check version of flutter
```
$flutter --version
         
Flutter 3.29.0 • channel stable • https://github.com/flutter/flutter.git
Framework • revision 35c388afb5 (12 days ago) • 2025-02-10 12:48:41 -0800
Engine • revision f73bfc4522
Tools • Dart 3.7.0 • DevTools 2.42.2
```

Check flutter with doctor
```
$flutter doctor 
           
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.29.0, on macOS 14.6.1 23G93 darwin-arm64, locale en-TH)
[✓] Android toolchain - develop for Android devices (Android SDK version 35.0.0)
[✓] Xcode - develop for iOS and macOS (Xcode 15.4)
[✓] Chrome - develop for the web
[✓] Android Studio (version 2024.2)
[✓] IntelliJ IDEA Community Edition (version 2024.3.1)
[✓] VS Code (version 1.97.1)
[✓] Connected device (3 available)
[✓] Network resources
``` 

## Software for android app
* [Android Studio](https://developer.android.com/studio)

## Software for iOS app
* [Xcode](https://developer.apple.com/xcode/)

## Editor for develop
* [VSCode](https://code.visualstudio.com/)

## Try to create and run Flutter project

Create project
```
// Simple
$flutter create demo01

// Specified platform
$flutter create --platforms android demo_android
$flutter create --platforms ios demo_ios
```


Run
```
$cd demo01
$flutter run
```