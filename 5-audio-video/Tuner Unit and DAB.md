---
tags: [cmu150, tuner, tau, dab, dbus, can, diagnostics]
---

# Tuner Unit and DAB

AM, FM and DAB are received by a separate box, the tuner and amplifier unit (TAU). The CMU has no radio
chip. It sends commands to the TAU and gets status, lists and texts back over CAN (`libjcimod_can.so`).
RDS-TMC, HD Radio and VICS data come over the serial port `/dev/ttymxc4` (`jciTds`).

## Identification

`com.jci.vbs.diag.Data_Request(y)` on the service bus reads one data item. The answer is the signal
`GetData_Response (yay)`. The stock test menu uses the same request.

| Test menu code | Data id | Content | Value on an EU MX-5 (ND) |
|---|---|---|---|
| 84 | 9 | maker code | `02` = Panasonic |
| 85 | 10 | part number | `NA9H` (four characters only) |
| 93 | 11 | software version | `1003040A` |

`svcjcitestdiag.so` prints "Panasonic" for maker code 2 and "Invalid" for any other value.

The parts catalogue for Europe lists NA9H-66-DRXA, DRXB and DRXC as the tuner for the MX-5 ND with nine
speakers, "AM/FM;ETR(RDS & DAB)" (catcar.info). NA9G is the version with six speakers; NA9E and NA9F have
no DAB. The letters A, B and C are production periods: up to December 2015, up to July 2017, and later.

The label of an NA9H 66 DRXA (photo in a used parts listing) reads: Ref.No. CR-LM14F7JM, Panasonic
Corporation, Made in Malaysia, S/W NA9H 1003 0401, KA300, DC 12 V. The box has a grey antenna connector
marked "FM75" and a blue one. Forum posts name the blue connector as the DAB input.

For the Mazda3 (BM) the factory DAB retrofit has two parts: a tuner unit, BRE7-66-DRX without Bose or
BRE8-66-DRX with Bose, and the DAB antenna C830-V6-650 (mazda-forum.info thread 70619, December 2017;
mazda3revolution.com thread 233111).

No datasheet, service manual or board photo for CR-LM14F7JM was found. The DAB receiver chip is not named
in the CMU software and is not known.

## Inside the box

Board photos exist for two TAUs without DAB from the same family: BAAN 66 DRX (Mazda3 2017, Ref.No.
CQ-TM26E04M, board YEAP01D363) and GMM4 66 DRX (Mazda6 2016, board YEAP01A625). Both carry the same main
chips. Markings as read from the photos:

| Marking | Position | Role |
|---|---|---|
| 70F3933B, sticker or print "J71E-TAU" | IC401 | microcontroller, probably Renesas V850 family |
| Panasonic MN103SM60SUB | centre of the board | large Panasonic chip, probably signal processing |
| Panasonic MN66732ABUB | IC11, next to the FM antenna input | probably the AM/FM receiver |
| Epson, marking not readable | IC1608 | not known |
| Toshiba TB2931HQ | heat sink | four-channel amplifier |
| Toshiba TB2930HQ | heat sink | power supply |

The roles marked "probably" follow from position and part number prefix; no datasheet was found for them.

Both boards have empty places: a large chip with its own crystal (IC1000, X1000), two smaller chips and a
flat cable connector (CN906). All boxes have a second, lower level under part of the main board. Photos of
three market versions show what differs there: the European box has the blue DAB connector, the US box has
the XM connector in the same place, and the Japanese box has neither. The DAB receiver is therefore
probably an optional second board in that level. No photo of that board was found.

Sources: drive2.ru posts 484912391591560014 (Mazda3) and 598706347508253953 (Mazda6); market versions: mazda-si.net topic 16695.

`DAB_Get_TAUStatus` returned destination code 2 and configuration status 1 on a unit with working DAB.

## Tuner firmware

- The CMU update package 74.00.324A has no step for the TAU ([[Firmware Update]]). Its small controller
  steps are `ibc1`, `ibc2`, `gnss` and `vip`. A CMU update does not change the TAU software.
- No TAU flashing code was found in the stock updater, VBS, DAB and test menu modules. The test menu only
  reads the maker code, part number, software version and fault codes.
- Forum posts by people who convert the region of a TAU name three parts that hold its software and
  settings: the D70F3933B microcontroller, a 24C08 EEPROM and a Macronix MX25L1633 SPI flash (16 Mbit,
  SOP8). Not verified here. Sources: mazda3revolution.com thread 208858, mazda6club.com thread 445897.
- It is not known what the SPI flash holds, or if the DAB board has its own flash. No public dump was found.
  A search in December 2026 by software version, part numbers, Panasonic reference numbers and chip names
  found only requests for a dump, no file.
