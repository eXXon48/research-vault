---
applet: "ash"
tags: [busybox/command]
skipped: true
---

# `ash`

> [!warning] Not captured
> This applet is skipped by the BusyBox Help dump because probing it
> with `--help` could reboot the unit, block, or daemonize (power/boot, shells, pagers, daemons).

Usage was therefore not recorded on the unit.

An assignment placed before a shell function call (`VAR=1 myfunc`) does not reach the
child processes the function starts (BusyBox 1.19.2, tested under qemu-arm with the stock
binary). Set the variable inside the function or export it first.

---
[[BusyBox|← All BusyBox commands]]
