---
layout: pid
title: "dub+special SP-1 FX"
owner: KiboHiFi
license: MIT
site: https://dubspecial.com/
source: https://github.com/roots-operator/dub-special-firmware
---
Clean-room bare-metal C11 open-source replacement firmware for the Teenage Engineering SP-1 (Nordic nRF52840). PID D0B3 enumerates as a class-compliant 48 kHz 16-bit stereo USB Audio Class 1.0 (UAC1) input device plus WebHID live telemetry interface for Mode 1 (4-Way Dub Preamp / LR4 Isolator) and Mode 3 (Dub Siren, Syndrum, Varispeed Echo, and Phaser FX Unit), separated from the USB-MIDI PIDs to avoid OS composite descriptor caching conflicts. Also serves paused-audio R1TX Transfer Mode (`bcdDevice 0x0102`, WebUSB/WINUSB bulk interface) for on-device eMMC management.
