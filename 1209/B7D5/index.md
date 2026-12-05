---
layout: pid
title: bt-headset-hid
owner: crazmoe
license: MIT
site: https://github.com/crazmoe/bt-headset-hid
source: https://github.com/crazmoe/bt-headset-hid
---
bt-headset-hid is an open-source (MIT) Linux daemon that makes the call
buttons of Bluetooth headsets work in softphones such as Teams, Zoom or
WebRTC browser apps. It translates the headset's HFP/HSP AT commands
(answer, hang up, mute) into a virtual USB HID telephony device (usage
page 0x0B: Hook Switch, Phone Mute, Off-Hook/Mute/Ring LEDs), created
through the kernel's /dev/uhid interface, so applications see it like a
USB headset dongle.

The project is software-only: there is no physical hardware, and every
installation presents the same virtual device. A fixed, registered
VID/PID is needed so that udev rules (hidraw access for browsers) and
applications can identify the device, and so it no longer has to use the
shared testing PID 1209/0001. Per-user PIDs would not make sense here,
same as for 1209/6ABB (Gabbro) and 1209/4C4B (localkey).
