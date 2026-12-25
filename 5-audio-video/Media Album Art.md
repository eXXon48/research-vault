---
tags: [cmu150, media, usb, bluetooth, gracenote]
---

# Media Album Art

Where the CMU150 gets album art for USB and Bluetooth media, which image formats work, and how
the Gracenote service affects it.

## Overview

For USB media, the RACE media engine reads the picture embedded in the audio file. Only when that
fails does it fall back to Gracenote. Bluetooth media gets art only from Gracenote. Gracenote has
no reconnect logic: if `gracenote_server` is not up when a media process starts, that process
gets no Gracenote art for the rest of the boot.

Related: [[Audio Architecture]], [[Boot Timeline]].

## Reference

### USB media (RACE)

- Process `/jci/usbm/usbms` with `/usr/lib/librace_interface.so` (RACE).
- First choice: the picture embedded in the file (`race_get_albumart_info` /
  `race_read_albumart`: offset, size and MIME type of the embedded picture).
- Fallback: Gracenote (`Failed to retrieve Albumart from device, trying to get Gracenote Albumart`
  → `GRACENOTE_CoverArtLookup`).
- The art is saved as a BMP under `/tmp/albumart` and announced with the `com.jci.usbms`
  `AlbumArtReady` signal.
- RACE also uses Gracenote for metadata lookup (`GRACENOTE_DBLookup`), "More Like This" playlists
  (`race_gnw_get_morelikethis`) and a collection DB (`/tmp/gracenotedb/`, saved to
  `/data/gracenotedb_save/`).
- Failure strings: `Gracenote support is disabled`, `Can not connect to gracenote server.`,
  `Gracenote wrapper init failed`. No reconnect logic is visible in the strings.
- In `sm.conf`, `jciUSBMS` and `jciUSBM` do not depend on `gracenote_server`. They depend only on
  `devicemanager`, and on `jciUSBMS`/`jciBLMSettings`/`audio_manager`/`jciRM`. `jciBTMUSIC` does
  depend on `gracenote_server`.

### Bluetooth media

`bds`, `svcjcibtmusic.so`: no AVRCP 1.6 / BIP cover-art strings. Bluetooth art comes only from
Gracenote; otherwise the log shows `No gracenote update. No album art.`

What a cover art client finds in the stock stack:

- The service record of the remote control (controller role, `0x110e`) in `libbluego.so` has profile version 1.6.
- `AVRCP_GetTgVersion(channel)` and `AVRCP_GetRemoteTargetFeatures(channel)` return the version and the
  supported features from the record of the phone. Bit 8 (`0x100`) of the features means cover art.
- `AVRCP_CtGetMediaInfo(channel, request, mask)` turns bits 0-7 of the mask into attributes 1-8. The stock service
  asks with `0x7f`; attribute 8 is the image handle of the cover.
- `GOEP_*` is a general OBEX client over RFCOMM or L2CAP, used by the phone book import. The library has no code
  for the image profile itself.
- The player screen takes the picture as a path: `artworkImagePath` in `setNowPlayingConfig()` of
  `NowPlaying4Ctrl`.

### OBEX client of the stock Bluetooth stack

`libbluego.so` has a generic OBEX client (`GOEP_*`), which the phone book import uses. It also runs over
L2CAP, as cover art needs; covers of two phones were fetched this way. Calls return 0 for success and 2 for pending.

- `GOEP_RegisterClientEx(client, info)`: client block of `0x84` bytes. `info`: type (u8, `0x00`), event
  callback (`0x04`), object store table (`0x0c`: read, write, length, flexible read), security (`0x14`).
  The write function returns `0x20` for success and `0x43` for failure.
- `GOEP_TpConnect(client, link)`: `link` stays in use. Transport (u8, `0x00`: 8 = L2CAP, 4 = RFCOMM),
  address (`0x04`), service query (`0x14`) and its length (u16, `0x18`), query type (u8, `0x1a`: 6 = class
  and attributes), attribute that holds the channel number (u16, `0x1c`), protocol to look for (u16,
  `0x1e`).
- For cover art, the query asks service `0x110c` for attribute `0x000d` and the protocol is `0x0100`. In an
  emulator, the parser of the stack returned both L2CAP numbers of a sample player record: `0x001b`
  (browsing) and the dynamic one of the cover channel. The client takes the one above `0x1000`.
- `GOEP_Connect(client, {target, who, target length, ...})`, `GOEP_ClientQueueHeader(client, 0x30, handle, 7)`
  (image handle, converted to Unicode by the stack), `GOEP_Pull(client, {name, type, object, ...}, 0)`,
  `GOEP_ClientContinue(client)`, `GOEP_TpDisconnect(client)`.
- Events: `0x02` continue needed, `0x0e` complete, `0x0f` failed (operation at `0x01`: 1 connect, 5 pull;
  reason at `0x0a`), `0x10` link up, `0x11` link down, `0x12` to `0x14` link failed.
- Image handle of the track: `AVRCP_CtGetMediaInfo(channel, request, 0x80)`, attribute 8 in the answer.
  When the remote control link goes down, the stack returns every queued request with event `0x14`.

### Covers that phones send

- **Galaxy S23+**: the cover channel opened after the unit was paired again. The developer options showed
  *Bluetooth AVRCP version 1.6*, which had not been changed by hand. The first read of its service record still says version 1.4 without cover art,
  so a client must look up the channel and not trust that record. Pictures are baseline JPEG, 200 x 200.
- **iPhone, video in the browser**: the record says version 1.6 with cover art. The phone lists JPEG
  200 x 200 and 280 x 280, but most requests return the first 37174 bytes of a TIFF file (`4d 4d 00 2a`).
  In five of the tracks observed, a thumbnail request right after a request for 280 x 280 returned a JPEG. Three
  tracks without the 280 x 280 request gave no JPEG. Why is not known.
- A transfer takes 1 to 4 seconds while music plays over the same radio.

### What shows on a USB stick (FAT32)

| Track | Shown |
|---|---|
| embedded ID3v2 `APIC`, baseline JPEG 160×160 | yes |
| embedded `APIC`, progressive JPEG 457×639 | no: `race_dbm_get_albumart_info ... Marker FFC2 found`, then `error=0x313` |
| `Folder.jpg` / `AlbumArt*.jpg` next to the tracks, nothing embedded | no: RACE reads only the embedded picture |
| no picture | no |

Each failure then tries the Gracenote fallback (`race_gnw_get_albumart`). Progressive JPEG is not
supported.

### When Gracenote starts late

- If `gracenote_server` starts after the boot-time `usbms` (~21 s), RACE in that process logs
  `Gracenote wrapper init failed. Error=0x800`. Every later fallback fails with
  `race_gnw_get_albumart ... Recieved NULL Pointers`. Playback uses this process.
- A stick inserted later starts a separate indexing process, which connects to Gracenote normally.
- BTMUSIC that starts without Gracenote logs `ServiceInit) Gracenote Connect failed` and does not
  retry. Bluetooth tracks get title and artist but no art until the next boot.

## Verified on

Firmware `cmu150_EU_74.00.324A`; strings from the stock image, behaviour on a bench unit.
