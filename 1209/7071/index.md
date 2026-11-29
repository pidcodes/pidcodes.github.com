---
layout: pid
title: BleRiot PY32F403 RF dongle
owner: drake.cz
license: MIT (software), CC-BY-SA-4.0 (hardware)
site: https://github.com/burgrp/bleriot
source: https://github.com/burgrp/bleriot
---
A USB radio dongle for the BleRiot register protocol.
The PY32F403 microcontroller controls a PAN2110 radio through three-wire SPI.
TinyGo firmware exchanges complete radio packets with the host through native
USB full-speed bulk endpoints.
The repository contains the KiCad schematic and layout, firmware, and Go host driver.

This device uses separate hardware and firmware from the USB-to-I2C bridge
registered as PID 7070 under the same owner.
