---
layout: pid
title: USBTMC Serial Bridge
owner: AmagasaLaboratory
license: MIT
site: https://github.com/rain-yukizora/usbtmc-serial-bridge
source: https://github.com/rain-yukizora/usbtmc-serial-bridge
---

Firmware for the Raspberry Pi Pico 2 and Seeed XIAO RP2350
(RP2350). It bridges a hardware UART - RS-232C through an external
level converter - to a composite USBTMC + CDC device interface, so
an instrument with an RS-232C remote interface can be controlled as
a USBTMC instrument from NI-VISA, Keysight VISA and PyVISA. The CDC
port doubles as a transparent USB serial converter and configuration
console.

The USB device identity is defined entirely by this firmware, which
is why the PID is requested by the firmware project rather than by
end users.
