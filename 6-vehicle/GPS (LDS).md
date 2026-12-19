---
tags: [cmu150, gps, lds, vehicle-data]
---

# GPS (LDS)

The Location Data Service (LDS), which owns the GPS receiver: its files, configuration and how the
receiver type is chosen.

## Overview

LDS is the SM service `jciLDS` (`/jci/lds/svcjcilds.so`). It reads NMEA from the receiver on
`/dev/ttymxc2` and publishes data on D-Bus (`com.jci.lds.control`, `com.jci.lds.data`). The legacy
board has an ST Teseo-family receiver; the WCP board has a u-blox receiver.

Related: [[Hardware and Firmware]] ("Board variants and SM configuration"),
[[Vehicle Data (VBS)]], [[Custom Apps (HMI)]], [[README|CMU150 research]].

## Reference

### Files (`/jci/lds/`)

| File | Role |
|---|---|
| `svcjcilds.so` | LDS service (SM service `jciLDS`) |
| `lds.xml` | configuration |
| `libjcilds-ublox.so` | u-blox support (referenced by `svcjcilds.so`) |
| `ubx_nmea` | ARM ELF helper (14 KB) |
| `lds-dbus-control-tester`, `lds-dbus-data-tester`, `lds-dbus-nmea-tester` | stock D-Bus test clients |
| `instConf.xml` | — |

### `lds.xml` (stock values)

| Setting | Value |
|---|---|
| `LDS_GPSDataSerialPort0` | `/dev/ttymxc2` (primary port; no secondary port) |
| `LDS_StartupMode` | `1`: LDS waits for D-Bus start/stop signals before processing GPS data |
| `LDS_InvalidDataTimeout` | 5 s |
| `LDS_NMEALoggerMode` | `0` (off); the log path would be `/jci/lds/nmea.log` |
| GPS hardware control | on for platforms `cmu140,cmu150,volans` |
| Firmware query | `$PSTMGETPAR,1500` |
| Ignore list | many `$PSTM*` sentences |
| Antenna supervision (ADC) | voltage channel 0 (660–734), current channel 4 (157–544) |

`$PSTM…` is the proprietary NMEA family of ST Teseo (STA80xx) receivers.

### Receiver selection

- `svcjcilds.so` has both paths: `LDS_UBX_isUblox`, `LDS_UBX_isJP`,
  `LDS_UBX_GPS_PowerUp/Down/Reset`, `LDS_DBUS_Ublox_PowerOff`, baud-rate setup.
- `sm_WCP.conf` passes `GPS=UBLOX` to `jciLDS` and adds a `stage_navi` dependency. `sm.conf` (legacy
  board) passes no GPS argument.

| Board | Receiver | NMEA |
|---|---|---|
| legacy | ST Teseo family | `$PSTM` proprietary sentences |
| WCP | u-blox | UBX |

### Reading the position over D-Bus

The data interface lives on the JCI service bus (`unix:path=/tmp/dbus_service_socket`), not on the
system bus. Bus name, object path and interface come from `/jci/lib/libjcilds-dbus-data-client.so`;
field names come from the format strings of `lds-dbus-data-tester`.

| Item | Value |
|---|---|
| Bus name | `com.jci.lds.data` |
| Object path | `/com/jci/lds/data` |
| Interface | `com.jci.lds.data` |
| Methods | `GetPosition`, `GetLastKnownPosition`, `GetSatelliteInfo`, `GetGPSFirmwareVersion`, `GetUbloxDiag` |
| Client library | `libjcilds-dbus-data-client.so` (`LDS_DATA_GetPosition`, ...); signals with signatures `(yy)`, `(iibiii)`, `(sibbbb)` |

```sh
dbus-send --address=unix:path=/tmp/dbus_service_socket --print-reply \
  --dest=com.jci.lds.data /com/jci/lds/data com.jci.lds.data.GetPosition
```

`GetPosition` reply, in order:

| # | Type | Field |
|---|---|---|
| 1 | `int32` | position accuracy (fix quality) |
| 2 | `uint64` | UNIX timestamp, UTC |
| 3 | `double` | latitude, degrees |
| 4 | `double` | longitude, degrees |
| 5 | `int32` | altitude, m |
| 6 | `double` | heading |
| 7 | `double` | velocity |
| 8 | `double` | hDOP |
| 9 | `double` | vDOP |

`GetLastKnownPosition` returns `uint64` timestamp, latitude, longitude.

- The call is a plain query and works while the HMI runs.
- Observed indoors on a bench unit: accuracy 2, timestamp 0, hDOP about 24 (weak fix). The
  timestamp stays 0 while the system clock is not set.

### Fix rate

- Stock output is 1 fix per second. `lds.xml` sets no rate; LDS reads what the receiver sends.
- A Teseo receiver takes its fix rate from its configuration data block, written with
  `$PSTMSETPAR` (RAM, lost at power-off unless saved with `$PSTMSAVEPAR`). The parameter ID for
  the rate on this firmware is not confirmed, and LDS may re-send its own setup on start.
- The kernel ships the USB serial drivers `cdc-acm`, `pl2303`, `ftdi_sio` and `usbserial`, so an
  external USB GPS receiver (10 Hz or more) appears as `/dev/ttyACM*` or `/dev/ttyUSB*` and can
  be read directly, outside LDS.
- Vehicle speed and acceleration arrive on D-Bus at about 10 Hz (see [[Vehicle Data (VBS)]]) and
  can fill the gaps between 1 Hz fixes.

## Verified on

Stock rootfs of firmware `cmu150_EU_74.00.324A`. The D-Bus query was run on a live unit with that
firmware.

## Open questions

- The exact receiver parts and their maximum fix rates. Public sources name the u-blox part NEO-M8L
  and the older receiver STA8088, and report about 2 fixes/s on STA8088 and about 10/s on u-blox,
  against 1 Hz in stock. None of this is confirmed on the unit.
