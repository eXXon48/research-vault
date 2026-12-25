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

### Bluetooth radio on both board variants

Firmware 74.00.324A supports one Bluetooth radio, a TI WL128x with ROM 6.0.15, on both boards:

- One `BdsConfiguration.xml` with a fixed `radioType="TI1283"` and one init script
  `TI128x_INIT.bts` ("Use this script on Quattro, 6.0.15 ROM device only"). No stock script
  selects another file by board type.
- `libjcibds.so` and `libbluego.so` still contain names of CSR and Marvell radios. The CSR patch
  files they refer to are not in the image.
- The chip on the WCP board itself is not confirmed: the FCC internal photos and test reports of
  `NT8-MAZDA68CMU` were not readable. The conclusion follows from the firmware only.
- Other firmware versions were not compared.

The boards differ in behavior, not in the radio. On the WCP board (`bds -interface dbus -wcp`,
`jciBCA` with `wcp`):

- `bds` delays its start command until the USB hub answers, then offers the CarPlay service UUID;
- `jciBCA` runs an additional wireless CarPlay connection state machine, which decides which
  phone gets hands-free and music.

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

An outgoing hands-free link takes its RFCOMM channel off the server list: `HF_CreateServiceLink`
calls `RF_DeregisterServerChannel` once the data link or the service query is pending. If that call
returns non-zero, the stack logs `Severe Error! File: hf.c, Line 566` and aborts `bds` (signal 6).
A hands-free channel must therefore be on the server list before it calls out. The channel is
registered again when the link closes (`HfCloseChannelEx`). A call on a channel that is not idle
returns 5 and changes nothing.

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
| `BDS_MethodDisconnect(conn, id)` | `0x1f` | 44 bytes, as PAN |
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

The device id is also present in every `bds` signal, so a client can learn it passively.
Signals use the same `(u type, (ay) data)` form with the same block head:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | signal type (`0x82` `SignalConnected_cb`, `0x83` `SignalDisconnected_cb`, `0x85` `SignalServiceConfiguration_cb`, `0x89`/`0x8a` audio browse connect/disconnect) |
| 4 | 4 | block length (`0x9c8` for `SignalConnected_cb`, `0x30`–`0x34` for the short ones) |
| 8 | 6 | Bluetooth address, raw, least significant byte first |
| 14 | 18 | the same address as text, `XX:XX:XX:XX:XX:XX` plus NUL |
| 32 | 4 | device id |
| 36 | 4 | service id |
| 40 | 4 | service type |
| 44 | 4 | status (`0x64` = 100 connected; `0x6b` seen during setup; `0x6f`, `0x67`, `0x75` on disconnects) |

Service id/type pairs seen for a phone: `1`/`0x1` (hands-free), `2`/`0x10` (audio), `4`/`0x1000`
(phonebook), `6`/`0x100` (messages), `8`/`0x4000` (seen on an iPhone); PAN is `3`/`0x400`.
Device ids are handed out in pairing order (first phone `1`, second `2`). While the unit retries
a phone that is out of reach it keeps sending `SignalConnected_cb` for it with status `0x6b` or
`0x67`, so only status `100` marks a real connect. Watch them with
`dbus-monitor --address unix:path=/tmp/dbus_service_socket "type=signal,sender=com.jci.bds"`
(`timeout` on the unit is the busybox one: `timeout -t <s>`).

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

`bdsdbustest` environment: `JCI_SERVICE_BUS=unix:path=/tmp/dbus_service_socket`,
`JCI_HMI_BUS=unix:path=/tmp/dbus_hmi_socket`, `LD_LIBRARY_PATH=/jci/lib:/jci/bds:/usr/lib`
(without them it fails with `Failed to open the DBUS interface` or a missing `libjcibds.so`).
Menu inputs in full: connect = `1` (connect), `3` (Network Client), device list index, `1`
(connect by device id); PAN connect = `3` (service operation), `3` (Network Client), `1`
(`NETWORK_CLIENT_CONNECT`; `2` is disconnect), `10` (`Pan Connection` in the carrier list). The
PAN connect asks for no device: it reports device id 0 and succeeds when the Network Client
service is already connected to a phone. Main menu `17` (Get Connected Devices) prints the
address, device id and connected service ids of every connected phone.

#### PAN with an iPhone (iOS, Personal Hotspot on)

The same two steps bring `bnep0` up: address `172.20.10.x/28`, gateway `172.20.10.1`, an IPv6
address as well, MTU 1400 set by the stock script. Ping to a public address 199–1249 ms (average
about 510 ms), throughput about 30 KB/s with the MTU left at 1400 (Android phone: about 120 KB/s
at MTU 1010). Personal Hotspot must be on; some iPhones do not show the Bluetooth part of the
hotspot instructions and were not tested.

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

### Translator library of the Bluetooth service

- `bds` reads `<xlator name="bluego" .../>` from `/jci/bds/BdsConfiguration.xml` and opens
  `libjcibds-xlator-<name>.so` with `dlopen(..., RTLD_NOW)` in local scope. The option `-xlator`
  gives the same name.
- It then looks up `BDS_Xlator_ManagerCommand`, `BDS_Xlator_DeviceManagerCommand` and
  `BDS_Xlator_ServiceManagerCommand` in that library. The stock file needs `libbluego.so`.
- A library with another name that depends on `libjcibds-xlator-bluego.so` passes these lookups on
  to the stock translator. Its own exports are found before those of `libbluego.so`, also for calls
  inside `libbluego.so`. Checked with the stock `bds` and libraries under `qemu-arm`, before
  `main`; not run on a unit.
- If the named file is missing, the `dlopen` fails and the service has no Bluetooth stack.
- `bds` also refers to a copy of the configuration, `/tmp/BdsConfiguration.xml`.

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

The paging comes from `jciBCA`, not from `bds`: `bca_NormalAutoConnectState_EventHandler`
in `svcjcibca.so` requests the hands-free connection.

Automatic and requested connections take different paths in `svcjcibca.so` (static analysis):

- Automatic: only the states `BootReconnect`, `LostReconnect` and `NormalAutoConnect` call
  `BCA_StartConnectRequestHFP` and `BCA_StartConnectRequestA2DP`.
- Requested from the menu: `BCA_processConnectSpecific`. After pairing:
  `bca_HfpAvpConnectRequestAfterBtPairingWith_STATE_TRAN`.
- Both end in `BCA_SendConnectSpecificToBds` and `BDS_MethodConnect`, so `bds` cannot tell them apart.

All three automatic states check `BCA_isAddStart` before they call. While it returns 0, they only
restart their timer. Nothing in the menu or pairing path checks it. It needs:

- `gs_isUsbMgrStart` = 1. Without wireless CarPlay this is set when the state machine starts.
- `gs_hubScheme` other than 0. It starts at 0 and is set only by the replies to
  `USBMGR_USBHubScheme_enable` and `USBMGR_USBGetHubScheme`. Its other readers belong to wireless CarPlay.
  The normal scheme on this board is 4. `BCA_USBGetHubScheme_cb(conn, scheme, ok, error)` stores the
  reply without further checks, so a later reply of 0 stops the automatic calls again.
- `BCA_isStartWifi`, always true on the board without wireless CarPlay.

The timer period is the settings value `com/jci/blm/bca/incomingConnTimeout`.

When a link is lost, `BCA_startLostAddInfo` also sets a connect filter in `bds`
(`BDS_MethodSetConnectFilter`), built from the lost phone's address. The filter is cleared when the
automatic calls end.

Source: disassembly of `svcjcibca.so`. The dependence on `gs_hubScheme` was also confirmed by running
the stock library in an emulator (0: no call allowed, 2: allowed); not measured on a unit.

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

### Firmware hangs

The Wi-Fi firmware can hang. The kernel driver detects it and restarts the firmware by itself. Two
messages were seen in `/data_persist/log/error_logs/` (messages at `err` and above, kept across
reboots):

- `wl12xx: ERROR watchdog interrupt received! starting recovery.`: four times in three days.
- `wl12xx: ERROR Tx stuck (in FW) for 5000 ms. Starting recovery`: twice. One came during an open
  Bluetooth serial link while another Bluetooth device was connecting.

After five of the six hangs the link survived or came back by itself. In the last case the network
worked again for about 18 s after the recovery, then the unit left it and did not return. Scans
kept completing, but no network was joined, and no further driver error was logged. Switching
Wi-Fi off and on in the menu, also with Bluetooth off, did not help; a reboot did. The cause of
this state is not established.

