---
layout: pid
title: Radio
owner: OpenRTX
license: GPL-3.0-or-later
site: https://openrtx.org/
source: https://github.com/OpenRTX/OpenRTX
---
OpenRTX is open-source firmware for amateur radio transceivers. It runs as custom firmware on existing
commercial radios, such as the TYT MD-UV380, replacing the manufacturer's firmware, and as the firmware of
bespoke hardware designed by the community, such as the open-hardware Module17 M17 modem. Its radios use
microcontrollers such as STM32 and NXP Kinetis parts. Over USB, the radio presents a CDC-ACM serial port for
CAT control and file transfer.

One PID covers every supported radio; the USB product string names the model. On commercial radios this PID
identifies the open firmware they run, not the radio.
