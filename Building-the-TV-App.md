# Building the TV App

The Android TV / Fire TV app (`tv/`) is a **separate Android project** (Kotlin). It isn't part of the desktop build and is released on its own. It's a thin viewer: a full-screen WebView showing the web interface the desktop app serves when **Share on Local Network** is on. Plans, videos and the player all live on the computer.

---

## Requirements

- **JDK 17** or newer
- **Android SDK**, platform 35. The easiest way is to install **Android Studio** and open the `tv/` folder.

---

## Build from a terminal

```bash
cd tv
```

```bash
echo "sdk.dir=$HOME/Library/Android/sdk" > local.properties
```

(That's the default SDK path on macOS; use yours.)

```bash
./gradlew testDebugUnitTest assembleDebug
```

This runs the unit tests and builds **`app/build/outputs/apk/debug/app-debug.apk`**.

---

## Install it on a TV

1. On the TV: **Settings → System** (or **Device Preferences**) **→ About**, click **Build** seven times to unlock developer options, then turn on **USB debugging** (often called *ADB debugging*) under **Developer options**.
2. On a computer on the same Wi-Fi:

```bash
adb connect <tv-ip>
```

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

---

## Release builds

Debug builds are signed with a throwaway key that's different on every computer. A release needs **your own key**, made once and kept safe (back it up): every future update must be signed with the same key, or it won't install over the old app.

1. Make the key, once, from `tv/`:

   ```bash
   keytool -genkeypair -v -keystore myfitnessplan-release.jks -alias myfitnessplan -keyalg RSA -keysize 4096 -validity 10000
   ```

2. Create **`tv/keystore.properties`** (ignored by git):

   ```properties
   storeFile=myfitnessplan-release.jks
   storePassword=…
   keyAlias=myfitnessplan
   keyPassword=…
   ```

3. Build: `./gradlew assembleRelease` → `app/build/outputs/apk/release/app-release.apk`.

A device with a debug build installed needs it **uninstalled once** before the first release build goes on, since the keys differ.

### On GitHub
Push a **`tv-v*`** tag (for example `tv-v1.0.0`), or run the **Build TV app** workflow by hand. `.github/workflows/build-tv.yml` builds the APK and attaches it to the run as an artifact (`MyFitnessPlanTV-<version>.apk`). For a **signed release** APK, add these repository secrets:

| Secret | |
|---|---|
| `TV_KEYSTORE_BASE64` | The `.jks` file, base64-encoded |
| `TV_KEYSTORE_PASSWORD` | |
| `TV_KEY_ALIAS` | |
| `TV_KEY_PASSWORD` | |

Without them the workflow builds a debug APK.

---

## How the web interface knows it's on a TV

The WebView's user agent ends in **`MyFitnessPlanTV/<version>`**. The web interface switches to TV mode (remote-friendly navigation, a full-screen player, no plan editing) only when it sees that marker, so browsers on computers, phones and tablets are unaffected.

The app finds the computer by asking every address on the TV's network for `GET /api/version` on the sharing port and listing whatever answers like MyFitnessPlan. If that fails, the user types the address shown in Settings → Devices.

The version is set in `tv/app/build.gradle.kts` (`versionName`, and a `versionCode` that must go up with every release).

---

**Related:** [Building the Desktop App](Building-the-Desktop-App) · [Releasing](Releasing) · [Phones, Tablets and TV](Phones-Tablets-and-TV)
