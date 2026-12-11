---
tags: [cmu150, android-auto, touch, input]
---

# Android Auto Touch Input

How `aap_service` turns panel touches into Android Auto touch events, and what the
protocol and the stock reader allow. Speed lock-out of touch: [[Touch Speed Restriction]].

## Panel

The touchscreen is capacitive multitouch, protocol B (`ABS_MT_SLOT`, `ABS_MT_TRACKING_ID`,
`ABS_MT_POSITION_X/Y`, `ABS_MT_TOUCH_MAJOR`). Raw node `event0` ("LVDS TouchScreen"); the
filtered mirror `event5` (`/dev/input/filtered-touchscreen0`) carries the same format.

## `AAPInputSource::onTouchEvent` (aap_service, 74.00.324A, `@000435f4`)

The event struct handed to it is multi-pointer:

| Offset | Field |
|--------|-------|
| `+0x00` | source: 1 = touch screen (`InputSource::reportTouch`), 2 = touch pad (`reportTouchPad`) |
| `+0x04` | pointer count |
| `+0x08` | X per pointer |
| `+0x30` | Y per pointer |
| `+0x58` | pointer id per pointer (rebased against the first id) |
| `+0x80` | action |
| `+0x84` | passed to the error log next to the action (likely the action index; unconfirmed) |

Action map (input → Android `MotionEvent`): 1 → `DOWN` (0), 2 → `UP` (1), 3 → `MOVE` (2),
4 → `POINTER_DOWN` (5), 5 → `POINTER_UP` (6). The protobuf `TouchEvent.Pointer` and
`PointerAction` types are linked in. So the function and the protocol accept two or more
pointers (pinch, two-finger gestures).

## Stock reader thread (same binary)

The thread that reads the touch node and calls `onTouchEvent` builds a single-pointer event
every time:

- pointer count fixed at 1, source fixed at touch screen;
- actions only 1 / 2 / 3 (down / up / move), derived from `ABS_MT_TOUCH_MAJOR > 0`;
- one X (`ABS_MT_POSITION_X`) and one Y (`ABS_MT_POSITION_Y`), no slot or tracking id;
- an event is committed only on `SYN_MT_REPORT` (protocol A), never on protocol-B `SYN_REPORT`.

Result: through the stock reader Android Auto gets one finger at most. A second finger
cannot be expressed by any input node format; it needs a caller that fills the struct with
two pointers and the `POINTER_DOWN` / `POINTER_UP` actions.

## Service constraints

`/jci/sm/sm.conf` (and `sm_WCP.conf`): `aap_service` runs with `retry_count="0"
reset_board="yes"`. A crash of the process reboots the unit, so any in-process change
(e.g. a preloaded library) carries a reboot-loop risk.
