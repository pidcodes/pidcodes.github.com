---
layout: pid
title: TOUFU-FAN
owner: knightsam1991
license: CERN-OHL-S-2.0, MIT, GPL-2.0-only
site: https://github.com/knightsam1991/TOUFU-FAN-Controller
source: https://github.com/knightsam1991/TOUFU-FAN-Controller
---
TOUFU-FAN is an open-source 10-channel 4-pin PWM fan controller / hub built around the RP2354A. Each channel provides independent 25 kHz PWM and tachometer feedback, with an onboard 1-Wire temperature sensor and one external DS18B20 probe input. It can run standalone from onboard temperature curves, or be controlled from a PC via a Windows FanControl plugin, a Linux standard hwmon driver, or a built-in web dashboard served over a driverless USB virtual network adapter. The USB composite device provides a CDC-ACM serial port, a CDC-NCM network interface and a read-only MSC drive with the control page and installers. Hardware (Altium schematics, PCB, Gerber, BOM and 3D models) is licensed under CERN-OHL-S-2.0; firmware and the Windows plugin are MIT; the Linux kernel module is GPL-2.0-only.
