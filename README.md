# Snake: build the Android APK

The game is bundled inside the app (www/index.html), so it plays fully offline.

## Option A: no installs, build in the cloud with GitHub (free)
1. Create a free GitHub account and a new repository.
2. Upload every file in this folder, keeping the folders. The hidden folder
   .github/workflows must come along. If it does not upload, use
   Add file > Create new file, type the name .github/workflows/build-apk.yml
   and paste in the contents of that file.
3. Open the repository's Actions tab, choose "Build APK" and press Run workflow.
   It also runs on every push. It takes about 5 to 10 minutes.
4. Open the finished run and download the "snake-apk" file at the bottom.
   Unzip it to get app-debug.apk.
5. Copy app-debug.apk to your phone, tap it, and allow installs from that app
   when Android asks.

## Option B: build on your computer
Needs Node 18+, JDK 17 and Android Studio.
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android
Then in Android Studio: Build > Build APK(s).

## Notes
- This makes a debug APK. It is signed automatically and is fine for installing
  on your own devices.
- Google Play needs a signed release bundle (AAB) instead.
- To change the game later, edit www/index.html, then build again.
- The app uses the default Capacitor icon until you replace it.
