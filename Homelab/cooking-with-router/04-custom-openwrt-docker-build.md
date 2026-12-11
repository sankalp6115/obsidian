# 04 — Building a Custom OpenWrt Image in Docker (macOS)

Because OpenWrt cannot compile on macOS's case-insensitive APFS filesystem, we build inside an `ubuntu:24.04` Docker container backed by a case-sensitive Docker volume (`openwrt-src`).

---

## 1. Extract `T21PRO` Hardware Info from Stock Backups

### LED GPIO Map (`/userfs/led.conf` in `tclinux-main.bin`)
1. Find the SquashFS (`hsqs`) offset in `backups/tclinux-main.bin` (`0x3dd0bd`) and extract `userfs/led.conf` with `unsquashfs`.
2. Relevant `T21PRO` GPIOs (`LED_MODE_ONOFF = 1`, active low):
   - `33` (`LED_INTERNET_STATUS`): **GPIO 4**
   - `54/55` (`LED_USB_STATUS`): **GPIO 26**
   - `64/65` (`LED_XPON_STATUS` / PON): **GPIO 6**
   - `66/67` (`LED_XPON_LOS_STATUS` / LOS): **GPIO 7**
   - `77` (`LOGO_R_LED_STATUS`): **GPIO 2**
   - `78` (`PWR_LED_STATUS`): **GPIO 8** (plus `GPIO 3` for green power)

### 5 GHz `MT7663` EEPROM Offset (`backups/reservearea.bin`)
Inspecting `reservearea.bin` revealed:
- `0x040000..0x04b000` is completely empty (`0xff`).
- The real `MT7663` calibration EEPROM (`63 76 ...`, `0x600` bytes) is at **`0x04b000`**.
- The `MT7603` 2.4 GHz EEPROM is at **`0x1c0000`**.

---

## 2. Create the Build Container & Fetch Sources

```bash
docker volume create openwrt-src
docker run -d --name openwrt-builder \
  -v openwrt-src:/build \
  -v /path/to/unlocked-GX-Titatnium-2122A:/kit:ro \
  ubuntu:24.04 sleep infinity
```

Install OpenWrt build dependencies inside `openwrt-builder`:
```bash
apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y \
  squashfs-tools build-essential clang flex bison g++ gawk gettext git \
  libncurses-dev libssl-dev python3-setuptools rsync swig unzip zlib1g-dev \
  file wget curl cpio xz-utils zstd python3-dev time
```

Download `openwrt` (`main` branch, which includes `target/linux/econet`) and the 5 feed tarballs (`packages`, `luci`, `routing`, `telephony`, `video` from `github.com/openwrt/*`), extract them into `/build/openwrt` and `/build/local-feeds/*`, point `feeds.conf` to `src-link`, and run:
```bash
./scripts/feeds update -a
./scripts/feeds install -a
```

---

## 3. Patch Target Files for `T21PRO`

1. **Copy kit files** into `target/linux/econet/`:
   - `dts/en7528_titanium_2122a.dts`
   - `dts/en7528_titanium_2122a_slave.dts`
   - `patches-6.18/782-net-dsa-mt7530-let-en7528-gphys-settle-after-reset.patch`
2. **Update DTS for upstream `main` & `T21PRO`:**
   - Replace `&gpio0` with `&pinctrl` (upstream `en7528.dtsi` pinctrl label; use Python replace, not `sed` `&`, which expands `&`).
   - Enable `&gsw_port3` (`label = "lan3"`) and `&gsw_phy3` (`compatible = "ethernet-phy-id03a2.9491", "ethernet-phy-ieee802.3-c22"`).
   - Add `led_pon` (GPIO 6), `led_los` (GPIO 7), and `led_usb` (GPIO 26) under `leds`.
   - Change `eeprom_reservearea_40000: eeprom@40000` to **`eeprom@4b000` (`reg = <0x4b000 0x4da8>;`)** so `MT7663` 5 GHz runs at full TX power instead of `3.00 dBm`.
