---
tags: [cmu150, display, wayland]
---

# Display Architecture

The display stack: the Wayland compositor and IVI layers, the three rendering clients, and which
screens work without Opera.

## Overview

The display is Wayland, with the compositor `wayland-viv-compositor` (Vivante GPU) and GENIVI
IVI-shell layer management (`wl_ivi`, `wl_ivi_shell`, `libwayland-ivi-*`; a vendor protocol, see "Compositor IVI protocol"). Clients draw independent surfaces
onto z-ordered IVI layers. Three clients render; only one of them is Opera.

A native IVI-shell client has its own layer above the HMI layer, so it keeps drawing when Opera
shows a black screen. It needs the compositor and VIM, so it can run only after SM has started
them.

Related: [[Audio Architecture]], [[Screen Capture]], [[01-architecture-and-boot]],
[[Boot Timeline]] ("Screens during boot").

## Reference

### Rendering clients

| Client | Kind | What it draws |
|---|---|---|
| `/jci/nativegui/svcjcinativeguictrl` (+ `svcjcinativegui.so`) | native Wayland | static PNGs only: boot splash, SafetyText (warning not to watch while driving), NoVideoSignal, PSMOpen (~101 images) |
| `/jci/cpugauge/jci_cpu_gauge` | native Wayland + Cairo | live text overlay (CPU, memory, threads, Linux version) |
| Opera / `jciMMUI` | Opera | the HMI: the JS/HTML apps under `/jci/gui` |

### `jci_cpu_gauge`

A standalone native Wayland client, 76 475 bytes, ARMv7 ELF. From `DT_NEEDED` and the dynamic
symbols:

| Item | Content |
|---|---|
| `NEEDED` | `libwayland-client.so.0`, `libwayland-ivi-client.so.0`, `libwayland-ivi-shell-client.so.1`, `libcairo.so.2`, `libjcivim_api.so`, plus `libjcicommon`, `libjcipc`, `libjcipcapi`, `libstdc++`, `libm`, `libpthread`, `libc` |
| Wayland | `wl_display_connect`, `wl_proxy_marshal*`; binds `wl_compositor`, `wl_shell`, `wl_ivi_shell`, `wl_shm`; `wl_shm_create_pool` / `wl_shm_create_buffer` (its own buffer) |
| Drawing | `cairo_*`: `cairo_image_surface_create_for_data`, `cairo_show_text`, move, rect, stroke |
| Strings | `ws_tm_draw`, `draw_fullscreenversion`, `draw_smallwindowversion`, `wl_display_bind('wl_ivi_shell')` |
| Input | hardware keys directly through VIM (`libjcivim_api`, `VIMC_Open` / `AddClient`) |

- No libwebsockets, no Opera or HMI dependency, no network socket (the only "connect" is
  `wl_display_connect`).
- Toggled by a hardware key through `systemHooks.sh` `SYSTEM_CPUGAUGE_TOGGLE` →
  `jci-cpugauge.sh on|off|toggle|display_off`. Flag file: `/data/integration/cpugauge_off_flag`
  (`-e` = `display_off`).

### GPU and OpenGL ES

| Item | Content |
|---|---|
| Libraries | `libEGL-wl.so`, `libGLESv2-wl.so`, `libGAL-wl.so` (Vivante, Wayland flavour) |
| API | OpenGL ES 2.0 only; `GL_SHADING_LANGUAGE_VERSION` "OpenGL ES GLSL ES 1.00"; no ES 3.x |
| Missing extension | `GL_OES_vertex_array_object` (no VAOs) |
| Present extensions (selection) | `GL_OES_mapbuffer`, `GL_OES_element_index_uint`, `GL_OES_depth24`, `GL_OES_packed_depth_stencil` |
| Window glue | `wl_egl_window_create` is exported by `libEGL-wl.so` itself (no separate `libwayland-egl`) |
| Wayland client ABI | 1.4 era: has `wl_proxy_marshal_constructor` and `wl_display_prepare_read`, no `wl_proxy_marshal_flags` |

- Context sharing: `eglCreateContext` with a share context returns `EGL_BAD_MATCH` (0x3009) when
  the share context is already current on another thread. Creating both contexts before either is
  made current works.
