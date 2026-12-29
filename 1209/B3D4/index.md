---
layout: pid
title: KEC keyboard and mouse switch
owner: GiT-BeDa
license: GPL-3.0
site: https://www.bk99.de/en/kec
source: https://github.com/GiT-BeDa/KleinerEingabeComputer
---
KEC switches one keyboard and one mouse between two PCs, either with a shortcut or by moving the pointer across the screen edge. One custom board carries two galvanically isolated RP2040 halves with USB-C, and a single PC can power both. This PID is used in normal operation, where each half appears to its PC as a USB HID keyboard and mouse. The firmware is based on hrvach/deskhop; the KiCad design files are under `hw/` and the firmware patch is under `firmware/` in the same repository.
