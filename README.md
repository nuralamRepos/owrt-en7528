# OpenWrt for Genexis/GX Titanium-2122A (EcoNet EN7528)

Custom OpenWrt build for the Airtel **GX Titanium-2122A** fiber ONT, turned into a
usable Wi-Fi repeater with a web UI.

## What this builds

| Item | Value |
|---|---|
| SoC | EcoNet EN7528 (MIPS 1004Kc, 900 MHz, 4 cores) |
| Target | `econet/en7528` |
| Device | `dasan_h660gm-a-airtel` (same SoC/radios, UBI layout) |
| Source branch | `naseef/openwrt` → `en7528-ubi-pr` |
| Kernel | 6.18 |
| WiFi | `kmod-mt7603` (2.4 GHz) + `kmod-mt7615e` + `kmod-mt7663-firmware-ap` (5 GHz) |
| Web UI | LuCI (full) |
| Bandwidth stats | nlbwmon + LuCI app |
| Storage | **UBI** — config persists across reboots |

## Why this branch

`cjdelisle/OpenWrt-EN7528-Builds` (the commonly linked prebuilt) is built from
`en7528-subtarget`, which predates UBI support. On that image the rootfs overlay
lands in RAM (`mount_root: ... using tmpfs overlay`) so **every setting is lost on
reboot** (openwrt/openwrt#24015).

`en7528-ubi-pr` carries `Device/tclinux-ubi`:

```make
IMAGE/tclinux.trx := append-kernel | pad-to KERNEL_SIZE | append-ubi
```

`append-ubi` makes the rootfs a real UBI volume on NAND, which is what the
maintainer says is required (`"All devices on en7528 are on ubi and as such
configurations are persistent"`).

## How to build

Push this repo to GitHub, then:

1. **Actions** tab → **Build OpenWrt EN7528** → **Run workflow**
2. Wait ~40–60 min
3. Download the `openwrt-en7528-airtel` artifact
4. Use the `.trx` file

No local toolchain needed.

## Flashing

Over UART via the TcBoot bootloader (`bldr>` prompt, `telecomadmin` / `nE7jA%5m`):

```
# at bldr>, transfer the .trx over XMODEM
xmdm 80020000 <file-length-hex>

# then write to the tclinux partition (0x80000)
flash 80000 80020000 <file-length-hex> 0

# boot
go
```

The image is ~9–10 MB and takes ~28 min at 115200 baud.

## Recovery

Slot B (`tclinux_slave`, `os2`) is untouched. If a flash fails, boot the original
firmware from the bootloader and start again.

## Post-flash setup (repeater)

LuCI at `http://192.168.1.1`:

- **Network → Wireless** → scan, join your upstream AP (client mode)
- Add an AP interface on the other radio
- **Network → Interfaces** → put the client interface in the `wan` firewall zone
- **Statistics → Bandwidth** for per-device usage

## Credits

- `naseef` — EN7528 target, UBI support
- `cjdelisle` — EcoNet Linux, kernel work, build infrastructure
- OpenWrt project
