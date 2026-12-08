# Catch a Monster 3D - Android APK Builder Kit

Is ZIP folder me aapka complete **3D Roblox-style Catch a Monster** game (`www/index.html`) aur Android APK banane ke liye ready configuration files hain.

## Option 1: Bina PC ke (GitHub Actions se free me APK banayein)
1. GitHub.com par ek naya repository banayein (e.g., `catch-a-monster-3d`).
2. Is ZIP ke andar ki saari files (`.github` folder samet) us repo me upload karein.
3. GitHub par **Actions** tab me jayein -> **Build Android APK** par click karein -> **Run workflow** dabaye.
4. 2-3 minute baad wahi par **CatchAMonster3D-debug-apk** download link mil jayega, jisme `.apk` file hogi!

## Option 2: PC / Laptop par (Android Studio + Node.js)
Terminal me is folder ke andar ye commands chalayein:
```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
Aapki APK yahan taiyar milegi: `android/app/build/outputs/apk/debug/app-debug.apk`
