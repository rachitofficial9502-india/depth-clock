# Depth Clock APK

## Easiest: build in the cloud (no Android Studio)
1. Create a free GitHub account and a new repository (private is fine).
2. Upload everything in this folder (drag and drop works; keep the .github folder).
3. Open the repo's Actions tab, wait for "Build APK" to finish (about 5 minutes).
4. Open the finished run, download the "depth-clock-apk" artifact, unzip it.
5. Copy app-debug.apk to your phone, tap it, allow "Install unknown apps" when asked.

## Or: build with Android Studio
1. Install Node.js and Android Studio.
2. In this folder run: npm install, then npx cap sync android, then npx cap open android
3. In Android Studio: Build > Build APK(s).
