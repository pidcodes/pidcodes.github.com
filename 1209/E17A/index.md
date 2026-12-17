---
layout: pid
title: Audio Router
owner: eira
license: MIT
site: https://codeberg.org/eira/eira-RaspberryPi
source: https://codeberg.org/eira/eira-RaspberryPi
---

eira is an open-source audio routing platform based on the
Raspberry Pi, designed to improve audio accessibility,
particularly for people with asymmetrical hearing.

It enables flexible audio routing, individual audio processing
and distribution across multiple wired and wireless audio
interfaces, including hearing devices, headphones and speakers.

The platform is designed to support future extensions such
as Auracast broadcasting and relaying.

It uses the Linux USB gadget framework to provide USB Audio
Class 2 (UAC2) and CDC-NCM networking as a composite USB device.

A dedicated USB product ID is needed to provide a consistent
device identity across installations and avoid conflicts
with unrelated USB devices.
