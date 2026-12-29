---
layout: pid
title: ailink V2
owner: huanfly
license: CERN-OHL-P-2.0 (hardware), Apache-2.0 (firmware)
site: https://github.com/Huanfiy/ailink-hw-v2
source: https://github.com/Huanfiy/ailink-sw-v2
---

ailink V2 is a USB debug probe based on the HPMicro HPM5301. Its RT-Thread
firmware provides two USB CDC ACM UART bridges, a third CDC ACM port for
controlling eight GPIOs, and a CMSIS-DAP v2 interface for SWD debugging.

The [bootloader](/1209/A153/) uses a separate PID for firmware updates and recovery.
