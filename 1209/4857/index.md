---
layout: pid
title: Virtual Audio Cable
owner: HYPEWave
license: MIT
site: https://github.com/HYPExMon5ter/hypewave
source: https://github.com/HYPExMon5ter/hypewave/blob/master/src-tauri/src/virtuals/windows.rs
---
A software-only virtual USB Audio Class 2 device that HYPEWave creates on
Windows to send a mix to the microphone input of another app. Each cable has
one stereo 48 kHz output and one stereo 48 kHz input.

There is no physical PCB or firmware. HYPEWave implements the device in Rust
using the usbip-audio library, and usbip-win2 attaches it to the same computer
over USB/IP. All cables use the same descriptor layout and are told apart by
serial number.
