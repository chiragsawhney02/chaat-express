CHAAT EXPRESS - ANDROID APK BUILD GUIDE
========================================

OPTION 1: BUILD APK IN THE CLOUD (NO ANDROID STUDIO NEEDED)
1. Unzip this folder and push/upload all files to a new GitHub repository.
2. Open the "Actions" tab in your GitHub repo.
3. Run "Build Chaat Express APK" (or wait ~2 minutes after pushing).
4. Download the "ChaatExpress-APK" artifact -> unzip -> install app-debug.apk on your Android phone!

OPTION 2: BUILD APK IN ANDROID STUDIO (MAC / WINDOWS)
1. Unzip this folder.
2. Open Android Studio -> File -> Open -> select this folder.
3. Wait for Gradle Sync to finish.
4. Click Build -> Build Bundle(s) / APK(s) -> Build APK(s).
5. Copy app/build/outputs/apk/debug/app-debug.apk to your phone and tap to install.

OPTION 3: PLAY OFFLINE RIGHT NOW WITHOUT BUILDING
Open app/src/main/assets/index.html directly in Chrome on your Android phone.
