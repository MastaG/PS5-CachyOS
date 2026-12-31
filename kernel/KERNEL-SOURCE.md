# Kernel 7.3.11-pc8fe9-bc3: source

Upstream's kernel [7.3.11-pc8fe9](https://github.com/abrocoma/PS5-CachyOS/releases/tag/kernel-7.3.11-pc8fe9) plus this fork's GFX1013 compute patches. Built from (in this order):

1. Linux **7.3.11** (kernel.org tarball, sha256 `8113b22d40f3b971283e134e5c666b3ad7f3874d9c1e9bbc0356ca3ff6cfc65e`)
2. [ps5-linux-patches](https://github.com/ps5-linux/ps5-linux-patches) `309a293`, as ported to 7.3.11 by upstream: `linux.patch` of the release above
3. This repo's `patches/0005`-`0008`, `0010`-`0012` (from upstream): PS5 Pro Bluetooth, L2CAP, HDMI 75 Hz and 1440p, CPU frequency on the PS5 Pro
4. This repo's `patches/0020`-`0028`: GFX1013 compute (KFD) fixes from linux-cachyos-bc250 and the PS5 Pro (`0x13DA`) gates (they were `0008`-`0016` before)

Config: the one of upstream's 7.3.11-pc8fe9 (`/proc/config.gz` of the running kernel) with `LOCALVERSION=-pc8fe9-bc3`.
Built-in firmware: `amdgpu/ps5_vcn.bin` from ps5-linux-patches at the same commit.
Wi-Fi: `moal`/`mlan` from [ps5-linux-mwifiex](https://github.com/ps5-linux/ps5-linux-mwifiex) `1ce8d6610eb4a9ff89a2179ea9634d539bf290f7`.
Compiler: GCC 16.2.1 20260810 (Arch Linux container). Build steps: [docs/advanced.md](../docs/advanced.md#building-your-own-kernel).
