---
tags: [cmu150, hud, navigation, lanes]
---

# HUD Lane Codes

How the stock navigation engine encodes lane guidance for the head-up display, and how
`svcjcinavi.so` turns it into the bytes of `SetRecommLaneReq`. Interface overview:
[[Head-Up Display (HUD)]].

## Overview

```
engine model navigation.laneinfo.list (arrow, highlight per lane)
  ─ UI script jci_mazda_api.lua ─> LaneIconID1..8 (0..70) in D-Bus signal GuidanceChangedForHUD
  ─ svcjcinavi.so lookup table ─> 8 bytes (0..35)
  ─ com.jci.vbs.navi SetRecommLaneReq(ay) ─> libjcimod_navigation.so ─> VIP ─> HUD
```

Two numbering spaces exist:

- **LaneIconID** (0..70): the value in `GuidanceChangedForHUD`. It is a sprite frame number of the
  stock lane icons plus a recommended / not-recommended offset.
- **HUD lane byte** (0..35): the value in `SetRecommLaneReq`. A coarser set; several LaneIconIDs share
  one byte.

## How the engine computes LaneIconID

Read directly from the compiled Lua 5.1 in `/jci/nng/ux/jci_mazda_api.zip`
(`ui_jci_mazda/common/ui/jci_mazda_api.lua`, `jci_mazda_api_enums.lua`):

- The result is an 8-element array, initialised to 0.
- It is filled only when `MODEL.navigation.has_laneinfo()`, `MODEL.lua.isValidRoute()` and
  `MODEL.navigation.car_pos_valid()` are all true. Otherwise all eight values stay 0.
- The script iterates `MODEL.navigation.laneinfo.list`. Element *i* (0-based) goes to `LaneIconID(i+1)`.
- Each lane item has two fields: `arrow` (an index) and `highlight` (true for a recommended lane).
- `highlight` true: `LaneIconID = eLaneGuidanceHightlight[arrow]`. The table is `{1, 2, ..., 48}`,
  so the code equals `arrow` (1..48). An `arrow` above 48 gives 0, a log line
  `invalid lane info icon id` and the alert `OperationAbandoned_Alert`.
- `highlight` false: `LaneIconID = eLaneGuidance[arrow]`. The table is `{49, 50, ..., 70}`, so the code
  is `48 + arrow` (49..70). An `arrow` above 22 gives 0, with the same log line and alert.

`arrow` is the frame number in the stock lane sprites, configured in `data.zip`
`ui_jci_mazda/800_480/laneinfo.ini` (`arrow_mode=5`, `max_lanes=8`, `min_lanes=2`,
`skip_opposite=1`). The sprite `lane_mode5.spr` (not recommended) has 23 frames of 55 px, frame 0 empty.
The sprite `lane_mode5_sel.spr` (recommended) has 49 frames, frame 0 empty. Frames 1..22 of both
sprites show the same shapes. Frames 23..48 exist only in the recommended sprite: a multi-direction
shape with one direction drawn white (the direction to take) and the others grey.

### LaneIconID table

Shapes are read from the sprite images (meaning of a drawing, not a named enum). The shapes and
the highlighted direction of frames 23..48 were checked visually against the decoded sprites.

