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

### Raw CAN at the OBD-II port (observed on an MX-5 ND)

The head unit does not receive the steering angle on this car, but the OBD-II port carries it.
Observed with an ELM327 v1.5 clone over the Bluetooth serial link of the unit (see
[[Wi-Fi and Bluetooth]]), engine idling or off with the ignition on, protocol ISO 15765-4 CAN 11/500:

- The port passes ordinary broadcast traffic: 32 different 11-bit IDs in 81 frames, among them
  `0x075`, `0x076`, `0x086`, `0x130`, `0x165`, `0x202`, `0x215`, `0x240`.
- Steering angle: ID `0x086`, bytes 0-1 big-endian, `(raw - 16000) * 0.1` degrees at the wheel.
  Ten frames taken while the wheel was turned from side to side read from -407.3 to 405.5. The
  sign is positive to the left: a wheel held about 90 degrees left read 95.2.
- The zero of that angle is not always the straight-ahead position. In one session (ignition on,
  engine off) the frame read exactly 16000 with the wheel about 90 degrees left, and 15057 (-94.3
  degrees) after the wheel was turned lock to lock and centred. The offset stayed after the turn.
  This fits a sensor that counts from its position at power-up. Starting the engine did not
  change the offset (still 15057 a minute later, car stationary). Not established: whether driving
  restores the absolute angle, and whether another byte of the frame marks it as valid.
- On this adapter a filter change takes effect only after the next request. `ATCF`, `ATCM` or
  `ATCRA` followed directly by `ATMA` keeps the previous filter, which after a reset passes no
  broadcast frames. Working order for one ID: `ATCM7FF`, `ATCF086` (or `ATCRA086`), `ATCAF1`, any
  request such as `010C1` (its answer may be filtered out), `ATCAF0`, `ATMA`. For the whole bus use
  `ATCF000` and `ATCM000`. Monitoring works with the engine off.
- With a filter for `0x086`, `ATMA` streams about 80 frames per second without stopping. The
  counter in the frame advanced by one step on every frame in two runs (190 and 205 frames), so no
  frame was lost.
- Without a filter the adapter stops with `BUFFER FULL` after about 14 frames. Sending `ATMA`
  again every 100 ms gave about 100 frames per second over all IDs. `ATMR86` and `ATMT86` did not
  narrow the traffic.
- Request and response polling: about 16 answers per second for one PID (`010C1`). A request for six
  PIDs (`010B0C0E0F10113`) is answered about 13.6 times per second, in three frames.
- Monitoring limit of this adapter, 2-3 s per filter: `0x200` and `0x202` together ran at about
  135 frames per second without a stop. `0x075` and `0x076` at about 167 per second stopped once with
  `BUFFER FULL`. Wider filters (`ATCM7E8`, `ATCF200`) stopped about four times per second.
- Supported mode 01 PIDs: `01`-`07`, `0B`-`11`, `13`, `15`, `1C`, `1F`, `21`, `23`, `2E`, `2F`,
  `30`, `31`, `33`, `34`, `3C`, `41`-`45`, `47`, `49`, `4A`, `4C`, `51`, `52`, `55`, `56`, `59`,
  `67`, `68`, `6D`. Fuel rate (`5E`) and oil temperature (`5C`) are not supported.
- Module at request ID `0x760` (response `0x768`): `223201` is rejected (`7F 22 31`), `223302`
  returns `1E78` (meaning not established), `222B0D` returns `FFFF` with the brake state not
  recorded.

#### Frame contents (MX-5 ND)

Bytes are counted from 0, numbers are big-endian. "Checked" means that frames captured on the car (engine idling, car
standing) decode to the expected value. The other rows come from the public tables listed below.

