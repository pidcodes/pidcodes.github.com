---
layout: pid
title: ailink V2 Bootloader
owner: huanfly
license: CERN-OHL-P-2.0 (hardware), Apache-2.0 (firmware)
site: https://github.com/Huanfiy/ailink-hw-v2
source: https://github.com/Huanfiy/ailink-sw-v2
---

The bare-metal bootloader on the HPM5301 exposes a single USB CDC ACM port
for YMODEM firmware updates. It verifies the application image before booting
and can accept a new image after an interrupted update.

The updater uses the PID to distinguish the bootloader from the
[ailink V2 application](/1209/A152/) and the USB serial number to identify the same board across resets.
