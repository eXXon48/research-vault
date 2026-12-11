---
tags: [cmu150, audio, audio-manager, dbus]
---

# Audio Source Registration

How an audio source (a "stream") is registered with the Audio Manager (AM), how it is arbitrated
and selected, and how the AM switches the audio path.

## Overview

- The AM is a Lua daemon. Its stream types, arbitration matrix and control logic are Lua bytecode
  files on the read-only rootfs.
- The AM is not an app registry. Each source client opens a session over D-Bus and registers its own
  stream at run time.
- When a stream gains focus, the control logic for its name mutes, switches the entertainment mux
  (softvol ALSA PCMs) and tells the vehicle bus the new source.
- A new client needs no AM config change if it uses an existing stream type (`Media`) and an unused
  stream name. It then gets arbitration but no mux switching, unless it uses a stream name that
  already has control logic.

Related: [[Audio Architecture]] (stack, ALSA devices), [[04-app-anatomy]] (Entertainment menu rows),
[[02-messaging-bus]] (MMUI), [[SM Service Graph]].

Sources: Lua sources and bytecode, ELF strings, `sm.conf`, `asound.conf` of the stock firmware.
Lines marked *(inferred)* are derived from constants or symbol names.

## Reference

### Components

| Piece | Path | Form |
|---|---|---|
| Audio Manager daemon | `/usr/bin/audioMgr.lua` | Lua 5.1 bytecode (`release/7462_/src/audioMgr.lua`), started by SM |
| Source matrix (stream types, arbitration) | `/usr/share/audio_management/audioMgr_SourceMatrix_JCI.lua` | Lua bytecode |
| Control logic (per-stream mux and VBS actions) | `/usr/share/audio_management/audioMgr_ControlLogic_JCI.lua` | Lua bytecode |
| Audio Control daemon (mux and mixer over ALSA) | `/usr/bin/audioCtrl.lua` + `audioCtrl_Config_JCI.lua` | Lua bytecode |
| Amplifier daemon | `/usr/bin/audioAmp.lua` + `audioAmp_Config_JCI.lua` | Lua bytecode |
| Client library | `/jci/lib/libaudiomanagement.so` (`audiomanagement.c`) | C, exports `AUDIO_AMSERVICE_*` wrappers |
| Sample client | `/jci/am/am-client` | ELF; opens 3 sessions, registers 3 streams, exercises focus |
| Shared Lua helpers | `/usr/share/lua/5.1/xse/{audioUtils,dbusUtils,commonUtils,pluginUtils,coroutineLock}.lua` | `audioUtils.lua` is bytecode (holds bus and object names) |

`/jci/am/SourceMatrix.lua`, `ControlLogic.lua` and `ControlConfig.json` are plain-text copies in an
older format and are not loaded: the SM launch line points at `/usr/share/audio_management/`. The
`/jci/am/` copies list fewer streams (`Pandora`, `Stitcher`, `BTMUSIC`, `USB`, `iPod`, `AM`, `FM`,
`Navi`, `BTHF`, `VR`) and a single `Cabin` destination.

### Launch and configuration

SM (`/jci/sm/sm.conf`) starts, in dependency order:

1. `audio_config` (`/jci/am/audioconfigupdate.sh`): creates the `/data/asound.conf` link if absent;
2. `audio_start` (`start_audio.sh`): runs `dbus-tracker` on both buses;
3. `audio_control`;
4. `audio_amplifier`;
5. `audio_manager`.

The `audio_manager` entry runs `/usr/bin/audioMgr.lua` with:

| Argument | Value |
|---|---|
| `-m` (matrix) | `/usr/share/audio_management/audioMgr_SourceMatrix_JCI.lua` |
| `-l` (control logic) | `/usr/share/audio_management/audioMgr_ControlLogic_JCI.lua` |
| `-g` / `--app` | `unix:path=/tmp/dbus_service_socket` |
| `--hmi` | `unix:path=/tmp/dbus_hmi_socket` |
| ready flag | `/tmp/dbus/com.xsembedded.service.AudioManagement` |