In that state the log shows three finished scans about 5.6 s apart, then 26 to 30 s without one,
repeated every 40 s. This is what `wpa_supplicant` 2.6 does when it finds no saved network: three
normal scans, then a scheduled scan inside the firmware, which leaves no log line until it finds
something. NMS restarts the attempt every 40 s. So the scans did not find the network; there is no
sign of failed authentication. The same pattern appeared once for four minutes without a hang
before it.

The two messages have different sources. `watchdog interrupt` means that the firmware stopped itself
on an internal check. `Tx stuck` comes from a driver timer: no frame was completed for 5 s. The timer
is extended during scans and off-channel periods, but does not take Bluetooth activity into account.

During recovery the driver also prints `Hardware recovery in progress. FW ver: ...` and
`pc: 0x...`, the address where the firmware stopped. Both have level `info`, so the kernel message
filter keeps them out of the log files (see [[Syslog-ng]]); read them with `dmesg` before a reboot.

In 34 hours of logs, all four `watchdog interrupt` hangs came close to a Bluetooth phonebook import
that ended with `Phonebook import not STATUS_COMPLETE: Disconnected (103)`: three of them 1 to 7 s
before that message. The same message appeared 16 times without a hang. Cause and effect are not
established.

One hang that the recovery did not cure was recorded with full driver logs. Conditions: about 1 MB/s
over Wi-Fi, music from one phone, an open Bluetooth serial link with about 80 short frames per
second, and a second phone that connected by itself.

- The second phone connected twice. Each time the firmware stopped with `watchdog interrupt` at
  `pc: 0x21cee`, less than 1 s before the phone opened its hands-free channel.
- After the first stop the recovery took 0.4 s and Wi-Fi went on working.
- After the second stop the restarted firmware stopped again 0.2 s after its boot, at `pc: 0x26bb4`,
  and was restarted once more. The third start reported no error, but Wi-Fi was dead from then on.
- In the dead state scans start and complete, but find no network. The driver logs no error.
- Bluetooth kept working: both phones stayed connected and music played.
- Disconnecting the second phone did not help. Switching Wi-Fi off and on in the menu did not help.
  A reboot did.

No phonebook import was running from the second phone, so an import is not a necessary condition.

The stall begins before the second phone is reported as connected, and it is not limited to Wi-Fi:

| Event | First stop | Second stop |
|---|---|---|
| Last data from the serial adapter | 0 s | 0 s |
| ACL link of the second phone reported | 3.6 s | 3.1 s |
| `watchdog interrupt` | 4.0 s | 4.0 s |
| Serial adapter link lost, `Connection Timeout (0x08)` | 5.0 s | 5.0 s |

- The link of the first phone kept working during the stall.
- The second phone also connected once between the two stops. The adapter link was lost in the same way,
  but Wi-Fi did not stop.
- When the second phone connected while the adapter was linked and the first phone was absent, no link was
  lost (seen once).

A later stop, with full logs, had the same signature with fewer conditions: one phone and
the serial adapter, no other phone, no music, and almost no Wi-Fi traffic (4 KB/s). The adapter went silent
2.3 s before the link of the phone was reported, `watchdog interrupt` came 4.3 s after the last adapter data at the
same check (`0x21cee`, the transmit monitor of the firmware: no frame sent for 4 s), and the adapter link was
lost with `Connection Timeout (0x08)`. The recovery worked and Wi-Fi stayed up. So neither a third Bluetooth link
nor Wi-Fi load is needed.

All phone connections made while the serial adapter was linked, over eight starts of the unit on one day:

| Connection | Count | Adapter link lost | Wi-Fi firmware stopped |
|---|---|---|---|
| The phone called, the unit is the slave of the link | 23 | 4 | 3 |
| No slave role in the log (mostly links that the unit called) | 27 | 0 | 0 |

- The same conditions pass without a loss most of the time, so chance (timing) plays a part.
- Before the stalls the log shows no command from the unit to the Bluetooth core. The stall begins inside the chip
  while a phone connects by itself.
- With 4 losses the difference between the two rows is a strong hint, not a proof. Three of the four losses came in one
  start of the unit.
- The dead state followed one of the three connections, the only one where the restarted firmware stopped again at once.

In the dead state the receiver is deaf. The firmware received 12 frames after its last start and then none
for more than 5 minutes, across scans of all 2.4 GHz channels. The count of transmitted frames kept rising.
On the working link the unit received 12 to 20 frames per second even without traffic. The driver sent
the same commands in the same order in the restart that worked and in the one that did not.

What the driver recovery resets:

- It removes the interfaces, powers the Wi-Fi core off, then powers it on and loads the firmware
  again. Firmware and NVS are cached in the driver, so no file is requested.
- The power-off is physical: `wl12xx_sdio` calls `mmc_power_save_host`, and `sdhci_set_power` calls
  a board callback in the kernel (`Powering %s wl12xx`) that drives GPIO 121 (`DO_WL_EN`).
- The Bluetooth core has a separate enable line, GPIO 112 (`DO_BT_EN`), behind an rfkill device.
  Wi-Fi recovery does not reset it.
- `ifconfig wlan0 down` runs the same power-off, and `up` loads the firmware again. Confirmed on a unit
  with working Wi-Fi: `Powering off wl12xx` on down, `Powering on wl12xx` and `firmware booted` 0.4 s
  later on up, then the network came back. Not tried in the failed state.

What the HMI and `NMS` can reset:

- The menu switch restarts `wpa_supplicant` through `NMS` (`SetMode`). It does not power-cycle the
  chip: `NMS` ends the supplicant with `KILL -9`, so the supplicant cannot take the interface down, and
  `start_wifi.sh` brings `wlan0` up only once, at boot. The driver modules are loaded once, at boot.
- After the change `com.jci.nms` sends the signal `InterfaceWiFiModeChanged` (`iii`: interface id, mode,
  state) on the service bus. The id of `wlan0` is 100; mode 0 is off, 1 is client. `com.jci.blm_nms`
  sends a signal of the same name with two arguments.
- `WIFI_Recovery` of `com.jci.nms` acts only in access-point mode, where it disables and enables the
  access point. In client mode it does nothing.
- `NMS_svc` and `bds` have `reset_board="yes"`, so killing them resets the board.

### Diagnostics for a hang

Taken from the stock module, the public driver source and the stock tools. Not tested on a unit, except
where noted.

- `debug_level` (sysfs, writable at run time) is a bit mask: 0x4 boot, 0x20 event, 0x40 Tx, 0x100
  scan, 0x400 power save, 0x800 mac80211, 0x1000 command, 0x2000 ACX. The messages have level
  `debug`, so they stay in `dmesg`.
- sysfs `fwlog` on the wl12xx device: a read blocks until the driver has recovered from a firmware
  failure, then returns the firmware's own log (binary, up to 4096 bytes).
- `core_dump=1` makes the recovery copy the firmware memory (348160 bytes: code, data, packet memory,
  registers) to sysfs `core_dump`, which also blocks until then. The driver reads the parameter once,
  when `wl12xx_sdio.ko` binds the device, so it must be set when `wl12xx.ko` is loaded
  (`start_wifi.sh`).
- Both dumps are taken only when the firmware still answers with its watchdog interrupt.
- The driver's debugfs directory also holds `start_recovery`, which is write-only: any write to it
  restarts the firmware.
- `dmesg` is BusyBox 1.19.2 and knows only `-c`, `-n` and `-s`. It prints no level numbers.
- `level 2` in interactive `wpa_cli` answers `FAIL`: the command goes out on the command connection,
  and only the separate monitor connection is attached. Observed on a unit.
- Do not attach a debug-level monitor to the stock `wpa_supplicant`. When a monitor falls behind by a
  few hundred messages, the supplicant holds back the events of all monitors, and `NMS` is one of
  them. Reproduced with the stock binary outside the unit. `status`, `list_networks`, `scan_results`
  and `blacklist` are plain queries and do not have this effect.
- Observed on a unit: both dumps are produced at every `watchdog interrupt` stop, also when two stops are
  less than 1 s apart. `fwlog` returned 504 bytes each time.
- The names in debugfs `fw-statistics` do not match this firmware. `pwr_rcvd_beacons` rises with every
  received frame, not only with beacons, so it shows whether the receiver works. `isr_rx_headers` rises
  with transmitted frames.
- `beacon_found` in the debug output is printed before a scan and is 0 on a working link too. It is not a
  scan result.
- `iw event` does not flush its output, so nothing appears for a long time when it writes to a file or
  a pipe.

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

