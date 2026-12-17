---
layout: pid
title: Syncro H-Shifter
owner: deadbandlabs
license: GPL-2.0-or-later (software), CERN-OHL-W-2.0 (hardware)
site: https://deadband.dev/
source: https://github.com/deadbandlabs
---
Deadband Labs Syncro is an open-source USB HID force-feedback interceptor based
on the STM32MP135 MYIR MYC-YF135 system-on-module. This PID covers the H-shifter
application (cogbox) and the OS-only/recovery gadget.

The device exposes a HID joystick with 32 buttons and a 16-bit slider, a
vendor HID channel on usage page 0xFF00, and the xferd bulk HID interface on
usage page 0xFF01 for device management and firmware updates. The OS-only/recovery
gadget shares this PID and exposes the xferd interface (plus ECM networking
in dev mode) without the app HID functions.

Only one app is active at a time. The H-shifter has its own PID because the
same hardware also exposes the Syncro Wheel force-feedback personality under
1209:DB70; distinct identities keep game input bindings, DirectInput devices,
and host tools from confusing the two modes when the active app changes.

Hardware design: https://github.com/deadbandlabs/syncro-mainboard
(CERN-OHL-W-2.0).
OS: https://github.com/deadbandlabs/syncro-os (GPL-2.0-or-later).
Device apps and xferd: https://github.com/deadbandlabs/syncro-apps
(GPL-2.0-or-later).
Shared HID protocol: https://github.com/deadbandlabs/syncro-protocol
(GPL-2.0-or-later).
