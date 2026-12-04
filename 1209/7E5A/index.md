---
layout: pid
title: Badge
owner: tessera
license: Apache-2.0, CERN-OHL-W-2.0
site: https://github.com/AntonioMR/tessera-fw
source: https://github.com/AntonioMR/tessera-fw
---
An open-hardware cryptographic identity badge in credit-card format, built on a Nordic nRF52840
with an ST25DV NFC tag and an STSAFE-A120 secure element. Over USB it is a composite device: an
OpenPGP card on a CCID interface, a FIDO2 security key on HID, a password keyboard on HID and a
management interface (MCUmgr SMP) on CDC ACM.

The firmware (Zephyr RTOS, nRF Connect SDK) is licensed under Apache-2.0:
https://github.com/AntonioMR/tessera-fw. The hardware (KiCad schematic and PCB) is licensed under
CERN-OHL-W-2.0: https://github.com/AntonioMR/tessera-hw/tree/dev.
