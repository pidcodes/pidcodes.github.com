---
layout: pid
title: pad360 DirectInput virtual gamepad
owner: victorbueno
license: MIT
site: https://github.com/victorbueno/pad360
source: https://github.com/victorbueno/pad360
---
pad360 is a Linux daemon written in Rust that turns generic DirectInput/HID gamepads (PS1/PS2 pads on USB adapters, DragonRise, no-name "USB Gamepad") into a virtual controller with working rumble, using uinput.

In its DirectInput mode the daemon creates a virtual USB HID gamepad and needs a stable, unique VID:PID so games, SDL and Steam can recognise it and so it never collides with a real device. It currently uses the shared test PID 1209:0001, which must not be shipped in redistributed software. This is a software-only device: there is no hardware design, and the source code (MIT) is public.
