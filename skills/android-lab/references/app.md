# Apps: `lab app`

SDK 35, 36 and 37, the sources of Android 16 in `$ANDROID_HOME/sources/android-36`, build-tools 36, Gradle, JDK 21, a rooted Android 16 emulator, `adb`, `scrcpy`, `ffmpeg`, `imagemagick`, `rsvg-convert`, `sqlite3`, `gh`.

## New app

Copy the folder `app/template` of this skill into the user's projects folder. It is Kotlin and Compose with `minSdk` 35. Replace `com.example.app`, the source folder of the same name, the label and the name in `settings.gradle.kts`. Then:

```bash
lab app gradle assembleDebug
lab app adb -s <serial> install -r app/build/outputs/apk/debug/app-debug.apk
lab app adb -s <serial> shell am start -n <applicationId>/.MainActivity
```

A tiny app without dependencies can skip Gradle and build in seconds: `aapt2`, `javac`, `d8`, `zipalign` and `apksigner` are on the `PATH`.

An existing project with a wrapper builds with `lab app ./gradlew assembleDebug`. Read its own instructions first.

## Test

- `lab app emu` starts the emulator without a window and prints its serial once it has booted. The first boot takes one to three minutes, later ones a few seconds. `adb -s emulator-5554 root` gives root. Stop it with `adb -s emulator-5554 emu kill`, it takes 4 GB of RAM.
- Look at the result: `lab app adb -s <serial> exec-out screencap -p > /tmp/<name>.png`, then read the file.
- `uiautomator dump` gives the exact bounds, `logcat --pid=<pid>` the crash.
- `INSTALL_FAILED_UPDATE_INCOMPATIBLE` means another key signed the installed app. Uninstalling it deletes its data, so ask first. Debug builds are signed with the key in the Docker volume `android-adb-keys`; keep that volume.
