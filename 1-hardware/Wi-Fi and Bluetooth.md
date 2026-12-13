---
tags: [cmu150, hardware, wifi, bluetooth]
---

# Wi-Fi and Bluetooth

The CMU150 radio: one TI WiLink combo chip and one antenna, 2.4 GHz only. Covers driver,
client mode, coexistence and why 5 GHz is unavailable.

## Overview

Wi-Fi and Bluetooth share one TI WiLink `wl12xx` chip on a shielded module, connected over
SDIO, and one printed antenna. The FCC grant covers 2.4 GHz only. The driver declares a
5 GHz band, but that band has no channels: the factory calibration file selects a
single-band front-end profile. When Bluetooth pages a phone that does not answer, Wi-Fi
scans come back empty, because both radios share the chip and the antenna.

## Reference

### Regulatory and hardware

- FCC ID `CB262932` (Johnson Controls Interiors, label `MAZDA_GEN_65_CMU`, granted 2013-07-16).
  The grants cover 2.4 GHz only: Bluetooth 2402–2480 MHz, WLAN 2412–2462 MHz. There is no
  5 GHz (UNII) grant.
- Internal photos (fccid.io exhibit 2017138) show one radio module and one antenna:
  - The module is a TI WiLink combo chip on a castellated module under a shield can. The
    photos also show the bare module and the can removed.
  - The antenna is a printed L-shaped trace on the board edge.
  - The module carries one small front-end IC. This is consistent with the single-band NVS
    profile below.
- The wireless CarPlay variant is a separate model: `MAZDA_68_CMU`, FCC ID `NT8-MAZDA68CMU`
  (Visteon, granted 2020-03-24). Its grant is also 2.4 GHz only (BT 2402–2480 MHz, WLAN
  2412–2462 MHz, no UNII). The Mazda Canada declaration of conformity lists both models as
  2.4 GHz: `MAZDA_GEN_65_CMU` without wireless CarPlay, `MAZDA_68_CMU` with it. Wireless
  CarPlay on this platform therefore runs over a 2.4 GHz access point.
  - <https://fccid.io/NT8-MAZDA68CMU>
  - <https://www.mazda.ca/en/digital-owners-manual/2023/cx-5/contents/09090107.html>
- The firmware image has the same Wi-Fi path for both boards: only the `wl12xx`, `wl1251` and
  `rt2x00` drivers, one `start_wifi.sh` without arguments, and `check-config.sh` calibrating
  every board from the single-band `TQS_S_2.6.ini`.

### Driver and firmware

| | |
|---|---|
| Chip | TI WiLink `wl12xx`, SDIO (`SDIO_ID=0097:4076`) |
| Driver | `wl1271_sdio`, backport `ol_R5.SP8.01` |
| Firmware | Rev 7.3.10.0.142 (see the blob table below) |
| BT codec link | `wl1285q-bt` |
| Tools | stock `/usr/sbin/iw`, `/usr/sbin/hostapd`; interface modes include `AP` |
| Client mode | `wpa_supplicant -c /data/nms/wpa_supplicant-wlan0.conf -i wlan0 -D nl80211` |

Firmware blobs in `/lib/firmware/ti-connectivity/`:

| File | Version | Size (bytes) | Used by the driver |
|---|---|---|---|
| `wl128x-fw-4-sr.bin` | Rev 7.3.10.0.142 | 373172 | yes (single role) |
| `wl128x-fw-4-mr.bin` | Rev 7.5.7.0.50 | 361756 | yes (multi role) |
| `wl128x-fw-4-plt.bin` | 7.3.10.0.142 | 354280 | yes (production test) |
| `wl128x-fw-multirole-roc.bin` | Rev 7.3.3.0.79 | 283856 | no |
| `wl128x-fw-multirole-plt.bin` | 7.3.3.0.79 | 271064 | no |

