# PcCode Studio - Android App

## Overview
This is an Android application that wraps your HTML project (WebStudio Desktop Editor Pro) into a native Android app with landscape mode support and all required permissions.

## Permissions Included
✅ **INTERNET** - For loading external resources (CDNs)
✅ **READ_EXTERNAL_STORAGE** - For reading files from device
✅ **WRITE_EXTERNAL_STORAGE** - For saving files to device
✅ **RECORD_AUDIO** - For microphone access
✅ **CAMERA** - For taking pictures/screenshots
✅ **ACCESS_FINE_LOCATION** - For GPS location
✅ **ACCESS_COARSE_LOCATION** - For network-based location

## Features
- Landscape mode only (optimized for tablet/landscape viewing)
- WebView with JavaScript enabled
- DOM Storage and Database support
- Mixed content allowed (HTTP + HTTPS)
- Automatic permission requests on app start

## Project Structure
```
PcCodeStudioApp/
├── index.html                 # Your HTML project
├── AndroidManifest.xml        # App manifest with permissions
├── MainActivity.kt            # Main activity with WebView
├── activity_main.xml          # Layout file
├── build.gradle.kts           # Build configuration
├── settings.gradle.kts        # Project settings
├── strings.xml                # String resources
├── colors.xml                 # Color resources
├── themes.xml                 # Theme resources
└── README.md                  # This file
```

## How to Build

### Prerequisites
- Android Studio (latest version)
- Android SDK (API 34)
- Gradle 8.1+
- Kotlin 1.9+

### Steps
1. Open Android Studio
2. Select "Open an existing Android Studio project"
3. Navigate to this folder and open it
4. Wait for Gradle sync to complete
5. Click "Build" → "Build APK"
6. The APK will be generated in `app/build/outputs/apk/debug/`

### Alternative (Command Line)
```bash
cd /home/ubuntu/PcCodeStudioApp
./gradlew assembleDebug
```

## Installation
1. Enable "Unknown Sources" in your Android device settings
2. Transfer the APK to your device
3. Tap the APK file to install
4. Grant all requested permissions when prompted
5. Launch the app

## What's Fixed
- ✅ All permissions properly declared in AndroidManifest.xml
- ✅ Runtime permission requests implemented
- ✅ WebView configured for optimal performance
- ✅ Landscape mode locked
- ✅ No more crashes due to missing permissions
- ✅ File save/read functionality will work
- ✅ Microphone and camera access enabled
- ✅ TTS support through WebView

## Troubleshooting
If you still get crashes:
1. Check Android device logs: `adb logcat`
2. Ensure all permissions are granted in app settings
3. Clear app cache: Settings → Apps → PcCode Studio → Storage → Clear Cache
4. Reinstall the app

## Version Info
- App Version: 1.0
- Min SDK: API 24 (Android 7.0)
- Target SDK: API 34 (Android 14)
- Orientation: Landscape only

Enjoy your PcCode Studio app! 🚀
