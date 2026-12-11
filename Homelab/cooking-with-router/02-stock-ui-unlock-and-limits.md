# 02 — Stock UI Unlock Investigation & Limitations

## 1. Why `display_mask` Kept Reverting for `admin`

In earlier experiments (`DETAILS.md`), editing `display_mask` in `romfile.cfg` from `0F 00 0F 08 00 00 00 00 00` to `FF FF FF FF FF FF FF FF FF` for `admin` temporarily showed extra data in one export, then reverted after reboot.

Using the root shell, we tested setting `Account_Entry1` (`admin`) directly via `tcapi` and saving to flash:
```sh
/userfs/bin/tcapi set Account_Entry1 display_mask "FF FF FF FF FF FF FF FF FF"
/userfs/bin/tcapi commit Account_Entry1
/userfs/bin/tcapi save
reboot
```
After reboot:
- `Account_Entry1` (`admin`) reverted to `0F 00 0F 08 00 00 00 00 00`.
- `Account_Entry0` (`excitel`) remained `FF FF FF FF FF FF FF FF FF`.

**Conclusion:** `T21PRO-V1.4EU` enforces `admin`'s restricted `display_mask` at boot via `cfg_manager` / `dyndisp`.

---

## 2. How to Unlock the Full Stock Web UI

Instead of fighting `Account_Entry1`, use `Account_Entry0` (`excitel`), which permanently holds the full `FF FF FF FF FF FF FF FF FF` mask:

```sh
/userfs/bin/tcapi set Account_Entry0 web_passwd "homelab123"
/userfs/bin/tcapi commit Account_Entry0
/userfs/bin/tcapi save
```

Logging into `http://192.168.1.1/` as `excitel` immediately exposes all hidden stock pages (`/boaroot/cgi-bin/`):
- **LAN / DHCP / DNS:** `net-dhcp.asp` (Primary/Secondary DNS, lease time, IPv6 DNS)
- **WAN:** `net-wanset.asp` (Route/Bridge, Static/DHCP/PPPoE)
- **Dual-Band Wi-Fi:** `net-wlan.asp` (2.4 GHz), `net-wlan11ac.asp` (5 GHz)
- **Routing & Security:** `net-routeset.asp`, `app-natset.asp`, `sec-firewall.asp`, `sec-macfilter.asp`, `sec-portfilter.asp`, `sec-urlfilter.asp`, `app-ddns.asp`, `app-upnp.asp`, `app-ipsecSet.asp`.

---

## 3. Why Stock Firmware Still Fell Short

Even with the full `excitel` UI unlocked, stock `T21PRO-V1.4EU` could not meet the homelab requirements:
1. **No Phone Hotspot (Wi-Fi Client / STA) WAN Uplink:** Although `apclii0` exists in the driver, there is no `apcli` / Wi-Fi WAN client support in `/boaroot/cgi-bin/*.asp` and no `iptables` binary in `/bin`, `/sbin`, `/usr`, or `/userfs`.
2. **No USB Phone Tethering or Modern Homelab Packages:** No `ksmbd`, `vsftpd`, `travelmate`, SQM/CAKE, or static DHCP lease flexibility comparable to OpenWrt.

This motivated migrating to **OpenWrt** on `tclinux_slave` while leaving stock `T21PRO-V1.4EU` intact on `tclinux`.
