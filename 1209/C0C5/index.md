---
layout: pid
title: usbcomcross
owner: vladimirgamalyan
license: MIT
site: https://github.com/vladimirgamalyan/usbcomcross
source: https://github.com/vladimirgamalyan/usbcomcross
---
A test rig for serial-port software on a Waveshare RP2040-Zero: two USB CDC-ACM ports bridged by a real UART line, plus a third CDC port for control. The control port injects faults (dropped, corrupted and delayed bytes, per-frame rules), sends BREAK, handles RTS/CTS, taps the line traffic and checks the wiring. Firmware in C on pico-sdk and TinyUSB; a Python package (comcross) with pytest fixtures drives the board from tests. A 3D-printable case is included.
