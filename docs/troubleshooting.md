# Troubleshooting

[← Back to the README](../README.md)

## Black screen

The GPU sends DisplayPort to an internal DP→HDMI bridge, which loses sync if the link speed drops. The image locks the link at boot, and kernel 7.3.11-pc8fe9 has a fix from upstream for the black screen after the screen turns off or the resolution changes, so **run Update PS5 CachyOS** if you can. It can still happen on first boot or after replugging the cable. Try in order:

1. **Switch TTYs** with a USB keyboard: <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F2</kbd>, wait 3 seconds, <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F1</kbd>. Repeat once or twice.
2. **Switch the TV input** away and back.
3. **Re-lock the link** from tty2 (log in blind) or over SSH (`ssh steam@ps5`):
   ```sh
   echo "4 0x1e" | sudo tee /sys/kernel/debug/dri/0/DP-1/link_settings
   echo 1 | sudo tee /sys/kernel/debug/dri/0/DP-1/trigger_hotplug
   ```
   Still black? Run the second line again a few seconds later. With this repo on the PS5, `sudo ./scripts/fix-black-screen.sh` does it all.

A few `CR` errors in dmesg at boot are normal.

## Drive not found at boot

**"Waiting for device", then an emergency shell:**
1. **Push the cable all the way in**, rear USB or front USB-C. A half-seated plug can drop to USB 2.0.
2. **Unplug the drive and plug it back in while the boot waits.** Some drives get stuck at the handover to Linux.
3. At the emergency shell: replug, wait 10 seconds, `mount /dev/disk/by-label/cachyos /new_root`, then `exit`.

**Slow drive?** `lsusb -t` should show `5000M` or `10000M` for the SSD. `480M` means USB 2.0: reseat the plug while Linux is off.

More USB settings: [cmdline.txt](advanced.md#boot-settings-cmdlinetxt).

## Games lag or stutter at high settings

Turn on [CPU boost](../README.md#7-extras-boost-fan-and-video) and raise the [VRAM](hardware.md#vram).

## Wi-Fi and Bluetooth

- **Wi-Fi missing:** run **Update PS5 CachyOS** (over Ethernet), then turn the PS5 **fully off** (not rest mode) and start Linux again.
- **Wi-Fi `unavailable`:** `nmcli radio wifi on`.
- **DualSense:** reconnects on its own. Speaker and headphone jack only work over USB, and don't plug in USB while it's connected over Bluetooth.
- **Controllers paired in PS5 OS** also work in Linux without pairing again when you start with `usbloader.elf`. If a keyboard or headset stops connecting in Linux, remove it in PS5 OS (Settings → Accessories) and pair it again in Linux.
- **PS5 Pro:** after you used the controller in PS5 OS, it sometimes connects on its second try (about 30 s).

## Websites slow to start loading

Some routers' DNS stalls on certain lookups, so websites and Steam take 5-10 seconds to start. Fix: **Update PS5 CachyOS** → **d** (Cloudflare DNS) at the end, or in **System Settings → Wi-Fi & Internet** set IPv4 and IPv6 to **Automatic (Only addresses)** with DNS `1.1.1.1, 1.0.0.1`.
