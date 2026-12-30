# WILDVERSE Android project

This is an Android Studio project starter for WILDVERSE (version 0.1.0).

## Build an APK
1. Install Android Studio on a computer.
2. Open this folder in Android Studio.
3. Allow Gradle sync to finish (internet is needed the first time).
4. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio creates the APK under `app/build/outputs/apk/debug/`.

## Important
- This is a starter 3D survival prototype, not a finished Palworld-scale game.
- The Three.js engine is currently loaded from jsDelivr, so the phone needs internet when the game starts.
- The Android wrapper itself is native and opens the game full-screen in landscape.
- For a fully offline build, the Three.js library must be bundled locally in `app/src/main/assets/` before building.
