---
tags: [cmu150, android-auto, navigation, hud]
---

# Android Auto Navigation Status

How turn-by-turn data from an Android Auto phone can reach the head unit, which stock components
carry it, and the data layout. Stock firmware does not use it: the feature is switched off in the
configuration and no callback is registered. HUD side: [[Head-Up Display (HUD)]].

## Components

```
phone (Google Maps, Waze)
  ─ AA NavigationStatusService (GAL legacy messages) ─> /usr/bin/aap_service   (SM process aap_service)
  ─ IPC, event E_AAP_EVENT_NAV_DATA_CB ─> /usr/lib/libaap_interface.so
  ─ callback slot 10 ─> /jci/aapa/blmjciaapa.so                                 (SM jci_service jciAAPA)
```

- `aap_service` is the AA receiver. It parses the configuration file and talks to the phone.
- `blmjciaapa.so` runs as `jciAAPA` under `sm_svclauncher`. It opens the session with
  `aap_create_session(config_path, 0, callbacks, &handle)` from `libaap_interface.so` (in `RaceAap::Init`).
- `config_path` is `/etc/aap_system_attributes.xml` or `/etc/aap_system_attributes_UCP.xml`, chosen
  by `blmjciaapa.so`.

## Configuration

Keys under `/aap_attributes/application/subscription_list/navigation/`, read by `aap_service`:

| Key | Values | Stock |
|---|---|---|
| `subscribe` | `TRUE`, `FALSE` | `FALSE` in both files |
| `cluster_type` | `IMAGE`, `ENUM` | absent |
| `icon_width`, `icon_height`, `icon_color_depth` | integers, used with `IMAGE` | absent |
| `min_interval` | milliseconds between updates | absent |

With `subscribe` `TRUE`, `aap_service` registers `NavigationStatusEndpoint` and announces
`NavigationStatusService` (type, minimum interval, image options for `IMAGE`) in service discovery.
Without it the log shows `Navigation feature is not subscribed`.

## Callback list

`aap_create_session` copies the callback list (19 words, 0x4c bytes) into the session object. Word 18
is a user context passed back as the first argument of every callback. Word 10 is the navigation
callback, `cb(context, nav_data *)`, called for `E_AAP_EVENT_NAV_DATA_CB`.

`blmjciaapa.so` fills words 0..6, 8 and 9. Word 10 stays 0, so `libaap_interface.so` logs
`No callback registered for navigation status` and drops the data.

## Navigation data

Each message is a 36-byte block of 32-bit little-endian words. The first word is the type.

| Type | Message | Word 1 | Word 2 | Word 3 | Word 4 | Word 5 | Word 6 | Word 7 | Word 8 |
|---|---|---|---|---|---|---|---|---|---|
| `0x500` | status | status | | | | | | | |
| `0x501` | next turn | road (`char *`, NUL-terminated) | road length | turn side | event | image (`void *`) | image length | turn angle | turn number |
| `0x502` | distance | distance in metres | time to turn (s) | display distance × 1000 | display unit | | | | |

Status: 0 unavailable, 1 active, 2 inactive.

Turn side: 1 left, 2 right, 3 unspecified, 0 not sent.

Turn angle and turn number are -1 when the phone does not send them. The image is empty with `ENUM`.

Event (after `aap_service` renumbering; AA protocol value in brackets where it differs):

| Value | Event | Value | Event |
|---|---|---|---|
| 0 | unknown | 9 | fork |
| 1 | depart | 10 | merge |
| 2 | name change | 11 | roundabout enter |
| 3 | slight turn | 12 | roundabout exit |
| 4 | turn | 13 | roundabout enter and exit |
| 5 | sharp turn | 14 | straight |
| 6 | U-turn | 15 | ferry boat (16) |
| 7 | on-ramp | 16 | ferry train (17) |
| 8 | off-ramp | 17 | destination (19) |

Other values are logged as `Server sent wrong next turn enum` and sent as 0.

Display unit: 0 unknown, 1 metres, 2 kilometres, 3 kilometres (one decimal), 4 miles, 5 miles (one
decimal), 6 feet, 7 yards. A distance message is forwarded only when the phone sends a non-zero unit.

The stock `aap_service` has no lane guidance message; the next-turn message is the legacy
(GAL 1.5) one.

## Related services

`com.jci.aapa` (served by `blmjciaapa.so`) also carries `SetNativeTurnByTurnStatus((b))`, the signal
`GetNativeTurnByTurnStatusRequest` and the signal `NotifyAANaviStatus(i)`.

## Verified on

Firmware `cmu150_EU_74.00.324A`, static analysis of `aap_service`, `libaap_interface.so` and
`blmjciaapa.so` (decompiled code, log strings, configuration files). Not captured from a live phone.

## Open questions

- Whether the phone sends next-turn data while the AA screen is not shown.
- How often the phone sends distance updates with and without `min_interval`.