### Two phones at once

Read from the binaries (static analysis; not tested on a unit unless stated).

| Layer | Limit |
|---|---|
| Links (`libbluego.so`, `MeGetFreeBrEdrRemoteDevice`) | 7 remote devices (`ScoHandleLinkConnectReq` walks the same 7 entries) |
| L2CAP (`AllocChannel`, `L2Cap_AllocPsmChannel`) | 281 (`0x119`) dynamic channels and 14 fixed ones in one table; 40 registered PSMs |
| Music streams (`AVDTP_RegisterStream`) | 63 |
| Hands-free (`BGCALL_ServiceCreate`) | one instance: a second create returns error `0xc`, and `BGCALL_ServiceConnect` rejects every instance id except 0 |
| Audio (`BGMEDIA_ServiceCreate`) | one instance: a second create returns an error, one global channel |
| Voice links (`ScoGetFreeConnect`) | one SCO slot |
| Serial ports (Wireless iAP and others) | several instances, as `noOfInstances` says |

- Below blueGO, the lowest limit is the 7 links, shared by every Bluetooth device. A phone with
  hands-free, music and remote control uses about five L2CAP channels, so L2CAP does not limit
  seven phones. The link limit of the WL128x controller firmware itself is not known.
- Observed on a unit with extra hands-free, music and remote-control channels registered: four
  phones connected at once, two links opened by the unit (`Create_Connection`, unit master) and
  two opened by the phones (`Accept_Connection_Request` with role 1, unit stays slave). So the
  controller holds at least four links and is slave in at least two piconets at once.
- When both connected phones had opened their links themselves (unit slave on both), a third
  phone could not connect: no `Connection_Request` event reached the host at all, although
  `Write_Scan_Enable` was 0x02 (page scan on). The phone shows "Connection Unsuccessful". Likely
  the controller does not page-scan while it is slave in two piconets; not confirmed. With at
  least one link opened by the unit, four phones connected.
- The stock service sets `Write_Scan_Enable` 0x00 for one to two seconds around each change of
  the local name / extended inquiry data, then back to 0x02; "Add New Device" sets 0x03.
- `BdsConfiguration.xml` sets `enableRoleSwitch="false"` and `MasterRole="false"` (the latter
  marked experimental). The stock HCI trace is enabled with `uartsnifferenable="true"` on the
  `transport` element; it is written in btsnoop format to `uartsnifferfilepath`
  (`/tmp/hci_btsnoop.log`), about 840 KB after the controller start (patch download).
- Role settings, as seen in the HCI trace:
  - `enableRoleSwitch="true"`: phones take the master role on links the unit opened
    (`Role_Change`, unit slave). The third phone still fails.
  - `MasterRole="true"` alone: `Accept_Connection_Request` still carries role 1.
  - blueGO `ME_SetConnectionRole(0)` (byte `+0x270` of the manager context; 0 = master,
    2 = any, set to 2 by `CMGR_Init`): `Accept_Connection_Request` carries role 0, but no
    `Role_Change` event follows and `Role_Discovery` after the connection reports slave. The
    phones (iPhone, Android) do not take the switch at accept. The third phone still fails.
  - `ME_SwitchRole` on a link where the unit is slave: `Switch_Role` gets Command Status 0x11
    (Unsupported Feature or Parameter Value), also with link policy 0x0005 (role switch + sniff,
    set through `ME_SetDefaultLinkPolicy(5, 4)`, inbound first). The controller does not switch
    the role on such a link while it is master on other links.
- When the connected phone of the stock service leaves, the stock service sends HCI `Disconnect`
  (reason 0x13) on every other ACL link about half a second later, through
  `ME_ForceDisconnectLinkWithReason`.
- Entering "Add New Device" on the unit drops the connected phone.
- `blueGO v.2.5.0` is a layer over Blue SDK. The hands-free profile code below it (`HF_RegisterEx`)
  keeps a list of channels; the single instance is a limit of the blueGO layer.
- `TI128x_INIT.bts` carries a disabled codec setup marked `# Simultaneous HFP`: the same
  `0xFD06` command with a second PCM channel. The active line sets up one channel.
- `noOfInstances="2"` for `callClient` and `audioSink` left a unit with neither Bluetooth nor
  Wi-Fi, followed by a reboot loop. The failing second create above is the likely cause.
- Hands-free and audio are independent services. `blm_bca-system.xml` gives both dependency `0`;
  phonebook and messages depend on hands-free, Pandora, Stitcher and Aha on audio. One phone can
  therefore hold hands-free while another one holds audio.
- The stock Bluetooth settings (`btpairing` app) have the matching connect choices per device:
  `PhoneAndAudio`, `PhoneOnly`, `AudioOnly`.
  - They are actions, not a stored per-device setting (static analysis). The GUI sends the bare MMUI
    event (`SelectPhoneOnly` and so on) to `/jci/mmui/uia/libjciuiabtpairing.so`. Its symbol names
    pair each choice with BCA connect and disconnect calls: `bcaPhoneProfileConn`,
    `bcaAudioProfileConn`, `bcaPhoneAudioProfileConn`, `bcaDeleteAudioProfileConn`,
    `bcaDeletePhoneProfileConn`, over D-Bus `com.jci.bca` `ConnectRequest`, `DisconnectRequest` and
    `ConnectRequestHfpAndAvp`.
  - The checked radio item is derived from the live connection state
    (`UIA_BTPAIRING_b_isPhoneOnlyConnected`, `d_isAudioOnlyConnected`), not read from storage.
  - What survives a restart is the BCA memory of the last connections,
    `/tmp/mnt/data/bt_connect_info_at_last_time.dat` (`svcjcibca.so`), plus per-device, per-service
    priorities (`DEV_GetBtDeviceHfpPriority`, `DEV_GetBtDeviceA2dpPriority`, `DEV_SetDevicePriority`,
    `BLM_updateVoicePriority`, `BLM_updateMusicPriority`). Auto-connect at start follows them.
  - `ConnectRequest` for a device makes it the device of that BCA service. The choices therefore act
    only on the one device each BCA service serves.
- `jciBCA` keeps separate voice and music priorities per device (`BLM_updateVoicePriority`,
  `BLM_updateMusicPriority`). It does not move audio to another phone while one is streaming.
- Wireless CarPlay and Android Auto take hands-free away from another phone.

Second hands-free channel below the blueGO layer (static analysis, not tested on a unit):

- `HF_RegisterSec` / `HF_RegisterEx` accept further channels. Each channel is a 0x2d30-byte
  structure with its own callback and is appended to the listener list of the same RFCOMM server
  channel. `bgcall_HfCallback` ignores events of any channel that is not its own.
- `HF_CreateServiceLink` opens an outgoing link on a given channel. `HfRfCallback` rejects an
  incoming hands-free link from a phone that already holds a channel.
- `HF_*`, `BGEXTTEST_KeepConnectionFunc` and `ME_ForceDisconnectLinkWithReason` are exported and
  are called through the PLT, so a preloaded library can call or replace them.
- `ME_ForceDisconnectLinkWithReason(handler, remote device, reason, force)` always takes a non-null
  `handler` off the handler list of the link (offset 0x1c of the remote device), also when other
  handlers keep the link up. `CMGR_RemoveDataLink` relies on this. A replacement that returns 0 has to
  do the same (`IsNodeOnList`, `RemoveEntryList`). Otherwise the next `CMGR_RegisterHandler` on that
  handler clears it while it is still on the list. The next event of the link then logs
  `Severe Error! File: mecon.c, Line 1367` (`IsListCircular(&(remDev->handlers))`) and aborts `bds`
  (signal 6). Reproduced with the stock library under emulation.
- After such an abort (seen once on a unit) `bds` was started again without a reboot of the unit. The adapter was connected
  again after 14 seconds and both phones after 40 seconds.
- `bgmgr_TimerConnection` drops a link that no blueGO service uses, after a timeout.
  `BGEXTTEST_KeepConnectionFunc` returning non-zero skips one of the two timeout paths; the path
  for link state 3 does not ask it.
- D-Bus `com.jci.bca` `ConnectRequestHfpAndAvp(u btDeviceId)` (HMI bus and service bus, path
  `/com/jci/bca`, returns `i`) is what the device menu sends for "Phone and Audio". The unit then opens
  hands-free, music and remote control itself.
  While an Android Auto session is active, `jciBCA` refuses the request for every phone; during CarPlay
  it refuses it for the CarPlay phone (static analysis of `bca_ConnectibleState_EventHandler`).