`wl12xx.ko` requests only the `wl128x-fw-4-{sr,mr,plt}.bin` names (plus the wl127x names and
`wl1271-nvs.bin`); the two `multirole-*` files are not referenced. The `sr`/`mr` versions match
the last WL128x releases in upstream linux-firmware (`wl128x-fw-5-sr` 7.3.10.0.142,
`wl128x-fw-5-mr` 7.5.7.0.50; later files are WiLink8 `wl18xx` only), so no newer public WL128x
firmware exists. The upstream `fw-4` files are older (7.3.5.0.98 / 7.5.2.0.15), and the
upstream `fw-5` files target the mainline driver API and differ in size from the stock blobs.
Source: linux-firmware `WHENCE`.

### Driver sources

| Component | Stock module | Version in the module | Public source |
|---|---|---|---|
| Wi-Fi | `wl12xx.ko`, `wl12xx_sdio.ko`, `compat.ko`, `mac80211.ko`, `cfg80211.ko` | `Compat-wireless backport release: ol_R5.SP8.01`; `Backport based on wl12xx.git ol_R5.SP4.01-2-g1aa2c8e` | TI-OpenLink `wl12xx`, `compat`, `compat-wireless` on GitHub. Newest public tag `ol_R5.SP7.01` (2013-12-16). No `ol_R5.SP8*` tag is public. |
| BT transport | `st_drv.ko`, `tty_hci.ko` (TI shared transport, GPL) | 3.0.35 in-tree | mainline `drivers/misc/ti-st` |
| BT UART | `hci_uart.ko` | 3.0.35 in-tree | mainline |
| BT SCO audio | `snd-soc-wl1285q.ko` (`wl1285q.c`), `snd-soc-imx-wl1285q.ko` (`imx-wl1285q.c`) | license GPL, author XS Embedded | not published; GPL source only on request from the vendor |

The Wi-Fi driver code itself is from `ol_R5.SP4.01` (2012); only the compat layer carries the
SP8.01 label. The public `ol_R5.SP7.01` wl12xx tree is therefore newer driver code than the stock
one. Mainline `wl12xx` through the kernel backports project is not an option: backports require
kernel 4.2 or later for wl12xx, the unit runs 3.0.35.

The stock base commit `1aa2c8e` sits on a side branch: `ol_R5.SP4.01` plus two commits
(`cfg80211: consider security during scan results update`, `wl12xx:support ap a2dp coex`).
`ol_R5.SP7.01` adds seven commits over it, all fixes, about 130 changed lines:

- `wl12xx: fix unsafe dereference of the wlvif`
- `wl12xx: don't switch channel on disconnected vifs`
- `mac80211: remove spurious warning on recovery`
- `mac80211: don't allow BA session actions during reconfig`
- `wl12xx: fix arp resp template for TSN mode`
- `wl12xx: fix TSN security type`
- `wl12xx: add configuration for FW to reject ADDBA frames while host is in suspend mode`

None of them concerns Bluetooth coexistence, scan behavior during paging, or throughput.

Sources: <https://github.com/TI-OpenLink/wl12xx/tags>,
<https://github.com/TI-OpenLink/compat-wireless/tags>, <https://github.com/TI-OpenLink/compat/tags>.

### Bluetooth init scripts

Bluetooth runs over UART (`/dev/ttymxc3`, 115200 → 3000000 baud), not over TI shared transport:
`/jci/bds/BdsConfiguration.xml` sets `tistsupport="false"`, `radioType="TI1283"`,
`patchFile="/jci/bds/TI128x_INIT.bts"`, `wbsPatchFile="/jci/bds/TI128x_AVPR.bts"`.
The audio path uses the board-specific ASoC modules `snd-soc-wl1285q.ko` and
`snd-soc-imx-wl1285q.ko`; they have no upstream counterpart.

