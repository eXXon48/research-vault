---
tags: [cmu150, carplay, iap2, navigation, hud, devmgr]
---

# CarPlay Route Guidance

How turn-by-turn data from a CarPlay iPhone can reach the unit, which stock components carry it,
and the layout of the messages. Firmware 74.00.324A.

Related: [[Head-Up Display (HUD)]], [[HUD Lane Codes]], [[Android Auto Navigation Status]].

## Summary

- The iPhone sends route guidance over iAP2 only after the accessory declares a route guidance
  display component during identification and then sends `StartRouteGuidanceUpdates`.
- Stock firmware declares no such component (`NaviSupported` is `FALSE`) and never asks for
  updates: `/jci/carplay/blmjcicarplay.so` does not import
  `eDevMgriPodStartNaviRouteGuidenceUpdates`.
- The iAP2 side is complete in `/usr/bin/ipoddev_full_auth`: it parses `RouteGuidanceUpdate` and
  `RouteGuidanceManeuverUpdate` and forwards both to every client process that opened the device.
- Nothing in stock firmware forwards CarPlay guidance to the HUD.

## Components

```
iPhone ─ iAP2 ─> /usr/bin/ipoddev_full_auth (device manager iPod process)
  ─ race message queue (msg 0x8058 / 0x8059) ─> client process
  ─ libdevmgr_interface.so event thread ─> mirroring callback slots 8 and 9
```

| Item | Value |
|---|---|
| Client library | `/usr/lib/libdevmgr_interface.so` |
| CarPlay service | SM service `jciCARPLAY`, `/jci/carplay/blmjcicarplay.so`, `reset_board="yes"`, `retry_count="0"` |
| iAP2 process | `/usr/bin/ipoddev_full_auth` |
| Config file | `/etc/devmgr_config_master.xml` |

## Configuration

Relevant entries in `/etc/devmgr_config_master.xml`:

| Name | Stock value | Meaning |
|---|---|---|
| `NaviSupported` | `FALSE` | declare a route guidance display component in iAP2 identification |
| `NaviCompId` | `0x5555` | component id used for the declaration and the start request |
| `NaviRoadNameLen` | `100` | maximum road name length announced to the phone |
| `MaxGuidenceManeuverCapacity` | `5` | maneuver capacity announced to the phone |
| `NativeNaviSupported` | `FALSE` | unrelated to CarPlay guidance |

Parser (`eDevMgriPodInitConfigParams`, same pattern in `eDevMgrInitConfigParams`):

- Reads the file line by line with `fgets` into a 150-byte buffer and parses each line on its own
  with expat. An entry must be one `<config><name>…</name><value>…</value></config>` line shorter
  than 150 bytes; entries split over lines are ignored.
- Each matching line assigns the value in file order, so a later duplicate overrides an earlier one
  (last wins). The stock file already contains duplicate names.
- The file has LF line endings and 305 lines; `</params>` is the last line, at column 0.
- The file is read when the device manager starts, so a change takes effect after a reboot. The
  iPhone caches the identification; a phone that was paired before the change may need to forget
  and re-pair the unit.

## Client API (`libdevmgr_interface.so`)

| Call | Notes |
|---|---|
| `eDevMgrRegisterProcess(&handle, serviceMask, callbacks, userData)` | CarPlay registers with mask `8` (mirroring). `callbacks` is `{devctl*, appctl*, media*, mirroring*}`; the mirroring table holds three functions (capability enabled, capability disabled, device notify), each `(appHandle, sDevMgrDeviceInfo*, userData)`. |
| `eDevMgrRegisterMirroringCallback(handle, table[13], userData)` | Requires mask `8`. Slot table below. |
| `eDevMgrOpenDevice(handle, devHandle)` | Adds the device to the process's device list. Required before any per-device call. `devHandle` is the word at offset 4 of the device info. |
| `eDevMgriPodStartNaviRouteGuidenceUpdates(appHandle, devHandle, compId)` | Sends command `0x440` `{0x440, pid, compId}` to the iPod process. Returns `1` on success. |
| `eDevMgriPodStopNaviRouteGuidenceUpdates(...)` | Counterpart of the above. |

Every per-device call checks that the caller's pid equals the pid stored in the handle and that the
device is in the handle's device list.

Mirroring callback slots (handle offsets `0x14a0`–`0x14d0`, user data at `0x14d4`):

| Slot | Event | Message id |
|---|---|---|
| 0 | now playing | `0x8050` |
| 1 | communications | |
| 2 | call state | |
| 3 | start location | |
| 4 | stop location | |
| 5 | GPRMC request | |
| 6 | start vehicle status | |
| 7 | stop vehicle status | |
| 8 | route guidance update | `0x8058` |
| 9 | route guidance maneuver update | `0x8059` |
| 10 | call list | |
| 11 | destination | |
| 12 | device time | `0x805e` |

