---
layout: pid
title: Syncro Wheel
owner: deadbandlabs
license: GPL-2.0-or-later (software), CERN-OHL-W-2.0 (hardware)
site: https://deadband.dev/
source: https://github.com/deadbandlabs
---
Deadband Labs Syncro is an open-source USB HID force-feedback interceptor based
on the STM32MP135 MYIR MYC-YF135 system-on-module. This PID covers the Wheel
application (tierod).

The device exposes a HID PID 1.01 force-feedback wheel interface, a vendor HID
channel on usage page 0xFF00, and the xferd bulk HID interface on usage page
0xFF01 for device management and firmware updates.

Only one app is active at a time. A separate PID is used because the same
hardware also exposes the H-shifter personality under 1209:DB70; distinct
identities stop games, DirectInput, and host tools from carrying wheel
bindings or cached configuration over to the H-shifter mode, and vice versa.

Hardware design: https://github.com/deadbandlabs/syncro-mainboard
(CERN-OHL-W-2.0).
OS: https://github.com/deadbandlabs/syncro-os (GPL-2.0-or-later).
Device apps and xferd: https://github.com/deadbandlabs/syncro-apps
(GPL-2.0-or-later).
Shared HID protocol: https://github.com/deadbandlabs/syncro-protocol
(GPL-2.0-or-later).