- Mazda bulletin 09-038/13 (2014 Mazda3, NHTSA document SB-10097965) corrects TAU faults, such as a version
  shown as "not available", by replacing the unit. It gives no reflash procedure.
- Later Mazda systems (for example CX-90, MX-30, Mazda3 from 2023) do update their "remote tuner" from USB,
  with `RT_7000R0A-*.kwi` files (NHTSA documents MC-10248344 and MC-11003357). That is another hardware
  generation. The files are not for this TAU.

## Commands

Service `com.jci.vbs.radio`, object `/com/jci/vbs/radio`.

`DAB_Control_Request (yy)`: type and value.

| Type | Function | Values |
|---|---|---|
| 0 | next or previous service | 1, 2 |
| 1 | next or previous ensemble | 1, 2, 3 (cancel, to be confirmed) |
| 2 | scan | 1, 2 |
| 3 | update the station list | 1 |
| 4 | DAB to FM link, or DAB to DAB link | 1, 2 |
| 5 | the other link setting | 1, 2 |
| 6 | band: Band III, L-band, both | 1, 2, 3 |
| 7 | diagnostic mode | 1 on, 2 off (as used by the test menu) |
| 8 | traffic announcements (TA) | 1, 2; 3 cancels a running announcement |

The type is not sent to the tuner. `libjcimod_radio.so` turns types 0 to 8 into separate tuner codes: 0x37, 0x55,
0x6D, 0x76, 0x79, 0xCA, 0xCB, 0xCC, 0xCE. It refuses any other type with result 0x68, so nothing reaches the
tuner. The frame is `A0 <code> <value> FF`.

`DAB_Command_Request (yyqq)`: requests for the ensemble list (1, 2), the component list (3, 4), radio
text (5) and labels (6; value 2 to 4 selects the label).

The frame is `A0 CD <type> <argument> <word 1> <word 2>`. Here the type goes out unchecked; the stock software
uses 1 to 6. The tuner's answer to other types is not known. No firmware file for the TAU is known, so a damaged
one could not be restored.

`DAB_DirectControl (ayqqy)`: tunes to a channel, ensemble id, service id and component id.

`dbus-send` cannot call these three methods, because it cannot send a struct.

Read without arguments: `DAB_Get_SignalStrength`, `DAB_Get_ChStatus`, `DAB_Get_ModeStatus`,
`DAB_Get_InfoStatus`, `DAB_Get_ListUpdateStatus`, `DAB_Get_Link_Status`, `DAB_Get_FMLink_Status`,
`DAB_Get_BandSelect_Status`, `DAB_Get_TAUStatus`, `DAB_Get_DABTA_OnOff_Status`.

## What the tuner reports

- DAB and DAB+ audio; the diagnostic page also knows the format DMB.
- Ensembles with channel number and name; services with names of up to 16 characters.
- Radio text, and DL Plus tags for title, artist, album and genre.
- Signal strength. In diagnostic mode also: hardware, software and DAB module version, signal in dBuV,
  audio bit error rate, broadcast format, number of ensembles and services, the PI code and the signal
  of the linked FM station.
- Traffic announcements (TA), only if the TAU reports them as equipped (see below).

There is no message for station logos, slideshow pictures, a programme guide or data services (see the
note on the navigation SD).

## Traffic announcements on DAB

`DAB_Get_DABTA_Config_Status` returns the "equipped" flag. The value comes from the TAU. The stock code
on the CMU only stores and forwards it, and has no command to change it.

On the TAU above (software 1003040A) the flag is 0. The HMI then ignores announcements and logs "DAB-TA
is not EQUIPPED(config=0, DABTASetting=1)". The setting was also requested directly while DAB played:

- `com.jci.dab.DABTA_Setting_Change_Req(i)` on the HMI bus, 0 = on, 1 = off.
- The request was posted to the TAU: "Posted DAB Control Request with Type = 8, Value = 2".
- `DAB_Get_DABTA_OnOff_Status` stayed 0 after "on" and after "off" (two runs). The TAU did not accept it.

TA on FM (RDS) is a separate function (`TA_Request`).

## Station data on the CMU

`/tmp/radio_database` (SQLite, in RAM) holds `Dab_ensemble_list`, `Dab_components_list`,
`Dab_current_playing_info` and `Dab_DLPlus_item_info`. The web layer reads them through the DBAPI
(`radio/DabEnsembleAndComponentList` and others).

The stock screen groups the station list by ensemble, without sorting. It shows no signal strength. The
band setting is hidden by a variant of the settings list. Tuner audio goes to the amplifier and does not
pass through the CMU.