- The compositor blends a surface by its buffer alpha. `eglChooseConfig` lists ARGB configs first
  even with `EGL_ALPHA_SIZE` 0; select a config whose alpha size is 0 (one exists with depth 24 /
  stencil 8) for an opaque surface.
- A GLES 2.0 client at 800×480 runs at 61 fps (vsync-locked) with the HMI running.
- GPU memory: the GPU has no dedicated memory; driver `galcore` (Galcore 4.6.9.9754 in `dmesg`)
  serves buffers from a reserved DDR pool. A GL client maps `/dev/galcore` as one 256 MB region
  with Rss 0 in `/proc/<pid>/smaps`, so textures and GPU buffers do not show in the client's RSS;
  CPU-side copies kept by the client (vertex data, glyph caches) do.

Renderers that require OpenGL ES 3 (current releases of several map engines) do not run on this
GPU; an ES 2.0 code path without VAOs is needed.

### Compositor IVI protocol

The compositor is XS Embedded `wlxs` 0.13.5 with the plugins `ivi`, `viv-output`, `notify`, `xkb`
and `screenshooter`. Its IVI protocol is not the GENIVI `ivi-application` protocol. Surfaces are
addressed by **name**, not by numeric id.

| Interface | Requests (opcode) | Events |
|---|---|---|
| `wl_ivi` | `register_surface(o wl_surface, s name)` (0) | — |
| `wl_ivi_shell` | `create_animation_group(n)` (0), `set_keyboard_focus` (1), `surface_snapshot` (2), `observe` (3), `output_snapshot` (4) | `surface_registered(s)`, `surface_deregistered(s)` |
| `wl_ivi_animation_group` | `start` (0), `stop` (1), `finish` (2), `destroy` (3), `add_trigger` (4), `animate_scalar(s u u u f u u)` (5), `animate_cubicbezier2d` (6) | — |

`animate_scalar` arguments: surface name, property id, start time, end time, value (`wl_fixed`),
ease mode, ease function. Times 0/0 apply the value at once after `start`.

| Property id | Property |
|---|---|
| 0 | position |
| 1 | z-order |
| 2 | alpha |
| 3 | size |
| 4 | origin |
| 5 | crop |
| 6 | destination |
| 7–10 | corners |
| 11 | picking alpha |
| 12 | rotation |

- `/etc/wayland/compositor.conf` sets `initial-visibility = hide`: a newly registered surface is
  invisible until a client sets its alpha (and z-order) through an animation group.
- Z-order: the HMI surface sits above z-order 100; a client surface at 10000 is drawn above it.
- The stock CLI `/usr/bin/ivi-shell` drives the same requests (options
  `f:a:p:s:z:o:c:d:r:0:1:2:3:C:D:P:gh`); it connects to the display before parsing `-h`.
