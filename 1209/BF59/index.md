---
layout: pid
title: BFS9000
owner: jguillen-lab
license: MIT (hardware) / GPL-2.0-or-later (firmware)
site: https://github.com/jguillen-lab/BFS9000
source: https://github.com/jguillen-lab/BFS9000
---
BFS9000 is an open-source split mechanical keyboard based on Sofle-Pico. Each
half has 58 keys, a rotary encoder, per-key RGB lighting, an SSD1306 OLED and an
RP2040 controller. The KiCad schematics, PCB layout and enclosure files are
published under the MIT licence.

This PID identifies the USB HID keyboard of the wired version, which runs QMK
firmware (with Vial and VIA keymaps) licensed under GPL-2.0-or-later. The board
definition has been submitted to QMK: https://github.com/qmk/qmk_firmware/pull/26681
