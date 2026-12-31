# Rest mode

[← Back to the README](../README.md)

**Experimental**, from kernel 7.3.8-pc8fe5. **Sleep** puts the PS5 into rest mode with your session kept (open apps and games stay), like PS5 OS does. Wake it with the **power button** or the **PS button** on a DualSense; the light bar turns orange while it rests. It comes from ps5-linux-patches ([#95](https://github.com/ps5-linux/ps5-linux-patches/pull/95), [#96](https://github.com/ps5-linux/ps5-linux-patches/pull/96), [#99](https://github.com/ps5-linux/ps5-linux-patches/pull/99)).

- **PS5 system software:** 3.00-13.60 with kernel 7.3.10-pc8fe6 or newer ([#99](https://github.com/ps5-linux/ps5-linux-patches/pull/99)); 7.3.8-pc8fe5 only has 11.20, 12.00, 13.20 and 13.60. Tested here on a launch model with 13.60, upstream on a launch model with 12.00 and a Pro with 11.20 and 13.20; the others are untested.
- **Turn it on:** Update PS5 CachyOS asks (default no), or add `S3_RESUME_ENABLED=1` to the end of the line in `/boot/efi/cmdline.txt`, then restart. Check: `cat /sys/power/mem_sleep` shows `[deep]`.
- **Sleep** appears in the KDE menu and in Steam's power menu only when rest mode works. Without it, Sleep stays hidden (otherwise the PS5 would only half-sleep, which isn't tested).
- After pressing Sleep it takes about 10 seconds before the console really rests; pressing the power button in that time does nothing.
- The SSD can be on any port, also the front USB-C port. Wi-Fi comes back after waking (tested on a launch model).
- If the screen stays white after waking (seen at 1440p 144 Hz), the updater's wake fix switches TTYs once by itself; by hand: <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F2</kbd>, then <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F1</kbd>.
- Turn it off: remove `S3_RESUME_ENABLED=1` from `cmdline.txt` and restart.