- Music of a phone that opened its link itself (unit slave) stutters while the unit is master on
  another busy link, such as a serial port streaming about 80 frames a second. The log shows repeated
  `UnderRun error` lines of `aal_playback.c`. With the unit as master on every link, the same devices
  played without stutter. Seen with two phones, in both arrangements.
- When the unit opens only hands-free to a phone, an iPhone was not seen to open music by itself (three
  connections out of three); an Android phone did so once. The stock service opens the rest itself:
  `A2VDP_OpenStream(stream, addr)`, then the stream callback gets event 3 per codec of the phone (codec
  pointer at `0x10`: type, length, pointer to the SBC bytes) and event 6, which has to be answered with
  `A2VdpSetStreamConfig(stream, codec, 0, 0)` (or `A2VdpCloseStream`); event 2 reports the open stream and
  `AVRCP_Connect(channel, addr)` follows (static analysis). The stock choice for SBC is the first common
  value of 48, 44.1, 32 and 16 kHz.
- The play status over AVRCP does not tell a notification from music on every phone. A Samsung phone
  reported "playing" 60 ms after the stream of a notification sound started and "paused" at its end.
- `hf.c:566` (`HF_CreateServiceLink`) aborts `bds` when `RF_DeregisterServerChannel` fails for the channel:
  it returns 1 when the channel is not on the server list and 11 while the channel's last RFCOMM link is still
  closing (static analysis, not seen on a unit). Deregister and register the channel first, and call only when both
  return 0.
- The stack checks itself in 2362 places (`BGLOG_Log` with level `0xa0`) and aborts the process when a check fails.
  Safe when a radio link ends (static analysis): `CMGR_RemoveDataLink`, `CMGR_CreateDataLink` on a
  link that is being closed (returns `0x13`, handler left clean), `A2VdpAvdtpCallback` without a stream, and
  `HfCloseChannelEx`.
- `avdevice.c:371` (`AVDEV_CreateACLLink`) aborts `bds` when a phone was opening its music signalling
  channel at the moment the radio link went, and the unit opens music later. `AvdevCmgrCallback` handles
  the link event first and sets the state byte of the waiting device record (`+0x2dc`) from 3 to 0. The
  disconnect event of the AVDTP channel then finds state 0, and `AvdevAvdtpCallback` frees the record,
  although the pointer to the waiting record still refers to it. `AVDTP_ReserveChannel` later returns 5.
  Reproduced with the stock library in an emulator. In the opposite event order nothing is freed.
- Remote control to an iPhone does not always open when the unit opens the music. With the same phone and
  the same stock sequence (music, then remote control about 1 s later) it opened once, 36 s after pairing.
  Five later connections were refused, each on both stock attempts; where the status was logged it was
  event 3, `0x42`. Pairing again did not help. After a restart of the iPhone the channel opened at the
  first attempt. What brings the iPhone into the refusing state is not known. Without this channel there are no track titles and no player
  keys. With hands-free only, the unit is not in the list of audio outputs of the iPhone.
- D-Bus `com.jci.bca` `ConnectRequest(u serviceId, u btDeviceId)` moves a service to another paired
  phone. When the service is connected to a different device, `BCA_analyzeConnectRequest` queues the
  change through `BCA_updateConnectSpecificReq`.
- `bds` has `reset_board="yes"` in `sm.conf`. Still, an abort of the process (signal 6) was seen to
  end with a new `bds` process and no reset of the board; killing it otherwise was not tested here.

Incoming hands-free links with several channels (static analysis; the accept and refuse paths also
ran on the stock library under `qemu-arm` with the radio side replaced):

- All channels share one RFCOMM server channel. `RfGetFreeServiceChannel` gives an incoming link to
  the first free channel in the order of registration.
- The channel callback gets event `0` with a pointer to the phone address at offset 8. The owner
  answers with `HF_ConnectionRsp(channel, accept, address)`.
- After an outgoing link closes, the stack registers the channel again, so it moves to the end of
  the list. After an incoming link it keeps its place.
- `RF_DeregisterServerChannel` returns 11 while the channel is in use.

Second music stream below the blueGO layer (static analysis, not tested on a unit):

- `A2VDP_Register` keeps a list of streams with a callback and a remote device per stream;
  `AVDTP_RegisterStream` stops at 63. `AVRCP_RegisterEx` keeps a list of control channels too.
- blueGO uses one of each: `BGMEDIA_ServiceCreate` registers a single stream, and
  `bgmedia_FindChannelById` knows a single channel.
- `SBC_InitDecoder` and `SBC_DecodeFrames` are exported and take the decoder state as an argument,
  so a second decoder can run beside the stock one.
- `BGAVAAL_Play(object, data, u16 offset, u16 length)` queues a packet for the job; `bgavaal_SbcStart` is
  the only caller of `SBC_InitDecoder`. The job passes `max` = `0x2000` minus what the buffer holds, and
  the decoder returns 0 as soon as `max` minus the length is less than a frame, so the output is written
  in pieces of about 4 KB.
- `bds` has no `affinity_mask` in `sm.conf` and runs on core 0 ([[HMI Performance Levers]]).
- `SBC_DecodeFrames(state, in, u16 length, u16 *used, out, u16 max)` appends to `out`: sampling rate
  (u8: 0 to 3 for 16, 32, 44.1 and 48 kHz), channels (u8), length in bytes (u16), data pointer; samples
  are 16-bit little endian. It returns `0x18` when all input is used and 0 when the buffer is full;
  the state is `0xbb4` bytes. `bgavaal_SbcDataJob` calls it through the PLT, then opens the output
  again when the sampling rate or the number of channels has changed. Run with the stock library in an
  emulator, two decoder states side by side do not disturb each other. The decoder uses software
  floating point.
- These functions belong to `libbluego.so`; the sound output side is in [[Audio Source Registration]]:
  PCM written straight into `dmix_48000` is not heard without audio-manager focus.

How blueGO handles music events (static analysis, not tested on a unit):

- `bgmedia_A2dpCallback(stream, event)` and `bgmedia_AvrcpCallback(channel, event)` do all the work,
  including SBC decoding and PCM output. Both ignore every channel except the one blueGO registered.
- The stack functions they use (`A2VDP_*`, `AVRCP_*`, `BGAVAAL_*`) are called through the PLT.
- Audio event: type at offset 0, data length (u16) at 2, error at 5, data pointer at `0x10`.

| Audio event | Meaning | Stock reaction |
|---|---|---|
| `0x01` | the phone asks to open the stream | accepts |
| `0x02` | stream open | |
| `0x08`, `0x09` | stream closed, idle | |
| `0x0a` | the phone asks to start | accepts |
| `0x0b` | started | `BGAVAAL_Start`, which resets the decoder |
| `0x0c` | suspended | `BGAVAAL_Stop` |
| `0x0d` | the phone asks for another codec setup | |
| `0x12` | sound packet | `BGAVAAL_Play`; ignored while not started |

- Remote-control event: type at offset 0. `0x01` connected, `0x02` connect request, `0x03`
  disconnected, `0x06` and `0x0a` key rejected and timed out, `0x0e` key confirmed (key at `0x0c`,
  pressed at `0x10`), `0x11` value changed, `0x12` response. In `0x11` the notification number is
  at `0x0c` and the play status at `0x10`: 0 stopped, 1 playing, 2 paused.
- `AVRCP_SetPanelKey(channel, key, 0)` sends press and release. Keys: `0x44` play, `0x45` stop,
  `0x46` pause, `0x4b` next, `0x4c` previous.
- Requests to the phone: `AVRCP_CtGetMediaInfo(channel, request, 0x7f)` (operation `0x20`: title,
  artist and so on), `AVRCP_CtGetPlayStatus(channel, request)` (`0x30`: position) and
  `AVRCP_CtRegisterNotification(channel, request, number, interval)` (`0x31`). They return 2 when
  the request was accepted. Any other result leaves the request block with the caller.
- The request block has `0x2c` bytes: operation at `0x08`, length (u16) at `0x0a`, data pointer at
  `0x0c`. blueGO allocates one per request and frees it on event `0x14`, block pointer at `0x0c`.
- `0x12` response: status at `0x08` (0 is success), operation at `0x0a`, values from `0x0c`.
  `0x13`: no response in time, operation at `0x0a`.
- Notification number 1 is the play status, 2 the track (8-byte track number at `0x10`). A
  notification fires once and has to be registered again. blueGO asks for the title when the track
  number differs from the stored one. The code that builds the title event does not look at the
  channel.
