---
tags: [cmu150, navigation, igo, nng, sd-card]
---

# Navigation SD and iGO

How the navigation SD card is detected and mounted, and where the map licensing decision is made.

## Overview

- `svcjcinavi.so` detects the internal SD slot by the USB ID of the built-in USB-SD bridge
  (`0424:4040`), mounts the card and checks the map database version.
- It contains no per-card authenticity check. The licensing decision comes from the NNG (iGO)
  navigation engine, and `svcjcinavi.so` only relays it.
- Any card in the internal slot passes detection. An external USB card reader has a different USB ID
  and is rejected.

Related: [[Custom Apps (HMI)]], [[SM Service Graph]], [[GPS (LDS)]].

## Reference

### Services

| SM service | Binary | Notes |
|---|---|---|
| `jcinavi` | `jci_service`, `/jci/navi/svcjcinavi.so` | `reset_board="yes"`; depends on `stage_navi`; launches and restarts `NNG` |
| `NNG` | `/data/navi/jci-linux_imx6_volans-release` | the iGO engine; `affinity_mask="0x02"` |

`stage_navi.sh` is an 11-byte stub (`#!/bin/sh`), linked from `bin` to `scripts`, with no logic.
The whole check is native, in `svcjcinavi.so` and the NNG engine.

### What `svcjcinavi.so` does

| Function | Behaviour |
|---|---|
| `isExpectedNaviDevice()` | walks the udev parents and compares `idVendor` and `idProduct` with fixed values. The only two 4-hex tokens in the binary are `0424` and `4040`: VID:PID `0424:4040` = SMSC/Microchip, the internal USB-SD bridge chip, not a card controller. The check identifies the internal slot, not the card. |
| `startNaviSDCheck()` | enumerates block devices through udev, picks the partition behind the bridge, calls `mountSDAndStartNavi()`. `thWatchMount()` does the same on hotplug (udev monitor). No card → `navi_PostEvent(4)`. |
| `mountSDAndStartNavi()` | mounts partition 1 at `/mnt/sd_nav` (vfat); if a second partition exists, mounts it at `/mnt/sd_nav2`. Otherwise logs "There is no 2nd partition on the SD-card, so … will not be mounted." |
| `ChangeLinkIfNeccessary()` | checks a file's content ("contents of the file is what it should be / different…", "%d bytes were read … instead of expected %d"). This selects the region variant (EU `/jci/nng/` or Taiwan `/jci/nng_twn/`); it is not a card check. |
| `getMapVersionNumber`, `NAVI_ComplyToDbVersion` | parse `/content/DbVersion.zip` with its own ZIP reader (`ReadEOCD`, `CDFH`, `LFH`): map database version compatibility |
| `NNG2NAVI_SDCardSeemsOK_Handler` | → `navi_PostEvent(5)` |
| `NNG2NAVI_SDCardProblem_Handler(…, problemType, restartInfo)` | posts error events 9, 10 or 11 and may call `executeSystemCommand(...)` |

The two handlers receive messages from the NNG engine (`/com/jci/navi2NNG`, `/com/NNG/Api/*`).

### Licensing decision

- The map content and license verdict (`SDCardSeemsOK` or `SDCardProblem` / `LICENSE_PROBLEM`) comes
  from the iGO engine (`/data/navi/jci-linux_imx6_volans-release`), which reads the map content and
  the `.lyc` files on the card.
- The `.lyc` file next to the engine,
  `/jci/nng/license_EU/Visteon_Mazda_UK_TMC_TrafficMaster.lyc`, is a TMC traffic license, not the map
  license.

### Traffic sources

The engine takes traffic from the tuner, from satellite radio and from the internet. The SKU, the license
and the hardware decide which ones apply.

| Source | Path into the engine |
|---|---|
| RDS-TMC (radio) | D-Bus `com.jci.tds` and `com.jci.vbs.navi.tmc` (`NNGTMCApi-DBUS.xml`) |
| VICS (Japan) | D-Bus `com.jci.traffic` (`NNGVICSApi-DBUS.xml`) |
| SiriusXM Apogee (North America) | D-Bus `com.jci.nng_sxms` (`sxms_nng_dbus_introspection.xml`) |
| Online traffic | HTTP to the NNG (Naviextras) servers, UX plugin `ux/online_tmc.zip` |

#### Online traffic

Settings are in `project_config/jci_mazda.ini` inside `/jci/nng/data.zip`:

| Section, key | Value |
|---|---|
| `[naviextras] boot_service_address` | `http://zippy.demoa.jci.naviextras.com/services/index/rest` |
| `[naviextras] boot_service_address_prod` | `http://zippy.naviextras.com/services/index/rest` |
| `[tmc-http] servers_source` | `bingo` |
| `[tmc-http] servers[0].url` | `http://htmc.naviextras.com/services/tmclite/data/nng-igo-tmc-jci/0/` |
| `[tmc-http] profile_name`, `profile_version` | `nng-igo-tmc-jci`, `2` |
| `[tmc-http] start` | `0` |
| `[activation_manager] activate_http_traffic` | `0`; the key name does not occur as a string in the engine binary |

- "Bingo" is the engine's name for the NNG web service protocol. The boot address is a service
  catalogue (`BOOT_CATALOG_FETCHER`). The traffic service is `tmclite` (`BINGO_TMCLITE_V1`, operations
  settings, list cells and download; internal URL `bingo://online-traffic/stuff`).
- Data is delivered per map cell. A cell carries TMC events (country code, location table, location,
  extent, direction) and TPEG data. A UDP transport also exists in the code (`udp.host`, `udp.port`).
