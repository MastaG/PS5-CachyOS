# Advanced: official image, own kernel, repo files

[← Back to the README](../README.md)

## Using the official image instead

The official [ps5-linux CachyOS image](https://github.com/ps5-linux/ps5-linux-image/releases/tag/latest) works, but needs these fixes on top. Download and flash it as in [section 1](../README.md#1-flash-the-image):

```sh
wget https://pub-561df4012f1a46fbbdf618d5cc5941f6.r2.dev/ps5-cachyos.img.xz
sha256sum ps5-cachyos.img.xz     # must match the checksum on the release page
```

**Then run `sudo ./install.sh`** ([section 7](../README.md#7-extras-boost-fan-and-video)). It installs the core fixes below and offers the Wi-Fi driver. Reboot afterwards.

| Fix | Problem | Files |
|---|---|---|
| **Black screen lock** | Black screen below 4K (link drops below HBR3) | `dp-link-lock` + `.service` |
| **DualSense reconnect** | Adapter starts non-connectable, so the controller pairs once and never reconnects. On the PS5 Pro the controller also often connects to PS5 OS's Bluetooth function (solid blue, no player light) unless Linux scans fast | `bt-connectable.service`, `dualsense.conf`, `FastConnectable = true` in `/etc/bluetooth/main.conf` |
| **Boot-order fix** | `ps5-stage-firmware.service` creates an ordering cycle, so systemd skips `systemd-sysctl` and `systemd-modules-load` | `DefaultDependencies=no` in that service |
| **zram swap** | No swap | `zram-generator.conf` (ram/2, zstd) |
| **Chrome video flags** | No hardware decode in Chrome | `chrome-flags.conf` |
| **Wi-Fi driver** (extra) | The kernel has no driver for the Wi-Fi chip | [ps5-linux-mwifiex](https://github.com/ps5-linux/ps5-linux-mwifiex) + `patches/0004` |

> [!IMPORTANT]
> **Reinstall the Wi-Fi driver after every kernel update** (`install.sh` → Wi-Fi driver), or Wi-Fi disappears.

**Not covered by `install.sh`:**
- **Switch to Desktop** in Gaming Mode may crash or leave a black screen on the official image. Use **boot to desktop** (`install.sh` extra, or `echo plasma > ~/.config/ps5-next-session` and reboot). Desktop → Gaming Mode is fine.
- **USB boot settings:** add `rootdelay=60 usbcore.autosuspend=-1` to `cmdline.txt`, plus `usbc_dp.enable=0` if your kernel has ps5-linux-patches `9bad84f` or newer ([details](#boot-settings-cmdlinetxt)).
- **SteamOS-style Gaming Mode (with HDR and Steam's refresh rate setting) and desktop HDR** are only in this guide's image.

Check the boot-order fix: `journalctl -b | grep -i "ordering cycle"` should return nothing.

## Building your own kernel

Not needed for the image. This is an example build of Linux 7.3.11 + ps5-linux-patches `309a293`, the source of the 7.3.11-pc8fe9 kernel (the exact source of each image's kernel is in `KERNEL-SOURCE.md` on its release page). It needs about **15 GB free** and takes **30-60 minutes** on the PS5. Add `usbc_dp.enable=0` to `cmdline.txt` first ([details](#boot-settings-cmdlinetxt)), or a USB-C SSD drops off.

**1. Build tools**
```sh
sudo pacman -S --needed base-devel bc pahole cpio git
```

**2. Get the sources** (keep this layout: the kernel config finds the video firmware in `../ps5-linux-patches/firmware`)
```sh
mkdir -p ~/kernel && cd ~/kernel
curl -LO https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.3.11.tar.xz
tar xf linux-7.3.11.tar.xz
git clone https://github.com/ps5-linux/ps5-linux-patches
git -C ps5-linux-patches checkout 309a293
# upstream's linux.patch is for 7.3.8; this one is ported to 7.3.11:
curl -L -o linux.patch https://github.com/abrocoma/PS5-CachyOS/releases/download/kernel-7.3.11-pc8fe9/linux.patch
```

**3. Patch, configure and build**
```sh
cd ~/kernel/linux-7.3.11
patch -p1 < ../linux.patch
for p in ~/PS5-CachyOS/patches/00{05,06,07,08,10,11,12}-*.patch ~/PS5-CachyOS/patches/002[0-8]-*.patch; do patch -p1 < "$p"; done   # Pro Bluetooth, 75 Hz, Slim 1440p, LG 1440p, Pro CPU, this fork's GFX1013 compute patches (path to this repo)
cp ../ps5-linux-patches/.config .config
scripts/config --set-str LOCALVERSION "-ps5"    # names it 7.3.11-ps5, so it doesn't clash with the image's kernel
scripts/config -e IKCONFIG -e IKCONFIG_PROC      # /proc/config.gz, needed by bpfland
make olddefconfig
make -j"$(nproc)" bzImage modules               # the long part
```

**4. Install the modules and initramfs**
```sh
KVER=$(make -s kernelrelease)                   # 7.3.11-ps5
sudo make modules_install INSTALL_MOD_STRIP=1   # stripped, or the initramfs grows to ~300 MB
sudo mkinitcpio -k "$KVER" -g "/boot/efi/initrd-$KVER.img"
sudo cp arch/x86/boot/bzImage "/boot/efi/bzImage-$KVER"
```
The PS5 boots from `/boot/efi`, not `/boot`, so `make install` does nothing.

**5. Test it without rebooting** (kexec starts the new kernel from the running one, so you stay in Linux)
```sh
nmcli radio wifi off; sudo modprobe -r moal mlan; sudo modprobe -r btusb   # the chip doesn't reset across kexec
sudo kexec -l "/boot/efi/bzImage-$KVER" --initrd="/boot/efi/initrd-$KVER.img" --command-line="$(cat /boot/efi/cmdline.txt)"
sudo systemctl kexec
```
Once it's up, check `uname -r` says `7.3.11-ps5`, then reinstall the Wi-Fi driver for it: `sudo ./install.sh` → **Wi-Fi driver**.

**6. Make it the default** (only once the test worked)
```sh
sudo cp /boot/efi/bzImage /boot/efi/bzImage.bak
sudo cp /boot/efi/initrd.img /boot/efi/initrd.img.bak
sudo cp "/boot/efi/bzImage-$KVER" /boot/efi/bzImage
sudo cp "/boot/efi/initrd-$KVER.img" /boot/efi/initrd.img
```

**Going back:** copy `bzImage.bak` and `initrd.img.bak` back over `bzImage` and `initrd.img`. If Linux won't boot at all, do it from a PC: the `boot` partition is FAT32, so any PC can open it.

When you're done, `rm -rf ~/kernel` frees the 15 GB.

## Updating single parts

**Update PS5 CachyOS** does all of this for you. To run only one part:

- **Kernel only:** `curl -fsSL https://raw.githubusercontent.com/abrocoma/PS5-CachyOS/main/scripts/update-kernel.sh | sudo sh`. Replaces `/boot/efi/bzImage` + `initrd.img` (old ones kept as `.bak`) and the modules, incl. the Wi-Fi driver. FreeSync and 1080p 144 Hz also need `hdmi.vrr=1 hdmi.extended_tmds=1` in `cmdline.txt`. Booting from USB with root on an M.2 drive works too.
- **Gaming Mode and Steam extras only:** `curl -fsSL https://raw.githubusercontent.com/abrocoma/PS5-CachyOS/main/scripts/update-extras.sh | sudo sh`. Stops Steam from "updating" on every switch between Gaming Mode and the desktop, adds the performance overlay, makes shader pre-caching use all 16 threads, lets you pick the refresh rate in Steam's own display settings, turns on HDR in Gaming Mode (PS5 Fat), sets 12-bit colour by default (PS5 Fat and Pro), fixes the error from Steam's "Check for updates" in Gaming Mode, and adds an on-screen keyboard to the lock screen. Changed files are kept as `.bak-extras`; a launcher you edited yourself is left alone (`--force` replaces it).
- **Kernel headers** (to build extra drivers with DKMS, e.g. `xone` for the Xbox Wireless Adapter): `curl -fsSL https://raw.githubusercontent.com/abrocoma/PS5-CachyOS/main/scripts/update-kernel.sh | sudo sh -s -- --headers`. Puts the build files at `/usr/lib/modules/<kernel>/build` and builds your DKMS drivers. Later kernel updates install new headers by themselves.
- **Undo** each one: the same line with `| sudo sh -s -- --rollback` at the end.

## Boot settings (cmdline.txt)

`cmdline.txt` on the `boot` partition contains `rootwait rootdelay=60` (wait for the disk), `usbcore.autosuspend=-1` (no USB sleep) and `usbc_dp.enable=0` (without it, a USB-C SSD on the front port drops off after boot).

- **USB-C SSD with resets or freezes?** Add `usb-storage.quirks=xxxx:yyyy:u` with your drive's ID from `lsusb`.
- **Precise timers:** `tsc=reliable`. Without it Linux on the PS5 only has 1 ms timers, which can cost performance in games ([ps5-linux-image #62](https://github.com/ps5-linux/ps5-linux-image/issues/62)). The updater adds it. Check: `python3 -c "import time; print(time.clock_getres(time.CLOCK_MONOTONIC))"` shows `1e-09`, not `0.001`.
- **NTSYNC:** the updater loads the kernel's `ntsync` module (`/etc/modules-load.d/ntsync.conf`), which newer Proton and Wine versions use for Windows games. Check: `ls /dev/ntsync`.
- **Renaming the root label** (useful with more than one ps5-linux drive): change `root=LABEL=` in `cmdline.txt` **and** the `/` line in `/etc/fstab`.

## What's in this repo

| Path | What it is | More |
|---|---|---|
| `install.sh` | Checks the core fixes, offers the extras | [7](../README.md#7-extras-boost-fan-and-video), [official image](#using-the-official-image-instead) |
| `scripts/boot-to-desktop.sh` | Pick `plasma` or `gamescope` for the next boot | [4](../README.md#4-gaming-mode-and-the-desktop) |
| `scripts/fix-black-screen.sh` | TTY switch + link re-lock + double hotplug | [6](../README.md#6-display-freesync-and-hdr) |
| `scripts/update.sh` | Updates an existing install in one go (kernel, fixes, Gaming Mode/Steam extras, FreeSync, optional fan curve, updater icon + daily check, system packages + Flatpaks), `--rollback` to undo steps 1–6 | [5](../README.md#5-updating) |
| `scripts/update-kernel.sh` | Installs the newest PS5 kernel without reflashing, `--rollback` to undo | [5](../README.md#5-updating) |
| `scripts/update-extras.sh` | Adds the Gaming Mode and Steam extras (no Steam update loop, desktop `-steamos3`, performance overlay, 16-thread shader pre-caching, refresh rate in Steam, HDR in Gaming Mode on FLAVA3, 12-bit colour by default, Steam update-check fix, lock-screen keyboard), `--rollback` to undo | [5](../README.md#5-updating) |
| `kernel/ps5-kernel-*.tar.zst` | Newest PS5 kernel + modules for `update-kernel.sh`, with `.sha256` | [5](../README.md#5-updating) |
| `scripts/quiet-fan.sh` | Quieter fan curve + SoC temperature in the panel, `--remove` to undo | [7](../README.md#7-extras-boost-fan-and-video) |
| `files/usr/local/bin/dp-link-lock` | Locks the display link to 4 lanes HBR3 | [6](../README.md#6-display-freesync-and-hdr) |
| `files/etc/systemd/system/dp-link-lock.service` | Runs it before the display starts | [6](../README.md#6-display-freesync-and-hdr) |
| `files/etc/systemd/system/bt-connectable.service` | Lets the DualSense reconnect | [Wi-Fi and Bluetooth](troubleshooting.md#wi-fi-and-bluetooth) |
| `files/etc/modules-load.d/dualsense.conf` | Loads `hidp` + `hid_playstation` | [official image](#using-the-official-image-instead) |
| `files/etc/systemd/zram-generator.conf` | zram swap, ram/2, zstd | [official image](#using-the-official-image-instead) |
| `files/home/steam/.config/chrome-flags.conf` | Chrome hardware decode flags | [7](../README.md#7-extras-boost-fan-and-video) |
| `files/home/steam/.config/ps5-next-session` | Session file (`plasma`) | [4](../README.md#4-gaming-mode-and-the-desktop) |
| `files/boot/efi/cmdline.txt.example` | Kernel command line | [boot settings](#boot-settings-cmdlinetxt) |
| `patches/0004-mwifiex-txpower-bounded-wait.patch` | Wi-Fi driver patch that stops a stuck firmware from freezing all networking | [Wi-Fi and Bluetooth](troubleshooting.md#wi-fi-and-bluetooth) |
| `patches/0005-btusb-ps5-pro-viola-0e8d-3605.patch` | Kernel patch: PS5 Pro internal Bluetooth (HCI on interface 3, ACL on bulk OUT `0x0d`), from [QuartConz/ps5-pro-viola-bluetooth](https://github.com/QuartConz/ps5-pro-viola-bluetooth). Apply after `linux.patch` | [Wi-Fi and Bluetooth](troubleshooting.md#wi-fi-and-bluetooth) |
| `patches/0006-bluetooth-l2cap-defer-security-block-while-encryption-pending.patch` | Kernel patch: the DualSense no longer disconnects right after connecting on the PS5 Pro (same source). Apply after `linux.patch` | [Wi-Fi and Bluetooth](troubleshooting.md#wi-fi-and-bluetooth) |
| `patches/0007-hdmi-75hz-range-clock-polarity.patch` | Kernel patch: 75 Hz and other modes on monitors whose EDID has no max TMDS clock (uses the range-limits clock, sends manual timings as +H -V). Apply after `linux.patch` | [6](../README.md#6-display-freesync-and-hdr) |
| `patches/0008-hdmi-verde-1440p-above-60hz.patch` | Kernel patch: 1440p at 120 / 144 Hz on the PS5 Slim (VERDE HDMI chip). Apply after `0007` | [6](../README.md#6-display-freesync-and-hdr) |
| `patches/0010-hdmi-flava3-1440p-any-sync-polarity.patch` | Kernel patch: 1440p above 340 MHz with any sync polarity on FLAVA3 (PS5 Fat / Pro), so TVs that list 1440p120 as +H +V (e.g. LG OLEDs) get it. Apply after `0008` | [6](../README.md#6-display-freesync-and-hdr) |
| `patches/0011-btusb-viola-no-upstream-pro-stack.patch` | Kernel patch: upstream's own PS5 Pro Bluetooth path is not stacked on `0005`; the Pro's 0e8d:3605 keeps the tested `0005` path. Apply after `0010` | [Wi-Fi and Bluetooth](troubleshooting.md#wi-fi-and-bluetooth) |
| `patches/0012-ps5-cpufreq-pro.patch` | Kernel patch: CPU frequency driver on the PS5 Pro. Apply after `0011` | [CPU frequency](hardware.md#cpu-frequency-and-boost) |
| `patches/0020`-`0028` (`amdkfd-*`, `amdgpu-*`) | Kernel patches: GFX1013 compute (KFD) fixes from linux-cachyos-bc250: TLB/VMID flushes that don't stall the KIQ under `sched_policy=2`, a TTM NULL-page guard, and opt-in module options (`bc250_gfx_queues`, `bc250_gfx_eop_events`, `bc250_tlb_flush_type`, `bc250_flush_by_runlist`, `bc250_mtype_rw`). `0028` adds the PS5 Pro (`0x13DA`) to the device gates. Apply after `0012` | [advanced](#building-your-own-kernel) |
| `scripts/files/ps5-sleep-check`, `scripts/files/ps5-sleep-check.service` | Rest mode: switches suspend off for the boot (so KDE and Steam hide Sleep) when rest mode isn't available. Installed by the updater | [rest mode](rest-mode.md) |
| `scripts/files/ps5-vt-refresh` | Rest mode: switches TTYs once after a wake, so modes like 1440p 144 Hz don't stay white. Goes to `/usr/lib/systemd/system-sleep/` | [rest mode](rest-mode.md) |
| `files/etc/udev/rules.d/50-viola-bt-power.rules`, `files/etc/modprobe.d/viola-btusb.conf` | PS5 Pro Bluetooth: no USB autosuspend (it kills the internal USB controller) | [Wi-Fi and Bluetooth](troubleshooting.md#wi-fi-and-bluetooth) |
| `files/usr/local/sbin/ps5-viola-bt-reset`, `files/etc/systemd/system/ps5-viola-bt-reset.service` | PS5 Pro Bluetooth: reloads btusb once at boot (after the first setup, before the pairing import and bluetoothd). The chip keeps power through the rest-mode handoff, and a DualSense used in PS5 OS otherwise stays caught by PS5 OS's Bluetooth function | [Wi-Fi and Bluetooth](troubleshooting.md#wi-fi-and-bluetooth) |
| `files/usr/local/sbin/ps5-viola-bt-revive`, `files/etc/systemd/system/ps5-viola-bt-revive.service` | PS5 Pro Bluetooth: saves the PS5 OS Bluetooth address the driver set as a btusb option (`/etc/modprobe.d/ps5-viola-bt-addr.conf`), and reloads btusb once if the adapter didn't power up after boot | [Wi-Fi and Bluetooth](troubleshooting.md#wi-fi-and-bluetooth) |
| `files/usr/local/bin/ps5-splash`, `files/usr/local/share/ps5-splash/*.png` | Full-screen "Gaming Mode" / "Desktop Mode" picture with a moving light on the console while switching modes (drawn on `/dev/fb0`, never touches DRM). `update-extras.sh` installs it and hooks it into the switch scripts | [5](../README.md#5-updating) |

The old kernel patches (`0001` Bluetooth, `0002`/`0003` 1440p @ 120 Hz) are gone: ps5-linux-patches `5f6b5d3` does all of that upstream.
