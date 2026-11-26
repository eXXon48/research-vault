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

## Known differences from the unit

- `TypeError: 'this._isStack' is not a function` at `Websockets.js:297` is
  thrown on every `focusStack`. `_isStack` is a global function, not a method.
  The same error appears on the unit and does not stop the screen change.
- Without `VehicleConfigData` from the settings app, the Applications list
  shows only Fuel Economy Monitor.
- The clock shows `00:00` and logs `Time value is unreadable` until a time
  message is sent.
- No knob or touch input; screens are changed by sending context frames.
