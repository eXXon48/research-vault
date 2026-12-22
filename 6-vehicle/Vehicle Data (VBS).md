---
tags: [cmu150, vehicle-data, vbs, can, dbus]
---

# Vehicle Data (VBS)

Which vehicle signals reach the unit's user space, through which modules and D-Bus names, and what
the HMI web layer receives.

## Overview

```
CAN ─> VIP MCU ─> VIP messages (PIDs, not raw CAN IDs) ─> libjcimod_can (dispatch table)
    ─> VBS function modules (/jci/vbs/modules/libjcimod_*.so) ─> D-Bus com.jci.vbs.*
    ─> native services (vdt, navi, aapa, carplay, blm*, MMUI modules)
    ─> HMI (Opera): only what the MMUI modules forward
```

Speed, RPM, steering, boost and many other signals are available on D-Bus. The Opera layer receives
only derived values (fuel economy, i-DM assessments, the at-speed state). A live gauge needs a
native D-Bus client of `com.jci.vbs.*` that forwards values to the web layer.

Related: [[Custom Apps (HMI)]], [[GPS (LDS)]], [[Vehicle VIN]], [[Touch Speed Restriction]],
[[README|CMU150 research]].

## Reference

### Components

- `/jci/vbs/`: `svcjcivbs.so` (SM service `jciVBS`), `vbs.conf`, `vbs-mod-wrapper`.
- `libjcimod_can` groups VIP messages by function (Power Train, ECM Status, Engine Throttle, …).
- `vim_app` also references yaw and brake-control signals.

### Modules and D-Bus names

- Modules: `am`, `bcm`, `can`, `cd`, `diag`, `drvididm`, `eem`, `navigation`, `radio`, `settings`,
  `vdt`, `vwm`.
- D-Bus names: `com.jci.vbs.{am,bcm,cd,diag,drvididm,eem,mod_can,navi,navi.tmc,radio,settings,vdt,vwm}`.
- Client libraries expose one subscription symbol per signal: `VBS_<MOD>_<Signal>_enable`.

### Signals by module

From the client-library enables (selection):

| Module | Signals |
|---|---|
| `vdt` | `Veh_V_ActlEng` (vehicle speed), `VehVActlEng_D_Qf` (quality), `EngAout_N_Actl` (engine speed), `ApedPos_Pc_ActlArb` (accelerator), `Lateral_Acceleration`, `VehLong_A_Actl`, `SteWhlComp_An_Est` (steering angle), `OdoCount`, `FuelPulse`, `Ignition_Status`, `GlobalRealTime`, `Total_Distance`, `PCM_DTC`, `TCM_DTC` |
| `bcm` | `CarSpeedResp`, `WheelSpeedNotification`, `GearPosNotification`, `BrakePedalDepressedStatus`, `PrkBrkActvNotification`, `TransmChangeLeverPositionNotification`, `BatteryVoltageFlag`, `NoSpeedRestrict_TouchDisplay`, `VideoRestrictNotification` |
| `vwm` (≈295 signals) | `BoostPressure`, `AirAmb_P_Actl_2`, `AirAmb_Te_Actl_2`, `EngClnt_Te_Actl_2`, `SteeringColumnTorque`, `SteeringAngleChangeRate`, `SteerMtrCurrent_I_Actl`, `BpedMove_D_Actl`, `OilPressureWarning`, tire-pressure status FL/RL/RR, `ShiftIndicatorLight`, `SilGearPos_D_Dsply`, `Turn_Ind_Cmd_Left/Right`, `HeadLght_D_Actl`, `FirstRowBuckleDriver`, `DrvSlipCtlLamp_D_Rq`, `Dsc_B_Falt` |
| `eem` | hybrid, i-stop and eco signals |

Yaw rate has no client-library enable. It exists internally: `VBS_VDT_SendSignal_YawRate`
(`libjcimod_vdt.so`), `VBS_BUS_CAN_YawRate_BrakeControl` (`libjcimod_can.so`),
`VDM_UpdateCVD_YawRate` (`libjcivdm.so`), and in `vim_app`.

### Current vehicle data (CVD) database

`/jci/smdb/vdm_vdt_current_data.xml` (≈580 fields) is the VDM/VDT current-data store. Per-model
drive-chart PIDs are in `vdm_vdt_pid_data.xml`. Selected fields and stock defaults (a default value
means "no data"):

| Field | Default |
|---|---|
| `VehicleSpeed`, `EngineSpeed`, `AccelPedalPosition` | 0 |
| `SteeringWheel` | 32766 |
| `LongitudinalAccelerometer`, `LateralAcceleration` | 4000 |
| `YawRate` | 4094 |
| `BrakePressure` | 152 |
| `LatitudeByGPS`, `LongitudeByGPS`, `FuelPulse`, `Odocount` | 0 |
| `TransmissionGearPosition`, `TransmChangeLeverPosition`, `EngineLoad`, `EngClnt_Te_Actl`, `DR_IntakeAirTemp`, `DR_Slope`, `DR_ClutchSW`, `DR_NeutralSW` | 0 |
| `Battery_StateOfCharge` | 254 |
| `*_Qf` quality flags (brake pressure, longitudinal and lateral acceleration) | 1 |

