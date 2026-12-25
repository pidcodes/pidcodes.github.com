---
layout: pid
title: Copapy runner
owner: nonan.net
license: MIT
site: https://copapy.de/
source: https://github.com/Nonannet/copapy
---
Copapy is a Python framework for deterministic, low-latency real-time computations. The project provides prebuilt Copapy runner firmwares for off-the-shelf dev boards (including Teensy 4.1 and Raspberry Pi Pico 2). On these boards it exposes the same USB CDC ACM interface and protocol. The Copapy host Python package uses the VID/PID to find connected runners automatically. End users typically install the firmware unchanged on dev boards, so one shared PID for the project is a good fit.
