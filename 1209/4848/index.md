---
layout: pid
title: Security Key
owner: hidhop
license: Apache-2.0 / CERN-OHL-P-2.0
site: https://hidhop.dftz.org/
source: https://github.com/nathanabrewer/hid-hop-stick
---
The open HID-HOP firmware (the original HID-HOP and the dev kit; HID-HOP Pro has 1209:484B) on its own stick (Stick C: nRF52840 module, ATECC608 secure element, USB-C) and on nRF52840 boards: a composite device with a FIDO2/CTAP2 authenticator (FIDO HID), a keyboard and mouse bridged from a phone over Bluetooth (HID), and a CDC ACM serial port for RFC 9421 request signing and setup. Hardware (KiCad): https://github.com/nathanabrewer/hid-hop-stick (CERN-OHL-P-2.0). Firmware (Zephyr, Rust): https://github.com/nathanabrewer/hid-hop-firmware (Apache-2.0).
