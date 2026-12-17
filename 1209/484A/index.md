---
layout: pid
title: Pro Update Mode
owner: hidhop
license: Apache-2.0 / CERN-OHL-P-2.0
site: https://hidhop.dftz.org/
source: https://github.com/nathanabrewer/hid-hop-firmware
---
The update mode of HID-HOP Pro (Stick C with the project's signed firmware): MCUboot in serial recovery over USB CDC ACM (MCUmgr), which starts only images signed by the project. A PID of its own so host tools can tell it from the HID-HOP application (1209:4848) and from the dev kit's open loader (1209:4849). Firmware: https://github.com/nathanabrewer/hid-hop-firmware (Apache-2.0). Hardware: https://github.com/nathanabrewer/hid-hop-stick (CERN-OHL-P-2.0).
