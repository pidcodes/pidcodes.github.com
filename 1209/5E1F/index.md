---
layout: pid
title: FLAG
owner: seiro
license: MIT (firmware), CERN-OHL-P-2.0 (hardware)
site: https://github.com/DimTimTM/seiro-flag
source: https://github.com/DimTimTM/seiro-flag
---
SEIRO FLAG is an open-source sim-racing flag display: an ATmega32U4 (Pro Micro) drives a WS2812B 8x8 RGB matrix
behind smoked glass and shows race flags, gear, pit limiter and spotter information from SimHub.
The firmware is an independent implementation of SimHub's "Standard Serial" device protocol (USB CDC), with a
per-frame current limiter for USB power, link-loss handling and EEPROM-stored orientation (MIT).
Wiring and bill of materials are published under CERN-OHL-P-2.0.