- The HMI side controls surfaces by name through the Opera plugin `waylandmanager.so`
  (`com.jci.WaylandManager`: `HideAll`, `ShowSurface`, `SetRequiredSurfaces`). Known names
  include `JCI_OPERA_PRIMARY`, `NNG_NAVI_MAP1`, `NNG_NAVI_MAP2` and `NNG_NAVI_HMI` (the navigation
  application's surfaces).

### Navigation surfaces and Opera layering

The embedded navigation app (`/jci/gui/apps/emnavi/js/emnaviApp.js`) shows its native surfaces
together with Opera; Opera is never hidden.

| Item | Content |
|---|---|
| Native surface names | `NNG_NAVI_ID`, `NNG_NAVI_MAP1`, `NNG_NAVI_MAP2`, `NNG_NAVI_HMI`, `NNG_NAVI_TWN` |
| Per-context switch | each context has `properties.visibleSurfaces` (list of names) and `keybrdInputSurface` |
| Framework | `GuiFramework._showTemplateSurfaces` / `_hideTemplateSurfaces` → `utility.setRequiredSurfaces(list, fadeOpera)` → `waylandmanager.so` `SetRequiredSurfaces("A,B,...", fade)`; names not in the list are hidden; `JCI_OPERA_PRIMARY` always stays in the list |
| Keyboard focus | `utility.setInputSurface(name)` (map context: `NNG_NAVI_ID`; Opera dialogs over the map: `JCI_OPERA_PRIMARY`) |
| Opera page over the map | template `EmNaviTmplt`: full screen 800×480, `background: transparent` |

- The navigation engine process is SM service `NNG` (`/data/navi/jci-linux_imx6_volans-release`,
  `autorun="no"`, `affinity_mask="0x02"`, core 1). The `jci_service` `jcinavi`
  (`/jci/navi/svcjcinavi.so`, after `stage_navi`, VBS, LDS, USB manager) starts and restarts it
  (`sm.conf`).
- The navigation SD slot is an internal USB card reader on the second host bus (`usb 2-1.1`,
  `0508:b000`, "clarion Ultra Fast Media Reader", SCSI "Ultra HS-COMBO 2.03"), authorized by the
  USB manager and attached as `/dev/sda`. A generic 16 GB card was detected with its full
  capacity, but every read returned a medium error (sense key 3, ASC 0x11), so nothing mounted;
  the same card reads fine in a PC reader, so the failure is card/bridge compatibility, not
  capacity. The failing card was an Integral UltimaPro 16 GB SDHC Class 10; an unbranded 32 GB
  SDHC FAT32 card mounts and reads normally (29.1G usable). A readable 8 GB FAT32 card is mounted at `/tmp/mnt/sd_nav` (`vfat rw,sync,dirsync,noatime`,
  `fmask=0000,dmask=0000`, `errors=remount-ro`) about 2 s after detection; the unit creates an
  empty `content/` directory in its root on insertion. The mount uses `iocharset=iso8859-1`, so
  long file names outside Latin-1 (Cyrillic, emoji) are listed as `?`; map files should use
  ASCII names.
- Opera is composited above the navigation surfaces with per-pixel alpha: transparent parts of the
  page show the map, and Opera dialogs (for example `AddressNotFound`, `Dialog3Tmplt`) are drawn on
  top of a visible map.
- `waylandmanager.so` also knows `JCI_OPERA_SECONDARY`, `NATGUI_SURFACE`, `TV_TOUCH_SURFACE` and the
  boot-logo surfaces; it moves surfaces and sets alpha through `IVI_UTILS_MoveSurface` /
  `IVI_UTILS_SetAlpha` and forwards to `NATIVEGUICTRL_SetRequiredSurfaces`.

### Compositor input

`/etc/wayland/compositor.conf` gives the compositor itself the input devices:
`input = /dev/input/filtered-keyboard0, /dev/input/filtered-mouse0, /dev/input/filtered-touchscreen0`,
with `disable-click-focus = 1`, `disable-touch-focus = 1` and `picking-alpha = 1` (alpha threshold
for picking). Touch therefore reaches Wayland clients through the compositor's seat; the picking
threshold suggests that fully transparent pixels of an upper surface do not take the touch.
Not yet verified on a unit.

### Diagnostics menu

The key combination Mute + Music + Favourite held 3–5 s opens a number pad that takes 2-digit codes
("Invalid" on a wrong code). It is `/jci/gui/apps/diag/js/diagApp.js` ("IHU GUI Test Screen
Diagnostics", JS/HTML, `baseApp`). It looks native only because `diagApp.css` is 0 bytes
(unstyled). It renders in Opera, so it disappears with an Opera black screen.

### Factory test mode

Fully native, no Opera:

1. `autostart` reads `/data_persist/testmode.conf`, before SM starts.
2. `TDE_TRIG_TEST_MODE` → `start_test_mode.sh` kills the normal compositor and relaunches
   `wayland-viv-compositor` with `/etc/wayland/compositor_testmode.conf`.
3. It runs the native `testapp` / `testdiag` (`/jci/testapp`, `/jci/testdiag`).

Opera (`/jci/opera/opera`) never starts. No key combination writes `testmode.conf` at run time;
only `testapp` itself does.

## Verified on

Stock rootfs of firmware `cmu150_EU_74.00.324A` (ELF and script analysis).
