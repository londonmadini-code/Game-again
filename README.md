# AGAIN. — Android APK build project (Phase 1)

This project wraps the playable Phase 1 game in a native Android app using Capacitor 8.
It is designed for a phone-only workflow: GitHub Actions builds the APK in the cloud.

## Build an APK using only your Samsung phone

### 1. Create a GitHub repository
- Open https://github.com in Chrome and sign in.
- Create a new **Public** or **Private** repository named `again-game`.
- Do not initialize it with a README (or choose to upload into an existing empty repository).

### 2. Upload these project files
Extract this ZIP on your phone. Upload the contents of the `AGAIN_Android_APK_Project` folder into the root of your repository. Make sure GitHub shows:
- `www/index.html`
- `package.json`
- `capacitor.config.json`
- `.github/workflows/android-apk.yml`

The `.github` folder is hidden in some Android file pickers. If it is not visible, use GitHub's web editor to create `.github/workflows/android-apk.yml` and paste in the workflow file from this ZIP.

### 3. Start the cloud build
- Open the repository's **Actions** tab.
- Choose **Build AGAIN. Android APK**.
- If prompted, enable Actions.
- Open the workflow and tap **Run workflow** (or push/commit any file to `main` to trigger it).

### 4. Download the APK
- Wait for the workflow to finish with a green check.
- Open the completed workflow run.
- Scroll to **Artifacts**.
- Download `AGAIN-debug-apk`.
- Extract the downloaded artifact ZIP to find `app-debug.apk`.
- Tap the APK and allow Chrome/My Files to install apps from this source if Android asks.

## App details
- Display name: AGAIN.
- Android application ID: `com.again.game`
- Orientation: portrait
- Offline core gameplay: yes
- Build type: debug APK (for testing)

## Important
This workflow builds a debug APK, not a Play Store release. Debug APKs are suitable for personal installation and testing. A signed release build requires a private signing key and securely configured GitHub repository secrets; do not commit a keystore or passwords to the repository.

Capacitor's Android platform supports Android API 24 and newer. The build runs on GitHub-hosted Linux with Node.js 22 and Java 21; your phone does not need Android Studio or a local compiler.

## Troubleshooting
- If the build fails, open the failed Actions run and copy the first red error section.
- If the `.github` workflow does not appear, confirm the path and filename exactly.
- If Android says the app cannot be installed, remove an older test build with the same app ID first, then try again.
