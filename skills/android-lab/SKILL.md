---
name: android-lab
description: >-
  Two Docker labs with every tool for Android work and sudo inside, so nothing
  gets installed on the host. Use to create, build, install, test, debug or
  screenshot Android and Wear OS apps (SDK, Gradle, rooted emulator, starter
  app), and for work below the app layer: boot images, firmware, kernels,
  Magisk modules, native ARM64 tools, decompiling and hooking apps (Ghidra,
  Frida, radare2, jadx, apktool).
license: MIT
compatibility: Requires Linux on x86_64 and Docker. The emulator needs /dev/kvm.
---

# Android Lab

| Lab | For | Read first |
|---|---|---|
| `lab app` | building, installing and testing apps | [references/app.md](references/app.md) |
| `lab root` | boot images, firmware, native root tools, reverse engineering | [references/root.md](references/root.md) |

`lab` is `scripts/lab` in this skill's folder. If it isn't on the `PATH`, call it by its full path. `lab app <command>` runs a command in the current directory.

**First call:** it builds the image, which takes 5 to 10 minutes and about 8 GB for `app` or 6 GB for `root`. Tell the user, then run `lab app true` or `lab root true` in the background.

## What the lab sees

- The user's projects folder and `/tmp`, at the same paths as on the host. The projects folder is `~/projects`. If the user keeps projects elsewhere, set `ANDROID_LAB_PROJECTS` to that folder in their shell profile before the first call.
- USB devices, the emulator device and the host network. Nothing else on the host.

## It is your playground

The container keeps running between commands. `sudo apt update && sudo apt install`, `sdkmanager`, `rustup`, `go install`, `pip` in a venv: whatever helps. Never install such tools on the host.

Something you will need again goes right above `USER ubuntu` in `app/Dockerfile` or `root/Dockerfile`, followed by `lab app --rebuild` or `lab root --rebuild`. A rebuild takes seconds to a few minutes, removes everything installed by hand and stops what runs in that lab. The home (Gradle cache, emulator) survives. An update of this skill replaces the Dockerfiles and takes effect after a rebuild, so tell the user what you added.

## Devices

- Several devices can be attached. Name one with `adb -s <serial>` or set `ANDROID_SERIAL`, which `lab` hands on. `adb devices -l` shows which is which.
- Test on the emulator first (`lab app emu`). Install on a real device when the user wants the app there.
- If `adb devices` says "no permissions", the host lets only root use the phone. Start the adb server as root: `lab app bash -c 'adb kill-server; sudo env HOME=$HOME $(command -v adb) start-server'`.
- Ask the user before you flash, wipe or unlock a device, change a partition, or uninstall an app with data.

## Gotchas

- Killing `lab` does not kill the command inside. Put a timeout inside: `lab app timeout 300 gradle ...`.
- Pipes, `$VARS` and globs belong to the host shell unless you write `lab app bash -c '...'`.
- Files made with `sudo` in a project belong to root on the host too. Use `sudo` for installs.
- `/tmp` also holds sockets of the user's desktop session. Don't run programs you don't trust in a lab.
