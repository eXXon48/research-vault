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
| VICS (Japan) | FM and DSRC data go to `JVMM`; tuner frequency acknowledgement over D-Bus `com.jci.traffic` (`NNGVICSApi-DBUS.xml`) |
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

#### RDS-TMC

- `jciTds` (`/jci/tds/svcjcitds.so`) opens the serial port `/dev/ttymxc4`. It broadcasts TMC messages
  as the D-Bus signal `com.jci.tds.TMC8A`, object `/com/jci/tds`, service bus
  `unix:path=/tmp/dbus_service_socket`. The arguments are the four 16-bit blocks of the RDS group (`qqqq`).
- The signal carries undecoded data. The engine does the ALERT-C decoding, the location table lookup and
  the TMC decryption (`TMCDECRYPTER`, `SVK_TABLE`).
- Station control is separate from the data. The engine emits the signals `TMCServiceListRequest` and
  `TMCSelectionRequest` (`com.NNG.Api.Server.TMCTuner`). `svcjcitraffic.so` receives them and calls the
  VBS navigation module, or queues them until the tuner is connected.

| Member on `/com/jci/vbs/navi` | Interface | Signature |
|---|---|---|
| method `TMCServiceListReq` | `com.jci.vbs.navi` | in `y`, out `y` |
| method `TMCSelectReq` | `com.jci.vbs.navi` | in `(yyyyy)`: operation (1 stop, 2 start; see below), search mode (0 automatic), country code, location table number, service identifier; out `y` |
| signal `ServiceListResponse` | `com.jci.vbs.navi.tmc` | `(yayayayayay)`: station count, then arrays of geographical scope, country code, location table number, service identifier, quality (up to 14 providers) |
| signal `ResponseToTMCSelection` | `com.jci.vbs.navi.tmc` | `yyyyyyy`: operation, search mode, country code, location table number, service identifier, quality (0-100), reception status (0 OK, 1 pending, 2 not OK) |

Observed on an EU unit without a stock navigation engine running (Germany, FM source on 88.9 MHz, BR):

- `TMCServiceListReq` with argument 1 returned 16. `ServiceListResponse` followed with one provider:
  scope `0x06`, country `0x0d` (13), location table 1, service identifier 15, quality 80.
- Before the request, 75 s of bus signals contained no `TMC8A` and no message on `com.jci.vbs.navi.tmc`.
  After it, `ResponseToTMCSelection` with all fields 0 and status 2 repeated every few seconds.
- `TMCSelectReq` with operation 1 did not start reception; every answer was operation 0, status 2. The
  interface text gives 0 for stop and 1 for start, but `svcjcitraffic.so`
  (`traffic_if_NNG_TMC_SelectionReq_cb`) adds 1 to the engine's value before it calls the method.
- With operation 2, search mode 0, country 13, table 1, service 15 the answer was `1, 0, 13, 1, 15, 80, 1`
  (pending), then the same with status 0 (OK). `TMC8A` started at once: 80 groups in about 70 s, block 1
  `0xD315`, groups repeated up to three times, valid ALERT-C with German locations. No stock navigation
  engine and no licence was involved. Operation 1 stopped it. The answers keep 0 for stop and 1 for start.
- `dbus-send` can send `TMCServiceListReq`. It cannot send `TMCSelectReq`, because it has no struct type.

Engine side (class `TMC_TUNER_INTERFACE_JCI`):

- The provider list is requested from a timer (`OnTimerProviderListRequest`). A station is selected when
  the provider selection changes (`TMC_PROVIDER_SELECTION_STATE_CHANGED_EVENT`, `SetActiveProvider`).
  `SetActiveProvider` sends `TMCSelectionRequest` with operation 1, search mode 0 (both constant), country,
  table and service identifier. It does not name a station or a frequency.
- The location table is map content under `/content/` on the navigation card (log strings
  `using tmc content /content/%s`, `need tmc content for tmc-loc-filter`, `no tmc content for cc=%u, ltn=%u`).

#### HD Radio traffic images (North America)

- `svcjcitraffic.so` runs the station search (band scan, AF search, AM search) and commands the tuner.
- `svcjcitds.so` assembles the received files: a 3 x 3 grid of map tiles (`Tds_Stm_Signal_Tmt_11` to
  `Tmt_33`) and a map information file. The result is shown by the HMI app `hdtrafficimage`.
- The tuner has a sub-tuner: method `SubTunerControl_Request` and signal `HD_Tuner2_Status_Response` on
  `com.jci.vbs.radio`.

#### VICS (Japan)

