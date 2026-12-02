---
layout: pid
title: KeeTap/DigiMacro
owner: MarcoCarnut
license: GPL-2.0
site: https://digimacro.postcogito.org/
source: https://github.com/marcocarnut/KeeTap
---
A single-key USB macro keyboard and mouse driven by morse code tapped on a touch pad
or by an infrared remote, which can also type TOTP codes. KeeTap, on an ATmega32U4
(DFRobot Beetle), adds an on-device SSH signer (ECDSA P-256, approved by a tap), a
hardware random number generator and its own bootloader. Its smaller sibling DigiMacro
(ATtiny85 Digispark, https://github.com/marcocarnut/DigiMacro) may move to this ID
later; the firmware tells the two apart. Firmware and host software under GPL-2.0,
hardware description under CERN-OHL-P-2.0.
