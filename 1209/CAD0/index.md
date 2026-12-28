---
layout: pid
title: Shokado
owner: blablack
license: GPL-3.0
site: https://blablack.github.io/shokado-firmware/
source: https://github.com/blablack/shokado-firmware
---
Open source replacement firmware for the 1010music bento, a portable groovebox. It is written from scratch in Rust for the bento's two chips, an STM32H747 and an STM32H750, and turns it into an 8 track groovebox with drum kits, multisamples, wavetables, a sequencer and effects. Over USB it is a serial port (CDC ACM), which a Python tool in the same repository uses to load new builds, copy files to the SD card and read logs. Not affiliated with 1010music.
