---
layout: pid
title: Dev Kit Loader
owner: hidhop
license: Apache-2.0 / CERN-OHL-P-2.0
site: https://hidhop.dftz.org/
source: https://github.com/nathanabrewer/hid-hop-firmware
---
The bootloader of the HID-HOP dev kit (Stick C for developers): MCUboot in serial recovery over USB CDC ACM (MCUmgr), which starts any image a developer loads; it checks the image's hash, not a signature. A PID of its own so host tools can tell it from the HID-HOP application (1209:4848) and from HID-HOP Pro's update mode (1209:484A), which takes signed images only. Firmware: https://github.com/nathanabrewer/hid-hop-firmware (Apache-2.0). Hardware: https://github.com/nathanabrewer/hid-hop-stick (CERN-OHL-P-2.0).
