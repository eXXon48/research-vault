---
tags: [cmu150, hud, navigation, vbs, dbus]
---

# Head-Up Display (HUD)

How turn-by-turn guidance reaches the Active Driving Display (HUD), which D-Bus methods carry it,
and which parts of the encoding are known.

## Overview

```
stock navigation engine (NNG, SD card)
  ─ D-Bus signal GuidanceChangedForHUD ─> svcjcinavi.so (/jci/navi)
  ─ D-Bus com.jci.vbs.navi (SetHUDDisplayMsgReq, SetRecommLaneReq, SetHUD_Display_Msg2)
  ─> libjcimod_navigation.so (/jci/vbs/modules) ─> VIP MCU ─> CAN ─> HUD
```

The HUD is a CAN device. The unit does not draw the HUD picture; it sends a maneuver code, a
distance, a speed limit, recommended lanes and a street name, and the HUD renders its own icons.

Any process with access to the system bus can call the same `com.jci.vbs.navi` methods. The service
does not check which navigation source the data comes from.

Related: [[Vehicle Data (VBS)]], [[Navigation SD and iGO]], [[GPS (LDS)]], [[CarPlay Route Guidance]].

## D-Bus interface `com.jci.vbs.navi`

Service `com.jci.vbs.navi`, object `/com/jci/vbs/navi`, served by
`/jci/vbs/modules/libjcimod_navigation.so`. Client library: `/jci/lib/libjcivbsnaviclient.so`. The
module carries its own introspection XML.

| Member | Signature | Purpose |
|---|---|---|
| `SetHUDDisplayMsgReq` | in `(uqyqyy)`, out `y` | maneuver, distance, speed limit |
| `SetRecommLaneReq` | in `(ay)`, out `y` | recommended lanes, one byte per lane |
| `GetHUDStatus` | out `y` | HUD equipment status |
| `HUDResp` (signal) | `y` | HUD equipment status changed |
| `SetTSRNavigationSignal` | in `(ybby)`, out `y` | map data for traffic sign recognition |

`SetHUDDisplayMsgReq` struct (`VBS_NAVI_HUD_Display_s_t`):

| Field | Type | Meaning |
|---|---|---|
| `nextManeuverInfo` | `u` | maneuver icon code |
| `distanceValue` | `q` | distance to the maneuver |
| `distanceUnit` | `y` | unit of `distanceValue` |
| `displaySpeedLimit` | `q` | speed limit to show |
| `displaySpeedUnit` | `y` | unit of the speed limit |
| `text_ID3` | `y` | not identified |

The return byte is a status: 100 when the request is accepted.

Interface `com.jci.vbs.navi.tmc` on the same object carries the street name:

| Member | Signature | Purpose |
|---|---|---|
| `SetHUD_Display_Msg2` | in `(sy)`, out `y` | `guidancePointName` (street name), `SyncBit` |
| `NaviCompassVal` | in `y`, out `y` | heading for the instrument-cluster compass |
| `NaviSignal` | in `y`, out `y` | not identified |

The module converts the name to UCS-2 before sending it to the VIP.

## Observing the frames

- The HUD methods are method calls addressed to `com.jci.vbs.navi`, so other clients see them only
  by eavesdropping. The stock service bus allows it: `/etc/dbus-1/service.d/jci_service.conf` puts
  `<allow eavesdrop="true"/>`, `<allow send_destination="*" eavesdrop="true"/>` and
  `<allow own="*"/>` in the default policy (`/etc/dbus-1/hmi.d/jci_hmi.conf` does the same on the
  HMI bus). libdbus is 1.6 (`libdbus-1.so.3.7.2`), so a match rule must carry `eavesdrop='true'`.
- The stock navigation also broadcasts every guidance change as the signal
  `com.NNG.Api.Server.Guidance.GuidanceChangedForHUD` (below), whether or not a HUD is installed.
  Any client can subscribe to it with a plain match rule.
- Neither source carries an arrival time or remaining distance. The `com.NNG.Api.Server.Guidance`
  interface has one more signal, `TSRInformation` (`CountryCode`, `FunctionalRoadClass`,
  `CarIsInCity`).

## How the stock navigation fills it

The navigation engine emits `GuidanceChangedForHUD` (documented in
`/jci/nng/ux/jci_mazda_api.zip`, `api_xmls/NNGServerApi-DBUS.xml`):

