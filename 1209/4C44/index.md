---
layout: pid
title: Legion Spectrum Keyboard (LampArray)
owner: hemiipatu
license: GPL-3.0
site: https://github.com/hemiipatu/LegionDynamicLighting
source: https://github.com/hemiipatu/LegionDynamicLighting
---
A virtual HID LampArray device that brings Windows Dynamic Lighting to Lenovo Legion laptops with a Spectrum per-key RGB keyboard. It is created by an open source user-mode (UMDF 2) HID minidriver, written in C, which passes the colours on to the laptop's own keyboard controller.

It is software only, with no PCB or firmware. Every copy of the driver creates the same device, and the project's companion app finds it by this ID, so one PID covers all users.
