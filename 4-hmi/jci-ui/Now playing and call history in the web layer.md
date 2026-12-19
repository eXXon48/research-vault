---
tags: [cmu150, hmi, mmui, dbapi, btaudio, usbaudio, fmradio, amradio, dab, phone]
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
| `btaudio` | `ObjectInfo` | `songDetails { titleInfo, artistInfo, albumInfo, trackDuration, albumArtPath }` | `trackDuration` in ms; `albumArtPath` is a local image file (for example `/tmp/<id>_btaudio.jpeg`), `""` = no cover |
| `btaudio` | `ElapsedTime` | `time` | ms |
| `btaudio` | `PlayerState` | `playerState` | `PLAYING`, `PAUSED`, `STOPPED`, `SCAN_FWD`, `SCAN_BKD` |
| `usbaudio` | `ObjectInfo` | `title, artist, album` (also `trackIndex`, `genre`) | |
| `usbaudio` | `PlaybackStatus` | `deviceId, trackDuration, elapsedTime` | seconds |
| `usbaudio` | `PlayerState` | `playerState` | `PLAY`, `PAUSE`, `STOPED` (stock spelling) |
| `usbaudio` | `CoverArt` | `path` | local image file, `"None"` = no cover; the stock app appends a `?time` query because the file name can stay the same for the next song (line 2363) |
| `fmradio` | `RadioTunerStatus` | `radioTunerStatus { freq, stationName, operationMode, picode }` | `freq` in MHz (`88.1`); `-1` when cleared |
| `amradio` | `RadioTunerStatus` | `radioTunerStatus { freq, stationName, ... }` | `freq` in kHz |

Message table lines: `btaudio/js/btaudioApp.js` 856-866, `usbaudio/js/usbaudioApp.js`
2359-2362, `fmradio/js/fmradioApp.js` 963, `amradio/js/amradioApp.js` 642.

`btaudio` time values above `2147483647` mean "unknown" (the device sent no value).

Opera loads both cover paths directly as an `<img>` source.

## Radio text and DAB labels

FM radio text and the DAB labels are not in the messages. The stock apps read them from the
radio database over DBAPI when a message says they changed; the reply arrives in
`msg.msgContent.params`, `eCode` 0 means success.

| Source | Call (`api` `"radio"`) | Reply fields | Read again on |
|---|---|---|---|
| FM | `FmNowPlayingMetadata`, params `{ region }` | `radioText`, `trackTitle`, `artistName`, `albumName`, `genre`, `albumArtPath`, `stationLogoPath` | a station change (`RadioTunerStatus`), `MetaDataInformation`, `MetaDataChangeNotification` |
| DAB | `DabNowPlayingContext`, params `{}` | `serviceName` (station), `ensembleName`, `componentName` | `ChannelInfo`, `MeataDataInfoChange` (stock spelling), `DabTunerStatus`, `ClearLabel` |
| DAB | `DabNowPlayingMetadata` | `radioText` | as above |
| DAB | `DabDLPlusNowPlayingMetadata` | `songName`, `artistName`, `albumName`, `genre`; `eCode` -9996 = no DL+ data | as above |

FM `region` is `"NA"` for `REGION_USA` and `"Other"` for every other region
(`fmradio/js/fmradioApp.js`, `_setButtonConfig`); the region arrives in `fmradio`
`RegionInformation` `payload.region`. On an EU unit with `"Other"`, `radioText` carries the RDS
text, for example an artist and title line. DAB call sites: `dab/js/dabApp.js` 588-592, message
table 446-456. FM: `fmradioApp.js` 1048 and 1925-1931, message table 963-976. Text fields may
carry trailing spaces.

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
| Next / previous track | `framework.sendEventToMmui("common", "Global.Next")`, `"Global.Previous"` |
| Pause / resume | `framework.sendEventToMmui("common", "Global.Pause")`, `"Global.Resume"` |

The `Global.*` transport events work from any context, including a page-code screen over Home.
On FM, AM and DAB, `Global.Next` and `Global.Previous` step through the favorites. Radio has no
pause: MMUI logs `Global.Pause` as an entertainment event it does not handle and passes it to
the system app.

## Delivery while Home is shown

In the desktop simulator (see [[Stock GUI in desktop Opera]]), `btaudio` frames sent while Home
is shown reach a `_handleMessage` wrapper, load the `btaudio` app, and leave the context at
`HomeScreen`. `GetCallHistory` with `LastAll` and limit 5 answers with items from page code.

On a unit, MMUI sends `btaudio`, `usbaudio` and radio messages while Home is shown, and a
page-code `GetCallHistory` works next to the stock Recent Calls screen.

## Empty call history after a failed phonebook import

`GetCallHistory` answers `eCode` -9996 (no data) when the phone's import failed. The contacts
app logs the import state in `UIA_Contacts_PbStatusCb`: `Importtype` 16 is the contacts import,
1, 2, 4, 8 and 15 are the call histories; `ImportError` 11 is a failed contacts import, after
which the call history is cleared too. The phone's sharing settings are not the cause when
contacts and call history access are already allowed. Deleting the phone from the unit and
pairing it again clears the error; the import then completes and the history fills.

A normal import after the phone connects runs in two parts. The four call histories (types 4, 8,
2, 1) come first, within about 3 s, up to 25 entries each. The contacts (type 16) follow about
85 s later. Until then the contacts list is empty. `Importstatus` 19 together with a
`pb_pbsil_delete_cb` warning appears after each part, in successful imports too: it is not a
sign of failure. Only `ImportError` 11 marks a failed import.