A callback is called as `(appHandle, devHandle, userData, payload)`. `payload` points to message
offset `0x1c`. Offsets below are message offsets; subtract `0x1c` for the callback payload.

## Message layouts

Strings are copied as raw bytes from iAP2 (UTF-8), each followed by a 16-bit length.

### Route guidance update, `0x8058`, 1628 bytes

| Offset | Type | Field |
|---|---|---|
| `0x00` | u32 | message id |
| `0x14` | u32 | device handle |
| `0x1c` | u32 | valid-field flags |
| `0x20` | u16 | component id |
| `0x24` | u32 | route state: `0` no route, `1` route set, `2` arrived, `3` loading, `4` locating, `5` rerouting, `6` proceeding to route |
| `0x28` | u32 | maneuver state |
| `0x2c` | char[256] | current road name, length u16 at `0x12c` |
| `0x12e` | char[256] | destination name, length u16 at `0x22e` |
| `0x230`, `0x234` | u32 | estimated time of arrival (two words) |
| `0x238`, `0x23c` | u32 | time remaining to destination (two words) |
| `0x240` | u32 | distance remaining |
| `0x244` | char[256] | distance remaining as displayed, length u16 at `0x344` |
| `0x348` | u32 | distance remaining display units |
| `0x34c` | u32 | distance to next maneuver, metres |
| `0x350` | char[256] | distance to next maneuver as displayed, length u16 at `0x450` |
| `0x454` | u32 | distance to next maneuver display units: `0` km, `1` mi, `2` m, `3` yd, `4` ft |
| `0x458` | u16[255] | maneuver list (indexes of upcoming maneuvers); `[0]` is the next one |
| `0x656` | u16 | number of entries in the maneuver list (at most 254) |
| `0x658` | u16 | maneuver count of the route |
| `0x65a` | u8 | guidance visible in the phone app |

### Route guidance maneuver update, `0x8059`, 840 bytes

| Offset | Type | Field |
|---|---|---|
| `0x14` | u32 | device handle |
| `0x1c` | u32 | valid-field flags: `0x10` road name present, `0x800` roundabout junction |
| `0x20` | u16 | component id |
| `0x22` | u16 | maneuver index |
| `0x24` | char[256] | maneuver description |
| `0x124` | u16 | description length |
| `0x128` | u32 | maneuver type (iAP2 enumeration) |
| `0x12c` | char[256] | road name after the maneuver |
| `0x22c` | u16 | road name length |
| `0x230` | u32 | distance between maneuvers |
| `0x234` | char[256] | distance between maneuvers as displayed, length u16 at `0x334` |
| `0x338` | u32 | distance between maneuvers display units |
| `0x33c` | u32 | driving side: `0` right-hand traffic, `1` left-hand traffic |
| `0x340` | u32 | junction type: `0` intersection, `1` roundabout |
| `0x344` | s16 | junction element angle |
| `0x346` | s16 | exit angle, degrees: `0` straight, negative left, positive right |

The phone resends the whole maneuver list from index 0 after every route recalculation, so the
index is a position in the current route, not a stable id. The maneuver to show is the one whose
index equals the guidance update's maneuver list `[0]`.

## iAP2 maneuver types

| Type | Meaning |
|---|---|
| 0 | no turn |
| 1, 2 | left, right |
| 3 | straight |
| 4, 26 | U-turn, U-turn when possible |
| 5 | follow road |
| 6, 7 | enter roundabout, exit roundabout |
| 8, 22, 23 | off ramp, highway off ramp left / right |
| 9 | on ramp |
| 10, 12, 27 | arrive at destination, arrive, arrive at end of directions |
| 11, 18 | start route, start route with U-turn |
| 13, 14 | keep left, keep right |
| 15, 16, 17 | ferry |
| 19 | U-turn at roundabout |
| 20, 21 | left / right turn at end of road |
| 24, 25 | arrive destination left / right |
| 28–46 | roundabout exit 1–19 |
| 47, 48 | sharp left, sharp right |
| 49, 50 | slight left, slight right |
| 51, 52, 53 | change highway, change highway left, change highway right |

Types 0, 5, 11 and 18 carry no visible maneuver. Lane guidance is not part of these two messages.

## Turn-by-turn owner

HMI bus, object `/com/jci/carplay`, interface `com.jci.carplay`:

| Member | Kind | Meaning |
|---|---|---|
| `TurnByTurnEntitySignal (u)` | signal | `0` nobody, `1` CarPlay, `2` built-in navigation gives directions |
| `SessionActiveSignal (tusss)` | signal | CarPlay session started |
| `SessionDeactiveSignal (tuuss)` | signal | CarPlay session ended |
| `SetTurnByTurnStatus (b)` | method | |

Guidance data should be shown only while the owner is `1`; the HUD should be cleared when it
changes or the session ends.
