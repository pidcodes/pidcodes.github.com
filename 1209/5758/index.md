---
layout: pid
title: Multitone fast transfer
owner: w0ts
license: AGPL-3.0
site: https://github.com/w0ts/multitone
source: https://github.com/w0ts/dn2-wishes
---
A temporary USB mode of open-source firmware modifications for the Elektron Digitone II synthesizer. While samples are
sent to or read from the synthesizer, it appears as a USB MIDI device with one additional vendor-specific bulk interface
(WinUSB / WebUSB). Afterwards it returns to its normal USB mode and its normal ID. The first firmware with this mode is
Wishes; Multitone is the shared kit through which other Digitone II firmwares can use the same mode. The hardware is a
commercial product, so there are no PCB files.