| ID | Bytes | Signal | Status |
|---|---|---|---|
| `0x202` | 0-1 | engine speed, `/ 4` rpm | checked: 758 rpm at idle |
| `0x202` | 2-3 | vehicle speed, `* 0.01` km/h | checked at 0 only |
| `0x202` | 4-5 | accelerator pedal; byte 4 `/ 2.5` % (another table: both bytes, `/ 640`) | checked: 0 to 100 %, engine off |
| `0x215` | 0-1, 2-3, 4-5, 6-7 | wheel speeds FL, FR, RL, RR, `(raw - 10000) * 0.01` km/h | checked at 0 only |
| `0x086` | 0-1 | steering angle, `(raw - 16000) * 0.1` degrees, left positive | checked; the zero may be shifted, see above |
| `0x082` | 2-3 | steering angle, `raw * 0.05 - 1600` degrees, left positive | checked: follows `0x086`, with the same zero |
| `0x078` | low 12 bits of 3-4 | brake, `(raw - 156) / 2.56` %, limited to 0-100 | checked: raw 150-153 at rest, up to 462 pressed hard with the engine off |
| `0x165` | 2-3 | not the clutch, as public tables say: the value follows the engine (about 0x1800 at a warm idle) and does not react to the pedal | checked with the engine off and running |
| `0x050` | 3 | clutch pedal switch: 1 released, 2 pressed; about 10 frames per second | checked: more than 30 presses in one minute, the shortest about 0.2 s |
| `0x165` | 0-1 | `0x4680` or `0x9700`; probably the brake pedal switch (`0x9700` = pressed) | seen in four captures, not tested on its own |
| `0x165` | 6-7 | gear ratio times 1000. The published ratios of the 6-speed manual gearbox are 5.087, 2.991, 2.035, 1.594, 1.286 and 1.000. Byte 6 alone is 19, 11, 7, 6, 5 and 3, which matches a public table (19 neutral or 1st, 11 2nd, 7 3rd, 6 4th, 5 5th) | `0x13DF` = 5087 in neutral, reverse and all six gears with the car standing, engine off and running; not captured while driving |
| `0x165` | 4 | `0x10` lever in neutral, `0x08` in a gear | checked for all gears, engine off and running |
| `0x165` | 3-4 | reverse: byte 3 `0xC3` instead of `0xC0`, byte 4 plus `0xC0` | checked, engine off |
| `0x420` | 0 | coolant temperature, `raw - 40` degrees C | checked: 14, the same as mode 01 PID `05` |
| `0x075`, `0x076` | 2-3 (low 12 bits), 4-5 | probably lateral acceleration and yaw rate (`0x075`), longitudinal acceleration (`0x076`): the values rest near their middle (2000, 18000) and carry sensor noise | scale not known |
| `0x240` | 0-1 | probably steering torque | not checked |

Loggers sold for this car also list lambda, manifold pressure, fuel flow, fuel level and an oil pressure switch for its
CAN bus; their IDs are not public. Coolant temperature, manifold pressure, throttle position, lambda and fuel level
are also available as the supported mode 01 PIDs `05`, `0B`, `11`, `44` and `2F`.

Other points:

- `0x082` does not help to find a shifted zero of `0x086`: both read 0 at the same wheel position in two captures.
  In one of them, with the wheel straight at the start, `0x086` read -2.2 and a turn of about 90 degrees to each side
  gave -105 to 105, so the zero was right in that session.
- Mode 22 on the engine module (request `0x7E0`), engine cold and off: `221310` answers `62 13 10 12 70`; with
  `(A * 256 + B) / 100 - 40` this is 7.2 degrees C. The public
  signal set `OBDb/Mazda-MX-5` lists the same request and formula as the engine oil temperature, from model year 2016.
  A later reading with the engine off gave 15.1 degrees C
  with the coolant at 22; in the first one the coolant was at 14. Not compared with a warm engine yet; whether the engine module measures or models the value is not known. `220519` (distance since the oil change on other
  cars) is rejected (`7F 22 31`).
- Tire sensors: public lists give mode 22 on the module at request `0x720` (response `0x728`), `222A05` to `222A08`
  for pressure (one byte, `* 0.01373` bar) and `222A0A` to `222A0D` for temperature (one byte, `- 50` degrees C). On
  the tested EU car, standing with the ignition on, the module answers but has no values: all four pressures are
  `FF` in three rounds, and all four temperatures are rejected (`7F 22 31`). The car probably has no sensors in the wheels.
  Not read while driving, when such sensors transmit.
- The same module answers `2261B1` with `1D`: 29, listed as fuel in whole liters. Not compared with the gauge.
- An adapter that lost its link while monitoring goes on monitoring. The first command after a new connection only
  stops it (`STOPPED`, `?`), so send the reset twice.
- An ELM327 has one filter and one mask. The mask `ATCM57B` with the filter `ATCF002` passes `0x082`, `0x086` and
  `0x202` together (IDs `0x002`, `0x006`, `0x282`, `0x286`, `0x206` also match and were not seen on the bus). Not
  tried: the sum may exceed what the adapter can forward.
- The mask `ATCM729` with the filter `ATCF000` passes `0x050`, `0x082` and `0x086` together, about 160 frames per
  second. Two recordings of 45 and 60 s, with music over Bluetooth at the same time, lost no `0x086` frame (its counter had no
  gap). Frames arrived in bursts, up to 0.25 s apart.

Sources: `mazda_2017.dbc` of commaai/opendbc (other Mazda models of the same period), `can_db/mazda_mx5_nd.md` of
timurrrr/RaceChronoDiyBleDevice (2019 MX-5), a shared CAN mapping sheet for Autosport Labs RaceCapture, the AiM
document "Mazda MX5-ND" 1.01 (channel list only), `gitgc/mx5-miata-nd2-obd-can` (clutch, ND2).

## Verified on

Stock rootfs of firmware `cmu150_EU_74.00.324A` (static analysis: symbol names and configuration
files). Live signal list: a bench unit on the same firmware, no vehicle CAN traffic.

## Open questions

- Value scaling per signal (offsets 10000 and 4000 seen as zero on a bench unit). The client libraries ship no introspection XML, but the modules in
  `/jci/vbs/modules/` do (see [[Head-Up Display (HUD)]] for `com.jci.vbs.navi`).
- Update rate per signal.
- Whether `WheelSpeedNotification` carries per-wheel speeds.