- FM: `svcjcitds.so` reassembles the VICS frames and sends them to `JVMM` (`TDS_JVMM_SendVicsData`).
  The engine requests the frequency; `svcjcitraffic.so` tunes the VICS tuner and answers with
  `VICSFrequencyChangeAck` (frequency `d`, state `i`: 0 success, 1 failed).
- Roadside units: `JVMM` contains a DSRC stack (`DSRC_ASM_*`, `DSRC_MID_*`, including `VicsMain`, `IrMain`
  and ETC parts). The kernel module is `dsrc_acm.ko`.

#### SiriusXM Apogee (North America)

- `svcjcisxms.so` serves the engine directly, without `jciTds` or `svcjcitraffic.so`.
- The engine requests a collection for an area. The service returns linear flow, ramp flow and
  incident messages.

#### DAB

The D-Bus interface `com.jci.vbs.radio` has DAB members for tuning, ensemble and component lists, labels,
radio text, signal strength and announcements (TA). None carries packet or stream data. On a unit with
7 ensembles received (5C, 5D, 6A, 6C, 8C, 10C, 11D) the component table `Dab_components_list` in
`/tmp/radio_database` (SQLite) listed audio programmes only, no data services.

DAB messages from the tuner reach `VBS_RADIO_ReceiveHandler` in `libjcimod_radio.so`. The handler accepts:

- channel, mode, signal strength, link, band and announcement (TA) status;
- ensemble list and component list records;
- service labels (16 characters);
- radio text and DL Plus tags;
- diagnostic status.

A component record is a 7-byte header (status, character set, two 16-bit identifiers, one index) and a
16-character label. It has no field for the service type, so a data service could not be told from an
audio one. The handler has no case for data groups, packets or a raw stream. It logs a warning for any
other message; none appeared while DAB played.

That warning does not cover everything. One layer below, the receive function in `libjcimod_can.so` takes
the DAB list message with a sub-code: 1 ensemble list header, 2 ensemble record, 3 component list header,
4 component record, 5 label. Any other sub-code is dropped without a log entry. So a quiet log does not
prove that the tuner sends nothing else. `DAB_Command_Request` on the way out does not check its type byte;
the stock software uses 1 to 6.

The messages reach this module through `libjcivim_api.so` from `vim_app`, which reads the controller on
`/dev/spidev1.0`. The library has a client list (`VIMC_AddClient`) and an event call for all registered
clients (`IPCAPI_SendClientEventToRegisteredClients`), so a second listener is possible.

Tested on a unit with a second listener (2026-12-27): 130 s of DAB in ensemble 5D and 80 s in 11D, EId 10A5,
the ensemble listed as carrier of the free TPEG service. The DAB list message had only the sub-codes 1 to 5.
Every message number of the tuner has a handler in the stock software. No message carried traffic or other
data; the station lists contained radio stations only. During a list update the records came about 30 ms
apart with 6 to 8 bytes each. The controller may filter messages before this point; that is not visible here.

While DAB played BR24, the RDS radio text message (0x1BC) and the RDS status with PI D315 arrived too.
`/dev/ttymxc4` stayed silent; no TMC selection was sent during that test.

**TMC from FM works while DAB plays (tested 2026-12-27, Germany).** The source was a DAB station of ensemble
5D without an FM counterpart. `TMCServiceListReq` returned the same provider as with FM (country 13, table 1,
service 15, quality 80). After `TMCSelectReq` with operation 2 the tuner searched for up to 40 s (status 1),
then sent TMC groups of another FM station, PI D313. In four minutes 102 groups arrived, which gave 33
messages, 13 of them different and active, with text and coordinates. Every poll (10 s apart) showed DAB mode,
the same DAB station and signal strength 5. So the tuner box has a receiver for TMC that works next to DAB.
The rate was about 0.4 groups per second, against about 1.1 with FM as the source, and the status fell back to
1 (pending) a few times. Whether the DAB sound had gaps was not checked by ear.

**TMC reception by audio source (tested 2026-12-27, Germany).** The provider was the same every time (country
13, table 1, service 15). The tuner chooses the station; no request for that is known.

| Source | Station of the TMC groups | Quality, status | Groups |
|---|---|---|---|
| DAB | D313 (BAYERN 3) | 80, OK | 0.4 to 0.7 per second |
| AM, 531 kHz | D313 | 80, OK | about 1.1 per second |
| USB, a song playing | D313 | 80, OK | about 1.1 per second |
| FM, ENERGY 106.9 MHz (carries no service of this provider) | D313 | 80, OK | about 1 per second |
| FM, BAYERN 3 | D313 | 80, OK | about 1.3 per second |
| FM, BAYERN 1 88.9 MHz (PI D311), weak | D311 | 69 to 75, mostly pending | 27 in eight minutes |