3. **Update `target/linux/econet/base-files/etc/board.d/02_network`:**
   Add `titanium,t2122a)` mapping `"lan1 lan2 lan3"`.
4. **Append `Device/titanium_2122a` & `Device/titanium_2122a_slave`** from `/kit/source/target/linux/econet/image/en7528.mk` to upstream `target/linux/econet/image/en7528.mk`.

---

## 4. Configure Packages (`.config`)

Start from `/kit/config/build.config` and append:
```ini
# USB Storage & Filesystems
CONFIG_PACKAGE_kmod-usb-storage=y
CONFIG_PACKAGE_kmod-usb-storage-uas=y
CONFIG_PACKAGE_block-mount=y
CONFIG_PACKAGE_kmod-fs-ext4=y
CONFIG_PACKAGE_kmod-fs-exfat=y
CONFIG_PACKAGE_kmod-fs-vfat=y
CONFIG_PACKAGE_kmod-fs-ntfs3=y
CONFIG_PACKAGE_kmod-nls-utf8=y
CONFIG_PACKAGE_kmod-nls-cp437=y
CONFIG_PACKAGE_kmod-nls-iso8859-1=y

# File Servers & Downloader
CONFIG_PACKAGE_ksmbd-server=y
CONFIG_PACKAGE_luci-app-ksmbd=y
CONFIG_PACKAGE_vsftpd=y
CONFIG_PACKAGE_aria2=y
CONFIG_PACKAGE_luci-app-aria2=y

# Hotspot, USB Tethering, SQM, USB LED
CONFIG_PACKAGE_travelmate=y
CONFIG_PACKAGE_luci-app-travelmate=y
CONFIG_PACKAGE_kmod-usb-net-rndis=y
CONFIG_PACKAGE_kmod-usb-net-cdc-ether=y
CONFIG_PACKAGE_kmod-usb-net-ipheth=y
CONFIG_PACKAGE_usbmuxd=y
CONFIG_PACKAGE_sqm-scripts=y
CONFIG_PACKAGE_luci-app-sqm=y
CONFIG_PACKAGE_kmod-usb-ledtrig-usbport=y
CONFIG_PACKAGE_luci-app-ledtrig-usbport=y
```

Run `FORCE_UNSAFE_CONFIGURE=1 make defconfig`.

---

## 5. Build Fixes & Compilation

1. **Tarball build version for `apk mkpkg`:** Since we built from a tarball without `.git`, `getver.sh` returned `unknown`, causing `base-files` packaging to fail. Fix:
   ```bash
   echo "r0-cbe5592" > /build/openwrt/version
   ```
2. **`hostapd` (`wpad-basic-mbedtls`) `CONFIG_IEEE80211BE` guards:** With `CONFIG_DRIVER_11BE_SUPPORT` disabled, `src/ap/ubus.c` and `src/ap/wpa_auth_ft.c` referenced `mld_ap` / `mld_link_id` / `ft_ds_resp_mld` / `hostapd_ubus_link_hapd` unguarded. Wrap those references in `#ifdef CONFIG_IEEE80211BE` after `make package/network/services/hostapd/prepare`.
3. **Compile & extract image:**
   ```bash
   FORCE_UNSAFE_CONFIGURE=1 make download -j4
   FORCE_UNSAFE_CONFIGURE=1 make -j8
   ```
   Output: `bin/targets/econet/en7528/openwrt-econet-en7528-titanium_2122a_slave-squashfs-tclinux.trx`.

---

## 6. Flash from Running OpenWrt

Copy `tools/mtdwrite` and the new `.trx` to `/tmp/` on `192.168.1.1`, verify `sha256sum`, and flash `/dev/mtd4`:
```sh
setsid sh -c '/tmp/mtdwrite /dev/mtd4 /tmp/new.trx > /tmp/flash.log 2>&1; echo EXIT=$? >> /tmp/flash.log; reboot' </dev/null >/dev/null 2>&1 &
```
Afterwards, remove the temporary Docker container/volume (`docker rm -f openwrt-builder && docker volume rm openwrt-src`).
