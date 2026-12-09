---
layout: pid
title: MEL007 Open Firmware
owner: Hohlmann13
license: GPL-3.0
site: https://github.com/Hohlmann13/anycubic-i3-mega-tft-open-firmware
source: https://github.com/Hohlmann13/anycubic-i3-mega-tft-open-firmware
---
The USB device of an open-source replacement firmware for the original Anycubic i3 Mega touchscreen (board MEL007, Nuvoton NUC120LC1BN). The firmware and its LDROM bootloader turn the display's Mini-USB port into a CDC-ACM serial port, over which a host (for example a Raspberry Pi running KlipperScreen) draws on the 480x320 panel, reads the resistive touch and updates the firmware. All USB code is part of the project's GPL-3.0 source; the stock firmware's USB IDs are not used.
