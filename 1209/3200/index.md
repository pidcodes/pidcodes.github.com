---
layout: pid
title: MTvave-32
owner: dani-the-alien
license: MIT
site: https://github.com/dani-the-alien/MTvave-32
source: https://github.com/dani-the-alien/MTvave-32
---
MTvave-32 is open-source replacement firmware for the M-VAVE FM-1 pocket synthesizer (JieLi AC791N
microcontroller) that turns it into an MT-32-compatible MIDI sound module for DOS games, played from
DOSBox or a real PC with an MPU-401. It enumerates as a class-compliant USB MIDI device, with an
optional CDC serial console and optional USB Audio output, and it shows the games' MT-32 display
messages on the FM-1's screen. Firmware under MIT; its FM engine is Apache-2.0 (msfa) and its hardware
layer is MPL-2.0 (felucca-bsp). The FM-1 itself is a commercial board without published design files,
so this is a firmware-only project; it needs its own PID because it replaces the vendor firmware with a
different USB interface set and currently ships on the pid.codes testing PID (1209:0001).