| File | Script version | Date in header | Size (bytes) | Used |
|---|---|---|---|---|
| `/jci/bds/TI128x_INIT.bts` | `TI_P6_15.113`, automotive, LMP subversion `2b71`, PHY 3.26 | 2017-01-27 | 46078 | yes (`patchFile`) |
| `/jci/bds/TI128x_TDEINIT.bts` | `TI_P6_15.111`, automotive, LMP `2b6f`, PHY 3.26 | 2016-11-29 | 46071 | test/RF configs |
| `/jci/bds/TI128x_AVPR.bts` | AVPR 2.6 (wide-band speech) | 2012-06-13 | 35525 | yes (`wbsPatchFile`) |
| `/lib/firmware/TIInit_10.6.15.bts` | `TI_P6_15.42`, LMP `2b2a`, PHY 3.22 | 2011-08-22 | 38144 | no (BDS does not reference it) |

Both automotive scripts end with a vendor block for CMU power tables and codec settings
(8 kHz narrow-band, 16 kHz wide-band speech).

Newer scripts: the last public WL128x (ROM 6.0.15) script is `TIInit_10.6.15.bts` service pack
2.14 (TI `ti-bt/service-packs`, last change 2015; mirror `TI-ECS/bt-firmware`, 2014). The
automotive `TI_P6_15.113` in the firmware is newer than that and is customer-specific (WL1285Q
has no public datasheet). No newer public Bluetooth patch exists for this chip. A public script
would also drop the vendor power and codec block.

### Bluetooth profiles and network access

Profiles enabled in `BdsConfiguration.xml` (`<serviceConfiguration>`): Handsfree, Audio Sink,
PIM client (phonebook), Message client, File server (OPP inbox `/tmp/inbox/telecom`), and serial
ports for Phone Gateway, Wireless iAP, JCI Reflash Server, Pandora, Stitcher, AHA Radio and
Android VDT (drive-log transfer to a phone app, used by `jciVdtcon`; see [[Drive Record app (vdt)]]).
Wireless CarPlay has its own UUID entry.

Network over Bluetooth (DUN and PAN) is present in the stack but switched off in stock firmware:

| Layer | State |
|---|---|
| `libbluego.so` | has `DUN_*` (with `AT+CGDCONT` dialing) and `BNEP_*` (PAN) |
| `bds` / `libjcibds.so` | exports `BDS_NetworkClient_Connect`, `…_ConnectAuthenticated`, `…_Disconnect`, `…_GetAccessPointList`, `…_GetAccessPointCurrent` |
| `BdsConfiguration.xml` and the three `BdsTde*` test configs | `<networkClient … enabled="false" panDisable="true">` |
| kernel | `net/bluetooth/bnep/bnep.ko` present; no stock script loads it |
| PPP | `pppd` and `ppp_*.ko` present; `/jci/scripts/load_ppp_modules.sh` is not called |
| consumers | no stock binary outside the BDS libraries calls the NetworkClient API |

The unit does not request a phone's Bluetooth tethering in stock firmware.

PAN path inside `bds` (`./service/network/bds_networkclient.c`):

- On connect, `startTunTap` opens `/dev/net/tun` and creates a TAP interface `bnep%d`, then runs
  `ifconfig <if> hw ether <addr> mtu 1400 up` and `udhcpc -i <if> -q -f -t 10 -n&`.
- DUN instead runs `/usr/sbin/pppd … defaultroute`.
- The kernel BlueZ module `bnep.ko` is not used: Bluetooth runs on the userspace Bluego stack.
- TUN is built into the kernel: `/dev/net/tun` (char 10,200) exists on a running unit with no
  `tun` module loaded.

D-Bus: `com.jci.bds` exposes one method, `SendCommand(u type, (ay) data)`; client library
functions in `libjcibdsdbusclient.so` wrap it.