| LaneIconID (recommended) | LaneIconID (not recommended) | Shape (`arrow`) | Highlighted direction |
|---|---|---|---|
| 0 | 0 | no lane | — |
| 1 | 49 | straight | whole shape |
| 2 | 50 | slight right | whole shape |
| 3 | 51 | right | whole shape |
| 4 | 52 | sharp right | whole shape |
| 5 | 53 | slight left | whole shape |
| 6 | 54 | left | whole shape |
| 7 | 55 | sharp left | whole shape |
| 8 | 56 | straight + slight right | whole shape |
| 9 | 57 | straight + slight left | whole shape |
| 10 | 58 | straight + slight left + slight right | whole shape |
| 11 | 59 | straight + right | whole shape |
| 12 | 60 | straight + left | whole shape |
| 13 | 61 | straight + left + right | whole shape |
| 14 | 62 | slight right + sharp right | whole shape |
| 15 | 63 | slight left + sharp left | whole shape |
| 16 | 64 | slight left + slight right (fork) | whole shape |
| 17 | 65 | straight + right (same drawing as 11) | whole shape |
| 18 | 66 | straight + left (same drawing as 12) | whole shape |
| 19 | 67 | left + right (T) | whole shape |
| 20 | 68 | HOV lane (diamond) | whole shape |
| 21 | 69 | bus lane | whole shape |
| 22 | 70 | taxi lane | whole shape |
| 23 | — | straight + slight right (8) | straight |
| 24 | — | straight + slight right (8) | slight right |
| 25 | — | straight + slight left (9) | straight |
| 26 | — | straight + slight left (9) | slight left |
| 27 | — | straight + slight left + slight right (10) | straight |
| 28 | — | straight + slight left + slight right (10) | slight left |
| 29 | — | straight + slight left + slight right (10) | slight right |
| 30 | — | straight + right (11) | straight |
| 31 | — | straight + right (11) | right |
| 32 | — | straight + left (12) | straight |
| 33 | — | straight + left (12) | left |
| 34 | — | straight + left + right (13) | straight |
| 35 | — | straight + left + right (13) | left |
| 36 | — | straight + left + right (13) | right |
| 37 | — | slight right + sharp right (14) | slight right |
| 38 | — | slight right + sharp right (14) | sharp right |
| 39 | — | slight left + sharp left (15) | slight left |
| 40 | — | slight left + sharp left (15) | sharp left |
| 41 | — | fork (16) | slight left |
| 42 | — | fork (16) | slight right |
| 43 | — | straight + right (17) | straight |
| 44 | — | straight + right (17) | right |
| 45 | — | straight + left (18) | straight |
| 46 | — | straight + left (18) | left |
| 47 | — | left + right (19) | left |
| 48 | — | left + right (19) | right |

A not-recommended lane always uses the plain shape (49..70); codes 23..48 occur only for recommended
lanes.

## svcjcinavi mapping

Read directly from `/jci/navi/svcjcinavi.so`, function `NAVI_SendHUDGuidaceDataToVBS`. One table of
71 `int32` values at link address `0xaa058` (file offset `0xa2058`) serves all eight lanes. The low byte
of each value is sent.

| LaneIconID | Byte | | LaneIconID | Byte | | LaneIconID | Byte |
|---|---|---|---|---|---|---|---|
| 0 | 0 | | 24 | 7 | | 48 | 7 |
| 1 | 1 | | 25 | 8 | | 49 | 22 |
| 2 | 2 | | 26 | 9 | | 50 | 23 |
| 3 | 2 | | 27 | 10 | | 51 | 23 |
| 4 | 3 | | 28 | 11 | | 52 | 24 |
| 5 | 4 | | 29 | 12 | | 53 | 25 |
| 6 | 4 | | 30 | 6 | | 54 | 25 |
| 7 | 5 | | 31 | 7 | | 55 | 26 |
| 8..19 | 1 | | 32 | 8 | | 56 | 27 |
| 20 | 19 | | 33 | 9 | | 57 | 28 |
| 21 | 20 | | 34 | 10 | | 58 | 29 |
| 22 | 21 | | 35 | 15 | | 59 | 27 |
| 23 | 6 | | 36 | 13 | | 60 | 28 |
| | | | 37 | 13 | | 61 | 29 |
| | | | 38 | 14 | | 62 | 30 |
| | | | 39 | 15 | | 63 | 31 |
| | | | 40 | 16 | | 64 | 32 |
| | | | 41 | 17 | | 65 | 30 |
| | | | 42 | 18 | | 66 | 31 |
| | | | 43 | 6 | | 67 | 32 |
| | | | 44 | 7 | | 68 | 33 |
| | | | 45 | 8 | | 69 | 34 |
| | | | 46 | 9 | | 70 | 35 |
| | | | 47 | 9 | | | |

Grouping of the byte values (inferred from which LaneIconIDs share a byte):

