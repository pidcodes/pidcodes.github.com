---
layout: pid
title: AirMic
owner: DramaLama25
license: MIT
site: https://github.com/DramaLama25/AirMic
source: https://github.com/DramaLama25/AirMic/tree/cb25c45ea1a26cc2e678c706da396ceb99e68276/experiments/usb-mic
---

AirMic turns an Android phone into a microphone for Windows. The phone sends
audio over Wi-Fi. On the PC, a Rust helper presents a capture-only USB Audio
Class 2 device over a local USB/IP connection. It exposes one 48 kHz mono
line input for voice calls, games and recording applications.

The device is implemented entirely in software. Windows enumerates the same
USB interface on each installation, so a single product ID lets Windows
recognize AirMic across reconnects and keep its settings separate from other
USB audio devices. The USB/IP host controller is installed separately.