| Function | `type` | `data` |
|---|---|---|
| `BDS_MethodNetworkClientPanConnect(conn, id)` | `0x51` | 44 bytes: `u32 type`, `u32 length (44)`, 36-byte service/device identifier |
| `BDS_MethodNetworkClientDunConnect(conn, id, dial, apn, user, pass)` | `0x51` | 0x170 bytes: header, identifier, dial code, APN, user, password |
| `BDS_MethodNetworkClientDisconnect(conn, id)` | `0x52` | 44 bytes, as PAN |
| `BDS_MethodConnect(conn, id)` | `0x1d` | 44 bytes, as PAN |
| `BDS_MethodEnableService(conn, id)` | `0x55` | 44 bytes, as PAN |

Results come back as `SignalNetworkClientConnected_cb` / `SignalNetworkClientDisconnected_cb`.

Wire format of `SendCommand` (object path `/com/jci/bds`, interface and destination
`com.jci.bds`, signature `u(ay)`):

- `u` = the command type (`0x1d`, `0x51`, …).
- `(ay)` = one byte array, little-endian, 44 bytes for the service commands above:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | command type (same value as the `u` argument) |
| 4 | 4 | total length (`44`) |
| 8 | 24 | device address (`BDS_DeviceAddress`); all zero when the device is given by id |
| 32 | 4 | device id (device manager id of the paired device) |
| 36 | 4 | service id: the `id` attribute of the service in `BdsConfiguration.xml` (`networkClient` = `3`) |
| 40 | 4 | service type: `0x400` network client (also `0x100`, `0x1000`, `0x4000` for other services) |

The method reply carries one `u32` status. `100` is success (status 103 = failure, see above).

Device ids come from the device manager library `libjcidevmgr.so` (`DM_GetAll`,
`DM_GetByActiveServices`, `DEV_GetBtDeviceEntry`), not from `bds`. `bdsdbustest` lists paired
devices through it and offers four connect forms: device id with zero address, address with
device id `0xc`, address with device id, zero address with device id `0xc`. The meaning of
`0xc` is not established.

The stock test client `/jci/bds/bdsdbustest` (interactive) calls these: its network menu lists
DUN carrier presets and `10. Pan Connection`.

DNS gap: the stock `udhcpc` script (`/usr/share/udhcpc/default.script`) writes
`/var/run/resolv.conf` (`/var` links to `/tmp/var`), while the resolver reads `/etc/resolv.conf`,
which links to `/tmp/resolv.conf` (written by the Wi-Fi setup). A lease on `bnep0` sets the address
and default route but not the DNS servers the system uses.

#### PAN on a unit (74.00.324A, Android phone with Bluetooth tethering)

Prerequisite: the `networkClient` entry enabled with `panDisable="false"`, then a restart (bds
copies the configuration to `/tmp/BdsConfiguration.xml` at start). With the phone paired and
connected, one `bdsdbustest` session (env as above) brings PAN up:

| Input | Meaning | Result |
|---|---|---|
| `1`, `3`, `1`, `1` | Connect: Network Client service, device 1 | `BDS_SIGOUT_CONNECTED (130)`, service 3, type 1024, Success |
| `3`, `3`, `1`, `10` | Network client: PAN connect, device 1 | `BDS_SIGOUT_NETWORK_CLIENT_CONNECTED (195)`, Success |

Without the connect step first, the PAN connect returns device id 0 and fails (status 103,
network error 2).

Outcome: `bnep0` up with MTU 1400, DHCP address from the phone, default route via the phone added
**next to** the Wi-Fi default route. Observed behaviour:

- The kernel still routed internet traffic through `wlan0` while both default routes existed.
  Removing the `wlan0` default route and flushing the route cache moved traffic to `bnep0`;
  the local Wi-Fi subnet route stays.
- Outgoing frames above 1024 bytes are lost: `bds` reads the TAP device into a 1024-byte buffer
  (`tuntapReadHandler`: `read(fd, buf, 0x400)`), so a longer Ethernet frame is truncated and
  dropped. The IP MTU limit is therefore 1024 − 14 = **1010** (verified: a 1024-byte frame
  passes, a 1025-byte frame does not). The stock `ifconfig ... mtu 1400` in `startTunTap` is above
  that limit. Incoming frames are written to the TAP device at their full length, and the BNEP
  L2CAP channel itself is registered with local MTU 5040 and minimum remote MTU 1691
  (`BNEP_RegisterEx` in `libbluego.so`), so neither limits the size.