- `BGMEDIA_Mute` silences the output while Bluetooth is not the selected source.

How blueGO handles call events (static analysis, not tested on a unit):

- `bgcall_HfCallback(channel, event)` ignores foreign channels in the same way. The event type is a
  u16 at offset 0.

| Hands-free event | Meaning |
|---|---|
| `0x00`, `0x02`, `0x03` | connect request, connected, disconnected |
| `0x04`, `0x05` | voice link up, voice link down |
| `0x0a`, `0x0b` | call state, parsed by `bgcall_ParseFromCallMgr` |
| `0x17`, `0x18` | battery level and signal strength; which is which is not checked |
| `0x1b` | in-band ringtone setting |
| `0x20`, `0x21` | text from the phone, such as an operator name or a number |
| `0x2c` | a command has finished |
| `0x34` | the list of current calls has been read |

- Calls are controlled with `HF_AnswerCall`, `HF_Hangup`, `HF_CallHold`, `HF_CreateAudioLink` and
  `HF_DisconnectAudioLink`, each with the channel as the first argument.
- Event layout: u16 type at 0, error byte at 2, pointer or value at 8.
  - `0x0a`: pointer to `{u8 line; u8 pad[3]; u32 multiparty; u8 state}`. States follow the HFP `+CLCC`
    numbers: 0 active, 1 held, 2 dialling, 3 alerting, 4 incoming, 5 waiting. Higher values mean no
    call. Every `0x0a` updates the call state of the service.
  - `0x0b`: pointer to line, index and the caller number (string pointer at 8). The stack repeats it
    while it polls the calls.
  - `0x2c`: pointer to the command block (0x30 bytes, owned by the caller). When the link closes, the
    stack returns all waiting blocks this way before event `0x03`.
- `bgcall_ParseFromCallMgr` does not look at the channel. A voice link event is accepted only while
  the stock channel is connected.
- After a connection the service sends to its own channel: noise reduction off (when `disableNrec` is
  set), caller number notification, call waiting notification. A channel that did not get these
  commands reports calls without a number.
- `HF_CreateServiceLink` aborts the process when its channel is not on the RFCOMM server list. When
  the outgoing link closes, the stack puts the channel back on the list.
- The stack has one voice link slot (see the table above): two phones cannot have call sound at the
  same time.

#### Phone names in the HMI

- The HMI shows the name of the phone that the Bluetooth service has on its own channels, by the
  service's device id. Three MMUI messages carry it:
  - `btaudio` / `DeviceInfo`: `payload.deviceName`, the title of the Bluetooth music screen;
  - `phone` / `CallIdInfo`: `payload.callIdInfoMsg.deviceName`, the call screen;
  - `btpairing` / `BTStatusAndList`: `payload.pairedDeviceList.listItem[]` with `itemLabel` (name),
    `status` (1 = connected, which shows the tick) and `connect_disconnect_Success` (1 phone,
    2 music, other values both).
- The GUI receives no device addresses, only names and the service's device ids.
- Paired devices are stored in `/data/devmgr/device<N>.trfs` (and an identical `.trsf` copy), 18482
  bytes, world-readable. The device id used by `bds`, `jciBCA` and the menu is `N` + 1: a device in
  `device4.trfs` had id 5. The files hold link keys, so treat them as secret.
- Format of a `.trfs` file (`libtrfs.so`, checked against files written by the stock `dmserver` in an
  emulator). All numbers are little-endian. The file is a small file system:
  - header: magic `67 45 8b 6b` at `0x0c`, number of nodes (`u16`) at `0x10`, start of the buffer table
    (`0x732`) at `0x18`, number of buffers at `0x1c`, start of the data (`0x9b2`) at `0x24`;
  - nodes from `0x32`, 14 bytes each: buffer number of the name (`u16`) at 2, buffer number of the value at 6.
    Buffers are counted from 1. Names and values up to a few bytes are stored in the node itself;
  - buffers, 5 bytes each: offset in the data (`u16`), length (`u16`), kind. Data is aligned to 16 bytes.
  - The value of the node `BT_DEV_ENTRY` (312 bytes) describes the device: `0x02` a `u32` that grows in pairing
    order (it is not the device id: `bds` answered a connect with id 2 with "Entry is not present", status
    120), `0x2c` the address, 6 bytes, least significant first, `0x38` the name length, `0x39` the name. The 16
    bytes before the address look like the link key.
  - The place of this value differs between devices (`0xc02` or `0xc42` in the files seen), because other values
    may come before it. Find it through the node, not by a fixed offset.
- `ME_GetRemoteDeviceName(token)` of `libbluego.so` asks a phone for its name over the radio.
  Token (32-bit): callback at `0x1c`, address at `0x20`. The callback gets an event: type `0x1e` at 0,
  HCI status at 1, the token at 8. The answer is in the token: length at `0x28` (at most 248), text
  pointer at `0x2c`, valid only during the callback. The function returns 2 (pending) and takes the
  stack lock itself.
- The HMI page is `file:///jci/gui/index.html` in Opera 12.10. A `<script>` element with a
  `file:///tmp/...js?<counter>` source loads the current file content every time; a missing file
  only fails that load.

### Serial port client, SDP and Bluetooth LE

Static analysis of `libbluego.so` (2253230 bytes), `libjcibds-xlator-bluego.so`, `libjcibds.so`
and `svcjcipa.so` of firmware 74.00.324A. Nothing here was run on a unit.

#### Serial port (SPP) is a client as well as a server

- The serial-port module of the stack (`./bluego/core/bgspp.c`) exports `BGSPP_Init`,
  `BGSPP_ServiceCreate`, `BGSPP_ServiceConnect`, `BGSPP_ServiceDisconnect`, `BGSPP_ServiceDelete`,
  `BGSPP_ServiceDataSend`, `BGSPP_ServiceDataRelease`, `BGSPP_ServiceConnInfo`,
  `BGSPP_GetDefaultServiceSettings` and `BGSPP_DeInit`. The public wrappers are
  `BLUEGO_ServiceCreate`, `BLUEGO_ServiceConnect`, `BLUEGO_ServiceConnectEx`,
  `BLUEGO_ServiceDataSend` and `BLUEGO_ServiceDataRelease`.
- `BGSPP_ServiceCreate` (`0xafffc`) takes a settings block whose first word is a role mask: bit 0
  allocates a server part (and calls `RF_RegisterServerChannel`, `0xb02bc`), bit 1 allocates a
  client part. The translator creates every serial-port service with the mask `3`, so each
  `serialPort` entry of `BdsConfiguration.xml` is server and client at once
  (`bluegoServiceCreateHandler` at `0x24940` of `libjcibds-xlator-bluego.so`, store of `3` at
  `0x24a30`).
- `BGSPP_ServiceConnect` (`0xb0d50`) starts an outgoing connection: the service must be idle, own a
  client part (else status 3), and the service type must be `0x400` (stack value for a serial
  port). It stores the remote address and queues the connect job (`0xae15c`).
- Connect job, client branch: `SDP_Query` (call at `0xae4fc`), then `RF_OpenClientChannel`
  (call at `0xae69c`) on the RFCOMM channel the query returned. The stock `bds` uses the same
  path for every serial-port service; its connect command is the generic service connect
  (`BDS_MethodConnect`, command `0x1d`) with the service id of the `serialPort` entry. Inside
  `bds` the serial-port service type is `0x4000` (assertion in `bds_bluegoserialport.c`); inside
  the stack it is `0x400`.
- Data path: `bds` opens a pseudo terminal per serial-port instance (`COMMON_IO_Pty_*`, a reader
  thread `ptyReadThread`, log line `PTY: %s`; it starts `/jci/startdevcpty` if the open fails).
  Bytes written to the terminal go to `BLUEGO_ServiceDataSend`; received bytes are written to
  the terminal (translator command `0x80` and event `0x81`).
- Configuration limits: one `serialPort` element carries `id`, `name`, `noOfInstances`, `enabled`,
  `critical`, `uuidServer`, `uuidClient` and `writeDelay`. Each UUID is 16 bytes (32 hex digits);
  a missing UUID is accepted (`BDS_SerialPortConfiguration_Add`, `0x10e40`: size byte `0` or `0x10`
  allowed). The loader rejects the file when the number of `serialPort` elements exceeds 20
  (`Serial port count exceeds the max limit`, compare against `0x13` at `0xb3a8` of
  `libjcibds.so`). Stock has 7 elements (12 instances: Wireless iAP has 6).
