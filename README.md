# CachyOS on PS5

**A full Linux desktop and Steam on a jailbroken PS5.** Flash the image to a USB SSD, load the Linux loader, play.

![Gaming Mode on the PS5: the Steam library in the SteamOS-style interface](images/gaming-mode.jpg)

Built on the official [ps5-linux](https://github.com/ps5-linux) image and kernel patches, with our own fixes, updater and tools on top. Tested on a PS5 launch model (CFI-1016B) with firmware 13.60, a 1440p 144 Hz monitor and a 4K 60 Hz TV.

## What you need

- A **jailbroken PS5**, firmware 3.00-13.60
- A **USB 3 SSD** (it will be erased)
- These files:

| File | What it's for |
|---|---|
| [**CachyOS image**](https://github.com/abrocoma/PS5-CachyOS/releases/latest) (`.img.xz`, 2 GB) | The system. Linux Flasher can download it for you |
| [**usbloader.elf**](https://github.com/abrocoma/PS5-Linux-Flasher/releases/latest/download/usbloader.elf) | The Linux loader: starts Linux from the USB SSD, every time |
| [**Linux_Flasher.elf**](https://github.com/abrocoma/PS5-Linux-Flasher/releases/latest/download/Linux_Flasher.elf) | Optional: writes the image to the SSD on the PS5 itself, no PC needed |
| [**m2loader.elf**](https://github.com/abrocoma/PS5-Linux-Flasher/releases/latest/download/m2loader.elf) | Only for [Linux on the M.2](#boot-from-the-m2-with-no-usb-m2linux) |

The `.elf` files are PS5 payloads from our [PS5-Linux-Flasher](https://github.com/abrocoma/PS5-Linux-Flasher) repo. `usbloader.elf` is the official [ps5-linux-loader](https://github.com/ps5-linux/ps5-linux-loader) with [one change](https://github.com/abrocoma/PS5-Linux-Flasher/tree/main/loader): it closes the PS5's drives cleanly, so the PS5 doesn't repair its storage after Linux.

## How it works

1. An **exploit** lets the PS5 run your own payloads.
2. The **Linux loader** reads the kernel from the SSD into memory and puts the PS5 into rest mode.
3. When you press the power button, the PS5 **wakes up in Linux** instead of PS5 OS.
4. **Restarting takes you back to PS5 OS.** To get into Linux again, run the exploit and the loader again.

From USB, Linux runs entirely from the SSD and installs nothing on the PS5's internal storage. Only the [M.2 setup](#boot-from-the-m2-with-no-usb-m2linux) puts a few small starter files there.

## Contents

1. [Flash the image](#1-flash-the-image)
2. [Boot into Linux](#2-boot-into-linux)
3. [First boot and getting online](#3-first-boot-and-getting-online)
4. [Gaming Mode and the desktop](#4-gaming-mode-and-the-desktop)
5. [Updating](#5-updating)
6. [Display, FreeSync and HDR](#6-display-freesync-and-hdr)
7. [Extras: boost, fan and video](#7-extras-boost-fan-and-video)
8. [Troubleshooting](#8-troubleshooting)

[Linux on the M.2](#boot-from-the-m2-with-no-usb-m2linux) &middot; [What's included and how it's done](#whats-included-and-how-its-done) &middot; [Advanced](docs/advanced.md)

---

## 1. Flash the image

> [!CAUTION]
> Flashing **erases the whole SSD**.

**On the PS5, no PC:** load [Linux_Flasher.elf](https://github.com/abrocoma/PS5-Linux-Flasher/releases/latest/download/Linux_Flasher.elf). It downloads the image, writes it to the SSD and checks it ([guide](https://github.com/abrocoma/PS5-Linux-Flasher#how-to-use)).

**With a PC:** download the `.img.xz` from the [latest release](https://github.com/abrocoma/PS5-CachyOS/releases/latest).
- **Windows / macOS:** extract it to get the `.img` (Windows: [7-Zip](https://www.7-zip.org/); macOS: double-click it), then flash that with [balenaEtcher](https://etcher.balena.io/).
- **Linux:** find the SSD with `lsblk`, check the download and write to the **whole disk** (`/dev/sdX`, not `/dev/sdX1`):
  ```sh
  sha256sum -c ps5-cachyos-*.img.xz.sha256     # the .sha256 file is on the release page; must say OK
  xzcat ps5-cachyos-*.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
  ```

## 2. Boot into Linux

Plug the SSD into the **front USB-C port** or a **rear USB port**. Not the front USB-A port: it's only USB 2.0.

1. **Turn on** (or restart) the PS5.
2. **Run your exploit** (Y2JB, Relapse, etc.).
3. **Load [usbloader.elf](https://github.com/abrocoma/PS5-Linux-Flasher/releases/latest/download/usbloader.elf)**, the way you load other payloads.
4. The PS5 **goes into rest mode** by itself. Wait until the power light **stops pulsing and stays solid orange**.
5. **Press the power button.** It boots into Linux.

> [!WARNING]
> **Don't run any other payload before the loader** (homebrew, FTP, cheats), or it crashes. If that happens, restart the PS5 and start again from step 1.

## 3. First boot and getting online

The system **grows to fill the SSD**, a **setup screen** asks for timezone, hostname and password, then **Gaming Mode** starts. The default login is **`steam`** / **`steam`**.

> [!WARNING]
> **Change the password** (*Customize* in the setup screen, or `passwd` later). SSH with password login is on.

**Ethernet** works straight away. **Wi-Fi:** Steam → **Settings → Internet** in Gaming Mode, or the network icon on the desktop.

Then switch to the desktop and run **Update PS5 CachyOS** once to get the newest kernel and fixes ([section 5](#5-updating)).

## 4. Gaming Mode and the desktop

The PS5 boots into **Gaming Mode**, Steam's console interface, or into the mode you used last.

- **To the desktop:** Steam's power menu → **Switch to Desktop**.
- **Back:** the **Return to Gaming Mode** icon on the desktop.
- **Quick menu** (performance overlay, frame limit, FreeSync, HDR): <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Tab</kbd>, also in a game.
- **Steam's Restart** is a real restart, so it takes you back to PS5 OS.

## 5. Updating

Click **Update PS5 CachyOS** on the desktop. It updates the PS5 kernel, our fixes, and all system packages and Flatpak apps, and asks before anything optional. No reflashing. Steam's own "up to date" message doesn't cover the system.

![The PS5 CachyOS Updater: console info at the top, one line per step including rest mode, all done in 57 s](images/updater-pc8fe5.png)

No icon (older install)? Run this once on the desktop, **without** `sudo`:

```sh
curl -fsSL https://raw.githubusercontent.com/abrocoma/PS5-CachyOS/main/scripts/update.sh | sh
```

**Undo:** the same line with `| sh -s -- --rollback` at the end. Package updates can't be undone. To update only one part, see [Updating single parts](docs/advanced.md#updating-single-parts).

## 6. Display, FreeSync and HDR

| | PS5 Fat / Pro | PS5 Slim |
|---|---|---|
| 1080p and 1440p up to 144 Hz | ✅ | ✅ |
| 4K 60 Hz | ✅ | ✅ |
| 4K 120 Hz | untested | untested |
| FreeSync / VRR at 60 and 120 Hz | ✅ | ✅ |
| HDR and 12-bit colour | ✅ | ❌ (HDMI chip) |

- **Resolution and refresh rate:** Steam **Settings → Display** in Gaming Mode, or **System Settings → Display** on the desktop.
- **FreeSync:** turn it on in the monitor's own menu and pick 60 or 120 Hz. Then quick menu → **Performance** → **Enable VRR**, or *Adaptive sync: Automatic* on the desktop.
- **HDR:** quick menu → **Performance** → **Enable HDR**, or **System Settings → Display → Enable HDR** on the desktop.
- **Color Mode** (PS5 Fat): the desktop icon switches between 12-bit colour (needed for HDR) and the sharpest text.

More: [display details](docs/hardware.md#display-modes).

## 7. Extras: boost, fan and video

> [!TIP]
> **Better performance in games: do these two first.**
> 1. **Turn on CPU boost:** run **Update PS5 CachyOS** and press **b** at the end. All cores then run at up to 3.5 GHz. In our CS2 test that was up to about 110 fps, against 40-60 with lag without it.
> 2. **Give the GPU more memory (VRAM):** the default is only 512 MB, so games stutter at high texture settings. Set **4-6 GB** ([how](docs/hardware.md#vram)).

The updater offers these at the end, one key each: CPU **boost**, **Cloudflare DNS**, the **PS5 Hardware Control** app, the **bpfland** CPU scheduler (smoother when the CPU is fully loaded; to turn it off: `sudo systemctl disable --now bpfland`) and a set of **KDE apps**.

- **Fan:** the image runs a quieter fan curve ([change it or go back](docs/hardware.md#fan)).
- **Video:** Firefox and Chrome decode video in hardware, but the PS5 has no AV1. Use the enhanced-h264ify extension for YouTube.

### Rest mode

**Experimental.** **Sleep** puts the PS5 into rest mode with your games and apps kept open. Wake it with the power button or the PS button on a DualSense. The updater asks if you want it (default no). [More about rest mode](docs/rest-mode.md).

## Boot from the M.2 with no USB (m2linux)

**Experimental.** Linux can start from an M.2 SSD with no USB drive plugged in, and updates keep working.

1. Start CachyOS from USB and copy it to the M.2 with [install-to-m2.sh](m2linux/install-to-m2.sh). **This erases the M.2, PS5 games included.**
2. On the PS5, load [Linux_Flasher.elf](https://github.com/abrocoma/PS5-Linux-Flasher/releases/latest/download/Linux_Flasher.elf) → **M2 → Set up USB-less boot**, once.
3. From then on, load [m2loader.elf](https://github.com/abrocoma/PS5-Linux-Flasher/releases/latest/download/m2loader.elf) instead of `usbloader.elf`.

Read the **[full guide](m2linux/)** first: Gen3 and Gen4 drives need different steps.

## 8. Troubleshooting

### Black screen

1. With a USB keyboard: <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F2</kbd>, wait 3 seconds, <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F1</kbd>. Repeat once or twice.
2. Switch the TV or monitor to another input and back.
3. Still black? [Re-lock the display link](docs/troubleshooting.md#black-screen).

### Other problems

- [Drive not found, or "waiting for device"](docs/troubleshooting.md#drive-not-found-at-boot)
- [Games lag or stutter](#7-extras-boost-fan-and-video): turn on CPU boost and raise the VRAM
- [Wi-Fi, Bluetooth and DualSense](docs/troubleshooting.md#wi-fi-and-bluetooth)
- [Websites slow to start loading](docs/troubleshooting.md#websites-slow-to-start-loading)

Not listed? [Open an issue](https://github.com/abrocoma/PS5-CachyOS/issues) with your PS5 model, firmware and the output of `uname -r`.

---

## What's included and how it's done

| Feature | How it's done | From |
|---|---|---|
| Linux on the PS5 | [ps5-linux-patches](https://github.com/ps5-linux/ps5-linux-patches) on the kernel.org kernel | ps5-linux |
| No black screens at 1080p / 1440p | [dp-link-lock](files/usr/local/bin/dp-link-lock) holds the link to the HDMI chip at full speed | this repo |
| More monitor modes: 75 Hz, 1440p 120 / 144 Hz on the Slim, 1440p 120 Hz on LG TVs | Kernel patches [0007](patches/0007-hdmi-75hz-range-clock-polarity.patch), [0008](patches/0008-hdmi-verde-1440p-above-60hz.patch), [0010](patches/0010-hdmi-flava3-1440p-any-sync-polarity.patch) | this repo |
| Gaming Mode extras: HDR, refresh rate in Steam, 16-thread shader caching, no fake Steam updates | [update-extras.sh](scripts/update-extras.sh) | this repo |
| Precise timers and NTSYNC for games | A kernel option and a module, turned on by [update.sh](scripts/update.sh) ([details](docs/advanced.md#boot-settings-cmdlinetxt)) | this repo |
| CPU speed follows the load | `ps5-cpufreq` driver ([#87](https://github.com/ps5-linux/ps5-linux-patches/pull/87)), plus [0012](patches/0012-ps5-cpufreq-pro.patch) for the Pro | ps5-linux, this repo |
| Quiet fan curve | [quiet-fan.sh](scripts/quiet-fan.sh) sets the kernel's fan driver | this repo |
| Rest mode | Kernel support from upstream ([#95](https://github.com/ps5-linux/ps5-linux-patches/pull/95), [#96](https://github.com/ps5-linux/ps5-linux-patches/pull/96), [#99](https://github.com/ps5-linux/ps5-linux-patches/pull/99)), plus our [wake fix](scripts/files/ps5-vt-refresh) | ps5-linux, this repo |
| Wi-Fi | [ps5-linux-mwifiex](https://github.com/ps5-linux/ps5-linux-mwifiex) driver | ps5-linux |
| DualSense reconnects by itself | [bt-connectable.service](files/etc/systemd/system/bt-connectable.service) | this repo |
| Bluetooth on the PS5 Pro | Kernel patches [0005](patches/0005-btusb-ps5-pro-viola-0e8d-3605.patch) and [0006](patches/0006-bluetooth-l2cap-defer-security-block-while-encryption-pending.patch) | QuartConz, WizGery, MastaG |
| Updates without reflashing, with undo | [update.sh](scripts/update.sh) | this repo |
| Flashing without a PC | [PS5-Linux-Flasher](https://github.com/abrocoma/PS5-Linux-Flasher) | our repo |
| Linux on the M.2 without USB | [m2linux](m2linux/) | our repo, on ps5-linux-loader |

Every file in this repo is explained in [docs/advanced.md](docs/advanced.md#whats-in-this-repo), which also covers [building the kernel yourself](docs/advanced.md#building-your-own-kernel) and [using the official image](docs/advanced.md#using-the-official-image-instead). The exact kernel source is attached to each [release](https://github.com/abrocoma/PS5-CachyOS/releases).

## Credits

- **[ps5-linux/ps5-linux-loader](https://github.com/ps5-linux/ps5-linux-loader)**: the Linux loader (firmware 3.00-13.60, PS5 Phat, Slim and Pro)
- **[ps5-linux](https://github.com/ps5-linux)**: [image](https://github.com/ps5-linux/ps5-linux-image) this guide's image is built on, [kernel patches](https://github.com/ps5-linux/ps5-linux-patches), [Wi-Fi driver](https://github.com/ps5-linux/ps5-linux-mwifiex), [tools](https://github.com/ps5-linux/ps5-linux-tools)
- **[QuartConz/ps5-pro-viola-bluetooth](https://github.com/QuartConz/ps5-pro-viola-bluetooth)** and **[WizGery/ps5-mediatek-fixes](https://github.com/WizGery/ps5-mediatek-fixes)**: PS5 Pro Bluetooth driver work
- **[MastaG](https://github.com/MastaG)**: PS5 Pro Bluetooth port and testing ([#7](https://github.com/abrocoma/PS5-CachyOS/pull/7)), faster DualSense reconnects
- **[NotHavocc](https://github.com/NotHavocc)**: [PS5 Hardware Control](https://github.com/NotHavocc/ps5-hwcon-gui) app and [Decky plugin](https://github.com/NotHavocc/ps5-hwcon-plugin)
- **[MassZero0](https://github.com/MassZero0/ps5-linux-cpuclock)**: found the SMU message for CPU P-states that `ps5-cpufreq` uses
- **Slip-Up**: pairing export in the loader ([ps5-linux-loader #97](https://github.com/ps5-linux/ps5-linux-loader/pull/97))
- **Aliakbar**: tested the [M.2 installer](m2linux) on a real Gen4 drive and found the missing `nvmescan` hook
- **kadhtobi**: CPU frequency tests on the PS5 Pro
- Everyone who tested and reported issues, especially on the PS5 Pro and Slim

## License

The scripts, files and docs in this repo are under the [GNU GPL-3.0](LICENSE): you may use, change and share them, and changed versions must stay under the GPL-3.0 with the source available. The kernel patches in `patches/` keep the license of the code they change (the Linux kernel's GPL-2.0), and the software in the image keeps its own licenses.

If this guide helped you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/abrocoma). Thanks!