- The phone's gateway address answers DNS; a public resolver in `/tmp/resolv.conf` also works.
- The stock firewall (`INPUT` policy `DROP`, `RELATED,ESTABLISHED` accepted) does not block
  outgoing connections over `bnep0`.
- The Wi-Fi setup rewrites the `wlan0` default route and `/tmp/resolv.conf` while Wi-Fi stays
  connected (seen within about 15 minutes), which moves traffic back to `wlan0`.
- Measured 1 MB over HTTP: 8.5–8.8 s with MTU 1010 (about 120 KB/s), 10–13 s with MTU 900,
  17 s with MTU 576. Ping RTT 85–510 ms, average about 250 ms.


| | |
|---|---|
| Band 1 (2.4 GHz) | channels 1–14 |
| Band 2 (5 GHz) | declared (HT20, MCS 0–7), **no frequencies** |
| Regulatory domain at runtime | `country 00` (world); its 5 GHz ranges are `PASSIVE-SCAN, NO-IBSS` |

### Why the 5 GHz band is empty

The NVS calibration file has `dual_mode_select = 0`. The wl12xx driver turns on 11a only when
that flag is set. Otherwise the 5 GHz band keeps zero channels.

- File chain: `/lib/firmware/ti-connectivity/wl1271-nvs.bin` → `/var/run/wl1271-nvs.bin` →
  `/config-mfg/wl1271-nvs.bin` (1113 bytes, mode 0600, factory partition).
- `/jci/scripts/check-config.sh` creates the file only when it does not exist:
  `calibrator plt autocalibrate wlan0 <wl12xx_sdio.ko> /usr/share/ti/wifi-utils/ini_files/128x/TQS_S_2.6.ini …`.
- `TQS_S_2.6.ini` is a TriQuint **single-band** front-end profile:
  `Single_Dual_Band_Solution = 00`, `FemVendorAndOptions = 01` (TQS), `XTALItrimVal = 04`,
  `Platform_configuration = 02`. Dual-band profiles ship alongside it but are unused
  (`TQS_D_1.0.ini`, `TQS_D_1.7.ini`: `Single_Dual_Band_Solution = 01`).
- In the factory NVS, the general parameters start at byte offset 468:
  `xtal_itrim 0x04, platform_conf 0x02, dual_mode_select 0x00`. `dual_mode_select` is byte 477.
- `wl12xx.ko` strings: the NVS request `ti-connectivity/wl1271-nvs.bin`, and the debug line
  `11a is %ssupported` after each firmware boot. In the upstream wl12xx driver of this era:
  - the driver fetches the NVS once, when the hardware registers;
  - with 11a off, firmware boot sets the 5 GHz band's channel count to 0.

  So a changed NVS takes effect only after a module reload or a reboot.

### Boot auto-connect

- About 20 s after `NMS` starts, `blm_nms` (log tag `Generic`) enters `WiFiAutoConnecting`.
- While no saved network shows up in the scan, `wpa_supplicant` rescans every ~5 s:
  `CTRL-EVENT-SCAN-STARTED` → `SCAN-RESULTS` → `NETWORK-NOT-FOUND`.
- The join time therefore depends on when a scan first contains the access point, not on the
  boot.

### Wi-Fi/Bluetooth coexistence

Bluetooth pages a paired phone for HFP: `HFP connect start` → `Handsfree: Disconnected->Connecting`.
If the phone does not answer, `Page time out is occurred` follows after 5 s, and the next try
starts ~5 s later. This repeats while the phone stays silent. During paging, Wi-Fi scans
return no BSS at all, even with the access point 2 m away. The first sighting of the access
point comes in a gap between page attempts.

### Coexistence controls

- Datasheet: no public datasheet exists for WL1283 or WL1285Q (TI shipped WiLink 7 only to
  selected customers; WL1285Q is a customized part).
