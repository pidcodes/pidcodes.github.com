---
layout: pid
title: tangLoader USB-JTAG bridge
owner: jsjdesigns
license: GPL-3.0
site: https://github.com/Thejayman77/tangLoader
source: https://github.com/Thejayman77/tangLoader/tree/main/bl616/usb_jtag
---
Firmware for the BL616 microcontroller on the Sipeed Tang Nano 20K that turns
the board's USB-C port into a vendor-specific USB-JTAG link to its Gowin FPGA.
The tangLoader controller (an ESP32-S3 USB host) finds the bridge by this
VID:PID and uses it to load cores, program the FPGA's flash and exchange shell
commands. Built with the Bouffalo SDK and CherryUSB.
