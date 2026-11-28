# Taxmate BD — Android app (v0.2.0)

Find the AIT/TDS and VAT deduction at source (VDS) for any payment in Bangladesh, described in everyday English, Bangla or Banglish. Works fully offline.

- App ID: `bd.taxmate.app`
- Built with Capacitor 8 (web app in `www/`, native Android project in `android/`)
- Rule base: FY 2026-27, 70 payment types, inside `www/index.html` (array `R`)

## Get the APK

### Option A: GitHub builds it for you (no Android tools needed)
1. Create a new **private** repository on GitHub (for example `taxmate-bd`).
2. Upload everything in this folder (except `node_modules`) to the repository, or push it with Git.
3. Open the repository's **Actions** tab. The workflow **Build Android APK** runs on every push to `main` (or start it with **Run workflow**).
4. When it finishes (about 5 minutes), open the run and download **taxmate-bd-debug-apk**. Unzip it to get `app-debug.apk`.
5. Copy the APK to an Android phone and open it. Allow "Install unknown apps" for your file manager when Android asks.

### Option B: Build on your computer
Needs Node.js 22+, Android Studio (with Android SDK 36) and JDK 21.
```
npm install
npx cap sync android
npx cap open android      # opens Android Studio: Build > Build APK(s)
```
Or from the command line: `npm run apk` → `android/app/build/outputs/apk/debug/app-debug.apk`

## Publish on Google Play
1. Create a Google Play Developer account (one-time USD 25 fee).
2. Create an upload key once: `keytool -genkey -v -keystore release.keystore -alias taxmate -keyalg RSA -keysize 2048 -validity 10000`. Keep this file and its passwords safe; you need them for every update.
3. In GitHub → Settings → Secrets and variables → Actions, add:
   `KEYSTORE_BASE64` (output of `base64 -w0 release.keystore`), `KEYSTORE_PASSWORD`, `KEY_ALIAS` (`taxmate`), `KEY_PASSWORD`.
4. The workflow then also builds **taxmate-bd-release-aab**. Upload that `.aab` in Play Console.
5. Before each update, raise `versionCode` and `versionName` in `android/app/build.gradle`.

Play Console will also ask for: a privacy policy URL, the 512×512 icon (`store-icon-512.png`), phone screenshots, a short description and a content rating. The app collects no personal data; saved slips stay on the phone.

## Changing the app
- Screens, rules and calculator: edit `www/index.html`, then `npx cap sync android` (Option A does this automatically).
- App icon and splash: PNGs under `android/app/src/main/res/mipmap-*` and `drawable*/splash.png`.

## What is in v0.2.0
- Search by plain description, with typo and Bangla support; browse by category.
- Deduction slip: bill amount, VAT-inclusive switch, company or individual, PSR and bank-channel penalty, Mushak 6.3 switch for goods; shows pay-to-vendor and deposit-to-government.
- Save slips and recent searches on the phone; share a slip through WhatsApp, email or any app.
- Laws tab: the Acts and SROs behind the rules, the 1 July 2026 changes, and the update process.
- Android back button closes the slip, then returns to Search, then exits.

## Not yet in the app
- **Taxmate AI** matching works in the web preview only. The app needs a small Taxmate server to call the AI on the user's behalf.
- **Automatic rule updates.** Rules ship inside the app; a change needs a new app version. Next step: the app downloads the latest approved rule file from the Taxmate server on start-up and keeps the bundled copy as the offline fallback.
- **iOS.** Run `npm install @capacitor/ios && npx cap add ios` on a Mac with Xcode.

Rates are compiled from practitioner summaries of the Finance Act 2026, TDS Rules 2026 and VDS Rules 2025 as amended, and are not yet checked line-by-line against the gazette. Not tax advice.
