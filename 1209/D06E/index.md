---
layout: pid
title: SpareDongle
owner: valeronm
license: MIT
site: https://github.com/valeronm/spare-dongle
source: https://github.com/valeronm/spare-dongle
---
An open-source USB receiver for wireless keyboards and mice, based on the
nRF52840. It supports NuPhy 2.4G on NuPhy's QMK keyboards, and Logitech Unifying
and Bluetooth LE keyboards and mice, one protocol at a time. It runs on the Pro
Micro nRF52840, the SuperMini nRF52840 and the HOLYIOT nRF52840 USB dongle. No
additional wiring or custom PCB is required.

The firmware uses Zephyr and Nordic's Enhanced ShockBurst library. It presents
USB HID interfaces for keyboard and mouse input, consumer and system controls,
and vendor-defined diagnostics. An open-source terminal tool and desktop app
find the receiver by VID and PID to read diagnostics and control it. In
bootloader mode the board uses [PID D06F](https://pid.codes/1209/D06F/).