- Observed while driving (petrol car, no hybrid): `EngineLoad` takes only 0 and 1 (1 near full
  throttle, pedal above about 70 %), so it is a flag, not a load percentage. `FuelPulse` is a
  wrapping 0-255 counter of injected fuel; its rate of change follows fuel flow, the volume per
  count is not documented. It is steady at idle (1.07-1.18 counts/s on three drives) and runs
  about 300-350 counts/km in town at 31-39 km/h average, which puts one count near 0.2-0.25 ml
  if typical consumption figures are assumed. Neither the CVD fields nor the D-Bus signals carry
  the instrument cluster's fuel economy, and `FuelGaugePosition` swings too much with sloshing to
  calibrate against. `EnergyFlow_*` and `HvEngPcm_Tq_Actl` belong to the hybrid
  energy-flow screen.
- Also present: i-DM driving-assessment counters (`DR_OpeAsses_*`, `*AssessPoint`), body
  customisation states (`CstmzStat_*`), HVAC, lamp and wiper states, hybrid energy flow, battery
  analysis records.
- `smdb_vdm_*.dat` under `/data` is the persisted copy. It is kept across a same-flavor update
  ([[Firmware Update]]).

### What the HMI web layer receives

- The stock apps `vdt`, `ecoenergy` and `idm` are fed by MMUI modules
  (`/jci/mmui/uia/libjciuiavdt.so`, `libjciuiaecoenergy.so`, `libjciuiaidm.so`,
  `libjciuiavehsettings.so`).
- They receive derived values only: fuel economy (current, cumulative, average), eco-graph data,
  i-DM assessments, and the speed-restriction state `Global.AtSpeed` / `Global.NoSpeed` (no
  payload, boolean only).
- `vdt` logs the VBS `vdt` signals into binary drive-log files under `/data/vdt/`; the GUI only
  gets the file list and recorder state (see [[Drive Record app (vdt)]]).
- No raw speed, RPM, yaw or wheel-speed stream reaches the Opera layer in stock firmware.

### Live signals on a bench unit

`dbus-monitor --address unix:path=/tmp/dbus_service_socket "type=signal"` (the service bus; the
HMI bus is `/tmp/dbus_hmi_socket`, both listed in `/tmp/dbus.env`). BusyBox `timeout` takes
`-t <seconds>`. Ten seconds on a bench unit with no vehicle CAN traffic:

| Interface | Member | Rate | Payload (bench) |
|---|---|---|---|
| `com.jci.vbs.bcm` | `CarSpeedResp` | ~10 Hz | `uint32 10000` |
| `com.jci.vbs.bcm` | `WheelSpeedNotification` | ~10 Hz | struct: `uint16 38670, 0, 10000, 10000, 10000, 10000`, `uint64 0` |
| `com.jci.vbs.vdt` | `Lateral_Acceleration` | ~10 Hz | `uint16` around 3993 to 4003 |
| `com.jci.vbs.vdt` | `VehLong_A_Actl` | ~8 Hz | `uint16` around 4003 |
| `com.jci.vbs.eem` | `CylinderDeactivation` | ~10 Hz | struct of 3 bytes: `0, 1, 0` |
| `com.jci.vbs.vdt`, `com.jci.vbs.vwm` | `GlobalRealTime` | 1 Hz | `uint32`, grows by about 10 per second |
| `com.jci.vbs.bcm` | `PASCDNotification` | 1 Hz | NMEA-style `$PASCD,…` sentence (dead-reckoning speed samples) |

- 10000 for the speeds and about 4000 for the accelerations match "zero" (the CVD defaults above
  use 4000 for the accelerometers). The exact scale is not confirmed: it needs a moving vehicle.
- `GlobalRealTime` counts in steps of about 100 ms and is not a calendar date
  (`2540246795` at RTC `1797702657`). The date comes from the RTC and GPS sync, see
  [[System Clock]].
- `WheelSpeedNotification` is `VBS_BCM_WheelSpeed_st` `(qqqqqqt)`: `id, len, FrontLeft,
  FrontRight, RearLeft, RearRight, TimeStamp` (introspection XML inside `libjcimod_bcm.so`).
  `com.jci.vbs.bcm` also has getters for the last value: `GetCarSpeed(u speedUnit)`,
  `GetWheelSpeed`, `GetGearPos`, `GetIgnitionStatus`.
- The update rate is set upstream of the SoC. The VIP MCU sends a PID message, and the bus module
  forwards each one as it arrives. `vdt` also runs a fixed 100 ms timer
  (`VBS_VDT_Initialize_100MS_Timer`). `vbs.conf` holds queue sizes and statistics settings, and
  no rate. The SoC never sees raw CAN, so about 10 Hz is the ceiling for speed and acceleration.
  Calling a getter more often only returns the same cached value.
- Engine speed, coolant and ambient temperature (`vwm`) were not sent on the bench. They are
  expected on change, with the engine running.

## Verified on

Stock rootfs of firmware `cmu150_EU_74.00.324A` (static analysis: symbol names and configuration
files). Live signal list: a bench unit on the same firmware, no vehicle CAN traffic.

## Open questions

- Value scaling per signal (offsets 10000 and 4000 seen as zero on a bench unit). The client libraries ship no introspection XML, but the modules in
  `/jci/vbs/modules/` do (see [[Head-Up Display (HUD)]] for `com.jci.vbs.navi`).
- Update rate per signal.
- Whether `WheelSpeedNotification` carries per-wheel speeds.