- `BdsConfiguration.xml` is read from `/jci/bds/` and copied to `/tmp/BdsConfiguration.xml`; a
  `serialPort` element therefore has to exist in the read-only file before the service starts.
  The stock UUIDs are application-specific 128-bit values, none of them is the Serial Port
  Profile UUID.
- No other stock binary connects an outgoing serial port to an arbitrary device. The consumers
  are the drive-log transfer (`jciVdtcon`, see [[Drive Record app (vdt)]]) and phone applications
  that connect to the unit.

#### Lost serial port blocks pairing (observed on a unit)

When a phone leaves while `bds` connects a serial port of it (the wireless accessory channel of an iPhone),
the port can get lost:

- The link handler of the module (`bgspp_StackHandler`) sets the port to idle on link event 6 and reports
  nothing. For an idle port, `BGSPP_ServiceDisconnect` returns 1, also without an event.
- `bds` logs `The "Connect" (1) command timed out for the "SerialPort" (16384) service` after 20 seconds and
  still counts the service as connecting.
- **Add New Device** first disconnects every service. The device manager then stays in `Disconnecting` for 60
  seconds, ends with `NoPairDisconnectFail`, and the unit never becomes discoverable. A retry ends the same way.
- A restart of the unit clears the state. It depends on the moment of the link loss: in another attempt
  the same steps took one second.

#### SDP client

- The stack has a full SDP client and server (`SDP_Query`, `SDP_ParseAttributes`,
  `SdpClientStartQuery`, `SDP_AddRecord`, `SDP_SetOnlyServiceUUID`, UUID matching across 16, 32
  and 128 bit forms in `SdpUuidCmp` / `SdpPromoteUUIDto32`). `SDP_Query` is also called by the
  hands-free, audio, remote-control, OBEX, PAN and device-id code.
- The serial-port client searches with a service search pattern chosen by the service's client
  UUID:
  - no client UUID: the fixed pattern at `0x1a06e0`, `35 09 19 01 00 19 00 03 19 11 01`
    (L2CAP `0x0100`, RFCOMM `0x0003`, Serial Port `0x1101`), maximum 100 attribute bytes
    (`00 64`), attribute list `35 03 09 00 04` (ProtocolDescriptorList, which holds the RFCOMM
    channel);
  - client UUID present: `35 <length>` followed by that UUID as a data element and the same seven
    tail bytes (`00 64 35 03 09 00 04`, source `0x1a0784`), built in `BGSPP_ServiceCreate`
    (`0xb01c0`–`0xb0250`).
- A serial-port service without a client UUID therefore asks for Serial Port `0x1101`. A
  128-bit client UUID `00001101-0000-1000-8000-00805F9B34FB` names the same service in the
  Bluetooth base form; whether a given remote SDP server matches the 128-bit form against its
  16-bit record was not checked.

#### Pairing a device that is not a phone

- Pairing is done by the pairing agent `svcjcipa.so` (SM service `jciPA`, D-Bus `com.jci.pa`),
  not by `bds` alone. Its states are `paLegacyPairState` and `paNumericCompState`. It starts an
  inquiry or the visible mode with `BDS_MethodDevicePair` (command `0x08`, 48 bytes), pairs with a
  found device with `BDS_MethodDevicePairInquiry` (command `0x0b`, 52 bytes), sends a legacy PIN
  with `BDS_MethodDeviceSetPin` (command `0x10`, 28 bytes: header and a 16-byte PIN) and answers
  numeric comparison with `BDS_MethodDeviceAuthConfirm`.
- Settings `/jci/settings/configurations/blm_pa-system.xml` (node `pa`):

  | Key | Value |
  |---|---|
  | `paIsRandomPinCodeUsed` | `false` |
  | `paPinCodeDigits` | `0000` (fixed legacy PIN; log line `Using default Pin code`) |
  | `paFilterClass` | `6291968` = `0x600200` |
  | `paInquiryScanTimeout` | `1500` |
  | `paPairTimeout` | `180000` |
  | `paMaxInquiredDevices` / `paMaxPairedDevices` | `15` / `7` |
  | `paInvalidPinRetryCount` | `3` |

- `paFilterClass` is passed as the class filter of the inquiry. `0x600200` is major class Phone
  (`0x200`) with the Audio and Telephony service-class bits (`0x200000`, `0x400000`). A device
  with another class of device (for example an OBD-II adapter) is therefore not offered in the
  pairing list. The match rule itself was not traced.

- Remote device object of `libbluego.so` (`0x230` bytes, array searched by
  `ME_FindRemoteDeviceP(addr)`): address at `0x13`, role of the unit at `0x1a`, class of device
  at `0x94`. `MeHandleLinkConnectReq` (`0x122444`) fills the class from bytes 6–8 of the HCI
  Connection Request event, so it is known for a link the remote device opened. Whether a link the
  unit opens gets a class there was not checked.

#### Pairing agent interface (static analysis)

Object `/com/jci/pa`, interface `com.jci.pa`, HMI bus. Methods return `i` at once and post a message
to the state machine; results are signals.

| Method | Argument | Effect |
|---|---|---|
| `StartPair` | `u` | `1` active search, `2` passive (what the HMI uses: unit visible) |
| `AbortPair` | `u` | `0` abort the pairing, `1` cancel the inquiry |
| `PairToSelectedDevice` | `(ay)` | 6 address bytes, in the order of `SearchedDeviceListResp`; during an inquiry the inquiry is cancelled first. Broken: the address is read from the wrong place, see "Page timeout during pairing" |
| `GetPairingPinCode` | none | answered by `PairingPinCodeResp` `(ay)` |
| `SetPairingPinCode` | `(ay)` | at most 4 bytes are used |

- `StartPair` first disconnects all connected devices (`PA_SendDisconnectAllToBds`). It refuses when the
  maximum number of paired devices is reached and in some Android Auto and CarPlay states.
- `SearchedDeviceListResp` carries `u` count, `u` index, `u` class, `(ay)` address (most significant
  byte first), `(ay)` name. The class is `1` when the class of device has bit `0x200000`, `2` for bit
  `0x400000`, else `-1`.
- `PairingStatusResp` is one 276-byte block: status at 4, error at 8.

| Status | Meaning |
|---|---|
| 1 / 2 / 3 | active pairing / passive pairing / search started |
| 4 / 6 | legacy PIN / numeric comparison |
| 7 / 8 | search cancelled / search complete |
| 9 | finished, error `0` = paired |
| 10 | failed; errors include `2` cancelled, `0xb` not ready, `0xc` too many devices |

- The HMI pairing module ignores `SearchedDeviceListResp` and the search statuses, so a search started
  by another client opens no window. Statuses 2, 4, 6, 9 and 10 do raise HMI events.
- `PairToSelectedDevice` is accepted only during a search or right after it (status 3 to 8). In the idle
  state it has no effect.
- `AbortPair(1)` during a search gives status 7, then 8. The service then stays in its search state, with
  the phones disconnected, until `AbortPair(0)`, which gives status 10 error 2, also from the idle state.
- While the phones are being disconnected before a search, `AbortPair(1)`, a passive start and a second
  `StartPair` have no effect.
- A passive start during a search ends the search and gives status 2, not status 8. An `AbortPair(0)`
  sent after that ends the visible mode.
- After a failed pairing (status 10, error other than 2) the service stays in the pairing state until
  `AbortPair(0)`. The HMI sends it for errors 5, 6, 7 and 10.
- `SetPairingPinCode` is confirmed by a `PairingPinCodeResp` with the new PIN. The PIN is one setting for
  all pairings and is kept over a restart.

#### Active inquiry from the shell (observed on a unit)

- The stock test client `/jci/pa/testapp_pa` drives `jciPA` from a menu on standard input. It
  needs `LD_LIBRARY_PATH=/jci/lib:/jci/pa` and the bus variables of the services
  (`JCI_SERVICE_BUS=unix:path=/tmp/dbus_service_socket`,
  `JCI_HMI_BUS=unix:path=/tmp/dbus_hmi_socket`); without them it prints
  `Failed to connect by using JCIDBUS connection object!`. Its output is fully buffered when
  standard output is not a terminal, so results appear only when it exits.
- Menu items used: `1` START_ACTIVE_PAIR (inquiry, about 10 s), `3` SELECT_DEVICE_TO_PAIR
  (prompts for the address as 12 hex digits without colons), `5` ABORT_INQUIRY, `10`
  VIEW_SEARCHED_DEVICE_LIST, `x` exit. The `com.jci.pa` interface (`StartPair`,
  `PairToSelectedDevice`, `RequestSearchDeviceList`, ...) is on the HMI bus; the object on the
  service bus has no interface.