| Byte | Recommended lane | Byte | Not-recommended lane |
|---|---|---|---|
| 0 | no lane | | |
| 1 | straight; also every multi-direction shape without a single highlighted direction (8..19) | 22 | straight |
| 2 | slight right or right | 23 | slight right or right |
| 3 | sharp right | 24 | sharp right |
| 4 | slight left or left | 25 | slight left or left |
| 5 | sharp left | 26 | sharp left |
| 6 | straight + right-side turn, straight taken | 27 | straight + slight right or right |
| 7 | straight + right-side turn, right taken; also T, right taken | 28 | straight + slight left or left |
| 8 | straight + left-side turn, straight taken | 29 | straight + left + right (or slight) |
| 9 | straight + left-side turn, left taken; also T, left taken | 30 | slight right + sharp right; also shape 17 |
| 10 | three-way, straight taken | 31 | slight left + sharp left; also shape 18 |
| 11 | three-way (slight), slight left taken | 32 | fork or T |
| 12 | three-way (slight), slight right taken | 33 | HOV |
| 13 | two right turns, slight right taken; also LaneIconID 36 | 34 | bus |
| 14 | two right turns, sharp right taken | 35 | taxi |
| 15 | two left turns, slight left taken; also LaneIconID 35 | | |
| 16 | two left turns, sharp left taken | | |
| 17 | fork, left taken | | |
| 18 | fork, right taken | | |
| 19 | HOV | | |
| 20 | bus | | |
| 21 | taxi | | |

Quirks, read directly from the table:

- Slight and normal turns share a byte (2, 4, 23, 25).
- LaneIconID 35 (three-way, left taken) maps to 15 and 36 (three-way, right taken) maps to 13, not to 11
  and 12.
- Shapes 17 and 18 map like 11 and 12 when recommended (43..46 → 6..9), but like 14 and 15 when not
  recommended (65, 66 → 30, 31).

### Message handling

Read directly from the decompiled code of `svcjcinavi.so` and `libjcimod_navigation.so`:

- `GuidanceChangedForHUD_Handler` checks each of the eight LaneIconIDs against 0..70. If any value is out
  of range, it logs an error and forwards the guidance with all eight lane bytes set to 0.
- Under some HUD setting states (global flags not identified), it forwards the guidance with maneuver 0
  and all lanes 0.
- `NAVI_SendHUDGuidaceDataToVBS` stores 8 bytes, slot *i* = table[`LaneIconID(i+1)`]. It sets a "lanes
  changed" flag only when at least one byte differs from the previous message.
- The worker thread `thUpdateGuidanceChangeToHUD` calls `SetHUDDisplayMsgReq` and `SetHUD_Display_Msg2`
  on every update, but `SetRecommLaneReq` only when the lanes-changed flag is set.
- `SetRecommLaneReq` always carries exactly 8 bytes. An empty slot is 0, not `0xFF`.
- `VBS_NAVI_SetRecommLaneReq_svc` in `libjcimod_navigation.so` copies exactly 8 bytes from the `ay`
  argument (without a length check) into the VIP request. It fills the 6 bytes after them with `0xFF`.

## Lane order and count

- At most 8 lanes (eight D-Bus arguments, eight bytes, `max_lanes=8` in `laneinfo.ini`).
- The lane info panel needs at least 2 lanes (`min_lanes=2`).
- Order is the order of `laneinfo.list`. Lane 1 is the leftmost lane: in `laneinfo.ini` the first lane
  of every layout uses `lane-bg_straightline-left.bmp` and the last uses
  `lane-bg_straightline-right.bmp` (inferred from the asset names).
- Unused trailing slots are 0.

## Verified on

Firmware `cmu150_EU_74.00.324A`, static analysis only:

- Lua tables and lane logic: disassembly of the compiled Lua 5.1 bytecode (NNG variant with 4-byte
  integer numbers).
- Shapes: stock sprites `lane_mode5.bmp` and `lane_mode5_sel.bmp` (NNG RL format) decoded to images.
- Byte table and message handling: `svcjcinavi.so` and `libjcimod_navigation.so` decompiled; table bytes
  read from the ELF data segment.

No capture of a live `GuidanceChangedForHUD` signal; no HUD-equipped car.

## Open questions

- How the HUD draws each byte value. The grouping above is inferred from the mapping only.
- Whether `0xFF` in a lane slot (reported by a third-party mod) is treated the same as 0.
- The difference between shapes 11/17 and 12/18: the drawings are the same, but the HUD mapping differs.
- Which engine lane attributes (OSM-style turn lanes, HOV) produce each `arrow` index.
- The exact settings that make `svcjcinavi` zero the lanes.
