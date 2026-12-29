# Display, fan, CPU and VRAM

[← Back to the README](../README.md)

## Display modes

| Mode | Status |
|---|---|
| 1080p @ 60 / 120 / 144 Hz | ✅ (144 Hz needs a monitor that offers it) |
| 1440p @ 60 / 120 / 144 Hz | ✅ |
| 2160p @ 60 Hz | ✅ |
| 75 Hz and other monitor modes (e.g. 1080p @ 75 Hz) | ✅ |
| 1440p @ 120 Hz on TVs that list it as their own timing (e.g. LG OLED) | ✅ (PS5 Fat / Pro) |
| 2160p @ 120 Hz | Needs an HDMI 2.1 TV (untested) |

## FreeSync

**FreeSync / VRR** works at **60 and 120 Hz**, not at 144 Hz (the PS5's HDMI chip doesn't do variable refresh there). First turn on **Adaptive-Sync / FreeSync** in the monitor's own menu. For fast games that already run above 144 fps (CS2, for example), fixed 144 Hz usually feels better.

- **Desktop:** pick 60 or 120 Hz, then **System Settings → Display → Adaptive sync:** *Automatic*.

## Refresh rate in Gaming Mode

Steam **Settings → Display** lists your screen's resolutions and refresh rates (for example 1440p at 60 / 120 / 144 Hz). The change is live, and Steam remembers it per screen. Games read the refresh rate when they start, so a game that's already running shows the new value in its own settings after a restart.

## FreeSync in Gaming Mode

1. In Gaming Mode: Steam **Settings → Display** → pick **120 Hz** (or 60 Hz).
2. Quick menu (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Tab</kbd>) → **Performance** (lightning icon) → **Enable VRR**.
3. To check it: set a **Frame Limit** below 120 (turn off **Disable Frame Limit** first). The monitor's info menu then shows **AMD FreeSync** and a refresh rate that follows the game.

The same menu has the **Performance Overlay Level** (fps, CPU/GPU load, temperatures). The frame limit wins over a higher in-game limit such as `fps_max` in CS2.

<img src="../images/gaming-mode-performance-vrr.jpg" alt="Steam quick menu in Gaming Mode, Performance tab, with Enable VRR on and Display state: VRR Enabled marked" width="300">

## HDR and colour

**Desktop HDR:** **System Settings → Display → Enable HDR**. HDR at 4K needs 12-bit colour, which is on by default on the PS5 Fat and Pro.

**HDR in Gaming Mode** (PS5 Fat and Pro / FLAVA3): turn on HDR in the monitor's menu if it has a setting for it, then quick menu → **Performance** → **Enable HDR**. Steam's SDR brightness slider works too. The PS5 Slim keeps sRGB output without HDR, because HDR signalling gives a black screen on its HDMI chip.

**Color Mode (PS5 Fat):** the **Color Mode** desktop icon switches between **4:2:2, 12-bit** (default: smoother gradients, needed for HDR) and **4:4:4, 8-bit** (sharpest colored text, no HDR). It switches right away and stays after a restart. Missing the icon? Run **Update PS5 CachyOS** once.

**HDMI chip:** check yours with `sudo dmesg | grep "HDMI IC"`. **FLAVA3** (launch model) does HDR and 12-bit colour. **VERDE** (Slim) is limited to 8-bit colour without HDR.

![KDE Display settings on the PS5: 2560x1440 at 144 Hz, Adaptive sync (FreeSync) available, Enable HDR ticked, 12 bits per colour](../images/display-vrr-pb33e.jpg)

## Fan

The image runs a quieter fan curve and shows "SoC Temp" in the panel. Back to the kernel's default curve: `curl -fsSL https://raw.githubusercontent.com/abrocoma/PS5-CachyOS/main/scripts/quiet-fan.sh | sh -s -- --remove`. Don't run ps5-linux-tools' `ps5fan` service with it: it pins the fan loud.

**Changing the fan curve:**

8 points in the `ps5_fan` hwmon folder: `pwm1_auto_point1..8_temp` (millidegrees) and `pwm1_auto_point1..8_pwm` (0-255, the last must be 255). The firmware still forces full speed at 90 °C. The image's curve holds CS2 at about 67 °C:

| °C | 55 | 60 | 65 | 70 | 75 | 80 | 85 | 88 |
|---|---|---|---|---|---|---|---|---|
| PWM | 5 | 16 | 31 | 48 | 67 | 120 | 190 | 255 |

Values reset at every boot. Only lower the curve if your console's cooling is in good shape.

## PS5 Hardware Control

[NotHavocc](https://github.com/NotHavocc)'s app ([ps5-hwcon-gui](https://github.com/NotHavocc/ps5-hwcon-gui)) shows temperatures, clocks, fan and estimated CPU/GPU power with history charts, and sets the fan, GPU clock, LED colour and more. Open it from the app menu; it asks for your password. Changing the fan curve in it replaces the image's quiet curve until the next restart. For Gaming Mode there's the Decky version, [ps5-hwcon-plugin](https://github.com/NotHavocc/ps5-hwcon-plugin).

## CPU frequency and boost

The CPU speeds up and slows down with load like on a PC: `/sys/devices/system/cpu/cpufreq` with the usual governors (default `schedutil`) and a `boost` switch. Boost on (the default with CPU boost installed): every core at 3.5 GHz, for gaming. Boost off: 800 MHz-3.2 GHz with the load, cooler and quieter on the desktop: `echo 0 | sudo tee /sys/devices/system/cpu/cpufreq/boost`. Driver: `ps5-cpufreq` from ps5-linux-patches ([#87](https://github.com/ps5-linux/ps5-linux-patches/pull/87)), PS5 and Slim, and the Pro from kernel 7.3.11-pc8fe8 (1.28-3.2 GHz, boost 3.5 GHz). Apps show 3.2 GHz as the maximum; boost comes on top of it.

## VRAM

The GPU gets only **512 MB of VRAM** by default, too little for high texture settings, so games keep swapping textures and stutter. **4 GB** is a good start, 6 GB for high settings. Pick one way:

- **In the terminal**, nothing to install:
  ```sh
  echo 100000000 | sudo tee /boot/efi/vram.txt     # 4 GB (180000000 = 6 GB)
  ```
- **With an app:** **PS5 Hardware Control → Memory → VRAM**. It isn't installed by default: run **Update PS5 CachyOS** and press **h** at the end.
- **Started from the M.2 without USB?** Set it in Linux Flasher's **M2** menu instead. The two ways above don't work there.

Then turn the PS5 **fully off** and start Linux through the loader again; a warm restart doesn't change it.

VRAM comes out of the 16 GB RAM: with 6 GB, Linux keeps about 8 GB. If swap fills up in long sessions, use 4 GB.

## Video

Firefox and Chrome use hardware video decode. The APU has **no AV1 decode**, so use the enhanced-h264ify extension for YouTube. KDE can't show GPU load; use `nvtop`.
