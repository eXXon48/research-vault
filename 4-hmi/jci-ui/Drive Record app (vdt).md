---
tags: [cmu150, hmi, jci-ui, vdt, vehicle-data]
---

# Drive Record app (vdt)

The stock app `vdt` is **Vehicle Data Transfer** (shown as **Drive Record** in the Applications
menu; Japanese strings call it ドライブログ, "Drive Log"). It is a **CAN data logger**, not a video
drive recorder: there is no camera, video or image path anywhere in the app or its services. It
records vehicle signals (speed, engine speed, accelerator, steering angle, accelerations, fuel
pulses, odometer, warning lamps, DTCs, GPS position) into binary log files and transfers them to a
phone app or to a USB drive. The feature set ("Drive Chart", "MyDoctor") targets the Japanese
market and is switched on per vehicle by end-of-line (EOL) configuration.

## Components

| Layer | Item |
|---|---|
| GUI app | `/jci/gui/apps/vdt/js/vdtApp.js` (UI spec "dri_vdt_details", 2013–2015) |
| GUI strings | `apps/vdt/js/vdtAppDict_<lang>.js` (short set) and `resources/js/vdt/vdtAppDict_<lang>.js` (full set) |
| MMUI module | `/jci/mmui/uia/libjciuiavdt.so` (log tag `MMUI_VDT`) |
| Logger service | `/jci/vdt/svcjcivdt.so`, SM service `jciblmVdt` (log tag `VDT`, `VDM`), D-Bus `com.jci.vdt` |
| Transfer service | `/jci/vdtcon/svcjcivdtcon.so`, SM service `jciVdtcon`, D-Bus `com.jci.vdtcon`, `com.jci.vdtconBca` |
| Vehicle signals | VBS module `/jci/vbs/modules/libjcimod_vdt.so`, D-Bus `com.jci.vbs.vdt` (see Vehicle Data (VBS)) |
| Client libraries | `libjcivdt_client.so`, `libjcivbsvdtclient.so`, `libjcivdtcon_dbus_cli_bind.so`, `libjcivdtcon_common.so`, `libjcivdtcon_hsm.so` |
| Config | `/jci/settings/configurations/blm_vdt-system.xml` (`vdtFactoryResetInitiated`), `blm_vdtcon-system.xml` (`FsProtocol/SnifferEnabled=false`, sniffer log `/tmp/vdtcon_fs_protocol.log`) |
| SMDB templates | `/jci/smdb/vdt_smdb.xml`, `vdm_vdt_*.xml` (all stored under `/data/`) |

`jciblmVdt` is `autorun="yes"`, depends on `jciVBS`, `settings`, `jciBLMSettings`,
`system_mazda_my14`, and has `save_at_shutdown="yes"`. `jciVdtcon` depends on `stage_usb` and
`jciBLMSettings`. Both start on every unit regardless of EOL configuration.

## Menu entry

`systemApp.js` (`_masterApplicationDataList`) holds two Applications entries, both
`isVisible: false` by default:

| appName | Label | MMUI event |
|---|---|---|
| `vdt` | `DriveRecord` → "Drive Record" | `SelectDriveRecord` |
| `vdt_settings` | `VehicleTelemetryTransfer` → "Vehicle Telemetry Transfer" | `SelectVehicleTelemetryTransfer` |

An entry becomes visible only when MMUI sends `StatusMenuVisible` with `appName` and
`state: "Visible"`. `vdt_settings` is in `_SpeedRestrictedApps` (greyed out at speed). There is no
`apps/vdt_settings/` GUI app in the firmware; its screens (`PhoneTransferSettings`,
`ConfirmONPhoneDataTransfer`) are served by the `vdt` app.

## Contexts

| Context | Template | Content |
|---|---|---|
| `DriveChartDetails` | `List2Tmplt` | Row 0: Start/Stop Recording Drive Log (with a countdown label while recording); rows 1..n: drive log files (`styleLock` items with lock/unlock and delete) |
| `ConfirmClearDriveChartData` | `Dialog3Tmplt` | "Delete this Drive Log Data?" Cancel / Delete |
| `RetryDelete` | `Dialog3Tmplt` | Delete failed, Cancel / Retry |
| `ProtectionError` | `Dialog3Tmplt` | "Only 1 protected file per Driver ID is allowed." |
| `PhoneTransferSettings` | `List2Tmplt` | On/Off toggle "Phone Data Transfer" |
| `ConfirmONPhoneDataTransfer` | `Dialog3Tmplt` | Back / Turn ON |