Bluetooth, Android Auto and CarPlay were not tested (no phone connected).

If the FM station that plays carries the service, the tuner takes the groups from it. It keeps a weak one: at
quality 71 to 75 it stayed for minutes. Once the quality fell to 69, the tuner went to D313 eight seconds
later and stayed there, still with BAYERN 1 playing. The same happened a second time: 72 to 74 for two and a
half minutes, then 63, and D313 with quality 80 nine seconds later. A limit of 70 fits all observations. Tuning
to the station again, or stop and start of the selection (also with a pause of 2.5 minutes), brings the
receiver back to D311; a repeated start alone does not.

Without a change of the station the receiver stays on D313: 1156 groups in 26 minutes, with BAYERN 1 playing.

The limit is not in the software of the head unit. `libjcimod_can.so`, `libjcimod_navigation.so`,
`svcjcitraffic.so`, `svcjcitds.so` and `vim_app` contain no comparison with a constant of 69 to 71; the quality
is only passed on. So the choice is made in the tuner, and the number 70 is a conclusion from the measured
values (left at 69 and 63, stayed at 71 to 76).

The FM setting "Alternative Frequency" (off in the tests above) does not change this. With it on, after a change
to USB and back to BAYERN 1, the radio stayed on 88.9 MHz and the receiver on D311 for more than seven minutes:
quality 72 to 76, about 16 groups.

The tuner keeps the selection over a restart of the head unit: groups arrived 29 s after the start, before any
request.

BAYERN 1 sent the same messages: 12 of its 15 were also received from D313 within the same hour. D313 repeats
each group two or three times; from D311 mostly single groups arrived, with gaps, so the groups were lost on
the air.

How a client registers: `vim_app` owns the POSIX queue `/ipc-2147483545-0`. A client creates its own queue,
announces it (message 0), waits for message 6, subscribes (message 2) and leaves with message 1. Events come
as message 8 with number, length and data. The server sends with a blocking `mq_send` while it holds its
client lock: a client that stops reading stops all controller messages for every client.

The tuner's second path, the serial port `/dev/ttymxc4`, carries no DAB either. `tds_rxMsgCallback` in
`svcjcitds.so` knows five message numbers: 1 TMC, 2 and 3 HD Radio (main and sub tuner), 4 VICS,
5 DSQM. In about 70 seconds of DAB playback without a TMC selection the port received no byte; its counter in
`/proc/tty/driver/IMX-uart` stood at 790 bytes, which is ten TMC frames of 79 bytes (eight groups each).

Not known: whether the tuner firmware itself can pass on data services with a command that the stock
software does not use. The stock commands for DAB are seek, scan, list update, the DAB and FM links, band
selection, traffic announcements on, off and cancel, the list requests and the direct station choice. None of
them concerns data services.

Raw access does not change this. The bytes on `/dev/ttymxc4` can be read, but only TMC arrives during DAB. The
CAN side reaches the CMU through the VIP controller as numbered messages (PIDs), not as raw frames
([[Vehicle Data (VBS)]]). DAB is demodulated and decoded in the tuner box, and its audio goes straight to
the amplifier.

What is on air: a list of DAB ensembles with TPEG services (fmlist.org/tpeg.php, entries of December 2026)
names most regional ARD ensembles in Germany, Bayern among them, and services in Belgium and the
Netherlands. The open-source receiver `rtoenniges/dab-radio` (GPL-3.0) documents the German service: packet
mode, transparent data channel, user application 0x004, TPEG2 frames with TEC (events) and TFP (flow, speed
per section), located by TMC codes and OpenLR (WGS 84). It needs a software radio, for example an RTL-SDR
stick. The spoken traffic service BR Verkehr closed in June 2026.

`svcjcidab.so` contains no TMC or TPEG strings. The engine's `tpeg_supported` flag belongs to the online
downloader.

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
- Whether RDS-TMC uses the sub-tuner, and so works while FM is not the audio source.
- Whether the engine requests TMC providers without a TMC license.
- Whether `TMC8A` is sent without `TMCSelectReq` while FM is playing. Up to 39 minutes of service bus signals from
  a moving car (card type and audio source not recorded, Bluetooth media position updates present, no TMC selection seen) contain no
  `TMC8A` and no provider list. `jciTds` was running and sent `STM_TileElapseTimeUpdate` about once a minute.