- The engine downloads only with an online traffic license and a network connection. Its log line is
  `can't download, has_online_tmc_lic=%d, has_net=%d, dl_on_wifi_only=%d, net_using_wifi=%d`.
- The device registers with the NNG service (`BINGO_REGISTER_V1`), which also delivers licenses.
  Requests carry device credentials.
- The menu row "Online Traffic" is visible when the plugin's HTTP source exists and
  `network.supported` is set. The network state comes from `svcjcinavi.so` over D-Bus
  (`SetNetworkConnectionStatus`: 0 = available, 1 = not available).
- The Hong Kong and Macau SKU sets `[tmc-http] enabled=0`. The EU SKU file does not change this section.
- The firmware does not name the company that supplies the traffic data. The provider name and icon
  come from the server (`services.tmclite.provider_text`, `provider_icon`).

Server state on 2026-12-26: `zippy.naviextras.com` has a DNS address and answers HTTP. A plain GET of
`/services/index/rest` returns 404 from the application server, and a plain GET of the `tmclite` data
path redirects to `robots.txt`. `htmc.naviextras.com` and `zippy.demoa.jci.naviextras.com` have no
address record.

### Read speed of the internal slot

The bridge enumerates as a USB 2.0 high-speed mass-storage device (`sda`, model string
`Ultra HS-COMBO`, `read_ahead_kb` 128). Cold-cache reads from a vfat card with the HMI running
(busybox `dd`, timed with `/proc/uptime`):

| Access | Result |
|---|---|
| Sequential, `bs=1M` and `bs=128k`, 64–96 MB | about 15.7 MB/s, the same in both runs |
| Random, 4 KiB per read | about 2.8 ms per read (dd process overhead subtracted) |
| Random, 64 KiB per read | about 6.7 ms per read, about 9.5 MB/s |

Sequential throughput is in the range of an SD card in High Speed mode behind a USB 2.0 bridge;
a faster (UHS) card is not expected to read much faster in this slot.

### Read pattern on the card

The cost of a read from the card is mostly per request, not per byte (see the random-read times
above). Measured with an application that reads map files from the card at random offsets
(cold cache, HMI running):

- **stdio buffering.** `stat` on a vfat file reports `st_blksize` 16 KiB (the cluster size), so a
  `FILE *` reader fills a 16 KiB buffer on every miss. Small random reads (1 KiB) through stdio
  turned 17 MB of requested data into about 260 MB read from the card. With the stream set to
  unbuffered (`setvbuf(f, NULL, _IONBF, 0)`) the same workload read 249–268 MB instead of
  358–422 MB in total and finished about 8 % faster.
- **Memory-mapped files.** A page fault on a mapped file reads `read_ahead_kb` (128 KiB).
  `madvise(MADV_RANDOM)` on the mappings cut the bytes read but tripled the number of requests,
  and the workload got slower. `MADV_WILLNEED` on large mappings reads data that is never used.
- **Page cache.** With about 210 MB free under the HMI, a second identical run read the same
  amount from the card again; a working set of a few hundred MB does not stay cached.

## HMI without a stock navigation card

- **NAV key.** The commander's NAV key goes from the input path to MMUI directly. It does not pass
  through the GUI's `framework.sendEventToMmui`, unlike Home → Navigation (`system` /
  `SelectNavigation`). The MMUI system UIA handles the hardkey. While Android Auto or CarPlay
  turn-by-turn is active, the key goes to that projection. Otherwise MMUI raises
  `Global.IntentNavi` to the `emnavi` UIA (`libjciuiaemnavi.so`). With no valid stock navigation
  card, it logs "The Navigation is not available.Entering the Compass..." and opens the `emnavi`
  app in context `Compass` (`/jci/gui/apps/emnavi`, template `CompassTmplt`). The GUI sees only
  that context change.
- **Card notices.** The `emnavi` GUI app shows the nav-card notices from the MMUI message
  `TimedSbn_SDCardStatus`. Its `payload.status` is `Inserted`, `Removed` or `Invalid`.
  `_TimedSbnMsgHandler` passes each one to `framework.common.startTimedSbn("emnavi", "emnaviSDCardSbn", ...)`
  with `text1Id` `SDCradInserted`, `SDCradRemoved` or `SDCardInvalid` ("Invalid SD Card").
  A card in the nav slot without stock map data gives `Invalid`.
- **App instance.** The GUI framework creates an app in `GuiFramework.prototype._initApp(uiaId)`
  (`new window[uiaId + "App"](uiaId)`, then `appInit()`, then stored in `_appInstances[uiaId]`).
  `emnaviApp.appInit` builds `this._contextTable` and `this._messageTable` with bound handlers.
  `BaseApp` reads `_contextTable[ctxtId]` again at each step of a transition (template name,
  `readyFunction`, context in/out functions), so an entry replaced after `appInit` takes effect
  on the next transition. The common template `NoCtrlTmplt` (no controls) is a valid empty
  replacement; the system app uses it for its logo animations.
- **Compass refresh.** Location updates call `_populateCompass` while the current context is
  `Compass`. It writes to `_currentContextTemplate.compassCtrl` without a check, so it throws if
  the template has no compass control.
- **Home.** The status bar's Home button sends `common` / `Global.IntentHome`. Home is the
  `system` app, context `Home`.

## Verified on

Stock rootfs of firmware `cmu150_EU_74.00.324A` (static analysis). Read speed: measured on a unit
with that firmware, vfat card.

## Open questions

- How the iGO engine validates the map content and `.lyc` files (for example, whether they are
  signed).
- Which of the two boot service addresses the engine uses, and whether the service still issues online
  traffic licenses and data to this device type.
