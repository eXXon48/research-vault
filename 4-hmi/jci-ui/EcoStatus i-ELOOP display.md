---
tags: [cmu150, hmi, ecoenergy, i-eloop, mx-5]
---

# EcoStatus i-ELOOP display

How the `ecoenergy` app draws the i-ELOOP screen (Fuel Economy Monitor, `ControlStatus`
context) and where the per-model graphics come from. Paths are under
`/jci/gui/apps/ecoenergy/`.

## Files

- App: `js/ecoenergyApp.js`.
- Control: `controls/EcoStatus/js/EcoStatusCtrl.js` and `controls/EcoStatus/css/EcoStatusCtrl.css`.
  The CSS file has CRLF line endings.
- Images: `controls/EcoStatus/images/`. Per-model car layers are separate files
  (`Car_BottomLayer_<model>.png`, `Car_TopLayer_<model>.png`, `Car_Glow_<model>.png`).
- The MX-5 (J12A) has its own folder, `images/EcoStatus_J12A_Assets/` (23 files).

## Vehicle model

- The app reads the model from shared data: `framework.getSharedData("syssettings", "VehicleType")`.
- The value is a string such as `SETTINGS_VehicleModelType_J12A` (MX-5),
  `SETTINGS_VehicleModelType_J36`, `SETTINGS_VehicleModelType_J78A`, `SETTINGS_VehicleModelType_J03A`.
- The app passes it to the control as the `vehicleType` control property of the `ControlStatus`
  context.
- The control applies it in `setdiv(value)`, which appends model suffixes to the layer class
  names. For J12A, `_changeStyleForJ12` switches the layers to the `*_J12` classes.

## MMUI messages

`ecoenergyApp.js` registers these message handlers:

| Message | Handler |
|---|---|
| `iELoopCntrlStatus` | `_setIEloopDataMessageHandler` |
| `iELoopEffectiveData` | `_setiEloopEnergyMsgHandler` |
| `iELoopEffectiveRate` | `_setiEloopEffectiveRateMsgHandler` |

`iELoopCntrlStatus` carries `payload.iELoop_CntrlStatus`:

| Field | Values | Cached as |
|---|---|---|
| `capacitor` | `LVL_0` … `LVL_6` | `capChgLvl` 0–6 |
| `motor_generator` | `NO`, `LEVEL1` … `LEVEL10` | `rgnPwrLvl` 0–10 (other values: -1) |
| `CapToElc_B_Actl` | `YES` / other | `electLdUsgLvl` (copied as is) |

The handler forwards the cached data to `EcoStatusCtrl.setIEloopData()` only while the current
context is `ControlStatus`. Mild-hybrid models use a separate payload, `MHybrid_CntrlStatus`
(`mhybrid_capacitor`, `mhybrid_motor_generator`).

## Display states

`setIEloopData` picks the state from `rgnPwrLvl` and `electLdUsgLvl`:

| Condition | State | Display |
|---|---|---|
| `rgnPwrLvl > 0` | `REGENERATION` | Charge arrows from the alternator to the capacitor |
| `rgnPwrLvl == 0` and `electLdUsgLvl == "YES"` | `DEGENERATION` | Capacitor powers the electrical loads |
| `rgnPwrLvl == 0`, otherwise | `BALANCED` | No flow |

The capacitor level animates towards the target one step at a time, through a timer. On J12A the
battery element gets the class `EcoStatusCtrlCarBattery_J12_0<level>`.

## Discharge (`DEGENERATION`) on J12A

- The discharge element has the id `EcoStatusDischargeJ12` and the class
  `EcoStatusCtrl_iEloop_BatteryToCarDischarge_J12`.
- `_arrowanimationJ12` starts `_startArrowAnimtions` on a 20 ms `setInterval`. In `DEGENERATION`
  it sets `visibility: visible` on the element and steps its `background-position` vertically by
  250 px per tick, from 0 to 4250, then wraps. In every other state it sets `visibility: hidden`.
  The animation is a sprite strip driven from JS, not a CSS animation.
- On discharge the control also sets the class `EcoStatusCtrl_iEloop_CarGlow_J12` on the car glow
  element (`iEloopCarGlow`). The CSS rule draws `EcoStatus_J12A_Assets/HEV_car_glow.png` in a
  709 × 371 box at `top: -8px; left: 47px`. The image therefore shows during discharge, although
  the image preload list has it commented out.
- Stacking order inside the container (all `z-index: auto` except the battery): bottom car layer,
  car glow, tyres, battery (`z-index: 8`), alternator, charge arrows, discharge element, top car
  layer. Both glow and discharge layers sit under the battery.

## Related

- [[apps-inventory]]
- [[04-app-anatomy]]
- [[Vehicle Data (VBS)]]
