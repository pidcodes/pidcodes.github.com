---
layout: pid
title: ESP32-S3 USB/IP CMSIS-DAP v2 + CDC-ACM
owner: PanicBeforeUse
license: MIT
site: https://github.com/PanicBeforeUse/esp32s3-usbip-dap-cdc
source: https://github.com/PanicBeforeUse/esp32s3-usbip-dap-cdc
---

A wireless debug probe based on the ESP32-S3, providing CMSIS-DAP v2 for SWD and CDC-ACM for UART communication over USB/IP.

The project runs on off-the-shelf ESP32-S3 development boards and does not use a custom PCB. The USB device and its descriptors are implemented in firmware rather than using the chip's physical USB peripheral.

A dedicated PID allows users to build and use the same probe firmware without having to obtain individual VID/PID assignments.