- The matrix and control-logic paths are fixed arguments in the SM configuration, and both files are
  on the read-only rootfs. No `/data` or `/data_persist` override exists for them.
- The audio services carry `reset_board="yes"`: an exit of `audio_manager`, `audio_control` or
  `audio_amplifier` reboots the board.

### D-Bus surface

Two buses, both `dbus-daemon` instances with `<allow_anonymous/>` and an allow-all default policy
(`/etc/dbus-1/service.conf`, `hmi.d/jci_hmi.conf`, `service.d/jci_service.conf`). The service bus also
listens on `tcp:port=3000,bind=*`.

| Bus | Socket | Object on `com.xsembedded.service.AudioManagement` | Role |
|---|---|---|---|
| service (APP) | `/tmp/dbus_service_socket` | `/com/xse/service/AudioManagement/AudioApplication` | source clients: sessions, streams, focus |
| HMI | `/tmp/dbus_hmi_socket` | `/com/xse/service/AudioManagement/HmiMode` | HMI side: source (mode) selection |

The helpers use the interface string `com.xsembedded.ServiceProvider`. Related services:

| Name | Object | Methods |
|---|---|---|
| `com.xse.service.AudioControl` | `/com/xse/service/AudioControl` | `setMux`, `getMux`, `setMixer`, `getMixer` |
| `com.xsembedded.service.AudioAmplifier` | `/com/xse/service/AudioAmplifier` | — |
| `com.xsembedded.service.xsesvc2dbus` | `/com/xse/service/xsesvc2dbus` | VBS gateway: `SetMute`, `SetUnMute`, `SourceSelect`, `GetActiveSource`, `GetMuteStatus` |

#### Source-client methods (service bus)

Payloads are JSON strings (`cjson`).

| Method | Payload fields | Notes |
|---|---|---|
| `openSession` | `busName`, `objectPath`, `destination` | returns a numeric `sessionId`. `busName`/`objectPath` is where the AM calls the client back. Destination default is `Cabin`. |
| `registerAudioStream` | `sessionId`, `streamName`, `streamModeName`, `streamType`, `focusType` | `focusType` ∈ `permanent`, `transient`. An empty `streamModeName` = not selectable from the HMI. One stream per session. |
| `requestAudioFocus` | `sessionId`, `requestType`, `forceReq` | `requestType` ∈ `request`, `query` (would it be granted), `queue`. The error `sessionId %d MUST be transient` exists on this path for a non-transient session. |
| `audioActive` | `sessionId`, `playing` | the client signals real audio start and stop. `audioActive(false)` has a timeout (`iAudioActiveFalseTimeout`), after which the AM calls it internally. |
| `abandonAudioFocus` | `sessionId`, `reason` | — |
| `closeSession` | `sessionId` | — |

| Error | Meaning |
|---|---|
| `ERR_INV_OP` | invalid operation |
| `ERR_INV_SESSION` | unknown session |
| `ERR_DUP_STREAMNAME` | stream names are unique per destination ("Duplicates not allowed") |
| `ERR_INV_STREAMTYPE` | type not in the destination's request matrix |
| `ERR_INV_FOCUSTYPE` | invalid `focusType` |
| `ERR_AUDIO_DISABLED` | audio disabled |
| `ERR_INV_MODE` | invalid mode |

Callbacks from the AM, on the `busName`/`objectPath` given at `openSession`:

| Callback | Values |
|---|---|
| `onAudioFocusChange` | `gained`, `lost`, `temporarilyLost`, and mixed variants |
| `onRequestAudioFocusResult` | `granted`, `failed`, `abandoned`, would-fail, would-be-granted |

Both carry `streamName`, `streamType` and `newFocus`. The AM suppresses a callback if the session is
already in that state.

#### HMI methods (HMI bus)