- The inquiry runs with `useCodFilter=TRUE codFilter=0x600200 codFilterDontCare=0x200`. An
  OBD-II adapter (classic Bluetooth, name `OBDII`) was still listed, with device class `-1`
  in `SearchedDeviceListResp` and `0` in `RequestedSearchListResp`: a device whose class of
  device is not known passes the filter.
- Pairing to that adapter failed twice with `bgmgr_PairingComplete ... errCode: 0x04` (HCI
  Page Timeout) about 5 s after `BLUEGO_Authenticate`: the adapter did not answer the page, so
  no PIN exchange took place. PA then reports `Pairing Status 10`, `Pairing Error 6`, followed
  by `Error 2` after the abort. Nothing is stored on a failed pairing.
- `GET PINCODE` (menu item `11`) returned another value on a unit whose settings file holds
  `paPinCodeDigits` `0000`: the PIN in use is not necessarily the file value. `SET PINCODE`
  (item `12`) rejected piped input with `ERROR : Pincode should contain exactly 4 digits !`
  and left the PIN unchanged.
- The stack side of legacy pairing: `BTEVENT_PIN_REQ` is answered with the PIN given by
  `BDS_MethodDeviceSetPin` (`Sending legacy PIN response`), or with the fixed PIN
  (`Fixed legacy PIN code, using: %s`); a second request while another pairing runs is refused.
  Secure Simple Pairing is on (`enableSsp="True"`, `ioCap="DISPLAY_YES_NO"`): a remote device
  that uses SSP with no input and no output is paired as Just Works
  (`Not in pairing mode, this is a just works pairing`); a Just Works request with no pairing in
  progress, or an incoming PIN request on a bond request, is denied
  (`BTEVENT_BOND_REQ PIN code request is always denied`).
- The HMI pairing app (`libjciuiabtpairing.so`) has legacy-PIN screens
  (`UIA_BTPAIRING_LegacyPairing`, `4DigitLegacyPairingCode`, `InvalidLegacyPIN`) and sets the
  PIN through the pairing agent (`PA_SetPairingPinCode`, `PA_GetPairingPinCode`).
- A paired device needs no hands-free or audio service. After pairing, the connection code in
  `jciBCA` (`bca_*` states) only acts on devices it has a service for; a device with no
  hands-free or audio record is just a stored pairing.
- Link keys: the stack keeps them in its device database (`bgdb.c`: `bgdb.devicelist`,
  `bgdb.corelist`; log lines `Saving link key`, `Link Key Deleted on Authentication Lost`) and
  hands them to the translator's write callbacks (`BGDB_Register`, `BGDB_Delete`). The persistent
  copy is in the device-manager store (`/data/devmgr/device<N>.trfs`, see above); which field of
  the record holds the key was not checked. The pairing limit is 7 devices
  (`paMaxPairedDevices`).

#### Bluetooth LE

- Stack: no GATT, ATT or Security Manager code. `libbluego.so` has no ATT opcode handling and no
  LE link type other than the assertion `remDev->type == BRDT_BR_EDR`.
- The blueGO API names an LE service type (`BLUEGO_SERVICE_LOW_ENERGY`, value `0x10000`) and
  exports `BLUEGO_LeScanStart`, `BLUEGO_LeScanStop`, `BLUEGO_LeDiscoverServices`,
  `BLUEGO_LeGetGattServiceUuid`, `BLUEGO_LeGetGattServiceIdx`, `BLUEGO_LeGetCharacteristicUuid`,
  `BLUEGO_LeGetCharacteristicIdx`, `BLUEGO_LeGetDescriptorUuid`, `BLUEGO_LeGetDescriptorIdx`,
  `BLUEGO_LeReadCharacteristicValue`, `BLUEGO_LeWriteCharacteristicValue`,
  `BLUEGO_LeWriteCharacteristicNotify`, `BLUEGO_LeReadDescriptorValue` and
  `BLUEGO_LeWriteDescriptorValue`. They are stubs in this build: `BLUEGO_LeScanStart`
  (`0xbb800`) and `BLUEGO_LeScanStop` (`0xbb808`) are `mov r0, #4; bx lr`; the others validate
  the service handle against `0x10000` and return `4` (or `0xc` for another type). No translator
  or other stock binary calls them.
- HCI layer: the Blue SDK tables name all Bluetooth 4.0 LE commands (`HCC_LE_SET_SCAN_PARMS`,
  `HCC_LE_SET_SCAN_ENABLE`, `HCC_LE_CREATE_CONNECTION`, `HCC_READ_LE_HOST_SUPPORTED`,
  `HCC_WRITE_LE_HOST_SUPPORTED`, and the rest) and LE events (`HCE_LE_META_EVENT`,
  `HCE_LE_ADVERT_REPORT`, `HCE_LE_CONNECT_COMPLETE`). `HciProcessEvent` logs
  `LE Read Buffer Size Complete: leTxPktLen=%d, leTxPkts=%d`, `LE Host Supported Complete` and
  `ACL Completed Pkts: le=%d, acl=%d`. These are the generic SDK tables; no code that starts an LE
  scan or connection was found.
- Exported helpers that reach the controller: `ME_SendHciCommand`, `ME_SendHciCommandAsync`,
  `ME_SendHciCommandSync`, `ME_SendHciCommandVendorSpecific`, `ME_GetBtFeatures`,
  `ME_GetBtVersionInfo`, `ME_GetHciSupportedCommands`, `ME_CheckRadioFeature`,
  `L2Cap_AllocFixedChannel`, `L2Cap_SendFixedChannelWithIdent`. A client could issue LE HCI
  commands through them, but it would need its own LE connection handling, ATT and (for
  encrypted links) SMP.
- Controller: WL128x with ROM 6.0.15 and the script `TI128x_INIT.bts` (see above). No public
  datasheet exists, and the controller's LE capability was not established from the image. The
  transport is owned by `bds` (`/dev/ttymxc3`); a second HCI user cannot share it.
- `BdsConfiguration.xml` has no LE or GATT setting. The string `Dual mode` in `libbluego.so` is
  the A2DP SBC channel mode.

#### Page timeout during pairing

- A pairing attempt that ends with `bgmgr_PairingComplete ... errCode: 0x04` is HCI status Page
  Timeout: the remote device did not answer the page, so no PIN exchange took place.
- The stack writes the HCI page timeout itself. Two sites in the manager code of `libbluego.so`
  (`0x8e77c` and `0x8ee80`) build a Write_Page_Timeout command (opcode `0x0c18`) with the
  parameter bytes `00 20`, which is `0x2000` slots, about 5.12 s (the Bluetooth default). The
  completion is logged as `Page timeout set for inquiry` (`0x919c4`). The radio-parameter task
  (`HandleCompleteTaskRadioParms`, `0x11ca20`) reads and re-writes the same value during radio
  initialisation. No configuration key or `BdsConfiguration.xml` attribute changes it.
- A longer timeout is only reachable by issuing Write_Page_Timeout through the exported
  `ME_SendHciCommand` family before the link is created; the HCI maximum is `0xFFFF` slots, about
  40.9 s. The raw-HCI translator `libjcibds-xlator-rawhci.so` is not an alternative: it is a
  replacement for the stack translator (baseband calls, device-under-test mode), with no
  page-timeout call, and `BdsConfiguration.xml` enables only the `bluego` translator.
- Observed cause of `errCode: 0x04` with the pairing test client: the page goes to a wrong
  address. In two attempts with an adapter that the inquiry listed correctly, the log
  line `BLUEGO_Authenticate ... address[...]` showed `xx:xx:06:00:00:00` and
  `xx:xx:05:00:00:00`: four varying bytes that look like a process pointer, then zeros, and
  `bds` logged `Remote Device with Device address XX:XX:05:00:00:00 in not present in the
  remote list` (log wording as printed). The remote answers no page for a device that does not exist, hence the timeout
  about 5 s later. The address is damaged before it reaches `bds`: the pairing agent's handler
  for `PairToSelectedDevice` (argument type `(ay)`) copies 6 bytes from the received argument
  structure instead of from the byte array it points to, while the test client passes a
  structure of the form {count 6, pointer to the 6 bytes}. This holds for every caller:
  the D-Bus skeleton unpacks `(ay)` into a cell with a pointer to the bytes and a cell with the
  length, and passes the addresses of both. `SetPairingPinCode` follows the pointer; the handler of
  `PairToSelectedDevice` (`0x21acc`) copies 6 bytes from the pointer cell itself. The method
  can therefore not pair a chosen device in this firmware. The HMI does not use it.
