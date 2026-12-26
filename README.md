# android-lab

An [Agent Skill](https://agentskills.io) that gives your coding agent two Docker labs for Android work. The agent gets every tool and `sudo` inside the lab, and your computer stays clean.

| Lab | For | Inside |
|---|---|---|
| `lab app` | building, installing and testing apps | SDK 35 to 37, Gradle, a rooted Android 16 emulator, scrcpy, a Compose starter app |
| `lab root` | everything below the app layer | Magisk's boot tools, OTA and Samsung firmware tools, NDK, Go, Rust, Ghidra, Frida, radare2, jadx, apktool |

## Install

```sh
npx skills add fablackner/android-lab -g
```

Or clone the repository and link the skill into your agent's skill folder:

```sh
git clone https://github.com/fablackner/android-lab
mkdir -p ~/.agents/skills
ln -s "$PWD/android-lab/skills/android-lab" ~/.agents/skills/
```

Claude Code uses `~/.claude/skills` instead of `~/.agents/skills`.

Requirements: Linux on x86_64, bash and Docker, with your user allowed to run `docker`. The emulator needs `/dev/kvm`.

Your projects are expected in `~/projects`. If they are somewhere else, add this to your shell profile:

```sh
export ANDROID_LAB_PROJECTS="$HOME/code"
```

If you change it later, run `docker rm -f android-lab-app android-lab-root` once. The next call creates the labs again with the new folder.

## Use

Tell your agent:

> Make me an Android app that shows the next trains from my station.

> Unpack this boot image and tell me what the vendor changed.

The agent builds the image it needs on first use. That takes 5 to 10 minutes and about 8 GB for `app` or 6 GB for `root`. After an update of the skill, run `lab app --rebuild` and `lab root --rebuild` to get the new tools.

You can use the labs by hand too. Link the script once with `ln -s ~/.agents/skills/android-lab/scripts/lab ~/.local/bin/lab`, then:

```sh
lab app gradle assembleDebug
lab app emu
lab root jadx -d out some.apk
lab root
```

## Before you run it

- Building the images downloads the Android SDK and accepts [its license](https://developer.android.com/studio/terms) for you.
- A lab sees your projects folder, `/tmp`, your USB devices and your network. It does not see the rest of your files. Programs in the lab can reach sockets in `/tmp`, such as those of your desktop session, so don't run software you don't trust in there.
- The skill tells the agent to ask before it flashes, wipes or unlocks a phone. Docker does not enforce that.
- Only use the reverse engineering tools on software and devices you are allowed to examine.

## Remove it

```sh
docker rm -f android-lab-app android-lab-root
docker image rm android-lab-app android-lab-root
docker volume rm android-lab-home android-adb-keys
```

`android-adb-keys` holds the key that signs your debug builds. Without it, you have to uninstall such an app from your phone before you can install a new build.

## License

MIT