| Arg | Type | Meaning |
|---|---|---|
| `DiriconID` | `i` | maneuver code (table below); 0 = unknown |
| `ManeuverDistance` | `i` | distance × 10 (113 = 11.3) |
| `ManeuverDistanceUnit` | `i` | 0 none, 1 m, 2 mi, 3 km, 4 yd, 5 ft |
| `StreetName` | `s` | next street |
| `SpeedLimit` | `i` | speed limit |
| `SpeedLimitUnit` | `i` | 0 none, 1 not used, 2 mph, 3 km/h |
| `LaneIconID1..8` | `i` | lane icons; 0 = no lane |

`svcjcinavi.so` forwards them in `NAVI_SendHUDGuidaceDataToVBS`. A worker thread
(`GuidanceChangeUpdateToHUD`) then calls the `com.jci.vbs.navi` methods.

- **Maneuver code, distance, distance unit.** Passed through unchanged, so `nextManeuverInfo` uses
  the `DiriconID` codes and `distanceValue` is in tenths.
- **Speed unit.** Remapped 0→0, 1→3, 2→1, 3→2, so `displaySpeedUnit` is 0 none, 1 mph, 2 km/h.
- **Lanes.** Eight lane values, each 0..70, are mapped through lookup tables to one byte per lane.
  Values out of range send the message without lanes.
- **Street name.** Truncated to 40 characters. `SyncBit` changes each time the name changes.
- **Maneuver code 0** clears the street name.

### Update cadence

- **Engine.** `sc_GuidanceInfoChanged` (in `jci_mazda_api.lua`, attached in
  `jci_mazda_api_hooks.lua`) runs when the engine's guidance data changes. If no broadcast is
  pending (`gGuidanceInfoBroadcastTimer == -1`), it schedules one with
  `doDelayed(1, sc_GuidanceInfoBroadcast)`. Changes in the meantime merge into that one
  broadcast. `sc_GuidanceInfoBroadcast` resets the timer to -1 and emits `GuidanceChangedForHUD`.
  This Lua has no periodic timer.
- **Service.** Each signal ends in `sem_post`. The worker thread
  (`thUpdateGuidanceChangeToHUD`) waits on that semaphore. For each signal it calls
  `SetHUDDisplayMsgReq` and `SetHUD_Display_Msg2`, even when nothing changed. It calls
  `SetRecommLaneReq` only when the eight lane bytes differ from the last ones sent. The service
  has no timer of its own. `NAVI2NNG_RequestGuidanceInfo` exists but nothing in the library calls
  it.
- How often the frame is repeated therefore depends on how often the engine's guidance data
  changes. Whether that data also changes while the car stands still has not been checked.

The service sends guidance only while the HUD is installed, switched on and its navigation option
is enabled (settings `CHudNavigation`, `Hud_Type`, `SpeedSignHUD` in `blm_settings-system.xml`).

With log level 5, `svcjcinavi` writes each forwarded message to the running log:
`NAVI Guidance that will be sent to VBS: SyncBit = %d, dirIcon:%d, maneuverDist:%d, distUnit:%d, ...`.

## Maneuver codes

The engine UI script (`ui_jci_mazda/common/ui/jci_mazda_api.lua` and `jci_mazda_api_enums.lua` in
`jci_mazda_api.zip`, compiled Lua 5.1) computes the code:

- On a roundabout: `eRoundaboutIconRightId[exit_section + 1]` (right-hand traffic) or
  `eRoundaboutIconLeftId[exit_section + 1]` (left-hand traffic), with 12 exit sections.
- Otherwise: `eDirectionIconId[direction_id + 1]`, where `direction_id` is the engine's maneuver
  icon index (55 values, drawn by `diriconbig_000..054.bmp` in `_skin_jci_mazda.zip`).
- 0 when the car position, GPS or dead reckoning is not valid.

Meaning of each code, read from the stock icon the engine draws for it:

