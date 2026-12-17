---
layout: pid
title: Pro
owner: hidhop
license: Apache-2.0 / CERN-OHL-P-2.0
site: https://hidhop.dftz.org/
source: https://github.com/nathanabrewer/hid-hop-firmware
---
HID-HOP Pro's application: the HID-HOP firmware as the project signs it for HID-HOP Pro (Stick C: nRF52840 module, ATECC608 secure element, USB-C), a composite device with a FIDO2/CTAP2 authenticator (FIDO HID), a keyboard and mouse bridged from a phone over Bluetooth (HID), and a CDC ACM serial port for RFC 9421 request signing and setup. A PID of its own so host tools need not parse a string to tell it from the open builds (1209:4848). Firmware: https://github.com/nathanabrewer/hid-hop-firmware (Apache-2.0). Hardware: https://github.com/nathanabrewer/hid-hop-stick (CERN-OHL-P-2.0).