The MMUI module also has an `Idle` context. USB copy, clear-all and PIN strings exist in the
dictionaries but have no contexts in this app version.

## Messages (MMUI → GUI)

| Message | Payload | Meaning |
|---|---|---|
| `DriveFileList` | `FileList: {Log_Count, Driver_Files: [{DrvNickName, DrvLogNum, DriverTimeStamp, Protected_Status}]}` | Log file list; `DrvNickName` is a Driver ID name or `UNKNOWN` |
| `activateDeactivate` | `recordingStatus`: `FILE_WRITE_INPROGRESS`, `FILE_WRITE_COMPLETE`, `MANUAL_RECORDING_DISABLE`, `MANUAL_RECORDING_ENABLE`, `RECORDING_MAX` | Recorder state; manual recording is enabled/disabled by the service |
| `RecordingTimeElapses` | `RecordingTimeElapses: "true"` | Recording time limit reached |
| `EnableStopRecording` | `enablestoprecording: true` | Stop recording |
| `EOLConfig` | `Type`: `EOL_DRIVECHART_DISPLAY` / `EOL_MYDOCTOR_DISPLAY`, `Value`: bool | EOL feature flags |
| `HVD_Setting` | `VDT_Setting_Type`: `HVD_DriveChartDataMD` / `HVD_MyDoctorDataMD`, `is_HVDOnOff`: bool | Phone transfer setting state |
| `MDStatus` | `MDProcessStatus`: `MD_TRANSFER_INPROGRESS` / `_SUCCESS` / `_FAILURE` | Phone transfer progress |
| `SBNMessage` | `sbnmessage`: `ShowSuccessfulDataDeleteSBN` / `ShowDataCouldNotbeDeletedSBN` | Status bar notification |
| `Global.AtSpeed`, `Global.NoSpeed` | none | Driving lock (see below) |

Alert: `GUI_SuccessfulDataDelete_Alert` (wink "Drive Log Deleted").

## Events (GUI → MMUI)

| Event | Payload |
|---|---|
| `SelectStartRecording`, `SelectStopRecording` | none |
| `SelectClearLogData`, `SelectClearDriveData`, `SelectRetry` | `driverID_logNumber`, `deleteRequest: "CMU_FILE_DELETE_REQUEST"` |
| `SetProtectFilesOnOff` | `logNumber`, `onOffValue: "CMU_PROTECT_FILE_ON_REQUEST"` / `"CMU_PROTECT_FILE_OFF_REQUEST"` |
| `SelectCDCSetting` | `onOffValue: "DriveChartDataMD_ON"` / `"DriveChartDataMD_OFF"` |
| `TurnSettingON` | none |

## Recording

- Manual recording ("Start Recording Drive Log") is the one-hour log. The GUI runs its own
  60:00 countdown and stops at 0; the service also reports the limit via `RecordingTimeElapses`.
  The SMDB record `OneHourRecord` is 1,292,426 bytes.
- Logs are kept per Driver ID (six drivers, see the `driverid` app). One protected file per Driver
  ID is allowed; unprotected files are rotated.
- Automatic triggers in the service: a "5000" drive chart (`Drv5000Log`, 645,000 bytes),
  distance/time triggers, warning and indicator lamp history, ODR data, engine-oil maintenance,
  heater, brake, battery and customise-settings analysis files.
- Recording needs a valid `SDLevel` signal (`Sds_TotSD_Point_D_Actl_2`); otherwise the service logs
  "SDLevel is invalid. Cannot start 5000DriveChart Recording".
- Speed restriction is boolean only (see below): start, delete and the phone setting are disabled
  while `Global.AtSpeed` is active.

## Storage

The service creates this tree on `/data` (eMMC, writable):

```
/data/vdt/
  drvchart/            DrvCht_1-1-A, DrvCht_1-1-B
  drvchart/onehrlog/   DrvLog_Driver*   (one-hour logs)
  mydoctor/            WrnHis_2-1-A/B, OdrDat_2-1-C, DrvCht_1-2-A/B/D/E/F/G
  compress/  encrypt/  transfer/
```

