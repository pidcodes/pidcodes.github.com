---
layout: pid
title: USB Microphone
owner: PhoneMic
license: MIT
site: https://github.com/z44440000z/phonemic-usb
source: https://github.com/z44440000z/phonemic-usb
---
A software-only, capture-only USB Audio Class 2 device for Windows.
The Rust process implements the USB descriptors, control requests and
isochronous audio stream over loopback USB/IP. It accepts 44.1 kHz mono
PCM from any host process. No custom hardware or proprietary client is required.