---
tags: [cmu150, hmi, mmui, fmradio, events]
---

# FM radio: seek and the Tune context

Which `fmradio` events MMUI acts on in which GUI context. Verified on a running unit (EU).

## Events

The GUI sends events with `framework.sendEventToMmui("fmradio", <event>, <params>)`
(see [[02-messaging-bus]]). MMUI handles them in `/jci/mmui/uia/libjciuiafmradio.so`. The library
exports one `GUIIFM_Process_Fmradio_<event>` function per event, among them:

- `SelectSeekNext`, `SelectSeekPrevious` (short press of the seek buttons);
- `ForcedSeekNextStart` / `Stop`, `ForcedSeekPreviousStart` / `Stop` (long press);
- `TuneUp`, `TuneDown` (step tuning);
- `TuneToFrequency`, `Tune`, `GenreSeek`, `SelectGenreSeek`.

`TuneToFrequency` is deprecated: the `fmradioApp.js` change log says it was replaced by `TuneUp`
and `TuneDown`. Those take a `payload` with `stepCount`, `FMFrequency`, `HD_ON`, `FMHDSpsNo` and
`event_from_vui`.

## Context matters

MMUI drops an event that the current context does not handle. Observed behaviour:

| Context | `SelectSeekNext`, `ForcedSeekNext*` | `TuneUp` / `TuneDown` |
|---|---|---|
| `NowPlaying` | seeks to the next station | — |
| `Tune` | ignored, frequency unchanged | steps the frequency |

The stock GUI matches this. In `NowPlaying` the UMP seek buttons send the seek events. The `Tune`
context uses the `Tuner4Tmplt` template, whose tuner control sends only `TuneUp` / `TuneDown`.

## Seeking from the Tune screen

Change to `NowPlaying`, send the seek event there, then return to `Tune`. On the unit this moves
to the next station and shows it on the Tune screen.

## Related

- [[02-messaging-bus]]
- [[04-app-anatomy]]
- [[apps-inventory]]
