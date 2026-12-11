# 03 — Booting Prebuilt OpenWrt on `tclinux_slave`

## 1. Critical Pre-Flight Check: Switch Port Mapping

Before flashing the prebuilt `openwrt-titanium-slave-le.trx` from `unlocked-GX-Titatnium-2122A`, we checked the live switch on `T21PRO`:

```sh
cat /proc/tc3162/gsw_link_st
brctl showstp br0 | grep -E "^[a-z]|port id"
```

- On `T21PRO`, one LAN jack maps to **Port 3 (`eth0.3`)** and the other maps to **Port 2 (`eth0.2`)**.
- The prebuilt `T2122A` OpenWrt DTS only enables **Port 1 (`lan1`)** and **Port 2 (`lan2`)**, disables Ports 3 and 4, and starts with Wi-Fi disabled.
- **Action:** Plug your Ethernet cable into the **Port 2** jack (verified via `Port2 : 100M/Full Duplex` in `gsw_link_st`) before flashing, so you retain wired access on first boot.

---

## 2. Flashing `tclinux_slave` & Setting the Boot Flag

Upload `openwrt-titanium-slave-le.trx` and `flagsec.bin` (`0x31` boot flag sector) to `/tmp` on the router over SMB:

```bash
smbclient -s tools/smb.conf //192.168.1.1/Samba_Share -U admin%1234 -c '
  put firmware/openwrt-titanium-slave-le.trx /tmp/openwrt-slave-le.trx;
  put firmware/flagsec.bin /tmp/flagsec.bin
'
```

In the router's root shell (`telnet 192.168.1.1 23`), write `tclinux_slave` (`9243088` bytes) and verify `HDR2`:
```sh
/userfs/bin/mtd -f write /tmp/openwrt-slave-le.trx 9243088 0 tclinux_slave
sync
/userfs/bin/mtd readflash /tmp/hdrchk.bin 4 0 tclinux_slave
```

Erase and write the `0x31` boot flag sector at `reservearea` offset `2097152` (`0x200000`) and verify:
```sh
/userfs/bin/mtd erasesector 2097152 reservearea
/userfs/bin/mtd writeflash /tmp/flagsec.bin 131072 2097152 reservearea
sync
/userfs/bin/mtd readflash /tmp/flagchk.bin 8 2097152 reservearea
```

**Power cycle** (unplug power for 5 seconds, plug back in, wait ~60 seconds).
- OpenWrt boots at `192.168.1.1` (LuCI HTTP/HTTPS and SSH `root`, initially empty password).
- Stock `T21PRO-V1.4EU` remains untouched on `tclinux` (`mtd2` in OpenWrt).
- OpenWrt automatically formatted `opt0` (`/dev/ubi0_0`) as UBIFS `/overlay`.

---

## 3. What OpenWrt Unlocked Immediately

- **Permanent local network** without GPON fibre (`br-lan` on `192.168.1.1/24`).
- **Full `dnsmasq` DHCP, DNS, and Static Leases** (**Network → DHCP and DNS**).
- **Simultaneous AP + STA Wi-Fi (`wpad`):** Both `MT7603` (2.4 GHz) and `MT7663` (5 GHz) support `managed` (STA client) + `AP` mode, enabling phone hotspot WAN uplink (`wwan`) alongside local Wi-Fi APs.
- **Software Flow Offloading & Full Firewall4** (`nftables`).

---

## 4. Limitations of the Prebuilt Image & the `apk` Lesson

1. **Missing USB Storage & File Server Drivers:** The prebuilt image lacked `kmod-usb-storage`, `kmod-usb-storage-uas`, `kmod-fs-ext4`/`exfat`/`vfat`/`ntfs3`, `ksmbd-server`, `vsftpd`, `travelmate`, and `sqm-scripts`.
2. **No Upstream Target `kmod` Feed:** `https://downloads.openwrt.org/snapshots/targets/econet/en7528/packages/packages.adb` returned **HTTP 404** because `econet/en7528` was a custom snapshot build (`r0-cbe5592`), so `kmod-*` packages could not be installed via `apk`.
3. **Never run `apk upgrade` on a custom snapshot:** Running `apk upgrade --force-missing-repositories` overwrote `/usr/bin/apk` in `/overlay` with a newer `apk-mbedtls` linked against `libubox.so.20261127`, while `/rom/lib/libubox.so.20260523` was in `/rom`, breaking `apk`.
   - **Recovery:**
     ```sh
     rm -f /overlay/upper/usr/bin/apk
     cp -a /rom/lib/apk/* /lib/apk/
     mount -o remount /
     ```
4. **Hardware gaps in prebuilt DTS:** `Port3` (`lan3`) was disabled, only 3 LEDs (`green:power`, `blue:wan`, `red:status`) were exposed, and the 5 GHz EEPROM offset (`0x40000`) didn't match `T21PRO` (`0x4b000`).