| Method or signal | Payload |
|---|---|
| `openSessionHMI`, `closeSessionHMI` | — |
| `getMode`, `getModeList` | — |
| `setMode` | `{"sessionId":N,"newMode":"<streamModeName>"}` |
| `ChangeToPrevMode` | switch back to the previous source |
| signal `onModeChange` | `activeMode` |
| signal `onModeListChange` | `modeList` |

- `setMode` makes the AM find the session whose stream registered that `streamModeName`
  (`FindModeSession`; only selectable streams are searched) and run a focus request for it.
- A failed switch returns `ERROR: Unable to change to %s at this time`.
- The MMUI system module (`libjciuiasystem.so`) links `libaudiomanagement.so` and uses
  `openSessionHMI` / `setMode` *(inferred from symbols)*.

### Stream types and arbitration

Stream types are defined in the request matrix of the source matrix (bytecode). A
`registerAudioStream` with a type that is not in the destination's matrix fails with
`ERR_INV_STREAMTYPE`.

- **Request-matrix types:** `Media`, `CPMedia`, `AAMedia` (`TypeGroup1`, mutually exclusive),
  `InfoUser`, `InfoMix`, `InfoSystem`, `LowAlert`, `VR`, `Telephony`, `HighAlert`, `MP911`,
  `IncomingRg`, `CPAlerts`, `CPInCall`, `CPTel`, `CPAltAudio`, `CPSiri`, `AAGuidance`,
  `AAGuidanceNoMix`, `AAVR`.
- **Priority-matrix names:** `SYSVR`, `BTRVR`, `EMAIL`, `PHONEBOOK`, `BTHFVOL`, `RINGTONEVOL`,
  `Navi`, `NaviAlt`, `NAVIVOL`.

Verbs, for each pair of requested × current stream:

| Verb | Effect |
|---|---|
| `Allow` | play; suspend the current stream |
| `Switch` | play; terminate the current stream (its client receives `lost`) |
| `Deny` | refuse |
| `Suspend` | suspend |
| `Mix` | play mixed with the current stream |
| `NA` | not applicable (default: deny) |
| `Prio_Switch` | priority switch |

Examples: `Media` requested while `Media` is active → `Switch` (new music replaces the old);
`Telephony` vs `Media` → `Media` suspended; `MP911` overrides almost everything.

The matrix also supports `typeOverrides` and `nameOverrides` (per-stream-name action overrides),
and a CarPlay check service (`DipoCheckRequest` / `DipoCheckResult` on its own bus name).

### Control logic

The control logic (bytecode) is keyed `Cabin → <streamName> → <event>`. Events: `pre_gained`,
`post_gained`, `pre_gainedMIX`, `pre_lost`, `pre_temporarilyLost`, `audioActive_true`,
`audioActive_false`, `pre_granted`, `pre_timeout`.

A stream name with no entry is accepted. The AM logs
`Stream %q (Destination %q) has no control logic. (not an error)` and performs no mux or VBS action.

The generic action, the same in the older text copy and in the loaded bytecode:

| Event | Action |
|---|---|
| `pre_gained` | mute (`SetMute`) → 50 ms → `AudioControl.setMux{name,input}` → VBS `SourceSelect` → 50 ms |
| `pre_lost` | mute → `setMux{input="off"}` |
| `audioActive_true` | unmute |

Stream names in the loaded control logic: `LM AM FM HAR CD AUX TV DVD XM USB USBVIDEO iPod Pandora
Stitcher SCREENREP AHA BTMUSIC TA DAB MLENT BTECA BTECAALERT BTHF BTHFALERT SYSVR BTRVR EMAIL SMS
PHONEBOOK BTHFVOL RINGTONEVOL CPINCALL CPTELEPHONY CPALERTS CPSIRI CPMEDIA AAVR AAMedia CPDEFAULT
CPDEFAULTIN Navi NaviAlt NAVIVOL CPALTAUDIO AAGuidance AAGuidanceNoMix`.

For the entertainment path the constants are: mux `entertainment_mux` with inputs
`entertainmentMuxUsbIn`, `entertainmentMuxBtsaIn`, `entertainmentMuxMlIn`; VBS name `CMUMEDIA`.

