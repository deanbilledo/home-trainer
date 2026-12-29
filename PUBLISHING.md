# Publishing Home Trainer
## 1. Build (on your computer)
Needs Node 22+ and Android Studio.
    npm install
    npx cap add android
    npx capacitor-assets generate --android --iconBackgroundColor "#0f6e61" --splashBackgroundColor "#0f6e61"
    npx cap sync
    npx cap open android
- Check android/variables.gradle: targetSdkVersion 36 or higher.
- Run on your tablet and phone in airplane mode. Test back button, sounds, calendar link, backup.
- Build > Generate Signed App Bundle. Keep the keystore and passwords backed up. Never commit them.
## 2. Before uploading
- Confirm the appId in capacitor.config.json BEFORE `cap add`. It cannot change after publishing.
- Check the name is not already used on Play.
- Fill in privacy-policy.html and host it at a public URL (GitHub Pages works).
## 3. Play Console
- Create a developer account (one-time US$25) and verify identity.
- Create app: Health & Fitness, free.
- Complete App content: privacy policy, Data safety (no data collected), Health apps declaration, content rating, target audience, ads (none).
- Upload listing text, icon, feature graphic and screenshots from store/.
## 4. Testing and release
- New personal accounts: closed test with at least 12 testers opted in for 14 days in a row. Invite 15-20.
- Then apply for production access.
- For each update raise versionCode in android/app/build.gradle.

## Build in the cloud instead (no Android Studio)
1. Create a GitHub repository and push everything in this folder, including .github.
2. Open Actions > Build Android > the latest run, and download the "home-trainer" artifact. app-debug.apk installs on your tablet for testing.
3. For Google Play, make an upload key once (needs Java) and keep it safe:
       keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
       base64 -w0 upload.jks
   Use the same password for store and key. In the repository: Settings > Secrets and variables > Actions, add KEYSTORE_BASE64 and KEYSTORE_PASSWORD.
4. Run the workflow again. Upload home-trainer.aab to Play Console.
A debug APK from a new run may not install over an older one. Back up your data in the app, then uninstall first.
