---
layout: pid
title: Badge Bootloader
owner: tessera
license: Apache-2.0, CERN-OHL-W-2.0
site: https://github.com/AntonioMR/tessera-fw
source: https://github.com/AntonioMR/tessera-fw
---
The bootloader of the Tessera Badge (PID 7E5A): MCUboot with serial recovery over USB, which
exposes only the management interface (MCUmgr SMP on CDC ACM) to update the firmware.

The firmware (Zephyr RTOS, nRF Connect SDK, MCUboot) is licensed under Apache-2.0:
https://github.com/AntonioMR/tessera-fw. The hardware (KiCad schematic and PCB) is licensed under
CERN-OHL-W-2.0: https://github.com/AntonioMR/tessera-hw/tree/dev.