| Stream names | Mux input |
|---|---|
| `USB`, `USBVIDEO`, `iPod` | `UsbIn` |
| `Pandora`, `Stitcher`, `AHA`, `BTMUSIC` | `BtsaIn` |
| `MLENT` | `MlIn` |
| `AM`, `FM` | own inputs |

The pairing is verbatim in the older text copy for Pandora, Stitcher, BTMUSIC (`BtsaIn` / `BT-A`),
USB, iPod (`UsbIn`), AM and FM. For the loaded file it is *(inferred)*.

### Mux PCMs

`/etc/asound.conf` (→ `/data/asound.conf`, templates `.LHD` / `.RHD`) says: *"These ALSA cards and
mixer elements are part of the Entertainment Mux"*. Each mux input is a named softvol PCM whose
control element carries the mux-input name. `AudioControl.setMux` switches the elements.

| PCM (write here) | softvol control (card 0) | Slave | Stock writer |
|---|---|---|---|
| `entertainmentUsb` | `entertainmentMuxUsbIn` | `generic_asymed` | `/jci/usbm/usbms` (USB media) |
| `entertainmentBtsa` | `entertainmentMuxBtsaIn` | `generic_asymed` | `/jci/bds/bds` (Bluetooth audio) |
| `entertainmentMl` | `entertainmentMuxMlIn` | `generic_asymed` | none (comment: "for mirror link media streams"); no JCI binary references it |
| `carplayMainAudio` | `carplayMuxCarPlayIn` | CarPlay chain | CarPlay |
| `androidautoMainAudio` / `…VR` | `aautoMuxAAutoIn` / `aautoMuxAAutoVRIn` | Android Auto chain | Android Auto |
| `informationGeneric`, `informationNavi`, `informationNaviAlt` | `informationMux*In` | — | TTS, navigation prompts |

- All `entertainment*` PCMs are `plug` front-ends: any input sample rate, 2 channels
  (`route_policy duplicate`), `min_dB -100`, `max_dB 0`.
- The `audioCtrl` configuration lists `entertainment_mux` inputs `UsbIn`, `BtsaIn`, `MlIn`, `AMIn`,
  `FMIn`. `AMIn` and `FMIn` are handled by an `extHdlr` script (tuner path).
- Mixer `IHU_Mixer` has the muxes `entertainment`, `information`, `vr`, `telephony`, `alert`,
  `carplay`, `carplayinformation`, `aauto`, `aautoinformation`.

### Stock sources

- Each source's native business-logic module opens its own AM session on the service bus and
  registers a stream. Modules that contain the string `registerAudioStream`:
  `/jci/radio/svcjciradio.so`, `btmusic/svcjcibtmusic.so`, `usbm/blmjciusbm.so`, `cd`, `dvd`,
  `auxin`, `dab`, `xm`, `xmaudio`, `bthf`, `bteca`, `btrvr`, `navi`, `pb`, `msg`,
  `carplay/blmjcicarplay.so`, `aapa/blmjciaapa.so`. The audio data goes to a mux PCM (for example
  from `usbms` or `bds`).
- Pandora, Stitcher and Aha are MMUI modules `libjciuiapandora.so` (uiaid 10),
  `libjciuiastitcher.so` (29) and `libjciuiaaharadio.so` (30), loaded through
  `/jci/mmui/mmui_config.xml`. Their stream names use the Bluetooth-audio mux input.
- The GUI never talks to the AM. Entertainment rows carry `audioSourceId` + `mmuiEvent`
  (`SelectRadioFM`, `SelectUSBA`, `SelectPandora`, …). The MMUI system module
  (`/jci/mmui/uia/libjciuiasystem.so`) implements each as a compiled handler
  (`GUIIFM_Process_System_Select<X>_Evt` → `UIA_SYSTEM_Event_Select<X>`) and runs an
  `AudioSourceManager` (`selectApp`, `setLastModeStack`, reconnect timers, `GoToActiveSource`). The
  set of `Select*` events is fixed in that library; an unknown `mmuiEvent` string has no handler.