- The BDS test client `/jci/bds/bdsdbustest` (menu on standard input, uses the same bus
  variables) drives pairing at the `bds` layer. Its main menu: `4` Device signal (submenu with
  `6` PAIR, `8` PAIR_ABORT, `9` PAIR_INQUIRY, `14` SET_PIN), `5` inquiry table, `6` paired
  devices, `7` Quick pair (starts a passive, discoverable pairing at once), `11` Quick pair max
  pin. It prints `Using fixed PIN: 0000` at start; `-pin <4 digits>` sets the fixed legacy PIN
  (`Using fixed PIN: 1234`).
- Pairing an OBD-II adapter (classic Bluetooth, legacy PIN `1234`, class `0x001F00`) worked
  through this client, with the address taken from the inquiry table of `bds`:
  1. Start with `-pin 1234`. Menu `4` (Device signal), `6` (PAIR), `2` (Active = True), pairing
     timeout `15000`, inquiry timeout `4000` (ms), maximum devices `3`, service class `1`
     (any), `0` (end of list). Inquiry results arrive as `BDS_SIGOUT_DEVICE_INQUIRY_RESULT`.
  2. After about 9 s: `4`, `9` (PAIR_INQUIRY). The client prints `Discovered Devices:` and asks
     `Device:`; entering the list index starts pairing.
  3. The log shows `AuthMethod: Legacy PIN`, then `Pair State: Complete` for the adapter address
     and a new device id; the paired-device count rose by one.
  4. Cleanup in the same run: `4`, `1` (CANCEL_INQUIRY) and `4`, `8` (PAIR_ABORT); the state
     returns through `Aborted` to `Idle`.
  Keep the inquiry short: Wi-Fi and Bluetooth share one chip, and a long inquiry or a pairing
  state left running can drop the Wi-Fi link.

#### Pairing commands of the Bluetooth service (static analysis)

Commands go through `SendCommand` (see the wire format above). An address has 24 bytes: six in
reverse order, then the text `00:11:22:33:44:55` with a final zero. A PIN has 20 bytes: length, up to
16 characters, zeros.

| Command | Type | Length | Data after the 8-byte header |
|---|---|---|---|
| `BDS_MethodDeviceCancelInquiry` | `0x03` | 8 | none |
| `BDS_MethodDevicePair` | `0x08` | 48 | active, service class, pairing timeout, PIN, inquiry timeout, maximum devices |
| `BDS_MethodDevicePairAbort` | `0x0a` | 8 | none |
| `BDS_MethodDevicePairInquiry` | `0x0b` | 52 | address, PIN |
| `BDS_MethodDeviceSetPin` | `0x10` | 28 | PIN |
| `BDS_MethodDeviceWriteAll` | `0x13` | 8 | none; stores the device list |
| `BDS_MethodDeviceAuthConfirm` | `0x14` | 40 | accept (`1`/`0`), address, authentication method |

| Signal | Type | Data |
|---|---|---|
| `SignalDevicePair_cb` | `0x76` | address at 8, active at 32, state at 36, paired before at 40, device id at 44 |
| `SignalDeviceServiceDiscovery_cb` | `0x77` | address at 8, status at 32, device id at 36 |
| `SignalDeviceAuthenticate_cb` | `0x79` | address at 8, method at 32, pass key at 36 (length, digits), status at 56 |

- Pair states: 1 idle, 2 disconnecting, 3 pairing, 4 inquiry, 5 inquiry complete, 6 incoming,
  7 complete, 8 failed, 9 aborted, 10 expired, 11 invalid PIN, 12 not connected or not found, 13 device
  does not allow pairing. Authentication methods: 2 legacy PIN, 3 compare the pass key, 4 automatic,
  5 display, 6 type, 7 stored key.
- `BDS_MethodDevicePairInquiry` pairs with one device; it is not an inquiry. It is accepted in the
  idle state and during an inquiry (which is then stopped). The PIN in the command answers the legacy
  PIN request of that device. A command that does not fit the state returns status 104; 105 means
  in progress.
- After state 7 the service reads the services of the device, then sends the discovery signal. The
  pairing agent and the test client then send `BDS_MethodDeviceWriteAll`.
- The pairing agent `jciPA` in its idle state ignores the pairing signals of a pairing that another
  client started, with one exception: state 9 makes it send status 10 with error 6.

#### What an OBD-II adapter adds

The unit already receives vehicle speed, engine speed, accelerator position, accelerations, steering
angle, gear, odometer, fuel pulse and (expected) coolant and ambient temperature as D-Bus signals
(see [[Vehicle Data (VBS)]]). An adapter would add what the vehicle's diagnostic request/response
service returns and the unit's gateway does not forward: fuel level, calculated load, intake air
and mass air flow, fuel trims, oxygen sensors, diagnostic trouble codes and freeze frames.

#### Serial port service without UUIDs (observed on a unit)

A `serialPort` element without `uuidServer` and `uuidClient` is accepted by the configuration
parser: only attributes that are present are read, and the unit's UUID buffers stay zeroed. The
service list of the test client then shows the new service (id 15 was free; the configuration
loader allows up to 19 serial port elements). The stack creates every serial port service with the
server and client roles, so the unit also advertises a generic serial port record.

Connecting the service to a paired classic-Bluetooth OBD-II adapter (ELM327 compatible, legacy PIN
pairing) with the test client (`BDS_SIGIN_CONNECT`, device id and service id) behaves as follows:

- The ACL link comes up and the remote features are read, so the adapter is reachable.
- About three seconds after the request the service reports `Not Supported (108)`, the service
  state goes `Connecting` to `Disconnected`, no RFCOMM channel opens and no pseudo-terminal is
  created. The ACL link is dropped by the unit later.
- Status 108 is the translator's value for stack status 4. In the stack's serial port code, a
  failure after the SDP query (parse error, or a result that is not exactly one attribute holding
  a one-byte channel number) ends in the same "connect failed" event (type 4).

The same adapter accepts a serial port connection from an Android phone and answers `ATI` with
`ELM327 v1.5`, so its serial port service works. The failure is in the unit's service search:

- The failed attempt logs `Evt:8,Serv:1024,Fn:10`. This matches the event the stack sends when the
  SDP query fails or its result cannot be used, before any RFCOMM channel is opened.
- With no UUIDs the stack sends its default query: service search pattern L2CAP (0x0100), RFCOMM
  (0x0003) and Serial Port (0x1101) together, attribute ProtocolDescriptorList (0x0004).
- With UUIDs the pattern holds only the `uuidClient` value, in 128-bit form.
- `bds` reads `uuidClient` only when `uuidServer` is also set. An element with `uuidClient` alone
  behaves like one with no UUIDs.

With `uuidServer` and `uuidClient` both set to the 128-bit Serial Port UUID
(`0000110100001000800000805F9B34FB`), the same adapter connects:

- The service goes `Connecting` to `Pass Thru` about one second after the request, with
  `Evt:7,Serv:1024,Fn:10`.
- `bds` creates the pseudo-terminal `/dev/pts/0` in raw mode (`The PTY name is:` in the log). A
  program opens it and exchanges bytes with the adapter.
- After a disconnect request the service returns to `Disconnected` and the pseudo-terminal is removed.
- A program that is a session leader without a terminal must open it with `O_NOCTTY`. Otherwise it
  becomes the controlling terminal and the program gets a hang-up signal when the link closes.

Exchange over the pseudo-terminal, ignition on and engine off:

| Command | Answer |
|---|---|
| `ATZ` | `ELM327 v1.5` |
| `ATSP0` | `OK` |
| `0100` | `41 00 FE 3F A8 13` |
| `ATDP` | `AUTO, ISO 15765-4 (CAN 11/500)` |
| `010C` | `41 0C 00 00` (0 rpm) |

Before `ATSP0` was sent, `010C` returned `NO DATA` with the ignition on.

The adapter's SDP response was not captured, so why the default three-UUID query fails with it is
not known. After pairing, the unit also tries Handsfree and Audio Sink on the adapter; they fail with
108 and 103, and the unit stops after two attempts each.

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
- Does `ifconfig wlan0 down` and `up` restore Wi-Fi after a firmware hang that the driver recovery
  did not cure? See Firmware hangs.
- Why did the NVS test fail? A repeat needs a connection that does not go through `wlan0` and a
  log on persistent storage.
