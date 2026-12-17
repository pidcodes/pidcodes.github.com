---
layout: pid
title: Xeneon Touch Bridge
owner: scyto
license: GPL-3.0
site: https://github.com/scyto/xeneon-touch
source: https://github.com/scyto/xeneon-touch/tree/main/bridge
---
USB bridge firmware for an RP2350 board that sits between the Corsair Xeneon Edge's touch controller and a Mac.
It enumerates the controller so that it reports 10-finger multi-touch, then presents the touch digitizer to the
host as its own USB HID device. The project's macOS driver matches this VID:PID to attach to the bridge, so the
bridge needs a stable ID of its own rather than the controller's.
