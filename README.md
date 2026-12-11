# My Collections
Static PWA, no bundler, relative paths → works at https://marwaneaz92.github.io/My-Collections-/
## 1. GitHub Pages
1. Upload ALL contents (including the hidden `.github` folder) to `main` of github.com/marwaneaz92/My-Collections- (use Git or GitHub Desktop; browser drag-and-drop may skip hidden folders).
2. Settings → Pages → Source: **GitHub Actions**. Wait for the "Deploy to GitHub Pages" run to turn green.
3. On Android Chrome open the URL once online → menu ⋮ → **Install app / Add to Home screen**. It then works offline.
## 2. Android APK (Capacitor)
Needs Node 20+, Android Studio.
1. `npm install`
2. `npm run build`
3. `npx cap add android`
4. In `android/app/src/main/AndroidManifest.xml` add inside `<manifest>`: `<uses-permission android:name="android.permission.CAMERA"/>`
5. `npx cap sync android`
6. `npx cap open android`
7. Android Studio: wait for Gradle sync → **Build > Build Bundle(s)/APK(s) > Build APK(s)** (debug APK; "locate" link opens the folder). Release: **Build > Generate Signed Bundle / APK**.
Note: photos live in the WebView's IndexedDB; uninstalling the app erases them. Use Settings ⚙ → Backup (ZIP) regularly.
## Backup format
`manifest.json` (format, version, folders, photos metadata) + `photos/<id>/orig.<ext>` / `edited.jpg`, stored (uncompressed) ZIP.


## 3. Build an Android APK with GitHub Actions

The repository includes `.github/workflows/android-build.yml`.
After pushing the project to the `main` branch:

1. Open the repository's **Actions** tab.
2. Select **Build My Collections Android APK**.
3. Wait for the `build-apk` job to finish successfully.
4. Open the completed workflow run and find **Artifacts**.
5. Download `My-Collections-debug`, unzip it, and install `app-debug.apk` on your Android phone.

The workflow creates the Android project with Capacitor on the GitHub runner, syncs the local `www/` files, and builds a debug APK. The APK build must complete successfully before an APK is available. This is a debug APK for testing, not a signed Play Store release.
