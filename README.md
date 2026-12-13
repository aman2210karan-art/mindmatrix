# MindMatrix – build your Android app

## Get the APK (no coding, about 10 minutes)
1. Create a free account at github.com and make a new repository (e.g. "mindmatrix").
2. Upload ALL files from this folder (including the hidden .github folder) to the repository.
3. Open the "Actions" tab and wait for "Build Android APK" to finish (about 5 minutes).
4. Open the finished run and download "MindMatrix-APK". Unzip it and install the .apk on an Android phone to test.

## Publish on Google Play
1. Install Android Studio (free) and open this project's android folder after running:
   npm install && npx cap add android && npx cap sync android
2. In Android Studio: Build > Generate Signed Bundle / APK > Android App Bundle. Create and SAVE your keystore safely.
3. Create a Google Play Console account (one-time $25) and upload the .aab file.
4. Add the app name, description, screenshots, a privacy policy and the note "For entertainment and brain training only. Not a clinical IQ test."

## Earn money
- Ads: add Google AdMob (npm i @capacitor-community/admob) and show an ad between levels.
- Purchases: add "Remove ads" with Google Play Billing.

## Change the app icon
Replace the icons in android/app/src/main/res/mipmap-* (Android Studio: right-click res > New > Image Asset).
