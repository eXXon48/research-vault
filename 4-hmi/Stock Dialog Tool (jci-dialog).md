---
tags: [cmu150, hmi, dialog, tools]
---

# Stock Dialog Tool (jci-dialog)

`/jci/tools/jci-dialog` draws a modal dialog over the HMI from a shell. It blocks until a button
is pressed and returns the answer as its exit code.

## Usage

```
jci-dialog --confirm --title=TITLE --text=TEXT --ok-label=YES --cancel-label=NO
```

Styles: `--info`, `--warning`, `--error`, `--question`, `--confirm`, `--3-button-dialog`
(with `--button3-label=STRING`). `--no-cancel` hides the cancel button.

- Exit code 0: the OK button was pressed.
- Exit code 1: the cancel button was pressed.
- Exit code 2: the third button was pressed (`--3-button-dialog`).

There is no timeout option. To time out, kill the process (`killall jci-dialog`).

## Environment

Started from a plain SSH shell, the tool crashes with SIGSEGV (exit code 139). It works with the
environment that the stock GUI processes use:

```
LD_LIBRARY_PATH=/jci/lib:/jci/opera/3rdpartylibs/freetype
JCI_SERVICE_BUS=unix:path=/tmp/dbus_service_socket
JCI_HMI_BUS=unix:path=/tmp/dbus_hmi_socket
XDG_RUNTIME_DIR=/tmp
HOME=/
```

The dialog is drawn on top of the current screen and can be answered by touch.

## Verified on

Firmware `cmu150_EU_74.00.324A`, live unit (screenshot and exit codes).