- Coexistence ("soft gemini") is configured by the Wi-Fi driver: `wl12xx_acx_sg_cfg` sends a
  parameter table to the firmware at boot, `wl1271_acx_sg_enable` switches it on or off.
- Runtime switch: sysfs attribute `bt_coex_state` on the wl12xx device (on/off only). There is
  no runtime access to the individual parameters and no external config file; the table is
  compiled into `wl12xx.ko` (`default_conf` in `main.c`).
- The table has scan-related entries, among them `CONF_SG_ACL_ACTIVE_SCAN_WLAN_BR` = 10,
  `CONF_SG_ACL_PASSIVE_SCAN_WLAN_BR` = 15, `CONF_SG_AUTO_SCAN_PROBE_REQ` = 170,
  `CONF_SG_PASSIVE_SCAN_DURATION_FACTOR_HV3` = 200 (values from the public source at the stock
  base commit `1aa2c8e`). It has no entry for Bluetooth paging.
- Other module parameters: `ap_ch_is_dominant`, `bug_on_recovery`, `core_dump`, `debug_level`,
  `fref`, `tcxo`, `fwlog`, `fwlog_mem_blocks`; sysfs `disable_sgi`.

### Weak-link symptoms in the log

- scans that list no BSS at all;
- `SME: Trying to authenticate` without `Associated`;
- kernel `wl12xx: WARNING Unable to flush all TX buffers, timed out (timeout 500 ms`;
- `CTRL-EVENT-DISCONNECTED ... reason=3 locally_generated=1` (the station leaves).

### Power save and throughput

Measured with a good link (signal -41 dBm, `tx bitrate: 72.2 MBit/s MCS 7`, 2.4 GHz) while
Bluetooth paged a paired phone that did not answer (HFP `Disconnected->Connecting` every 10 s,
each attempt about 5 s, see the coexistence section above):

| Condition | Round trip to the access point | HTTP download |
|---|---|---|
| Power save on (the default, `iw dev wlan0 get power_save`) | 4-535 ms, average about 115 ms | 10 MB in 65 s (1.3 Mbit/s); 1.27 MB in 5.7 s |
| Power save off (`iw dev wlan0 set power_save off`) | 4-136 ms, average 39 ms, 10 % loss | 10 MB in 61 s (1.3 Mbit/s) |

A PC on the same access point sees 1-2 ms. Turning power save off lowers the latency but not
the throughput, so the shared radio time taken by Bluetooth paging is the limit, not power
save. TCP buffers are not the limit either: window scaling is on, `tcp_rmem` is
`4096 17825792 41943040`. SSH from the unit to a PC on the same access point moves 15 Mbit/s
(bound by SSH encryption on the CPU).

A client that downloads packages must not give the whole transfer a short total timeout.

## Measurements

| Condition | Result |
|---|---|
| Phone answers the HFP page in 2 s | Wi-Fi connected 8 s after `WiFiAutoConnecting` |
| Phone does not answer | 11 page cycles; access point first seen after 66 s, then repeated auth/disconnect |

### Test: 5 GHz through a changed NVS

Procedure:

1. Put a copy of the NVS with `dual_mode_select = 1` (byte 477) in tmpfs.
2. Point the `/var/run/wl1271-nvs.bin` symlink at the copy.
3. `rmmod wl12xx_sdio wl12xx`, then `insmod` both modules again.

Result: the unit did not come back on the network within 10 minutes and needed a reset. The
reset restored the stock symlink. The log was in tmpfs, so it was lost and the cause is not
known.

## Verified on

Firmware `cmu150_EU_74.00.324A`, legacy board.

## Open questions

- Does the board's RF front-end (FEM) have a 5 GHz path? The single-band profile and the
  2.4 GHz-only grants of both board variants point to no.
- Why did the NVS test fail? A repeat needs a connection that does not go through `wlan0` and a
  log on persistent storage.
