---
tags: [cmu150, hmi, jci-ui, desktop, simulation]
---

# Stock GUI in desktop Opera

The stock `/jci/gui` web root runs outside the unit in desktop Opera 12.10
(Presto 2.12, the engine of the unit's browser), provided three stub WebSocket
servers stand in for the native backend. This allows screens to be viewed and
images or styles to be checked without a head unit.

See [[01-architecture-and-boot]] for the boot chain and [[02-messaging-bus]]
for message formats.

## Setup

- Serve the stock web root over HTTP (for example `http://127.0.0.1:8760/jci/gui/index.html`).
  The socket host is taken from the page URL, so the stubs listen on the same host.
- Stub servers on the stock ports and subprotocols:
  MMUI `:2700` `ihu-guiifm-protocol`, AppSDK `:2800` `ihu-appsdk-protocol`,
  DBAPI `:2766` `ihu-dbapi-protocol`.
- An 800x480 page area. A headless X server (Xvfb) works; screenshots can be
  taken from the X display.
- `index.html` loads `../../data/integration/developer_mode_GuiConfig.js` when
  present, so serving `/data/integration/` from a local folder gives a place for
  logging hooks without touching stock files.
- Replacing any stock file (PNG, CSS) is done by serving a local copy at the
  same URL path ahead of the stock tree.

## Frames needed to reach Home

1. The GUI connects and sends `event Global.GetStartupSettings` (uiaId `common`).
   No answer is required: after 20 s `GuiFramework._getStartupSettings` applies
   defaults (region North America, `en_US`, 12 h clock, Fahrenheit, miles,
   vehicle type `J36`) and continues.
2. The GUI sends `event Global.InitGui`.
3. The backend sends, in this order, sharing one trailing sequence character:
   - `{"msgType":"ctxtChg","uiaId":"system","ctxtId":"HomeScreen","contextSeq":<n>,"params":{}}`
   - `{"msgType":"focusStack","appIdList":[{"id":"system"}]}`
   - `{"msgType":"transition","enabled":false}`
4. The GUI draws the Home menu (`MainMenuTmplt`) and about one second later
   sends `InitializeGuiComplete`.

`ctxtChg` and `focusStack` alone load the app but draw nothing: the template is
created only in `GuiFramework._transitionChange(false)`.

Each `ctxtChg` / `focusStack` / `transition` frame ends with one extra
character, the sequence counter read by `Websockets.js` MMUI `onmessage`. A
`ctxtChg` starts a new value; the `focusStack` and `transition` that belong to
it reuse that value.

## Other screens

The same three-frame set with another `uiaId` / `ctxtId` switches screens, for
example `system/Applications`, `system/Entertainment`, `fmradio/StationList`.
The `focusStack` for an app screen is `[{"id":"<uiaId>"},{"id":"system"}]`.

Data for a screen comes from two sources:

- **MMUI `msg` frames** routed by `msgId` to the app's `_messageTable`:
  `{"msgType":"msg","msgId":"<id>","uiaId":"<uiaId>","params":{"payload":{...}}}`.
  Send these after the template is up.
- **DBAPI requests** from the GUI:
  `{"msgType":"method","msgContent":{"api","methodName","reqId","params"}}`.
  The answer is `{"msgType":"methodResponse","msgContent":{...}}` with the same
  `api`, `methodName` and `reqId` (the callback key is their concatenation) and
  the result in `params`.

Example, FM station list: after `fmradio/StationList` is shown, the msg
`StationListStatusInfo` with `{"StationListStatus":"AVAILABLE"}` makes the app
request `radio/FmStationList`. A response with
`{"eCode":0,"count":N,"totalCount":N,"stationList":[{"stationName","frequency","genre","piCode"},...]}`
fills the list.

## Feeding the media and settings apps

A backend that answers the events below makes the radio, USB audio and
Settings screens behave as on the unit. All names are the ids the apps use;
payload fields are listed by name only.

### FM and AM radio (`fmradio`, `amradio`)

- Msg `RadioTunerStatus`, payload `radioTunerStatus { freq, stationName,
  operationMode, picode }`. FM `freq` is in MHz (88.1), AM in kHz (1000).
  `operationMode` `NORMAL_MODE` is the settled state; the `SEEK_*` modes only
  describe a seek in progress.
- FM only: msg `StationListStatusInfo` with `StationListStatus` `AVAILABLE`
  makes the app request the list over DBAPI `radio/FmStationList`; the reply
  carries `eCode`, `count`, `totalCount` and `stationList` (frequency in MHz).
  AM has no list request.
- Events from the controls: `TuneUp` and `TuneDown` (payload `stepCount`),
  `ForcedSeekNextStart` and `ForcedSeekPreviousStart` (the matching `Stop`
  events need no answer), `SelectStationName` (payload
  `FMStationData.FMFrequency`, list item), `SelectFavoritesStation` (payload
  `radioData.frequency`, preset button). A tuner change is shown only after a
  new `RadioTunerStatus` arrives.

Band limits and step per region (the stock apps' `_stepCountData` tables; the GUI
steps by these values and wraps from the high end to the low end):

| Region | FM low-high (MHz), step | AM low-high (kHz), step |
|---|---|---|
| North America | 87.7-107.9, 0.2 | 530-1710, 10 |
| Europe | 87.5-108.0, 0.1 | 153-279 and 531-1602, 9 |
| Japan | 76.0-90.0 (wide band 76.0-99.0), 0.1 | 522-1629, 9 |
| China/Taiwan | 87.5-108.5, 0.1 | 153-279 and 531-1602, 9 |
| 4A sub-regions | per sub-region table | 5 kHz: 530-1620, step 5; 9 kHz: 522-1629, step 9; Australia and UAE: 531-1602, step 9; other: as Europe |

### USB audio (`usbaudio`)

- Device msgs: `TimedSbn_ConnectionStatus` (`status`, `usb`, `name`,
  `deviceId`, `type`), `MetadataBrowsingPossible` (`deviceId`, `isEmpty`,
  `isEmptyRadio`; enables the root menu entries) and `DeviceSelected`
  (`deviceId`).
- Playback msgs: `NowPlayingData` (`filters` with `filterEnum` and
  `idLevel1` to `idLevel3`, `playListName`, `trackId`, `trackIdOffSetInList`,
  `repeatMode`, `shuffleMode`), `ObjectInfo` (`trackIndex`,
  `trackIdOffSetInList`, `genre`, `artist`, `title`, `album`),
  `PlaybackStatus` (`deviceId`, `trackDuration`, `elapsedTime`) and
  `PlayerState` (`playerState` `PLAY` or `PAUSE`).
- The `Songs` context takes a `ctxtChg` payload `path` that selects the
  browse request. The list is read over AppSDK `usbms/BrowseContext`
  (request `browseContext { offset, count }`, reply `browseContextReply {
  totalCount, itemList [{ itemName, itemId, itemType }] }`); item type 2 is
  a playable file. `usbms/GetAlphabet` is answered with an empty `item` list.
- Events: `PlaySongIndex` (payload `filter`, `objectId`), `BrowseSongs`,
  `SongList`, `SelectRootFolder`, `SelectSourceMenu`; transport buttons send
  `Global.Play`, `Resume`, `Pause`, `Next` and `Previous` to uiaId `common`.

### Bluetooth audio (`btaudio`)

- Track msgs (`btaudioApp.js` `_messageTable`): `ObjectInfo` (payload
  `songDetails`: `titleInfo`, `artistInfo`, `albumInfo`, `albumArtPath`,
  `trackDuration`, `isGracenoteUpdate`), `ElapsedTime` (payload `time`),
  `PlayerState` (payload `playerState`), `DeviceCapability` (payload
  `capability`, selects the AVRCP 1.0/1.3/1.4 button set).
- The app stores the last `songDetails` in `_cachedSongDetails` and
  `_elapsedTime` whatever context is shown; it updates the screen only in the
  `NowPlaying*` contexts.
- `SBN_ObjectInfo` (payload `titleInfo`) shows the track title as a timed
  status bar notification (`SbnTrackInfo`, type E). It is meant for track
  changes while another screen is shown.
- Transport buttons send `Global.Play`, `Pause`, `Next` and `Previous`
  (`_umpButtonConfigAVRCP1x`).
- Not yet checked on a unit: whether MMUI sends `ObjectInfo` and `ElapsedTime`
  while `btaudio` is not the top of the focus stack.

### Home menus (`system`)

- Msg `StatusMenu` (`statusMenu { appName, appStatus }`) and `StatusMenuVisible`
  (`appName`, `state`) enable and show menu items; `StatusMenuUSBAudio` does
  the same for a USB source; `StatusUpdateAudioSource` (`statusAudio {
  audioSource, audioActive }`) sets the now-playing icon.
- An Entertainment item is enabled by its audio source id (`FMRadio`,
  `AMRadio`, `USB_A`, and others).
- Msg `VehicleConfigData` (`evData` `Old` or `New`, from the settings app)
  decides which apps the Applications list holds.

### Settings (`syssettings`)

Each tab reads a set of msgs named after the setting, and each control sends
one change event that is only shown as changed once the matching msg comes
back (a toggle stays greyed until then).

| Event (payload field) | Msg (payload field) | Values |
| --- | --- | --- |
| `SetDayNightAuto` (`displayDayNightAuto`) | `DayNightMode` (`dayNightSetting`) | Auto, Day, Night |
| `SetBrightness` (`brightnessValue`) | `Brightness` (`brightnessSetting`) | -5 to 5 |
| `SetContrast` (`ContrastValue`) | `Contrast` (`ContrastSetting`) | -5 to 5 |
| `SetToolTips` (`toolTips`) | `ToolTips` (`toolTips`) | On, Off |
| `Set_VR_Example` (`evData`) | `Get_VR_Example` (`evData`) | On, Off |
| `SetUnitsTemperature` (`unitsTemperature`) | `Temperature` (`temperatureUnits`) | Fahrenheit, Celsius |
| `SetUnitsDistance` (`unitsDistance`) | `Distance` (`distanceUnits`) | Miles, Kilometers |
| `SetGpsSync` (`enableGpsSync`) | `GPSSync` (`enableGpsSync`) | On, Off |
| `SetTimeFormat` (`formatTime`) | `TimeFormat` (`timeFormat`) | hrs12, hrs24 |
| `SetDaylightSavingTime` (`enable`) | `DayLightSavingsTime` (`dst`) | On, Off |
| `SetTimeZone` (`timeZone`) | `TimeZone` (`timeZone`) | index into the time zone list |
| `SetAndroidAuto` (`enable`) | `AndroidAutoSettings` (`enable`) | On, Off |
| `SetAppleCarPlay` (`enable`) | `AppleCarPlaySettings` (`enable`) | On, Off |

Other msgs the tabs read: `AndroidAutoAvailable`, `AndroidAutoConnection`,
`AppleCarPlayAvailable`, `AppleCarPlayConnection`,
`AppleWirelessCarPlayAvailable` (payload `enable`), `TemperatureUnit_Installed`
and `DistanceUnit_Installed` (payload `evData`), `LanguageSupported` (payload
`languageName { languageID, vrSupport, ttsSupport }`) and `SendCurrentTimeEpoch`
(payload `u32TimestampSec`, the status bar clock). The tab is chosen by the
event `Global.IntentSettingsTab` (uiaId `common`, payload `settingsTab`:
Display, Clock, Devices, System, HUD, Safety, Sound, Vehicle). The HUD, Safety,
Sound and Vehicle tabs belong to the `vehsettings` and `audiosettings` apps.

### Settings variants

Some tabs and items are built only when a gate holds. The region is the value
the framework reports (startup default North America).

| Tab or item | Reads | Hidden or changed when |
| --- | --- | --- |
| HUD tab (label AD-Disp, the Active Driving Display, a head-up display) | shared data `vehsettings` `HudInstalled`, set by msg `Hud_Installed` (payload `evData`) | not installed; the value is false when the `vehsettings` app starts |
| System: VRExamples (`Set_VR_Example`) | region | any region other than North America |
| System: Language (`SelectChangeLanguage`) | region, number of languages | region Japan with exactly one language |
| System: Temperature, Distance | msgs `TemperatureUnit_Installed`, `DistanceUnit_Installed` | the msg reports not installed |
| Clock: daylight saving (`SetDaylightSavingTime`) | region | any region other than 4A, Europe and North America |
| Clock: Adjust Time, time zone, daylight saving enabled | msg `GPSSync` | GPS sync is On |
| Communication settings: DownloadCallText, SMSNotifications, PresetMessages | region | region China/Taiwan |
| Communication settings: DownloadCallEmail (`SetDownloadCallEmail`) | region, shared data `email` `emailSupported` | region Japan or China/Taiwan, or email not supported |
| Devices: CarPlay row | msg `AppleWirelessCarPlayAvailable` | wireless support turns the row from a toggle (`SetAppleCarPlay`) into a submenu (`SelectAppleCarPlay`) |
| Devices: Network Management row | wireless CarPlay support, region | no wireless support and region North America or Japan |
| Devices: CarPlay and Android Auto rows | hidden flags cached from the `AppleCarPlayAvailable` and `AndroidAutoAvailable` msgs | the flag says hidden |

## Known differences from the unit

- `TypeError: 'this._isStack' is not a function` at `Websockets.js:297` is
  thrown on every `focusStack`. `_isStack` is a global function, not a method.
  The same error appears on the unit and does not stop the screen change.
- Without `VehicleConfigData` from the settings app, the Applications list
  shows only Fuel Economy Monitor.
- The clock shows `00:00` and logs `Time value is unreadable` until a time
  message is sent.
- No knob or touch input; screens are changed by sending context frames.
