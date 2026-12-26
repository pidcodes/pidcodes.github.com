---
layout: pid
title: bc250rx Receiver
owner: LeanWasTaken
license: MIT
site: https://github.com/LeanWasTaken/bc250rx
source: https://github.com/LeanWasTaken/bc250rx
---
Open-source firmware that turns a Raspberry Pi Pico W into a wireless game
controller receiver, built for the AMD BC-250. It connects to an Xbox or
DualSense controller over Bluetooth and presents it to the host as a wired
one, with rumble. It remembers paired controllers and has its own
vendor-specific USB interface for status, settings and reboot to bootloader.
As an optional build feature, it can also press the BC-250's power button
from the controller.

This ID identifies the receiver itself, which it uses while no controller is
connected. With a controller connected it presents that controller's USB
identity.