- The UI learns the active source from the MMUI message `StatusUpdateAudioSource`
  (`payload.statusAudio.audioSource`). `systemApp.js` shows the Now Playing icon on the row whose
  `audioSourceId` matches. The set of values is native.
- Hardware keys reach the Opera UI as DOM key events. Track next and previous are handled by the
  current MMUI module and context.

### Requirements for a source client

1. Connect to `/tmp/dbus_service_socket`, own a bus name and export a method handler for the
   callbacks.
2. `openSession` → `registerAudioStream` → `requestAudioFocus`.
3. On `gained`: write PCM to an `entertainment*` PCM and call `audioActive`.
4. When done: `abandonAudioFocus`, `closeSession`.

`am-client` and `libaudiomanagement.so` implement this sequence.

- Registration needs no AM config change as long as `streamType` exists in the matrix (`Media`) and
  `streamName` is unused. An unlisted name gets arbitration (`Media` × `Media` = `Switch`, so the
  previous source receives `lost`) but no mux or VBS action.
- A stream name that already has control logic, and whose stock client is not running (for example
  `MLENT`, `AHA`, `DAB`, `SCREENREP`, `HAR`, `DVD`, `AUX`), gets mux selection without editing the
  control logic. A stock module must not already have registered that name
  (`ERR_DUP_STREAMNAME`).
- From the HMI side, the source is selected with `HmiMode.setMode(streamModeName)` on the HMI bus.
  Any HMI-bus client can open an HMI session; the bus policy is allow-all.
- A new name in the control logic, a new type in the matrix, a new native `Select*` event or a new
  MMUI module requires changing rootfs files: `/usr/share/audio_management/*`,
  `/jci/mmui/mmui_config.xml`, `/jci/sm/sm.conf`, compiled module `.so` files. None of them has a
  `/data` override. `/data/asound.conf` is the only audio configuration file on a writable path.

### Navigation prompts (verified on a unit)

A third-party client plays navigation prompts through the information mux with the stock
`Navi` stream name. The `ServiceProvider.Request(methodName, jsonArgs)` calls, in order:

```
openSession          {"busName": <own bus name>, "objectPath": <own path>, "destination": "Cabin"}
registerAudioStream  {"sessionId": N, "streamName": "Navi", "streamModeName": "",
                      "streamType": "InfoMix", "focusType": "transient"}
requestAudioFocus    {"sessionId": N, "requestType": "request", "forceReq": false}
audioActive          {"sessionId": N, "playing": true}
```

Focus is granted and the AM selects the `NAVI` mux input. PCM written to `informationNavi`
(`aplay -D informationNavi file.wav`, 48 kHz S16_LE) is heard. Whether and how much the entertainment source is lowered meanwhile is not measured.
When done: `audioActive` with `"playing": false`, then `abandonAudioFocus {"sessionId": N,
"reason": ""}` and `closeSession {"sessionId": N}`. A reboot also clears the session. This works
while no stock navigation module has registered `Navi`.

`Cabin` is the only destination in the loaded configuration (`audioMgr_ControlLogic_JCI.lua`,
`audioMgr_SourceMatrix_JCI.lua`, `audioAmp_Config_JCI.lua`).

