# Below the app layer: `lab root`

| Job | Tools |
|---|---|
| Boot images | `magiskboot`, `unpack_bootimg`, `mkbootimg`, `avbtool`, `dtc`, `cpio`, `lz4`, `/opt/tools/magisk.apk` |
| Firmware | `payload-dumper-go` (OTA), `samloader` (Samsung), `simg2img`, `fsck.erofs --extract`, `debugfs -R 'rdump / out'`, `binwalk` |
| Flashing | `adb`, `fastboot`, `heimdall` (Samsung) |
| Native ARM64 | `aarch64-linux-android35-clang` (Android), `aarch64-linux-gnu-gcc` (Linux chroot), `GOARCH=arm64 go build`, `rustup`, `qemu-aarch64` to run a static result here |
| Apps | `jadx -d out app.apk`, `apktool d app.apk -o out`, `apktool b out -o new.apk` |
| Binaries | `analyzeHeadless` (Ghidra), `r2`, `gdb-multiarch`, `readelf`, `patchelf` |
| Live hooks | `frida`, `frida-trace`, `objection`, the matching servers in `/opt/frida/frida-server-{arm64,x86_64}` |
| Network | `mitmdump`, `tshark`, `nmap` |

Mounting images is blocked in the container. Extract them with the tools above.

## Working on a phone

- Look before you change: root is `adb -s <serial> shell 'su -c "..."'`.
- `lab app emu` starts a rooted Android 16 emulator. Try risky things there first.
- Prefer a Magisk module, which can be removed, over a change to a partition.
- Before you change a partition, ask the user and save exactly that partition: `adb -s <serial> shell 'su -c "dd if=/dev/block/by-name/<partition> of=/sdcard/<partition>.img"'`. Pull the file and compare its checksum with the partition. Phones with two slots have `boot_a` and `boot_b` instead of `boot`; `getprop ro.boot.slot_suffix` shows the active slot.
- Frida: push the server to `/data/local/tmp`, start it with `su`, stop and delete it when you are done. Some apps, such as banking apps, detect Frida and may lock the account, so try the emulator first and ask before you hook such an app.
