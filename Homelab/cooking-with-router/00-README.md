# GX Titanium T21 Pro (`T21PRO-V1.4EU`) — Complete Unlock & OpenWrt Guide

This folder documents the full, reproducible end-to-end journey of unlocking an Excitel **GX Titanium T21 Pro** (`Titanium-2122A` / `C40-210`) GPON ONT, migrating it to OpenWrt on the secondary (`tclinux_slave`) flash bank, and building a custom OpenWrt image with USB file sharing, phone tethering, SQM QoS, and hardware-matched DTS fixes.

---

## Device Specifications & Verified Hardware

| Parameter | Value |
|---|---|
| Product / Dashboard Model | GX Titanium T21 Pro / `Titanium-2122(T21PRO)` |
| Hardware Revision | `C40-210` |
| Stock Firmware | `T21PRO-V1.4EU` (5 June 2023), model string `T2122EV` |
| SoC | EcoNet EN7528 (MIPS 1004Kc, little-endian `mipsel_24kc`) |
| RAM / Flash | 256 MB DDR3 / 256 MB SPI-NAND |
| Wi-Fi Radios | `MT7603` (2.4 GHz, `14c3:7603`) + `MT7663` (5 GHz, `14c3:7663`) |
| Ethernet | 2 × Gigabit LAN (wired to switch **Port 2** and **Port 3**) |
| USB / Voice | 1 × USB 2.0 (`xhci-mtk`), 1 × FXS |
| Bootloader | Free Bootbase 1.1 (`bldr`, UART `115200 8N1`, login `telecomadmin` / `nE7jA%5m`) |

### Key Differences Found on `T21PRO` vs. `T2122-V1.32EXU`
1. **Updater Model String:** `/lib/libcfg_clisvc.so` checks for `T2122EV` (not `T2122EUZ`).
2. **Switch Port Wiring:** The two physical LAN jacks map to **Port 2 (`lan2`)** and **Port 3 (`lan3`)**. Prebuilt `T2122A` OpenWrt images disable Port 3, leaving only one LAN jack active unless Port 3 is enabled in the DTS.
3. **5 GHz EEPROM Offset:** In `reservearea`, `MT7663` factory calibration data sits at **`0x04b000`** (`0x600` bytes), while `0x040000` is empty (`0xff`). Using `0x40000` caps 5 GHz TX power at `3.00 dBm`.
4. **Front-Panel LEDs (`/userfs/led.conf`):** `Internet` = GPIO 4, `PON` = GPIO 6, `LOS` = GPIO 7, `USB` = GPIO 26, `Power` = GPIO 3/8, `Logo Red` = GPIO 2.

---

## Guide Index

1. [01-root-access-and-backup.md](01-root-access-and-backup.md) — Zero-flash root shell via Samba `magic script` and full flash backup.
2. [02-stock-ui-unlock-and-limits.md](02-stock-ui-unlock-and-limits.md) — Why `admin` `display_mask` reverted, unlocking via `excitel` + `tcapi`, and stock firmware limitations.
3. [03-booting-openwrt-prebuilt.md](03-booting-openwrt-prebuilt.md) — Pre-flight switch checks, flashing OpenWrt to `tclinux_slave`, and package/ABI lessons (`apk`).
4. [04-custom-openwrt-docker-build.md](04-custom-openwrt-docker-build.md) — Building a custom OpenWrt image in Docker on macOS with `Port3`, LEDs, `0x4b000` 5 GHz EEPROM, USB storage, SMB/FTP, Travelmate, USB tethering, and SQM.
5. [05-services-networking-and-troubleshooting.md](05-services-networking-and-troubleshooting.md) — Configuring SMB3 (`ksmbd`), FTP (`vsftpd`), USB auto-mount, phone hotspot (`Travelmate` & `usb0`), SQM, and recovery notes.
