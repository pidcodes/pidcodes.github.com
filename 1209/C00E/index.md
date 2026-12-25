---
layout: pid
title: Cooee SDR
owner: vk3tr
license: GPLv3
site: https://github.com/VK3TR/Cooee.SDR
source: https://github.com/VK3TR/Cooee.SDR
---
Cooee SDR is open-source replacement firmware for the Malahit DSP1, a handheld HF-to-UHF
software-defined radio receiver built on an STM32H743 microcontroller. It provides the
receiver, the noise reduction, the decoders (FT8, FT4, WSPR, RTTY, SSTV and others) and the
user interface.

USB interface: a composite device with three CDC ACM serial ports (log and command console,
Kenwood TS-480 CAT control, and a screen mirror for a browser page), and in one mode a USB
Audio Class function for received audio and I/Q. The firmware is updated through the
STM32's own ROM DFU bootloader, which keeps ST's ID.

The radio hardware is a commercial product whose design is not published. The USB device
is defined entirely by this GPL-3.0 firmware: the descriptors, interfaces, protocols and
host tools are all in the repository, and none of them come from the hardware's maker.
The firmware currently uses the pid.codes test PID 1209:0001.
