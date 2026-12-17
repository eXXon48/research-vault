---
tags: [cmu150, hmi, mmui, dbapi, btaudio, usbaudio, fmradio, amradio, phone]
---

# Now playing and call history in the web layer

Which stock MMUI messages and DBAPI calls carry the current track or station and the recent
calls, and how page code can read them while another screen (for example Home) is shown.
Read from the stock `/jci/gui` web root (firmware 74.00.324A, EU). Message formats are in
[[02-messaging-bus]]; app structure in [[04-app-anatomy]].

## One entry point for every message

`routeMmuiMsg` in `framework/js/GuiFramework.js` hands every `msgType: "msg"` frame to
`GuiFramework.prototype._handleMessage(uiaId, msg)` (line 1268). When the target app is not
loaded yet, the router first loads its files, then calls `_handleMessage` (line 2385). The
framework wraps the app handler in its own `try`/`catch`.

So a wrapper around `framework._handleMessage` sees every message of every app, loaded or not,
whatever screen is shown. The message shape is
`{ msgType: "msg", uiaId, msgId, params: { payload } }`.

## Active audio source

`system` `StatusUpdateAudioSource` (`apps/system/js/systemApp.js`, line 556):

| Field | Values |
|---|---|
| `payload.statusAudio.audioSource` | `FMRadio`, `AMRadio`, `BTAudio`, `USB_A`, `USB_B`, `AuxIn`, `CD`, `DAB`, `CarPlay`, others |
| `payload.statusAudio.audioActive` | `"Play"` while the source plays |

The system app keeps no readable copy of the active source. Code that needs it must observe
this message from HMI start.

## Track and station per source

| App (`uiaId`) | Message | Payload fields | Units and notes |
|---|---|---|---|
| `btaudio` | `ObjectInfo` | `songDetails { titleInfo, artistInfo, albumInfo, trackDuration }` | `trackDuration` in ms |
| `btaudio` | `ElapsedTime` | `time` | ms |
| `btaudio` | `PlayerState` | `playerState` | `PLAYING`, `PAUSED`, `STOPPED`, `SCAN_FWD`, `SCAN_BKD` |
| `usbaudio` | `ObjectInfo` | `title, artist, album` (also `trackIndex`, `genre`) | |
| `usbaudio` | `PlaybackStatus` | `deviceId, trackDuration, elapsedTime` | seconds |
| `usbaudio` | `PlayerState` | `playerState` | `PLAY`, `PAUSE`, `STOPED` (stock spelling) |
| `fmradio` | `RadioTunerStatus` | `radioTunerStatus { freq, stationName, operationMode, picode }` | `freq` in MHz (`88.1`); `-1` when cleared |
| `amradio` | `RadioTunerStatus` | `radioTunerStatus { freq, stationName, ... }` | `freq` in kHz |

Message table lines: `btaudio/js/btaudioApp.js` 856-866, `usbaudio/js/usbaudioApp.js`
2359-2362, `fmradio/js/fmradioApp.js` 963, `amradio/js/amradioApp.js` 642.

`btaudio` time values above `2147483647` mean "unknown" (the device sent no value).

## Recent calls

The phone app reads call history over DBAPI ([[02-messaging-bus]]):

1. `phone` `PbConnectStatus` gives `{ connStatus: "connected" | "noDevice", deviceId }`
   (`apps/phone/js/phoneApp.js`, line 1126). The app keeps the id in `_devId`.
2. `framework.sendRequestToDbapi(uiaId, callback, "pb", "OpenCallHistoryDb", { deviceId })`.
   The phone app tracks the open state in `_callHistoryDbOpenStatus` and closes the database
   on `noDevice`.
3. `framework.sendRequestToDbapi(uiaId, callback, "pb", "GetCallHistory",
   { deviceId, limit, offset, category: "LastAll", sort: "OrderId" })`.
   `category` also takes `Missed` and `Dialled`.

The callback receives the reply in `msg.msgContent.params`:

```js
{ eCode, count, totalCount, offset,
  callHistories: [ { id, displayName, number, category, timestamp } ] }
```

`category` is `Missed`, `Dialled` or `Received`. `timestamp` is in seconds. `eCode` 0 means
success. DBAPI callbacks are matched by request id; the `uiaId` argument does not route the
reply.

Messages that mean the list changed: `phone` `ShowCallEndSbn` (line 1137, a call ended) and
`system` `StatusUpdateMissedCallCount` (`systemApp.js`, line 559).

## Events that open the screens

| Action | Call |
|---|---|
| Resume the active audio source (what the Home Entertainment tile does) | `framework.sendEventToMmui("system", "SelectEntertainment")` (`systemApp.js`, line 1927) |
| Open the recent calls list (the Communication list item) | `framework.sendEventToMmui("system", "SelectCallHistory")` (`systemApp.js`, line 790) |

## Delivery while Home is shown

In the desktop simulator (see [[Stock GUI in desktop Opera]]), `btaudio` frames sent while Home
is shown reach a `_handleMessage` wrapper, load the `btaudio` app, and leave the context at
`HomeScreen`. `GetCallHistory` with `LastAll` and limit 5 answers with items from page code.

Not yet confirmed on a unit: that MMUI sends `btaudio` metadata while the audio screen is not
shown, and that a page-code `GetCallHistory` leaves the stock Recent Calls screen working.
