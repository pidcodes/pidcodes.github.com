---
layout: pid
title: rpJTAG USB JTAG adapter
owner: klingler
license: CERN-OHL-S-2.0 (hardware), MIT (firmware)
site: https://www.klingler.net/
source: https://github.com/richardklingler/rpjtag
---
Open source USB JTAG adapter based on the Raspberry Pi RP2354A, with a level-shifted JTAG port for 1.15 V to 3.6 V targets.
The firmware (Pico SDK, TinyUSB) provides a CMSIS-DAP v2 interface, a vendor interface for fast FPGA loading
and boundary-scan sampling, and a CDC diagnostics port. The PCB is designed with KiCad.
