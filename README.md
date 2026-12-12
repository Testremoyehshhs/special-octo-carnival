# Flag Studio
Independent, ad-free Android JSON configuration editor. No network permission, no Roblox file injection. Launching Roblox does not apply settings.

## Build in browser
Create a GitHub repository, upload the extracted project files including the hidden `.github/workflows/build.yml` file (Codespaces or git can help). Open Actions, select Build Android APK, run the workflow, then download FlagStudio-APK from the successful run's Artifacts section. Extract the ZIP to obtain the debug-signed APK.

## Local build
Open this directory in Android Studio with JDK 17 and Android SDK 35. Sync Gradle and select Build APK(s), or run `gradle assembleDebug` with Gradle 8.9. Output: app/build/outputs/apk/debug/app-debug.apk.

## Status
Source only; no Android SDK or Gradle available in the creation environment, so compilation and device testing have not been performed. Presets are user-created; no claim of Roblox flag compatibility.

## Version 1.1
Added local configuration backup and restore and Shizuku installation detection. Detection does not grant permissions, verify the service, or apply flags. Android Masterstrap binary contains Shizuku and URI sharing references, but official Roblox acceptance of these configurations is unverified.
