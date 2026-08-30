# Mobile and Android Deployment Guide

The `camninja-mobile/` directory provides a standalone HTML5/WebGL game client packaged with **Capacitor** for Android deployment.

## 1. Local Testing
```bash
cd camninja-mobile
npm run dev
Open `http://localhost:5173/` in your mobile browser or desktop Chrome.
```

## 2. Building the Android APK
```bash
cd camninja-mobile
npx cap open android
```

1. Android Studio will open the native project in `camninja-mobile/android/`.
2. Select Build -> Build Bundle(s) / APK(s) -> Build APK(s).
3. The generated APK will be located at: `camninja-mobile/android/app/build/outputs/apk/debug/app-debug.apk`

## 3. Android Permissions & Configuration
`AndroidManifest.xml` is pre-configured with:

* `<uses-permission android:name="android.permission.CAMERA" />`
* `<uses-feature android:name="android.hardware.camera.front" android:required="false" />`
* `android:screenOrientation="sensorLandscape"`