Prompts play on the driver side only, by design. `informationNavi`, `informationNaviAlt`,
`informationCarPlayAltAud` and `informationAndroidAutoAltAud` end in the `routeLeft*` PCMs, which mix
the input to the left output channel and silence the right one ("route mono or stereo input to the
left channel only"). The control logic has a `MuteDriversSideMedia` action, and media passes through
`genericLRCrossover` → softvol `driversideMute` → `dmix_48000`; `asound.conf.RHD` swaps the channels
in `genericLRCrossover` and its siblings. This setup mutes media on the driver side while a prompt
plays.

The mechanism, from the compiled control logic (`luac -l` of the `/usr/share/audio_management/*.lua`
bytecode):

- `srcMixList` = `Navi`, `NaviAlt`, `NAVIVOL`, `CPALTAUDIO`, `AAGuidance`, `AAGuidanceNoMix`. For
  these streams `pre_gainedMIX` calls `MuteDriversSideMedia("mute")` and `pre_lostMIX` calls it with
  `"unmute"`.
- `MuteDriversSideMedia` calls `AudioControl.setMixer` with `{name: "Generic_Mixer",
  coefficient: {input: g_driversSide, output: "out", value: 0 | 99}, unit: "percent"}`, then waits
  0.35 s on mute. `g_driversSide` is `"left"`.
- In `audioCtrl_Config_JCI.lua`, `Generic_Mixer` has the inputs `left` and `right` (default 99 each).
  Its handler clamps the value to the element's volume range and writes it to the `Front Left` or
  `Front Right` channel of the ALSA softvol `driversideMute`, which every ALSA entertainment path passes through (broadcast radio does not)
  (`genericLRCrossover` → `driversideMute` → `dmix_48000`).
- Separate from this, the amplifier gets a vehicle-bus `SourceSelect` for the `NAVI` / `CPALTAUDIO`
  sources. A second source slot carries `DUCKING_OFF` unless `/tmp/user/duckingON.cpalt` exists; the
  source matrix creates that file only for CarPlay alternate audio. Amplifier-side ducking is
  therefore requested for CarPlay prompts only.

Any client on the service bus can call `AudioControl.setMixer` on `Generic_Mixer` the same way, for
example to lower both media channels to a partial level while a prompt plays instead of muting one
side. The stock `pre_lostMIX` restores only the `left` input to 99.

Details that matter when changing this behaviour:

- `/etc/asound.conf` is a symlink to `/data/asound.conf`, which in turn is a symlink to
  `/etc/asound.conf.LHD` or `/etc/asound.conf.RHD` on the read-only rootfs. SM service
  `audio_config` (`/jci/am/audioconfigupdate.sh`) creates it by software flavor, and only when
  `/data/asound.conf` does not exist yet (`cmu150_EU` → LHD). The file ALSA reads is the rootfs
  template.
- The two templates differ only in the `ttable` of `genericLRCrossover` and its siblings (left and
  right swapped). The four `routeLeft*` PCMs are identical in both.
- `routeLeft` ← `informationNaviVol`, `informationNaviAltVol`, `informationCarPlayAltAudVol`;
  `routeLeft_CP_tel` ← `informationCarPlayTelAltAudVol`; `routeLeft_CP_siri` ←
  `informationCarPlaySiriAltAudVol`; `routeLeft_AA` ← `informationAndroidAutoAltAudVol`. The first
  three use `ttable.0.0 0.5`, `ttable.1.0 0.5`; `routeLeft_AA` uses `1.0` / `1.0`. `ttable.0.1` and
  `ttable.1.1` (the right output) are `0.0` in all four. Setting them to the left-output values does
  **not** centre the prompt (measured, see "Information path in hardware" below); it only halves the
  level of channel 0 in the three `0.5` routes.
- `driversideMute` is a softvol with `min_dB -100.0`, `max_dB 0.0`, `resolution 100`. The
  `Generic_Mixer` handler clamps the value to the element's `volrange` and writes it as the raw
  control value, so `99` = 0 dB and one step is about 1 dB (`89` ≈ -10 dB).
- The audio manager loads the `-l` file with `loadfile(path)`, calls the chunk with the argument
  `"module"` and asserts that the result has `ControlLogic`. If `loadfile` fails it logs
  `WARNING: Project control logic not loaded, no control logic used` and runs without control logic.
  The `-l` path comes from the `audio_manager` line of `/jci/sm/sm.conf` (identical line in
  `sm_WCP.conf`); that service has `reset_board="yes"`.
- In the control logic chunk, `pluginCmds_AudioCtrl` and `socket` are locals set once from
  `require` and `g_driversSide` is the constant `"left"`; none is reassigned later.
  `MuteDriversSideMedia(args)` takes `args[1]` = `"mute"` | `"unmute"` and `args[2]` = stream name,
  and sleeps 0.35 s after a mute for every stream. It is upvalue `MuteDriversSideMedia` of
  `M.init`, which reads it when building the event tables, so replacing that upvalue before `init`
  runs (`debug.setupvalue`, Lua 5.1) changes the action for every stream in `srcMixList`.

### Information path in hardware (measured on a unit)

- The information (navigation prompt) path plays **only channel 0 of `hw:0,0`, on the driver-side
  speakers**. With AM focus held for a `Navi` stream, a stereo test signal written through
  `asymed` with audio in channel 1 only is not heard. Channel 1 of the information path goes nowhere,
  so `routeLeft*` cannot centre a prompt, and the stock left-only routing is the only routing that
  is heard at full level.
- Without AM focus, PCM written straight into `dmix_48000` is not heard on either channel: the
  information mux is closed until the AM selects it.
- `driversideMute` sits only in the ALSA entertainment chains: `generic_asymed` and
  `telephony_asymed` play through `genericLRCrossover` → `driversideMute` → `dmix_48000`; their
  inputs are the entertainment-mux sources `entertainmentMl`, `entertainmentUsb`, `entertainmentBtsa`
  and the CarPlay / Android Auto main audio. `asound.conf` has no PCM for the tuner (FM / DAB), so
  broadcast radio does not pass `driversideMute`. A driver-side drop of radio during a prompt comes
  from outside ALSA; how `Generic_Mixer` `right` sounds on USB / Bluetooth / phone-projection media
  is not measured.
- The amplifier service (`/usr/bin/audioAmp.lua` with `audioAmp_Config_JCI.lua`) is a generic
  zone/knob service. Its knobs are volume and the audio profile (`Bass`, `Treble`, `Balance`,
  `Fade`, `CenterPoint`, `AutoPilot`), sent to the vehicle bus (`vbs_SetVolume`,
  `vbs_SetAudioProfile`). It has no per-source position or navigation-channel setting; `Balance` /
  `Fade` move every source at once.
- A navigation prompt is announced to the external amplifier on the vehicle bus as an interrupt
  source. On focus the AM sends `SourceSelect(["NAVI","NONE","NONE","NONE","NONE","NONE"])`
  (`Source1 = NAVI`); the amplifier answers `Source Select[SourceIndex = DAB, InterruptIndex = NAVI,
  DuckingState = NONE]`. On focus loss it sends `SourceOff = NAVI` (fourth parameter) and the
  amplifier reports `InterruptIndex = NONE`. Mixing the prompt over the main source, and lowering
  broadcast radio on the driver side, is done by the amplifier while `InterruptIndex = NAVI`. The
  channel-0-only result above was measured in this state with DAB as the main source; with a CMU
  media source (USB, Bluetooth, projection) as `SourceIndex` it is not measured.
- `SourceSelect` is served by `com.jci.vbs.am` (`/com/jci/vbs/am`, module
  `/jci/vbs/modules/libjcimod_am.so`). Of its six string arguments the module reads only `Source1`,
  `Source2` and `SourceOff`; `Source3`, `CMU_Audio_Left` and `CMU_Audio_Right` are ignored.
  `Source1` and `SourceOff` map to a source index; only `Navi`, `NAVIVOL` and `NAVI` map to the
  navigation index, and only that index is sent to the amplifier as an interrupt (interrupt slot 1).
  Every other name (`SYSVR`, `NAVIVR`, `RINGTONE_PROMPT`, `BTHFALERT`, ...) is sent as a main-source
  change. The interrupt message has three states: on with ducking, on without ducking
  (`Source2 = "DUCKING_OFF"`, used by the stock control logic for CarPlay alternate audio while
  `/tmp/user/duckingON.cpalt` is absent), and off. The message carries no channel, position or level
  field, so where the amplifier plays the interrupt is fixed in the amplifier.
- Measured on a unit with DAB as the main source, the interrupt raised directly with `dbus-send`
  and a prompt written straight into `dmix_48000`: the prompt is heard only from CMU channel 0,
  on the driver side; channel 1 is silent. The driver-side radio drops while the interrupt is on
  and returns about 3 s after `SourceOff`. With `Source2 = "DUCKING_OFF"` the result is the same,
  and the amplifier reports `DuckingState = NONE` in both cases: this amplifier ignores the
  no-ducking request. No `SourceSelect` argument centres the prompt or keeps the radio up.
- Main-source switches measured the same way (radio stops in both, and comes back with
  `SourceSelect(DAB, NONE, NONE, <source>)`): `RINGTONE_PROMPT` (reported back as `RINGTONEVOL`)
  plays CMU stereo on the **rear** speakers only, channel 0 left and channel 1 right; `SYSVR` is
  reported back as `RINGTONEVOL` too and sounds the same; `BTHF` (reported as `BTHF`) also plays
  stereo on the rear speakers only, with or without `Source2 = "DUCKING_OFF"` (the module reads
  `Source2` only for the navigation interrupt). The amplifier groups the other names: `NAVIVR`,
  `BTRVR`, `EMAIL`, `PHONEBOOK`, `BTHFALERT` → `RINGTONEVOL`; `BTECA`, `BTECAALERT` → `BTHF`;
  `SCREENREP` → `CMUMEDIA`. `ALARM` is its own source: the amplifier plays its FM tuner, and CMU
  audio is not heard. After a series of such direct switches (bypassing the AM) the Bluetooth
  hands-free link stopped connecting (`Connection Terminated By Local Host (0x16)`, BDS stuck in
  `Disconnecting`) until a SafeReboot; the exact trigger is not isolated. `CMUMEDIA`
  plays CMU stereo on the **front** speakers, channel 0 left and channel 1 right. The only source
  that the amplifier mixes over broadcast radio is the `NAVI` interrupt.

## Verified on

Stock rootfs of firmware `cmu150_EU_74.00.324A` (static analysis). The navigation prompt sequence
was run on a unit with that firmware.

## Open questions

1. The exact D-Bus wire form: method names and argument signatures of the `ServiceProvider`
   interface (JSON string arguments per method), and the callback method names and signature at the
   client's object path. They are defined in the generic-request handlers of
   `libaudiomanagement.so` / `dbusUtils.lua`.
2. Which `streamModeName` values the stock modules register, and whether the MMUI system module
   calls `setMode` for the Entertainment rows (visible with `getModeList` at run time).
3. Which stock stream names are registered at run time with no phone or USB stick attached; this
   decides which names are free.
4. The exact stream name → mux input / VBS name table in the loaded control logic. The behaviour of
   `setMux` + `SourceSelect` for `MLENT` / `AHA` with no stock writer. Whether the vehicle-bus
   gateway accepts an unknown VBS source name.
5. Whether PCM written to `entertainmentMl` is audible when `entertainmentMuxMlIn` is selected
   (softvol default state, `generic_asymed` chain, DSP routing).
6. The `focusType` that media streams use (`permanent` or `transient`), the `audioActive` timeout
   (`iAudioActiveFalseTimeout`) in the loaded matrix, and the conditions for `ERR_AUDIO_DISABLED`
   (`bDisableAudioAtStartup`).
7. Whether the MMUI system module shows a non-stock stream in Now Playing, the status bar or
   last-source resume (`lastModeStack`), and what happens to the current module context when AM
   focus moves to an unknown stream.
8. How hardware next, previous and volume keys behave when the active AM stream is not one of the
   module-owned sources. Volume is on the ALSA / amplifier side; track keys are on the module side.
9. D-Bus access from a process outside SM: socket owner and mode (`service.d/jci_service.conf` has
   `allow user="*"`, `allow own="*"` and eavesdropping enabled; the HMI-bus file was not compared),
   and AM cleanup when a client holding focus disappears from the bus.
10. The effect of an AM exit, given `reset_board="yes"` (for example a malformed request crashing the
    Lua daemon).
