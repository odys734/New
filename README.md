# Liquid Logic: Energy Flow

A 2.5D physics-based puzzle game built with Vite + React + TypeScript, packaged as a native Android app with Capacitor.

## Project structure

```
.
├── android/                # Full native Android (Capacitor) project — committed as-is
│   ├── app/                 # App module (manifest, Java, resources)
│   ├── gradle/wrapper/       # Gradle wrapper jar + properties
│   ├── gradlew, gradlew.bat  # Gradle wrapper scripts
│   ├── build.gradle           # Top-level Gradle config
│   ├── settings.gradle
│   ├── variables.gradle
│   ├── gradle.properties
│   └── local.properties.example  # Template — rename to local.properties for local builds
├── src/                    # React app source
├── dist/                   # Vite build output (generated, gitignored)
├── .github/workflows/android-build.yml  # CI: builds a debug APK on every push
└── capacitor.config.ts     # appId: com.liquidlogic.app, appName: Liquid Logic
```

## Building the APK via GitHub Actions

Push this repository to GitHub as-is. The workflow at `.github/workflows/android-build.yml`
runs automatically on every push to `main` (and can be triggered manually from the
**Actions** tab). It will:

1. Install Node dependencies and run `vite build` to produce `dist/`.
2. Run `npx cap sync android` to copy the built web assets and plugin config into
   `android/app/src/main/assets/public` (these generated/derived files are intentionally
   gitignored inside `android/`, since they're regenerated from source on every build).
3. Run `./gradlew assembleDebug` inside `android/`.
4. Upload the resulting APK as a workflow artifact named **liquid-logic-debug-apk**
   (find it under the run's **Artifacts** section).

The debug APK is signed with the Android debug keystore automatically, so it can be
installed straight on a device or emulator for testing.

## Building locally (optional)

Requires Node 20+, JDK 21, and the Android SDK.

```bash
npm install
npx vite build
npx cap sync android
cd android
cp local.properties.example local.properties   # then edit sdk.dir to point at your SDK
./gradlew assembleDebug
```

The APK will be at `android/app/build/outputs/apk/debug/app-debug.apk`. You can also just
open the `android/` folder directly in Android Studio.

## Building a release APK/AAB

`assembleDebug` above is unsigned-for-release (debug-signed only). For a Play Store
release build you'll need to:

1. Generate a keystore (`keytool -genkey -v -keystore release.keystore ...`).
2. Add signing config to `android/app/build.gradle` (or supply it via CI secrets).
3. Run `./gradlew assembleRelease` or `./gradlew bundleRelease` for an AAB.

## App identity

- **App name:** Liquid Logic
- **Package / Application ID:** `com.liquidlogic.app`

Change these in `capacitor.config.ts`, then re-run `npx cap sync android` to propagate
the changes to the native project.
