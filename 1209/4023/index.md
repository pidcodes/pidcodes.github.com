---
layout: pid
title: USBTMC-USBCDC Bridge
owner: AmagasaLaboratory
license: MIT
site: https://github.com/rain-yukizora/usbtmc-usbcdc-bridge
source: https://github.com/rain-yukizora/usbtmc-usbcdc-bridge
---

Firmware for the Waveshare RP2350-USB-A board (RP2350). The board's
USB-A port works as a USB host for USB serial converters (Prolific
PL2303, FTDI, CP210x, CH34x and standard CDC devices), while the
USB-C device port presents a composite USBTMC + CDC interface to the
PC. Instruments whose only remote interface is a legacy USB serial
port - for example the HIOKI SS7012 DC signal source, whose PL2303TA
is refused by current Windows drivers - can then be used as native
USBTMC instruments from NI-VISA, Keysight VISA and PyVISA.

The USB device identity is defined entirely by this firmware; the
host board is an unmodified commercial product and the end user
cannot change the VID/PID, which is why the PID is requested by the
firmware project rather than by end users.