| Code | Maneuver |
|---|---|
| 0 | none / unknown (also straight-through-junction icons) |
| 1 | straight |
| 2 | turn left |
| 3 | turn right |
| 4 | slight left |
| 5 | slight right |
| 6 | enter motorway |
| 7 | leave motorway (right) |
| 8 | destination |
| 9 | sharp right |
| 10 | U-turn, right side |
| 11 | sharp left |
| 12 | waypoint |
| 13 | U-turn, left side |
| 14 | fork, keep right |
| 15 | fork, keep left |
| 16 | change lane / exit left |
| 17 | change lane / exit right |
| 18, 19 | board ferry, leave ferry |
| 20 | curve right at a junction |
| 21 | curve left at a junction |
| 22, 23 | U-turn on a divided road, left side, right side |
| 24, 25 | start, end of a road for motor vehicles |
| 26, 27 | board car train, leave car train |
| 30 | leave motorway (left) |
| 31 | T-junction, left |
| 32 | T-junction, right |
| 33, 34 | destination on the left, on the right |
| 35, 36 | waypoint on the left, on the right |
| 37..48 | roundabout exit, right-hand traffic, exit sections 0..11 |
| 49, 60..50 | roundabout exit, left-hand traffic, exit sections 0..11 |
| 61..70 | lane icons (`eLaneGuidance`) |

Codes 28, 29 appear in `eLaneGuidanceHightlight`. Compass icons (engine indices 9..16, shown
off-route) map to 0.

## Verified on

Stock rootfs of firmware `cmu150_EU_74.00.324A` (static analysis: introspection XML, log strings,
decompiled code of `svcjcinavi.so`, engine API XML and compiled Lua; no live capture, no HUD).

Live call on a unit in a Mazda MX-5 (ND), which has no HUD:

- `GetHUDStatus` returns 0.
- `SetHUDDisplayMsgReq` returns 100 for any code. The running log shows `Received HUD Display msg request with [nextManeuverInfo = N] ...` from `VBS_BUS_NAVI`.
- The instrument cluster shows nothing for codes 2, 3, 8 and 37. The cluster does not render the HUD guidance message.

- `com.jci.vbs.navi.tmc` `NaviCompassVal` returns 100 for the values 0, 4, 8 and 12. The cluster compass shows N, E, S and W, so the value is a 16-point heading (22.5° steps, 0 = N, clockwise). The cluster renders this method. On the MX-5 (ND) the heading appears in the top row of the left multi-information display (compass icon), which shows `--` when there is no heading. Tested while parked, when `svcjcinavi` does not publish its own heading.
- `NaviSignal` with value 1 returns 100. The cluster shows nothing.

At the default log level the log has no line that says whether the frame was forwarded to the VIP.

## Reported by third-party mods (not verified here)

An open-source Android Auto mod that drives the same interface on real cars reports:

- **Maneuver codes.** Its road-tested Android Auto → HUD table uses the same codes as the table above.
- **Roundabouts.** The roundabout code is the base (37 for right-hand traffic, 49 for left-hand traffic) plus the exit angle rounded to 30°.
- **`text_ID3`.** It carries the same sync bit as `SetHUD_Display_Msg2`. The bit changes when the maneuver icon or the street name changes, not on distance updates.
- **Speed limit.** `displaySpeedLimit = 0xFFFF` means no speed limit.
- **Lane codes (0..70).**
  - 0: no lane.
  - 1: straight.
  - 2..7: slight, normal and sharp turns.
  - 8..19: multi-direction lanes.
  - 20..22: HOV, bus and taxi lanes.
  - 23..48: a recommended multi-direction lane with one direction highlighted.
  - Not-recommended lanes: the same shape code + 48 (49..70).
  - In `SetRecommLaneReq`, an empty slot is `0xFF`. The stock service sends `0` instead (see
    [[HUD Lane Codes]]).
- **Status.** `GetHUDStatus` 0 means no HUD.
- **Street name.**
  - On EU firmware, the navigation service blanks the street line for the HUD types sold there.
  - The HUD font covers code points below about U+0800.
- **Compass.** `svcjcinavi` publishes the compass through `NaviCompassVal` only while its "compass allowed" flag is set.
  - The flag follows the VIP speed threshold: on at 9 km/h, off at 7 km/h.
  - The flag is forced to 0 when NVRAM `bus_bcm_speed_restriction` is `disable`.
  - Value 16 means no heading; the cluster shows `N`.

## Open questions

- How the HUD itself draws each code (the table above is the stock engine's intent).
- Meaning of `text_ID3`.
- How the HUD draws each lane byte (engine and service side: [[HUD Lane Codes]]).
- Whether the HUD keeps the last message or needs periodic refresh. A third-party CarPlay bridge
  reports that the stock navigation repeats the frame twice a second and that the HUD keeps its
  last frame across a head unit restart. Neither the service nor the engine's Mazda API Lua has a
  repeat timer (see Update cadence).
- Whether the module forwards the message to the VIP when `GetHUDStatus` is 0.