Files are binary records; `compress/`, `encrypt/` and `transfer/` are staging directories for the
transfer path. The service also reads
`/config-mfg/fgsn.dat`. SMDB stores (`vdm_vdt_settings_data`, `vdm_vdt_onehrlog_data`,
`vdm_vdt_5000DrvLog_data`, `vdm_vdt_odr_data`, `vdm_vdt_custsetting_data`, `vdt_smdb` `DI0`..`DI5`)
live under `/data/` as well. `vdm_vdt_settings_data` holds the EOL flags
(`EOLDriveChartDisplay`, `EOLMyDoctorDisplay`, `EOLDriveChartDataTrans`,
`EOLDriveChart_Log_Distance`, all default `0`), `VTT_PhoneTransferSetting` (default `1`), per-driver
PINs, the VIN, vehicle type, brand, fuel type and per-trigger "transfer failed" flags.

## Transfer

`svcjcivdtcon.so` moves files to two kinds of target:

- **Mobile device** ("DTU"): Bluetooth SPP ("VDT SPP", the "Android VDT" serial port in the
  Bluetooth configuration) and iAP over USB or Bluetooth. Channel names: `USB_VDT_1`, `USB_VDT_2`,
  `BT_VDT`, `BT_ANDROID_VDT`.
- **USB mass storage**: `UMASS_Device_Status` and `UmassTransferProgress` signals; file groups sent
  are warning lamps, drive chart, ODR, 5000 drive chart, oil maintenance, heater, brake, customise
  settings, powertrain and battery analysis, and protected/unprotected one-hour logs. The current
  GUI has no context that starts a USB copy.

## D-Bus interface `com.jci.vdt`

Methods: `MMUI_Startup_Initiated(b)`, `DriveLogRecordingStatus(u)`,
`One_HrLog_File_Protect_Delete((yy))`, `File_List_Req()`, `DiagnosticsMode_Request(q)`,
`UserMode_Setting(q,b)`, `UserMode_Request(q)`, `PIN_Request(q,q)`, `Screen_Req(u)`.

Signals: `Drv_File_List((ya(syub)))` (count, then name / log number / timestamp / protected),
`UMASS_Device_Status(q)`, `MD_Device_Status(q,b)`, `ClearDataStatus(q)`,
`UmassTransferProgress(q,q)`, `ActivateDeactivateRecordingStatus(u)`,
`Send_Pin_Validation_Result(b)`, `Send_Pin_Updation_Result(b,q)`, `Send_EOLConfig_Status(q,b)`,
`Send_HVD_Setting(q,b)`, `Delete_DriveRecord_DataStatus(q)`.

The service is also a client of `com.jci.vbs.vdt`, `com.jci.vbs.navi` (GPS position),
`com.jci.vdtcon` and `com.jci.settings.blmvdt` (GPS time sync).

## EOL gating

The four EOL flags arrive from the VBS `vdt` module as signals `EOLDriveChartDisplay`,
`EOLMyDoctorDisplay`, `EOLDriveChart_DataTrans` and `EOLDriveChart_Log_Distance`, are stored in
SMDB and are forwarded to the GUI as `EOLConfig`. With the flags off, the menu entries stay hidden.

On an EU unit the services run and periodically try to push automatic
trigger files to a phone ("DTU not connected yet", retry flags written to SMDB), but no
`StatusMenuVisible` for `vdt` is sent and the Drive Record entry is not shown.

## Global.AtSpeed

`Global.AtSpeed` and `Global.NoSpeed` carry **no payload**. `libjciuiacommon.so` has no payload
serializer for them, and `Common._AtSpeedMsgHandler` / `_NoSpeedMsgHandler` only set a boolean
(`framework.common._atSpeed`) and forward the message to the focused app. Apps read the state with
`framework.common.getAtSpeedValue()`. The actual vehicle speed is not available to the GUI through
this message; the `vdt` service receives speed as the VBS signal `Veh_V_ActlEng`.

## Related

[[04-app-anatomy]], [[apps-inventory]], [[05-framework-modules]], [[Vehicle Data (VBS)]],
[[Touch Speed Restriction]], [[Wi-Fi and Bluetooth]], [[Boot Timeline]].
