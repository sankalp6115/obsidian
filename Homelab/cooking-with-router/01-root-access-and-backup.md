# 01 — Root Access & Full Flash Backup (Zero-Flash)

Before flashing anything, obtain a temporary root shell in RAM and back up all critical flash partitions.

---

## 1. Enable Root Shell via Samba `magic script`

The stock `T21PRO-V1.4EU` firmware exposes Samba (`TCP 445`) on `Samba_Share` mapped directly to `/` as `root` (default credentials `admin` / `1234`).

1. If port `445` is closed, open `http://192.168.1.1/cgi-bin/app-samba.asp` in the web UI, enable Samba, and wait ~30 seconds.
2. Verify port `445` and share access from macOS/Linux using the legacy SMB1 config (`tools/smb.conf` in `unlocked-GX-Titatnium-2122A`):
   ```bash
   smbclient -s tools/smb.conf //192.168.1.1/Samba_Share -U admin%1234 -c 'ls'
   ```
3. Run the Samba magic-script helper to add `magic script = telnet_start.sh` to `/etc/samba/smb.conf` in RAM and start `utelnetd` on port `23`:
   ```bash
   ./tools/samba_telnet.sh 192.168.1.1 admin 1234
   ```
4. Connect to the root shell (`uid=0`):
   ```bash
   telnet 192.168.1.1 23
   ```
5. **Security hygiene:** Once finished, remove the `magic script` line from `/etc/samba/smb.conf`:
   ```sh
   sed -i "/^magic script = telnet_start.sh$/d" /etc/samba/smb.conf
   ```

---

## 2. Inspect Hardware & Flash Layout

Inside the root shell, verify the SoC, Wi-Fi chips, and `/proc/mtd` partition table before touching flash:

```sh
uname -a
cat /proc/cpuinfo
cat /proc/mtd
cat /proc/bus/pci/devices
```

Expected `/proc/mtd` layout on `T21PRO-V1.4EU`:
- `mtd0`: `bootloader` (`0x00040000`)
- `mtd1`: `romfile` (`0x00040000`)
- `mtd4`: `tclinux` (`0x01900000` — main/stock firmware bank)
- `mtd7`: `tclinux_slave` (`0x01900000` — secondary firmware bank)
- `mtd8`: `opt0` (`0x00800000` — OpenWrt UBIFS `/overlay`)
- `mtd11`: `reservearea` (`0x00240000` — EEPROMs + boot flag at `+0x200000`)

---

## 3. Dump Full Flash Backups

Dump the partitions to `/tmp` (RAM) one or two at a time (keep free RAM in mind) and pull them off over SMB:

```sh
cat /dev/mtd1  > /tmp/romfile.bin
cat /dev/mtd11 > /tmp/reservearea.bin
cat /dev/mtd4  > /tmp/tclinux-main.bin
```

Pull via `smbclient`:
```bash
smbclient -s tools/smb.conf //192.168.1.1/Samba_Share -U admin%1234 -c '
  get /tmp/romfile.bin backups/romfile.bin;
  get /tmp/reservearea.bin backups/reservearea.bin;
  get /tmp/tclinux-main.bin backups/tclinux-main.bin
'
```

Delete `/tmp/*.bin` on the router, then dump and pull `mtd7`:
```sh
rm -f /tmp/*.bin
cat /dev/mtd7 > /tmp/tclinux-slave.bin
```
```bash
smbclient -s tools/smb.conf //192.168.1.1/Samba_Share -U admin%1234 -c '
  get /tmp/tclinux-slave.bin backups/tclinux-slave.bin
'
```

Verify the `HDR2` headers locally:
```bash
python3 tools/t2122a_patch.py --check backups/tclinux-main.bin
python3 tools/t2122a_patch.py --check backups/tclinux-slave.bin
```

> **Privacy note:** Keep `romfile.bin` and `reservearea.bin` private—they contain your device MAC, serial number, Wi-Fi keys, and ISP credentials.
