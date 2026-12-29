---
layout: pid
title: KORE 2 MIDI firmware
owner: Sysex89
license: MIT
site: https://github.com/Sysex89/kore2
source: https://github.com/Sysex89/kore2
---
Open source replacement firmware for the Native Instruments KORE 2, a discontinued USB controller (eight knobs, a wheel, 22 buttons, a 128x64 LCD and MIDI DIN jacks) built on a Cypress FX2LP (CY7C68013A, 8051 core). It turns the KORE 2 into a class-compliant USB-MIDI 1.0 device with two ports, the panel's controls and the DIN jacks, that works on the operating system's built-in MIDI driver. Written in C for SDCC. The same repository has the loader that puts the firmware into the FX2's RAM when the unit is plugged in, a host library (libkore2) and a test bench.
